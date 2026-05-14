# Helm :: Values, Templates und Debugging

Dieses Dokument enthält wichtige Helm-Befehle zum Prüfen von Values, Rendern von Templates und Analysieren von Fehlern.

---

## 9. Values prüfen und überschreiben

### Standard-Values eines Charts anzeigen

```text
helm show values <repo>/<chart>
```

Beispiel:

```text
helm show values bitnami/nginx
```

**Verwendung:**  
Zeigt, welche Konfigurationswerte ein Chart unterstützt.

---

### Gesetzte Values eines Releases anzeigen

```text
helm get values <release-name>
```

Mit Namespace:

```text
helm get values <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt Werte, die bei Installation oder Aktualisierung explizit gesetzt wurden.

---

### Alle Values eines Releases anzeigen

```text
helm get values <release-name> --all
```

Mit Namespace:

```text
helm get values <release-name> --all -n <namespace>
```

**Verwendung:**  
Zeigt gesetzte Werte und Standardwerte zusammen an.

---

### Values-Datei bei Installation verwenden

```text
helm install <release-name> <repo>/<chart> -f values.yaml
```

Mit Namespace:

```text
helm install <release-name> <repo>/<chart> -f values.yaml -n <namespace>
```

**Verwendung:**  
Installiert ein Chart mit eigener Konfiguration.

---

### Values-Datei bei Aktualisierung verwenden

```text
helm upgrade <release-name> <repo>/<chart> -f values.yaml
```

Mit Namespace:

```text
helm upgrade <release-name> <repo>/<chart> -f values.yaml -n <namespace>
```

**Verwendung:**  
Aktualisiert ein bestehendes Release mit geänderten Werten.

---

### Einzelne Werte direkt setzen

```text
helm install <release-name> <repo>/<chart> --set <key>=<value>
```

Oder bei Aktualisierung:

```text
helm upgrade <release-name> <repo>/<chart> --set <key>=<value>
```

**Verwendung:**  
Geeignet für kleine Anpassungen, Tests oder einmalige Änderungen.

---

## 10. Templates lokal rendern

### Chart lokal rendern

```text
helm template <release-name> <repo>/<chart>
```

**Verwendung:**  
Rendert die Kubernetes-Manifeste lokal, ohne sie im Cluster zu installieren.

---

### Chart mit Values-Datei rendern

```text
helm template <release-name> <repo>/<chart> -f values.yaml
```

**Verwendung:**  
Prüft, welche Kubernetes-Ressourcen mit einer bestimmten Konfiguration entstehen würden.

---

### Template-Ausgabe mit Debug-Informationen

```text
helm template <release-name> <repo>/<chart> --debug
```

Mit Values-Datei:

```text
helm template <release-name> <repo>/<chart> -f values.yaml --debug
```

**Verwendung:**  
Hilfreich, wenn Templates nicht korrekt gerendert werden.

---

### Namespace beim Rendern setzen

```text
helm template <release-name> <repo>/<chart> --namespace <namespace>
```

**Verwendung:**  
Setzt den Namespace-Kontext für die generierten Manifeste.

---

## 11. Installation testen und simulieren

### Installation simulieren

```text
helm install <release-name> <repo>/<chart> --dry-run
```

Mit Namespace:

```text
helm install <release-name> <repo>/<chart> --dry-run -n <namespace>
```

**Verwendung:**  
Prüft eine Installation, ohne Ressourcen im Cluster dauerhaft anzulegen.

---

### Installation mit Debug-Ausgabe simulieren

```text
helm install <release-name> <repo>/<chart> --dry-run --debug
```

Mit Values-Datei:

```text
helm install <release-name> <repo>/<chart> -f values.yaml --dry-run --debug
```

**Verwendung:**  
Sehr hilfreich, um Template-Fehler oder ungültige Values zu erkennen.

---

### Aktualisierung simulieren

```text
helm upgrade <release-name> <repo>/<chart> --dry-run
```

Mit Namespace:

```text
helm upgrade <release-name> <repo>/<chart> --dry-run -n <namespace>
```

**Verwendung:**  
Prüft eine Aktualisierung, ohne sie wirklich auszuführen.

---

### Aktualisierung mit Debug-Ausgabe simulieren

```text
helm upgrade <release-name> <repo>/<chart> --dry-run --debug
```

Mit Values-Datei:

```text
helm upgrade <release-name> <repo>/<chart> -f values.yaml --dry-run --debug
```

**Verwendung:**  
Gut geeignet, um Fehler vor einer echten Aktualisierung zu erkennen.

---

## 12. Fehleranalyse

### Release-Status prüfen

```text
helm status <release-name>
```

Mit Namespace:

```text
helm status <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt den aktuellen Zustand eines Releases und oft auch Hinweise aus dem Chart.

---

### Gerendertes Manifest eines Releases anzeigen

```text
helm get manifest <release-name>
```

Mit Namespace:

```text
helm get manifest <release-name> -n <namespace>
```

**Verwendung:**  
Prüft, welche Kubernetes-Ressourcen Helm tatsächlich erzeugt hat.

---

### Values eines Releases prüfen

```text
helm get values <release-name> -n <namespace>
```

Alle Values anzeigen:

```text
helm get values <release-name> --all -n <namespace>
```

**Verwendung:**  
Hilfreich, wenn ein Release anders konfiguriert ist als erwartet.

---

### Hooks eines Releases anzeigen

```text
helm get hooks <release-name>
```

Mit Namespace:

```text
helm get hooks <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt Helm-Hooks, die bei Installation, Aktualisierung oder Löschung ausgeführt werden können.

---

### Kubernetes-Ressourcen prüfen

```text
kubectl get all -n <namespace>
```

**Verwendung:**  
Zeigt, welche Ressourcen durch das Release im Namespace existieren.

---

### Ressource detailliert untersuchen

```text
kubectl describe <ressource> <name> -n <namespace>
```

Beispiel:

```text
kubectl describe pod <pod-name> -n <namespace>
```

**Verwendung:**  
Zeigt Details und Events einer Kubernetes-Ressource.

---

### Logs prüfen

```text
kubectl logs <pod-name> -n <namespace>
```

Live verfolgen:

```text
kubectl logs -f <pod-name> -n <namespace>
```

Vorherigen Container anzeigen:

```text
kubectl logs --previous <pod-name> -n <namespace>
```

**Verwendung:**  
Wichtig, wenn Pods starten, abstürzen oder Fehler im Anwendungslog enthalten.
