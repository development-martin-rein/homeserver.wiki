Dieses Dokument enthält wichtige Flux-Befehle für ein Kubernetes-GitOps-Setup.

---

## 15. Flux-Befehle für GitOps

### Flux-Kustomizations anzeigen

```text
flux get kustomizations
```

Mit Namespace:

```text
flux get kustomizations -n flux-system
```

**Verwendung:**  
Zeigt den Zustand der Flux-Kustomizations an.

---

### Git-Quelle anzeigen

```text
flux get sources git
```

Mit Namespace:

```text
flux get sources git -n flux-system
```

**Verwendung:**  
Zeigt, ob Flux das Git-Repository erfolgreich abrufen kann.

---

### Git-Quelle manuell synchronisieren

```text
flux reconcile source git flux-system -n flux-system
```

**Verwendung:**  
Erzwingt, dass Flux den aktuellen Stand aus dem Git-Repository abruft.

---

### Kustomization manuell synchronisieren

```text
flux reconcile kustomization <kustomization-name> -n flux-system
```

Beispiel:

```text
flux reconcile kustomization cluster-apps-production -n flux-system
```

**Verwendung:**  
Erzwingt, dass Flux eine bestimmte Kustomization neu auswertet und anwendet.

---

### HelmReleases anzeigen

```text
flux get helmreleases -A
```

Oder in einem bestimmten Namespace:

```text
flux get helmreleases -n <namespace>
```

**Verwendung:**  
Zeigt den Zustand von Anwendungen, die über HelmRelease verwaltet werden.

---

### HelmRepositories anzeigen

```text
flux get sources helm -A
```

**Verwendung:**  
Zeigt, ob Flux Helm-Repositories erfolgreich erreichen kann.

---

### OCI-Repositories anzeigen

```text
flux get sources oci -A
```

**Verwendung:**  
Zeigt OCI-basierte Quellen an, wenn Flux Helm-Charts oder andere Artefakte aus OCI-Registries verwendet.

---

### Flux-Logs anzeigen

```text
flux logs
```

Logs für einen bestimmten Controller:

```text
flux logs --kind=Kustomization
```

Oder mit Namespace:

```text
flux logs -n flux-system
```

**Verwendung:**  
Hilfreich bei der Fehlersuche, wenn Ressourcen nicht angewendet werden.

---

### Flux-System prüfen

```text
flux check
```

**Verwendung:**  
Prüft, ob Flux korrekt im Cluster installiert ist und alle notwendigen Komponenten laufen.

---

### Flux-Status kompakt prüfen

```text
flux get all -A
```

**Verwendung:**  
Gibt einen Gesamtüberblick über Quellen, Kustomizations und HelmReleases.

---

## Typischer Ablauf bei Änderungen

Nach einem Git-Push kann man Flux manuell anstoßen:

```text
flux reconcile source git flux-system -n flux-system
```

Danach die gewünschte Kustomization synchronisieren:

```text
flux reconcile kustomization <kustomization-name> -n flux-system
```

Anschließend den Zustand prüfen:

```text
flux get kustomizations -n flux-system
```

Und bei Helm-basierten Anwendungen zusätzlich:

```text
flux get helmreleases -A
```
