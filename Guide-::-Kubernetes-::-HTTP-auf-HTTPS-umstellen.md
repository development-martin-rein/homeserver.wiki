Dieses Dokument beschreibt, wie Dienste im HomeLab von HTTP auf HTTPS umgestellt werden, wie Zertifikate automatisch über cert-manager erzeugt werden und was beim Einhängen neuer Services zu beachten ist.

---

## Zielbild

Der Gateway stellt intern HTTPS für Dienste unter `home.lan` bereit.

Beispiele:

```text
https://nextcloud.home.lan
https://nextcloud-staging.home.lan
https://gitlab.home.lan
```

HTTP kann für einzelne Dienste deaktiviert werden, indem die jeweilige `HTTPRoute` nur noch an den HTTPS-Listener des Gateways gebunden wird.

---

## Beteiligte Komponenten

### Envoy Gateway

Envoy Gateway stellt den zentralen Einstiegspunkt in den Cluster bereit.

Der Gateway hat eine feste interne LoadBalancer-Adresse, zum Beispiel:

```text
192.168.178.240
```

Über diese Adresse werden die internen Dienste im Heimnetz erreicht.

### Gateway API

Die Gateway API definiert:

- den zentralen `Gateway`
- die Listener für HTTP und HTTPS
- die `HTTPRoute` Ressourcen der einzelnen Dienste

### cert-manager

cert-manager erzeugt und erneuert Zertifikate automatisch.

In diesem Setup wird eine interne lokale Zertifizierungsstelle verwendet, weil Domains wie `home.lan` nicht öffentlich über Let's Encrypt validiert werden können.

### Lokale Home-LAN-Zertifizierungsstelle

Für interne Domains wird eine eigene Zertifizierungsstelle verwendet.

Diese erzeugt Zertifikate für interne Dienste wie:

```text
*.home.lan
nextcloud.home.lan
nextcloud-staging.home.lan
gitlab.home.lan
```

---

## Warum HTTPS notwendig ist

Viele Anwendungen funktionieren hinter HTTP nur eingeschränkt oder fehlerhaft.

Typische Probleme ohne korrektes HTTPS sind:

- fehlerhafte Login-Weiterleitungen
- Cookies werden nicht korrekt gesetzt
- Benutzer können nicht sauber angelegt werden
- falsche interne Links
- falsche WebDAV- oder API-Adressen
- Browser-Warnungen oder blockierte Funktionen
- Anwendungen leiten von HTTPS wieder zurück auf HTTP

Bei Nextcloud muss zusätzlich die Anwendung selbst wissen, dass sie extern über HTTPS erreichbar ist.

---

## Gateway mit HTTP und HTTPS

Der zentrale Gateway besitzt einen HTTP- und einen HTTPS-Listener.

Beispiel:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: home-gateway
  namespace: gateway-system
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All

    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.home.lan"
      tls:
        mode: Terminate
        certificateRefs:
          - name: home-gateway-tls
            kind: Secret
      allowedRoutes:
        namespaces:
          from: All
```

Wichtig:

```text
home-gateway-tls
```

ist das TLS Secret, das von cert-manager automatisch erzeugt wird.

Das Secret muss im gleichen Namespace liegen wie der Gateway:

```text
gateway-system
```

---

## Automatische Zertifikatserzeugung mit cert-manager

Die Zertifikatserzeugung besteht aus mehreren Schritten.

### 1. SelfSigned ClusterIssuer

Dieser Issuer wird verwendet, um eine lokale Zertifizierungsstelle zu erzeugen.

Datei:

```text
kustomize/infra/cert-manager/home-lan-selfsigned-clusterissuer.yaml
```

Inhalt:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: home-lan-selfsigned-issuer
spec:
  selfSigned: {}
```

---

### 2. Lokale Home-LAN-CA erzeugen lassen

Datei:

```text
kustomize/infra/cert-manager/home-lan-ca-certificate.yaml
```

