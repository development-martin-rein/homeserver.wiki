# Kubernetes :: Informationen

Dieses Dokument enthält wichtige Befehle, um Informationen über ein Kubernetes-Cluster, seine Ressourcen, Zustände und Rollouts abzufragen.

---

## 1. Allgemeine Cluster-Informationen

### Aktuelle Kubernetes-Version anzeigen

```text
kubectl version
```

Zeigt die Version des lokalen Kubernetes-Clients und des Kubernetes-Servers an.

**Verwendung:**  
Nützlich, um zu prüfen, ob der lokale Client mit dem Cluster kommunizieren kann und welche Versionen verwendet werden.

---

### Cluster-Informationen anzeigen

```text
kubectl cluster-info
```

Zeigt grundlegende Informationen über das Cluster an, zum Beispiel die Adresse der Kubernetes-Steuerungsebene.

**Verwendung:**  
Gut für eine erste Prüfung, ob das Cluster erreichbar ist.

---

### Aktuellen Kontext anzeigen

```text
kubectl config current-context
```

Zeigt an, mit welchem Kubernetes-Kontext aktuell gearbeitet wird.

**Verwendung:**  
Wichtig, wenn mehrere Cluster oder mehrere Kontexte eingerichtet sind.

---

### Alle Kontexte anzeigen

```text
kubectl config get-contexts
```

Listet alle bekannten Kubernetes-Kontexte auf.

**Verwendung:**  
Hilfreich, um zwischen verschiedenen Clustern oder Umgebungen zu unterscheiden.

---

### Cluster-Knoten anzeigen

```text
kubectl get nodes
```

Zeigt alle Kubernetes-Knoten im Cluster an.

**Verwendung:**  
Nützlich, um zu prüfen, ob die Knoten bereit sind.

Erweiterte Ausgabe:

```text
kubectl get nodes -o wide
```

Zeigt zusätzliche Informationen, zum Beispiel interne Adressen und Betriebssysteminformationen.

---

## 2. Ressourcen anzeigen

### Pods anzeigen

```text
kubectl get pods
```

Zeigt Pods im aktuellen Namespace an.

Alle Pods in allen Namespaces anzeigen:

```text
kubectl get pods -A
```

**Verwendung:**  
Sehr häufiger Befehl, um zu prüfen, ob Anwendungen laufen.

---

### Services anzeigen

```text
kubectl get services
```

Zeigt Services im aktuellen Namespace an.

Kurzform:

```text
kubectl get svc
```

**Verwendung:**  
Nützlich, um interne und externe Zugriffspunkte auf Anwendungen zu prüfen.

---

### Deployments anzeigen

```text
kubectl get deployments
```

Zeigt Deployments im aktuellen Namespace an.

Kurzform:

```text
kubectl get deploy
```

**Verwendung:**  
Hilfreich, um den Zustand verwalteter Anwendungen zu prüfen.

---

### Namespaces anzeigen

```text
kubectl get namespaces
```

Kurzform:

```text
kubectl get ns
```

**Verwendung:**  
Zeigt die logische Aufteilung des Clusters.

---

### Alle wichtigen Ressourcen anzeigen

```text
kubectl get all
```

Zeigt mehrere Standardressourcen im aktuellen Namespace an, zum Beispiel Pods, Services, Deployments und ReplicaSets.

Für einen bestimmten Namespace:

```text
kubectl get all -n <namespace>
```

---

### Events anzeigen

```text
kubectl get events
```

Zeigt Ereignisse im aktuellen Namespace an.

Nach Zeit sortieren:

```text
kubectl get events --sort-by=.lastTimestamp
```

**Verwendung:**  
Sehr nützlich bei Fehleranalyse, zum Beispiel bei fehlgeschlagenen Starts, ImagePullBackOff oder Scheduling-Problemen.

---

## 3. Ressourcen detailliert untersuchen

### Pod detailliert anzeigen

```text
kubectl describe pod <pod-name>
```

Mit Namespace:

```text
kubectl describe pod <pod-name> -n <namespace>
```

**Verwendung:**  
Zeigt Details, Ereignisse, Containerstatus, Volumes und Umgebungsvariablen eines Pods.

---

### Service detailliert anzeigen

```text
kubectl describe service <service-name>
```

Mit Namespace:

```text
kubectl describe service <service-name> -n <namespace>
```

**Verwendung:**  
Hilfreich, um Ports, Selektoren und Endpunkte eines Services zu prüfen.

---

### Deployment detailliert anzeigen

```text
kubectl describe deployment <deployment-name>
```

Mit Namespace:

```text
kubectl describe deployment <deployment-name> -n <namespace>
```

**Verwendung:**  
Nützlich, um Replikate, Strategie, Events und Pod-Vorlagen zu prüfen.

---

### Node detailliert anzeigen

```text
kubectl describe node <node-name>
```

**Verwendung:**  
Zeigt Zustand, Ressourcen, Labels, Taints und laufende Pods auf einem Knoten.

---

## 4. Logs anzeigen

### Logs eines Pods anzeigen

```text
kubectl logs <pod-name>
```

Mit Namespace:

```text
kubectl logs <pod-name> -n <namespace>
```

**Verwendung:**  
Standardbefehl, um Anwendungslogs zu prüfen.

---

### Logs live verfolgen

```text
kubectl logs -f <pod-name>
```

Mit Namespace:

```text
kubectl logs -f <pod-name> -n <namespace>
```

**Verwendung:**  
Gut geeignet, wenn man sehen möchte, was während eines Starts oder Fehlers direkt passiert.

---

### Logs eines vorherigen Containers anzeigen

```text
kubectl logs --previous <pod-name>
```

Mit Namespace:

```text
kubectl logs --previous <pod-name> -n <namespace>
```

**Verwendung:**  
Sehr hilfreich, wenn ein Container abgestürzt und neu gestartet wurde.

---

### Logs eines bestimmten Containers anzeigen

```text
kubectl logs <pod-name> -c <container-name>
```

Mit Namespace:

```text
kubectl logs <pod-name> -c <container-name> -n <namespace>
```

**Verwendung:**  
Notwendig, wenn ein Pod mehrere Container enthält.

---

## 8. Rollouts und Deployment-Status prüfen

### Rollout-Status prüfen

```text
kubectl rollout status deployment/<deployment-name>
```

Mit Namespace:

```text
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

**Verwendung:**  
Prüft, ob ein Deployment erfolgreich ausgerollt wurde.

---

### Rollout-Verlauf anzeigen

```text
kubectl rollout history deployment/<deployment-name>
```

Mit Namespace:

```text
kubectl rollout history deployment/<deployment-name> -n <namespace>
```

**Verwendung:**  
Zeigt vorherige Revisionen eines Deployments.

---

### Rollout rückgängig machen

```text
kubectl rollout undo deployment/<deployment-name>
```

Mit Namespace:

```text
kubectl rollout undo deployment/<deployment-name> -n <namespace>
```

**Verwendung:**  
Setzt ein Deployment auf die vorherige Version zurück.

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
Zeigt die tatsächlich im Cluster vorhandenen Speicherressourcen.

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
Hilfreich, wenn Speicher nicht gebunden wird oder eine Anwendung nicht startet.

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
