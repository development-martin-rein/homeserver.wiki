# Kubernetes :: Management

Dieses Dokument enthält wichtige Befehle zum Verwalten, Anwenden, Aktualisieren, Löschen und Organisieren von Kubernetes-Ressourcen.

---

## 5. In Container hineingehen

### Befehl in einem Pod ausführen

```text
kubectl exec <pod-name> -- <befehl>
```

Beispiel:

```text
kubectl exec <pod-name> -- ls
```

Mit Namespace:

```text
kubectl exec <pod-name> -n <namespace> -- ls
```

**Verwendung:**  
Nützlich, um direkt im Container einfache Prüfungen auszuführen.

---

### Interaktive Shell öffnen

```text
kubectl exec -it <pod-name> -- sh
```

Falls Bash vorhanden ist:

```text
kubectl exec -it <pod-name> -- bash
```

Mit Namespace:

```text
kubectl exec -it <pod-name> -n <namespace> -- sh
```

**Verwendung:**  
Gut für manuelle Fehleranalyse im Container.

---

### In einen bestimmten Container eines Pods gehen

```text
kubectl exec -it <pod-name> -c <container-name> -- sh
```

Mit Namespace:

```text
kubectl exec -it <pod-name> -c <container-name> -n <namespace> -- sh
```

**Verwendung:**  
Notwendig, wenn ein Pod mehrere Container enthält.

---

## 6. Ressourcen anwenden und aktualisieren

### Manifest anwenden

```text
kubectl apply -f <datei.yaml>
```

Oder einen ganzen Ordner anwenden:

```text
kubectl apply -f <ordner>
```

**Verwendung:**  
Standardbefehl, um Kubernetes-Ressourcen aus YAML-Dateien zu erstellen oder zu aktualisieren.

---

### Ressource erstellen

```text
kubectl create -f <datei.yaml>
```

**Verwendung:**  
Erstellt Ressourcen neu. Im Unterschied zu `apply` ist dieser Befehl weniger gut für wiederholbare Aktualisierungen geeignet.

---

### Ressource ersetzen

```text
kubectl replace -f <datei.yaml>
```

**Verwendung:**  
Ersetzt eine bestehende Ressource vollständig durch die angegebene Definition.

---

### Deployment neu starten

```text
kubectl rollout restart deployment/<deployment-name>
```

Mit Namespace:

```text
kubectl rollout restart deployment/<deployment-name> -n <namespace>
```

**Verwendung:**  
Startet die Pods eines Deployments kontrolliert neu, ohne das Deployment zu löschen.

---

### Änderungen vor dem Anwenden prüfen

```text
kubectl diff -f <datei.yaml>
```

**Verwendung:**  
Zeigt Unterschiede zwischen aktuellem Cluster-Zustand und geplanter Manifest-Datei.

---

## 7. Ressourcen löschen

### Ressourcen aus Manifest löschen

```text
kubectl delete -f <datei.yaml>
```

Oder einen ganzen Ordner löschen:

```text
kubectl delete -f <ordner>
```

**Verwendung:**  
Entfernt Ressourcen, die über YAML-Dateien definiert wurden.

---

### Pod löschen

```text
kubectl delete pod <pod-name>
```

Mit Namespace:

```text
kubectl delete pod <pod-name> -n <namespace>
```

**Verwendung:**  
Löscht einen Pod. Wenn der Pod durch ein Deployment verwaltet wird, wird er automatisch neu erstellt.

---

### Deployment löschen

```text
kubectl delete deployment <deployment-name>
```

Mit Namespace:

```text
kubectl delete deployment <deployment-name> -n <namespace>
```

**Verwendung:**  
Entfernt ein Deployment und die dadurch verwalteten Pods.

---

### Namespace löschen

```text
kubectl delete namespace <namespace>
```

**Verwendung:**  
Löscht einen Namespace inklusive der darin enthaltenen Ressourcen.

**Achtung:**  
Dieser Befehl kann viele Ressourcen auf einmal entfernen.

---

## 9. Namespaces verwenden

### Namespaces anzeigen

```text
kubectl get namespaces
```

Kurzform:

```text
kubectl get ns
```

**Verwendung:**  
Zeigt alle Namespaces im Cluster an.

---

### Namespace erstellen

```text
kubectl create namespace <namespace>
```

**Verwendung:**  
Erstellt einen neuen logischen Bereich im Cluster.

---

### Standard-Namespace für aktuellen Kontext setzen

```text
kubectl config set-context --current --namespace=<namespace>
```

**Verwendung:**  
Legt fest, welcher Namespace standardmäßig verwendet wird.

---

### Pods in einem bestimmten Namespace anzeigen

```text
kubectl get pods -n <namespace>
```

**Verwendung:**  
Fragt Ressourcen gezielt in einem Namespace ab.

---

### Alle Ressourcen in einem Namespace anzeigen

```text
kubectl get all -n <namespace>
```

**Verwendung:**  
Gibt einen schnellen Überblick über die wichtigsten Ressourcen in einem Namespace.