Inhalt:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: home-lan-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: HomeLab Local CA
  secretName: home-lan-ca
  duration: 87600h
  renewBefore: 720h
  privateKey:
    algorithm: RSA
    size: 4096
  issuerRef:
    name: home-lan-selfsigned-issuer
    kind: ClusterIssuer
    group: cert-manager.io
```

Dadurch erzeugt cert-manager automatisch das Secret:

```text
cert-manager/home-lan-ca
```

Dieses Secret enthält die lokale Zertifizierungsstelle.

---

### 3. CA ClusterIssuer anlegen

Datei:

```text
kustomize/infra/cert-manager/home-lan-ca-clusterissuer.yaml
```

Inhalt:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: home-lan-ca-issuer
spec:
  ca:
    secretName: home-lan-ca
```

Dieser Issuer verwendet die automatisch erzeugte Home-LAN-CA.

---

### 4. Gateway-Zertifikat erzeugen lassen

Datei:

```text
kustomize/infra/gateway/home-gateway-certificate.yaml
```

Inhalt:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: home-gateway-tls
  namespace: gateway-system
spec:
  secretName: home-gateway-tls
  duration: 2160h
  renewBefore: 360h
  privateKey:
    algorithm: RSA
    size: 2048
  dnsNames:
    - "*.home.lan"
    - nextcloud.home.lan
    - nextcloud-staging.home.lan
    - gitlab.home.lan
  issuerRef:
    name: home-lan-ca-issuer
    kind: ClusterIssuer
    group: cert-manager.io
```

Dadurch erzeugt cert-manager automatisch das Secret:

```text
gateway-system/home-gateway-tls
```

Dieses Secret wird vom HTTPS-Listener des Gateways verwendet.

---

## Kustomization-Dateien erweitern

### cert-manager

Datei:

```text
kustomize/infra/cert-manager/kustomization.yaml
```

Beispiel:

```yaml
resources:
  - namespace.yaml
  - helmrepository.yaml
  - helmrelease.yaml
  - home-lan-selfsigned-clusterissuer.yaml
  - home-lan-ca-certificate.yaml
  - home-lan-ca-clusterissuer.yaml
```

Alte oder doppelte Issuer-Dateien sollten entfernt werden, wenn sie nicht mehr verwendet werden.

Beispiel:

```text
home-lan-clusterissuer.yaml
```

Wenn diese Datei durch `home-lan-ca-clusterissuer.yaml` ersetzt wurde, sollte sie gelöscht oder nicht mehr in der Kustomization referenziert werden.

---

### Gateway

Datei:

```text
kustomize/infra/gateway/kustomization.yaml
```

Beispiel:

```yaml
resources:
  - namespace.yaml
  - gatewayclass.yaml
  - gateway.yaml
  - home-gateway-certificate.yaml
```

---

## Dienst nur über HTTPS veröffentlichen

Damit ein Dienst nur noch über HTTPS erreichbar ist, wird in der `HTTPRoute` der HTTPS-Listener explizit referenziert.

Wichtig ist:

```yaml
sectionName: https
```

Beispiel für Nextcloud Production:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nextcloud
  namespace: nextcloud-production
spec:
  hostnames:
    - nextcloud.home.lan
  parentRefs:
    - name: home-gateway
      namespace: gateway-system
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: nextcloud
          port: 80
```

Der Backend-Service kann intern weiterhin HTTP verwenden.

Die TLS-Terminierung passiert am Gateway.

Das bedeutet:

```text
Client → HTTPS → Gateway → HTTP → Service im Cluster
```

---

## HTTP für einen Dienst deaktivieren

HTTP wird deaktiviert, indem die `HTTPRoute` nicht mehr allgemein an den Gateway gebunden wird, sondern nur noch an den HTTPS-Listener.

Vorher:

```yaml
parentRefs:
  - name: home-gateway
    namespace: gateway-system
```

