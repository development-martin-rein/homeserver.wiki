Dieses Dokument beschreibt wichtige Zusammenhänge und Befehle für Helm im GitOps-Kontext mit Flux.

---

## 17. Helm im GitOps-Kontext verstehen

### Helm CLI

Mit der Helm CLI werden Releases manuell installiert, aktualisiert oder gelöscht.

Beispiel:

```text
helm upgrade --install <release-name> <repo>/<chart> -n <namespace> -f values.yaml
```

**Verwendung:**  
Gut für lokale Tests, manuelle Installationen oder Debugging.

---

### HelmRelease

Im GitOps-Kontext mit Flux wird Helm meist nicht dauerhaft manuell über die Helm CLI gesteuert, sondern deklarativ über eine `HelmRelease`-Ressource.

Dabei liegt die gewünschte Konfiguration im Git-Repository.

**Verwendung:**  
Flux liest die Konfiguration aus Git und sorgt dafür, dass der Cluster-Zustand dazu passt.

---

### Manuelle Installation gegen deklarative Installation

Manuell mit Helm:

```text
helm install <release-name> <repo>/<chart>
```

Deklarativ mit Flux:

```text
HelmRelease
HelmRepository
Kustomization
```

**Einordnung:**  
Bei GitOps sollte die dauerhafte Konfiguration im Repository liegen. Manuelle Helm-Befehle sind vor allem für Tests und Analyse sinnvoll.

---

### Werteverwaltung über `values.yaml`

Bei klassischem Helm werden Werte häufig über eine Datei gesetzt:

```text
helm install <release-name> <repo>/<chart> -f values.yaml
```

**Verwendung:**  
Gut für lokale oder manuelle Installationen.

---

### Werteverwaltung über Flux `HelmRelease`

Bei Flux werden Values direkt in der `HelmRelease` oder über referenzierte Wertequellen gepflegt.

Beispielstruktur:

```text
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: example
  namespace: example
spec:
  chart:
    spec:
      chart: example-chart
      version: 1.0.0
      sourceRef:
        kind: HelmRepository
        name: example-repo
        namespace: flux-system
  values:
    service:
      type: ClusterIP
```

**Verwendung:**  
Geeignet für reproduzierbare und versionierte Deployments.

---

## 18. Flux-Helm-Befehle

### HelmReleases anzeigen

```text
flux get helmreleases
```

Alle Namespaces:

```text
flux get helmreleases -A
```

**Verwendung:**  
Zeigt den Zustand aller von Flux verwalteten Helm-Releases.

---

### Helm-Quellen anzeigen

```text
flux get sources helm
```

Alle Namespaces:

```text
flux get sources helm -A
```

**Verwendung:**  
Zeigt HelmRepository-Quellen, aus denen Flux Charts abrufen kann.

---

### HelmRelease manuell synchronisieren

```text
flux reconcile helmrelease <release-name> -n <namespace>
```

Beispiel:

```text
flux reconcile helmrelease gitlab -n gitlab-production
```

**Verwendung:**  
Erzwingt eine erneute Auswertung und Anwendung eines HelmReleases.

---

### HelmRepository manuell synchronisieren

```text
flux reconcile source helm <source-name> -n <namespace>
```

Beispiel:

```text
flux reconcile source helm gitlab -n flux-system
```

**Verwendung:**  
Erzwingt, dass Flux eine Helm-Quelle erneut abruft.

---

### Flux-Logs anzeigen

```text
flux logs
```

Mit Namespace:

```text
flux logs -n flux-system
```

**Verwendung:**  
Hilfreich, wenn Flux ein HelmRelease nicht erfolgreich anwenden kann.

---

### Flux-Gesamtstatus anzeigen

```text
flux get all -A
```

**Verwendung:**  
Zeigt Quellen, Kustomizations und HelmReleases gesammelt an.

---

## 19. Typische HelmRelease-Prüfung

### HelmRelease mit kubectl anzeigen

```text
kubectl get helmrelease -A
```

Oder in einem Namespace:

```text
kubectl get helmrelease -n <namespace>
```

Kurzform:

```text
kubectl get hr -A
```

**Verwendung:**  
Zeigt HelmRelease-Ressourcen direkt über Kubernetes an.

---

### HelmRelease detailliert beschreiben

```text
kubectl describe helmrelease <release-name> -n <namespace>
```

Kurzform:

```text
kubectl describe hr <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt Events, Fehler und den Zustand eines HelmReleases.

---

### Flux-Zustand prüfen

```text
flux get helmreleases -A
```

**Verwendung:**  
Zeigt übersichtlich, welche HelmReleases bereit sind und welche Fehler haben.

---

### Kubernetes-Events prüfen

```text
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

**Verwendung:**  
Hilfreich, wenn ein HelmRelease Ressourcen erzeugt, diese aber nicht korrekt starten.

---

### Durch Helm erzeugte Ressourcen prüfen

```text
kubectl get all -n <namespace>
```

**Verwendung:**  
Zeigt, welche Ressourcen im Ziel-Namespace vorhanden sind.

---

### Pods prüfen

```text
kubectl get pods -n <namespace>
```

**Verwendung:**  
Prüft, ob die durch Helm erzeugten Pods laufen.

---

### Pod-Logs prüfen

```text
kubectl logs <pod-name> -n <namespace>
```

**Verwendung:**  
Hilft bei der Analyse von Anwendungsfehlern innerhalb eines Helm-Releases.

---

## Typischer GitOps-Ablauf mit Flux und Helm

Git-Quelle synchronisieren:

```text
flux reconcile source git flux-system -n flux-system
```

Kustomization synchronisieren:

```text
flux reconcile kustomization <kustomization-name> -n flux-system
```

HelmRelease prüfen:

```text
flux get helmreleases -A
```

HelmRelease bei Bedarf direkt synchronisieren:

```text
flux reconcile helmrelease <release-name> -n <namespace>
```

Events prüfen:

```text
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```
