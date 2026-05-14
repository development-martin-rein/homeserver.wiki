Dieses Dokument enthält wichtige Helm-Befehle zum Installieren, Aktualisieren, Löschen und Zurückrollen von Releases.

---

## 5. Releases installieren

### Release installieren

```text
helm install <release-name> <repo>/<chart>
```

Beispiel:

```text
helm install my-nginx bitnami/nginx
```

**Verwendung:**  
Installiert ein Helm-Chart als Release im Kubernetes-Cluster.

---

### Release in einem bestimmten Namespace installieren

```text
helm install <release-name> <repo>/<chart> --namespace <namespace>
```

Beispiel:

```text
helm install my-nginx bitnami/nginx --namespace web
```

**Verwendung:**  
Installiert ein Release gezielt in einem bestimmten Namespace.

---

### Namespace bei Installation automatisch erstellen

```text
helm install <release-name> <repo>/<chart> --namespace <namespace> --create-namespace
```

Beispiel:

```text
helm install my-nginx bitnami/nginx --namespace web --create-namespace
```

**Verwendung:**  
Praktisch, wenn der Ziel-Namespace noch nicht existiert.

---

### Release mit Values-Datei installieren

```text
helm install <release-name> <repo>/<chart> -f values.yaml
```

Mit Namespace:

```text
helm install <release-name> <repo>/<chart> -f values.yaml -n <namespace>
```

**Verwendung:**  
Installiert ein Chart mit eigener Konfiguration aus einer Values-Datei.

---

### Einzelne Werte direkt setzen

```text
helm install <release-name> <repo>/<chart> --set <key>=<value>
```

Beispiel:

```text
helm install my-nginx bitnami/nginx --set service.type=ClusterIP
```

**Verwendung:**  
Gut für kleine Anpassungen oder schnelle Tests.

---

## 6. Releases aktualisieren

### Release aktualisieren

```text
helm upgrade <release-name> <repo>/<chart>
```

Mit Namespace:

```text
helm upgrade <release-name> <repo>/<chart> -n <namespace>
```

**Verwendung:**  
Aktualisiert ein bestehendes Release.

---

### Release mit Values-Datei aktualisieren

```text
helm upgrade <release-name> <repo>/<chart> -f values.yaml
```

Mit Namespace:

```text
helm upgrade <release-name> <repo>/<chart> -f values.yaml -n <namespace>
```

**Verwendung:**  
Wendet neue oder geänderte Konfigurationen auf ein bestehendes Release an.

---

### Einzelne Werte bei Aktualisierung setzen

```text
helm upgrade <release-name> <repo>/<chart> --set <key>=<value>
```

Mit Namespace:

```text
helm upgrade <release-name> <repo>/<chart> --set <key>=<value> -n <namespace>
```

**Verwendung:**  
Ändert einzelne Werte eines Releases.

---

### Installieren oder aktualisieren

```text
helm upgrade --install <release-name> <repo>/<chart>
```

Mit Namespace:

```text
helm upgrade --install <release-name> <repo>/<chart> -n <namespace>
```

**Verwendung:**  
Installiert das Release, wenn es noch nicht existiert. Wenn es existiert, wird es aktualisiert.

---

### Installieren oder aktualisieren mit Namespace-Erstellung

```text
helm upgrade --install <release-name> <repo>/<chart> -n <namespace> --create-namespace
```

**Verwendung:**  
Sehr praktisch für wiederholbare Installationsbefehle.

---

## 7. Releases löschen

### Release löschen

```text
helm uninstall <release-name>
```

Mit Namespace:

```text
helm uninstall <release-name> -n <namespace>
```

**Verwendung:**  
Entfernt ein Helm-Release aus dem Cluster.

---

### Prüfen, ob das Release gelöscht wurde

```text
helm list -A
```

**Verwendung:**  
Kontrolliert, ob das Release nicht mehr vorhanden ist.

---

## 8. Rollbacks durchführen

### Release-Historie anzeigen

```text
helm history <release-name>
```

Mit Namespace:

```text
helm history <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt verfügbare Revisionen eines Releases.

---

### Auf vorherige Revision zurückrollen

```text
helm rollback <release-name>
```

Mit Namespace:

```text
helm rollback <release-name> -n <namespace>
```

**Verwendung:**  
Setzt ein Release auf die vorherige Revision zurück.

---

### Auf bestimmte Revision zurückrollen

```text
helm rollback <release-name> <revision>
```

Mit Namespace:

```text
helm rollback <release-name> <revision> -n <namespace>
```

Beispiel:

```text
helm rollback my-nginx 2 -n web
```

**Verwendung:**  
Stellt gezielt eine ältere bekannte Version wieder her.

---

## Typischer Ablauf

Repository aktualisieren:

```text
helm repo update
```

Release installieren oder aktualisieren:

```text
helm upgrade --install <release-name> <repo>/<chart> -n <namespace> --create-namespace -f values.yaml
```

Status prüfen:

```text
helm status <release-name> -n <namespace>
```

Kubernetes-Ressourcen prüfen:

```text
kubectl get all -n <namespace>
```