Nachher:

```yaml
parentRefs:
  - name: home-gateway
    namespace: gateway-system
    sectionName: https
```

Dadurch wird die Route nicht mehr über den HTTP-Listener auf Port 80 angenommen.

---

## GitLab auf HTTPS umstellen

Für GitLab sollte ein Host unter `home.lan` verwendet werden.

Empfohlen:

```text
gitlab.home.lan
```

Nicht mehr empfohlen:

```text
gitlab.system
```

Grund:

Das Gateway-Zertifikat deckt `*.home.lan` ab.

### GitLab HTTPRoute

Datei:

```text
kustomize/production/gitlab/httproute.yaml
```

Beispiel:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: gitlab
  namespace: gitlab-production
spec:
  hostnames:
    - gitlab.home.lan
  parentRefs:
    - name: home-gateway
      namespace: gateway-system
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: gitlab-webservice-default
          port: 8181
```

Der Name und Port des Backend-Service müssen zur tatsächlichen GitLab-Installation passen.

Prüfen mit:

```bash
kubectl get svc -n gitlab-production
```

### GitLab HelmRelease

In der GitLab HelmRelease sollte GitLab auf HTTPS und `home.lan` gesetzt werden.

Beispiel:

```yaml
global:
  hosts:
    domain: home.lan
    https: true
    gitlab:
      name: gitlab.home.lan
  ingress:
    enabled: false
```

Wichtig:

```yaml
https: true
```

Damit GitLab selbst Links, Redirects und Clone-Adressen mit HTTPS erzeugt.

---

## Nextcloud Production auf HTTPS umstellen

Die `HTTPRoute` von Nextcloud Production sollte nur an den HTTPS-Listener gebunden werden.

Datei:

```text
kustomize/production/nextcloud/httproute.yaml
```

Wichtig:

```yaml
sectionName: https
```

Zusätzlich muss Nextcloud selbst auf HTTPS eingestellt werden.

Im Container:

```bash
kubectl exec -it -n nextcloud-production deploy/nextcloud -- bash
```

Dann:

```bash
su -s /bin/bash www-data -c "php occ config:system:set overwritehost --value=nextcloud.home.lan"
su -s /bin/bash www-data -c "php occ config:system:set overwriteprotocol --value=https"
su -s /bin/bash www-data -c "php occ config:system:set overwrite.cli.url --value=https://nextcloud.home.lan"
su -s /bin/bash www-data -c "php occ config:system:set trusted_domains 1 --value=nextcloud.home.lan"
su -s /bin/bash www-data -c "php occ maintenance:repair"
```

Wenn Nextcloud hinter dem Gateway falsche Proxy-Informationen erkennt, kann zusätzlich ein Trusted Proxy gesetzt werden.

Beispiel für k3s:

```bash
su -s /bin/bash www-data -c "php occ config:system:set trusted_proxies 0 --value=10.42.0.0/16"
```

---

## Nextcloud Staging auf HTTPS umstellen

Empfohlener Host:

```text
nextcloud-staging.home.lan
```

Nicht ideal:

```text
nextcloud.staging.home.lan
```

Grund:

Ein Zertifikat für `*.home.lan` deckt `nextcloud-staging.home.lan` ab, aber nicht automatisch mehrstufige Namen wie `nextcloud.staging.home.lan`.

Datei:

```text
kustomize/staging/nextcloud/httproute.yaml
```

Beispiel:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nextcloud
  namespace: nextcloud-staging
spec:
  hostnames:
    - nextcloud-staging.home.lan
  parentRefs:
    - name: home-gateway
      namespace: gateway-system
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: nextcloud
          port: 80
```

Nextcloud Staging muss ebenfalls intern auf HTTPS eingestellt werden:

```bash
kubectl exec -it -n nextcloud-staging deploy/nextcloud -- bash
```

Dann:

