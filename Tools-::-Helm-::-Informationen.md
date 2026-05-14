Dieses Dokument enthält wichtige Helm-Befehle, um Informationen über Helm, Repositories, Charts und installierte Releases abzufragen.

---

## 1. Allgemeine Helm-Informationen

### Helm-Version anzeigen

```text
helm version
```

Zeigt die installierte Helm-Version an.

**Verwendung:**  
Nützlich, um zu prüfen, ob Helm installiert ist und welche Version verwendet wird.

---

### Helm-Umgebung anzeigen

```text
helm env
```

Zeigt wichtige Helm-Umgebungsvariablen und Pfade an.

**Verwendung:**  
Hilfreich, wenn Helm-Repositories, Cache-Verzeichnisse oder Konfigurationspfade geprüft werden sollen.

---

### Helm-Hilfe anzeigen

```text
helm help
```

Zeigt eine allgemeine Hilfe zu Helm an.

Für einen bestimmten Befehl:

```text
helm help <befehl>
```

Beispiel:

```text
helm help install
```

**Verwendung:**  
Gut geeignet, um direkt in der Kommandozeile Details zu einem Helm-Befehl nachzuschlagen.

---

## 2. Repositories anzeigen und verwalten

### Helm-Repositories anzeigen

```text
helm repo list
```

Zeigt alle lokal eingerichteten Helm-Repositories an.

**Verwendung:**  
Nützlich, um zu prüfen, welche Chart-Quellen Helm kennt.

---

### Helm-Repository hinzufügen

```text
helm repo add <name> <url>
```

Beispiel:

```text
helm repo add bitnami https://charts.bitnami.com/bitnami
```

**Verwendung:**  
Fügt eine neue Chart-Quelle hinzu.

---

### Helm-Repositories aktualisieren

```text
helm repo update
```

Aktualisiert die lokalen Informationen zu allen eingerichteten Helm-Repositories.

**Verwendung:**  
Wichtig, wenn neue Chart-Versionen verfügbar sein könnten.

---

### Helm-Repository entfernen

```text
helm repo remove <name>
```

Beispiel:

```text
helm repo remove bitnami
```

**Verwendung:**  
Entfernt ein lokal eingerichtetes Helm-Repository.

---

## 3. Charts suchen und anzeigen

### Charts in lokalen Repositories suchen

```text
helm search repo <suchbegriff>
```

Beispiel:

```text
helm search repo nginx
```

**Verwendung:**  
Sucht nach Charts in bereits hinzugefügten Helm-Repositories.

---

### Charts im Artifact Hub suchen

```text
helm search hub <suchbegriff>
```

Beispiel:

```text
helm search hub postgres
```

**Verwendung:**  
Sucht online nach verfügbaren Helm-Charts.

---

### Chart-Metadaten anzeigen

```text
helm show chart <repo>/<chart>
```

Beispiel:

```text
helm show chart bitnami/nginx
```

**Verwendung:**  
Zeigt Metadaten eines Charts, zum Beispiel Name, Version und Beschreibung.

---

### Standard-Values eines Charts anzeigen

```text
helm show values <repo>/<chart>
```

Beispiel:

```text
helm show values bitnami/nginx
```

**Verwendung:**  
Sehr wichtig, um herauszufinden, welche Werte ein Chart unterstützt.

---

### README eines Charts anzeigen

```text
helm show readme <repo>/<chart>
```

Beispiel:

```text
helm show readme bitnami/nginx
```

**Verwendung:**  
Zeigt die Dokumentation eines Charts direkt in der Kommandozeile an.

---

### Alle Chart-Informationen anzeigen

```text
helm show all <repo>/<chart>
```

Beispiel:

```text
helm show all bitnami/nginx
```

**Verwendung:**  
Zeigt Chart-Metadaten, Standardwerte und weitere Informationen gesammelt an.

---

## 4. Releases anzeigen und prüfen

### Releases im aktuellen Namespace anzeigen

```text
helm list
```

Kurzform:

```text
helm ls
```

**Verwendung:**  
Zeigt installierte Helm-Releases im aktuellen Namespace an.

---

### Releases in allen Namespaces anzeigen

```text
helm list -A
```

**Verwendung:**  
Sehr hilfreich, um alle Helm-Installationen im Cluster zu finden.

---

### Release-Status anzeigen

```text
helm status <release-name>
```

Mit Namespace:

```text
helm status <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt den Zustand eines installierten Releases.

---

### Verwendete Values eines Releases anzeigen

```text
helm get values <release-name>
```

Mit Namespace:

```text
helm get values <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt die Werte, die bei der Installation oder Aktualisierung gesetzt wurden.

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
Zeigt sowohl gesetzte als auch Standardwerte eines Releases.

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
Zeigt die Kubernetes-Ressourcen, die Helm aus dem Chart erzeugt hat.

---

### Hinweise eines Releases anzeigen

```text
helm get notes <release-name>
```

Mit Namespace:

```text
helm get notes <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt Hinweise, die ein Chart nach der Installation ausgibt.

---

### Release-Historie anzeigen

```text
helm history <release-name>
```

Mit Namespace:

```text
helm history <release-name> -n <namespace>
```

**Verwendung:**  
Zeigt frühere Revisionen eines Releases.
