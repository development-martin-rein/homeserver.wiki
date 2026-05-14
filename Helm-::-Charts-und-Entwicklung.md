Dieses Dokument enthält wichtige Helm-Befehle und Grundlagen für eigene Charts, Chart-Abhängigkeiten und Chart-Pakete.

---

## 13. Eigenes Chart erstellen

### Neues Chart erzeugen

```text
helm create <chart-name>
```

Beispiel:

```text
helm create my-application
```

**Verwendung:**  
Erstellt eine Standardstruktur für ein neues Helm-Chart.

---

### Chart prüfen

```text
helm lint <chart-path>
```

Beispiel:

```text
helm lint ./my-application
```

**Verwendung:**  
Prüft ein Chart auf typische Fehler und formale Probleme.

---

### Chart lokal rendern

```text
helm template <release-name> <chart-path>
```

Beispiel:

```text
helm template my-application ./my-application
```

**Verwendung:**  
Prüft, welche Kubernetes-Manifeste aus dem Chart entstehen.

---

### Chart mit eigenen Values rendern

```text
helm template <release-name> <chart-path> -f values.yaml
```

**Verwendung:**  
Prüft ein Chart mit angepasster Konfiguration.

---

## 14. Chart-Abhängigkeiten verwalten

### Abhängigkeiten anzeigen

```text
helm dependency list <chart-path>
```

Beispiel:

```text
helm dependency list ./my-application
```

**Verwendung:**  
Zeigt Abhängigkeiten eines Charts an.

---

### Abhängigkeiten aktualisieren

```text
helm dependency update <chart-path>
```

Beispiel:

```text
helm dependency update ./my-application
```

**Verwendung:**  
Lädt oder aktualisiert Abhängigkeiten aus `Chart.yaml`.

---

### Abhängigkeiten aus Lock-Datei bauen

```text
helm dependency build <chart-path>
```

Beispiel:

```text
helm dependency build ./my-application
```

**Verwendung:**  
Stellt Abhängigkeiten anhand der vorhandenen Lock-Datei wieder her.

---

## 15. Chart paketieren

### Chart paketieren

```text
helm package <chart-path>
```

Beispiel:

```text
helm package ./my-application
```

**Verwendung:**  
Erstellt eine `.tgz`-Datei aus einem Chart.

---

### Lokales Chart installieren

```text
helm install <release-name> ./<chart-name>
```

Beispiel:

```text
helm install my-application ./my-application
```

**Verwendung:**  
Installiert ein lokales Chart-Verzeichnis direkt im Cluster.

---

### Paketiertes Chart installieren

```text
helm install <release-name> ./<chart-name>.tgz
```

Beispiel:

```text
helm install my-application ./my-application-0.1.0.tgz
```

**Verwendung:**  
Installiert ein gepacktes Helm-Chart.

---

## 16. Chart-Struktur verstehen

### Typische Chart-Struktur

```text
my-chart/
├── Chart.yaml
├── values.yaml
├── templates/
├── charts/
└── templates/_helpers.tpl
```

---

### `Chart.yaml`

Die Datei `Chart.yaml` enthält Metadaten des Charts.

Typische Inhalte:

```text
apiVersion: v2
name: my-chart
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.0.0"
```

**Verwendung:**  
Definiert Name, Version, Beschreibung und Typ des Charts.

---

### `values.yaml`

Die Datei `values.yaml` enthält Standardwerte für das Chart.

**Verwendung:**  
Hier werden konfigurierbare Werte zentral gesammelt, zum Beispiel Image, Ports, Ressourcen, Speicher oder Service-Typ.

---

### `templates/`

Der Ordner `templates/` enthält Kubernetes-Manifeste mit Helm-Template-Syntax.

Beispiele:

```text
deployment.yaml
service.yaml
ingress.yaml
configmap.yaml
secret.yaml
```

**Verwendung:**  
Aus diesen Vorlagen erzeugt Helm die finalen Kubernetes-Ressourcen.

---

### `charts/`

Der Ordner `charts/` enthält heruntergeladene Chart-Abhängigkeiten.

**Verwendung:**  
Wird genutzt, wenn ein Chart andere Charts einbindet.

---

### `_helpers.tpl`

Die Datei `_helpers.tpl` enthält wiederverwendbare Template-Hilfsfunktionen.

**Verwendung:**  
Typisch für Namen, Labels und gemeinsame Template-Bausteine.

---

## Typischer Entwicklungsablauf

Chart erstellen:

```text
helm create my-application
```

Chart prüfen:

```text
helm lint ./my-application
```

Chart lokal rendern:

```text
helm template my-application ./my-application
```

Installation simulieren:

```text
helm install my-application ./my-application --dry-run --debug
```

Chart installieren:

```text
helm install my-application ./my-application
```