```bash
su -s /bin/bash www-data -c "php occ config:system:set overwritehost --value=nextcloud-staging.home.lan"
su -s /bin/bash www-data -c "php occ config:system:set overwriteprotocol --value=https"
su -s /bin/bash www-data -c "php occ config:system:set overwrite.cli.url --value=https://nextcloud-staging.home.lan"
su -s /bin/bash www-data -c "php occ config:system:set trusted_domains 1 --value=nextcloud-staging.home.lan"
su -s /bin/bash www-data -c "php occ maintenance:repair"
```

---

## Neuen Service über HTTPS einhängen

Wenn ein neuer Dienst über HTTPS veröffentlicht werden soll, sind diese Punkte wichtig.

### 1. Hostnamen festlegen

Der Hostname sollte unter `home.lan` liegen.

Beispiele:

```text
grafana.home.lan
vaultwarden.home.lan
paperless.home.lan
wiki.home.lan
```

Nicht ideal sind mehrstufige Subdomains wie:

```text
service.staging.home.lan
```

wenn nur ein Zertifikat für `*.home.lan` verwendet wird.

Besser:

```text
service-staging.home.lan
```

---

### 2. DNS oder Hosts-Datei anpassen

Der Hostname muss auf die Gateway-Adresse zeigen.

Beispiel:

```text
192.168.178.240 grafana.home.lan
```

Unter Linux:

```bash
sudo nano /etc/hosts
```

Unter Windows:

```text
C:\Windows\System32\drivers\etc\hosts
```

---

### 3. HTTPRoute anlegen

Beispiel:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: grafana
  namespace: grafana-production
spec:
  hostnames:
    - grafana.home.lan
  parentRefs:
    - name: home-gateway
      namespace: gateway-system
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: grafana
          port: 80
```

Wichtig:

```yaml
sectionName: https
```

Damit der Dienst HTTPS-only ist.

---

### 4. Zertifikat prüfen oder erweitern

Wenn das Zertifikat `*.home.lan` enthält, sind einfache Subdomains automatisch abgedeckt.

Abgedeckt:

```text
grafana.home.lan
gitlab.home.lan
nextcloud.home.lan
```

Nicht automatisch abgedeckt:

```text
grafana.staging.home.lan
nextcloud.staging.home.lan
```

Für solche Namen müsste das Zertifikat erweitert werden.

Datei:

```text
kustomize/infra/gateway/home-gateway-certificate.yaml
```

Beispiel:

```yaml
dnsNames:
  - "*.home.lan"
  - "*.staging.home.lan"
  - nextcloud.home.lan
  - nextcloud-staging.home.lan
  - gitlab.home.lan
```

Danach erzeugt cert-manager das Gateway-Zertifikat neu beziehungsweise erneuert es.

---

## Lokale CA auf Clients vertrauen

Da die Zertifikate von einer internen HomeLab-CA stammen, müssen Clients dieser CA vertrauen.

### CA-Zertifikat aus Kubernetes exportieren

```bash
kubectl get secret home-lan-ca -n cert-manager -o jsonpath='{.data.tls\.crt}' | base64 -d > home-lan-ca.crt
```

Falls das Zertifikat im Secret unter `ca.crt` liegt:

```bash
kubectl get secret home-lan-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > home-lan-ca.crt
```

Prüfen:

```bash
cat home-lan-ca.crt
```

Erwartung:

```text
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

---

## CA-Zertifikat unter Linux installieren

Unter Debian und Ubuntu wird eine lokale CA üblicherweise hier abgelegt:

```text
/usr/local/share/ca-certificates/
```

Beispiel:

```bash
sudo cp home-lan-ca.crt /usr/local/share/ca-certificates/home-lan-ca.crt
sudo update-ca-certificates
```

Danach liegt das Zertifikat im System-Truststore.

Hinweis:

Firefox unter Linux nutzt häufig einen eigenen Zertifikatsspeicher. Deshalb kann es notwendig sein, die CA zusätzlich direkt in Firefox zu importieren.

