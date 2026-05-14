Dieses Dokument enthält wichtige Befehle für Speicher, Netzwerkzugriffe, YAML-Ausgaben und Debugging in Kubernetes.

---

## 11. Speicher prüfen

### Persistent Volume Claims anzeigen

```text
kubectl get persistentvolumeclaims
```

Kurzform:

```text
kubectl get pvc
```

Mit Namespace:

```text
kubectl get pvc -n <namespace>
```

**Verwendung:**  
Zeigt Speicheranforderungen von Anwendungen.

---

### Persistent Volumes anzeigen

```text
kubectl get persistentvolumes
```

Kurzform:

```text
kubectl get pv
```

**Verwendung:**  
Zeigt die tatsächlich vorhandenen Speicherressourcen im Cluster.

---

### Persistent Volume Claim detailliert prüfen

```text
kubectl describe persistentvolumeclaim <claim-name>
```

Mit Namespace:

```text
kubectl describe persistentvolumeclaim <claim-name> -n <namespace>
```

**Verwendung:**  
Hilfreich, wenn Speicher nicht gebunden wird oder ein Pod wegen Speicherproblemen nicht startet.

---

### StorageClasses anzeigen

```text
kubectl get storageclass
```

Kurzform:

```text
kubectl get sc
```

**Verwendung:**  
Zeigt verfügbare Speicherklassen im Cluster.

---

## 12. Netzwerk und Zugriff testen

### Services anzeigen

```text
kubectl get services
```

Kurzform:

```text
kubectl get svc
```

Mit Namespace:

```text
kubectl get svc -n <namespace>
```

**Verwendung:**  
Zeigt interne und externe Zugriffspunkte von Anwendungen.

---

### Endpoints anzeigen

```text
kubectl get endpoints
```

Mit Namespace:

```text
kubectl get endpoints -n <namespace>
```

**Verwendung:**  
Prüft, welche Pods tatsächlich hinter einem Service erreichbar sind.

---

### Port-Forwarding einrichten

```text
kubectl port-forward service/<service-name> <lokaler-port>:<service-port>
```

Mit Namespace:

```text
kubectl port-forward service/<service-name> <lokaler-port>:<service-port> -n <namespace>
```

Beispiel:

```text
kubectl port-forward service/my-service 8080:80 -n my-namespace
```

**Verwendung:**  
Ermöglicht lokalen Zugriff auf einen Service, ohne ihn extern freizugeben.

---

### Pod per Port-Forwarding erreichbar machen

```text
kubectl port-forward pod/<pod-name> <lokaler-port>:<container-port>
```

Mit Namespace:

```text
kubectl port-forward pod/<pod-name> <lokaler-port>:<container-port> -n <namespace>
```

**Verwendung:**  
Nützlich für direkte Tests eines einzelnen Pods.

---

### Deployment als Service freigeben

```text
kubectl expose deployment <deployment-name> --type=ClusterIP --port=<service-port> --target-port=<container-port>
```

**Verwendung:**  
Erstellt einen Service für ein bestehendes Deployment.

**Hinweis:**  
In GitOps-Setups sollte die Service-Definition normalerweise als YAML-Datei im Repository liegen.

---

## 13. YAML-Ausgabe und Debugging

### Pod als YAML anzeigen

```text
kubectl get pod <pod-name> -o yaml
```

Mit Namespace:

```text
kubectl get pod <pod-name> -o yaml -n <namespace>
```

**Verwendung:**  
Zeigt die vollständige Ressourcendefinition eines Pods.

---

### Deployment als YAML anzeigen

```text
kubectl get deployment <deployment-name> -o yaml
```

Mit Namespace:

```text
kubectl get deployment <deployment-name> -o yaml -n <namespace>
```

**Verwendung:**  
Hilfreich, um aktuelle Deployment-Einstellungen zu prüfen.

---

### Service als YAML anzeigen

```text
kubectl get service <service-name> -o yaml
```

Mit Namespace:

```text
kubectl get service <service-name> -o yaml -n <namespace>
```

**Verwendung:**  
Nützlich, um Ports, Selektoren und Service-Typen zu prüfen.

---

### Erklärung zu Kubernetes-Ressourcen anzeigen

```text
kubectl explain <ressource>
```

Beispiel:

```text
kubectl explain deployment
```

Für verschachtelte Felder:

```text
kubectl explain deployment.spec.template.spec.containers
```

**Verwendung:**  
Zeigt Dokumentation direkt über die Kommandozeile an.

---

### Geplante Änderungen vergleichen

```text
kubectl diff -f <datei.yaml>
```

**Verwendung:**  
Zeigt an, was sich durch ein `kubectl apply` ändern würde.

---

### Ausgabe filtern

```text
kubectl get pods -A | grep <suchbegriff>
```

**Verwendung:**  
Praktisch, um Ressourcen in längeren Ausgaben schnell zu finden.

---

### Ressourcen mit mehr Details anzeigen

```text
kubectl get pods -o wide
```

Mit Namespace:

```text
kubectl get pods -o wide -n <namespace>
```

**Verwendung:**  
Zeigt zusätzliche Informationen, zum Beispiel den Knoten, auf dem ein Pod läuft.