---

## CA-Zertifikat in Firefox importieren

Firefox:

```text
Einstellungen
Datenschutz & Sicherheit
Zertifikate
Zertifikate anzeigen
Zertifizierungsstellen
Importieren
```

Datei auswählen:

```text
home-lan-ca.crt
```

Beim Import aktivieren:

```text
Dieser Zertifizierungsstelle vertrauen, um Websites zu identifizieren
```

Danach Firefox vollständig schließen und neu öffnen.

---

## Zertifikatsdateien nicht ins Git Repository aufnehmen

Beim Export des CA-Zertifikats entsteht häufig lokal eine Datei wie:

```text
home-lan-ca.crt
```

Diese Datei sollte nicht versehentlich mit `git add .` ins Repository aufgenommen werden.

Besonders kritisch sind private Schlüssel:

```text
*.key
tls.key
home-lan-ca.key
```

Private Schlüssel dürfen niemals ins Repository gelangen.

Auch Zertifikate sollten nur dann eingecheckt werden, wenn das bewusst gewollt ist.

---

## Gitignore ergänzen

Datei:

```text
.gitignore
```

Empfohlene Einträge:

```gitignore
# Lokale Zertifikate und Schlüssel
*.crt
*.key
*.pem
*.p12
*.pfx

# Lokale Secret-Verzeichnisse
secrets/
certs/
```

Danach prüfen:

```bash
git status
```

Wenn eine Zertifikatsdatei bereits vorgemerkt wurde:

```bash
git restore --staged home-lan-ca.crt
```

Wenn sie nur im Arbeitsverzeichnis liegt und nicht ins Repository soll:

```bash
rm home-lan-ca.crt
```

Oder in einen sicheren lokalen Ordner verschieben:

```bash
mkdir -p ~/homeserver-secrets/certs
mv home-lan-ca.crt ~/homeserver-secrets/certs/
```

---

## Wichtige Prüfkommandos

### Gateway prüfen

```bash
kubectl get gateway -A
kubectl describe gateway home-gateway -n gateway-system
```

Wichtig ist, dass der HTTPS-Listener keine Fehler zeigt.

Fehlerbeispiel:

```text
Secret gateway-system/home-gateway-tls does not exist
InvalidCertificateRef
```

Das bedeutet, dass das TLS Secret noch nicht erzeugt wurde.

---

### Envoy LoadBalancer prüfen

```bash
kubectl get svc -n envoy-gateway-system
```

Erwartung:

```text
80:xxxxx/TCP,443:yyyyy/TCP
```

Wenn Port 443 fehlt, ist der HTTPS-Listener wahrscheinlich ungültig.

---

### Zertifikate prüfen

```bash
kubectl get certificate -A
```

Erwartung:

```text
cert-manager      home-lan-ca
gateway-system    home-gateway-tls
```

Details prüfen:

```bash
kubectl describe certificate home-gateway-tls -n gateway-system
```

---

### Secrets prüfen

```bash
kubectl get secret -n cert-manager home-lan-ca
kubectl get secret -n gateway-system home-gateway-tls
```

---

### HTTPRoutes prüfen

```bash
kubectl get httproute -A
kubectl describe httproute nextcloud -n nextcloud-production
kubectl describe httproute nextcloud -n nextcloud-staging
kubectl describe httproute gitlab -n gitlab-production
```

Wichtig bei HTTPS-only Routen:

```text
Section Name: https
```

---

### HTTPS testen

```bash
curl -I https://nextcloud.home.lan/
curl -I https://nextcloud-staging.home.lan/
curl -I https://gitlab.home.lan/
```

Wenn die lokale CA noch nicht vertraut ist:

```bash
curl -k -I https://nextcloud.home.lan/
```

`-k` ignoriert Zertifikatsfehler und sollte nur zum Testen verwendet werden.

---

### HTTP testen

Wenn HTTP für einen Dienst deaktiviert wurde:

```bash
curl -I http://nextcloud.home.lan/
curl -I http://gitlab.home.lan/
```

Erwartet ist dann, dass keine passende Route mehr gefunden wird oder der Gateway einen Fehler zurückgibt.

---

## Typische Fehler und Ursachen

### Port 443 ist nicht offen

Prüfen:

```bash
kubectl get svc -n envoy-gateway-system
```

Wenn nur Port 80 angezeigt wird, ist der HTTPS-Listener nicht gültig.

Meistens fehlt dann das TLS Secret:

```text
gateway-system/home-gateway-tls
```

---

### Gateway meldet InvalidCertificateRef

Prüfen:

```bash
kubectl describe gateway home-gateway -n gateway-system
```

Typische Ursache:

```text
Secret gateway-system/home-gateway-tls does not exist
```

Dann prüfen:

```bash
kubectl get certificate -A
kubectl describe certificate home-gateway-tls -n gateway-system
```

---

### Browser zeigt Risiko-Warnung

Ursache:

Der Browser vertraut der internen HomeLab-CA noch nicht.

Lösung:

- CA-Zertifikat exportieren
- unter Linux in den System-Truststore legen
- bei Firefox zusätzlich direkt importieren

---

### Nextcloud leitet von HTTPS auf HTTP zurück

Symptom:

```bash
curl -k -I https://nextcloud.home.lan/
```

zeigt:

```text
location: http://nextcloud.home.lan/login
```

Lösung:

```bash
kubectl exec -it -n nextcloud-production deploy/nextcloud -- bash
```

Dann:

```bash
su -s /bin/bash www-data -c "php occ config:system:set overwriteprotocol --value=https"
su -s /bin/bash www-data -c "php occ config:system:set overwritehost --value=nextcloud.home.lan"
su -s /bin/bash www-data -c "php occ config:system:set overwrite.cli.url --value=https://nextcloud.home.lan"
```

---

### Wildcard-Zertifikat passt nicht

Ein Zertifikat für:

```text
*.home.lan
```

deckt ab:

```text
nextcloud.home.lan
gitlab.home.lan
wiki.home.lan
```

Es deckt nicht automatisch ab:

```text
nextcloud.staging.home.lan
gitlab.internal.home.lan
```

Für Staging daher besser:

```text
nextcloud-staging.home.lan
```

oder das Zertifikat explizit erweitern.

---

## Änderungen mit Flux anwenden

Nach Änderungen im Repository:

```bash
git add .
git commit -m "Update HTTPS gateway routing"
git push
```

Dann Flux anstoßen:

```bash
flux reconcile source git flux-system -n flux-system
flux reconcile kustomization cluster-infra -n flux-system
flux reconcile kustomization cluster-apps-production -n flux-system
flux reconcile kustomization cluster-apps-staging -n flux-system
```

Für GitLab zusätzlich, falls notwendig:

```bash
flux get helmrelease -A
flux reconcile helmrelease gitlab -n gitlab-production
```

---

## Zusammenfassung

Für HTTPS im HomeLab sind diese Punkte entscheidend:

- Der Gateway braucht einen HTTPS-Listener auf Port 443.
- Der HTTPS-Listener braucht ein gültiges TLS Secret.
- cert-manager kann dieses TLS Secret automatisch erzeugen.
- Für interne Domains wird eine eigene lokale Zertifizierungsstelle verwendet.
- Die lokale CA muss auf Clients und gegebenenfalls zusätzlich in Firefox vertraut werden.
- Dienste werden per `HTTPRoute` an den HTTPS-Listener gebunden.
- HTTP wird pro Dienst deaktiviert, indem `sectionName: https` gesetzt wird.
- Neue Dienste sollten einfache Hostnamen unter `home.lan` verwenden.
- Exportierte Zertifikate und besonders private Schlüssel dürfen nicht versehentlich im Git Repository landen.
