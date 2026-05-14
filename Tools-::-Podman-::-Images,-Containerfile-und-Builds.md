Dieses Dokument enthält wichtige Podman-Befehle und Grundlagen für Images, Containerfiles und Build-Prozesse.

Podman kann in der Regel Dockerfiles verwenden. Häufig wird im Podman-Kontext auch der Begriff `Containerfile` verwendet.

---

## 12. Images bauen

### Image aus Containerfile oder Dockerfile bauen

```text
podman build <pfad>
```

Beispiel:

```text
podman build .
```

**Verwendung:**  
Baut ein Container-Image aus dem Containerfile oder Dockerfile im angegebenen Verzeichnis.

---

### Image mit Tag bauen

```text
podman build -t <image-name>:<tag> <pfad>
```

Beispiel:

```text
podman build -t my-app:1.0.0 .
```

**Verwendung:**  
Baut ein Image und vergibt direkt einen Namen mit Tag.

---

### Image ohne Cache bauen

```text
podman build --no-cache -t <image-name>:<tag> <pfad>
```

Beispiel:

```text
podman build --no-cache -t my-app:latest .
```

**Verwendung:**  
Erzwingt einen vollständigen Neubau ohne zwischengespeicherte Layer.

---

### Beim Build aktuelle Basis-Images ziehen

```text
podman build --pull -t <image-name>:<tag> <pfad>
```

Beispiel:

```text
podman build --pull -t my-app:latest .
```

**Verwendung:**  
Stellt sicher, dass das Basis-Image möglichst aktuell ist.

---

## 13. Containerfile-Grundlagen

### `FROM`

Legt das Basis-Image fest.

Beispiel:

```text
FROM nginx:1.27
```

**Verwendung:**  
Jedes Containerfile beginnt normalerweise mit `FROM`.

---

### `RUN`

Führt Befehle während des Image-Builds aus.

Beispiel:

```text
RUN apt-get update && apt-get install -y curl
```

**Verwendung:**  
Installiert Pakete oder bereitet das Image vor.

---

### `COPY`

Kopiert Dateien vom Build-Kontext in das Image.

Beispiel:

```text
COPY ./app /app
```

**Verwendung:**  
Wird meist verwendet, um Anwendungscode oder Konfigurationen in das Image zu kopieren.

---

### `ADD`

Kopiert Dateien ähnlich wie `COPY`, kann aber zusätzlich Archive entpacken und entfernte Quellen verarbeiten.

Beispiel:

```text
ADD archive.tar.gz /app
```

**Verwendung:**  
Nur verwenden, wenn die Zusatzfunktionen wirklich benötigt werden. Sonst ist `COPY` meist klarer.

---

### `WORKDIR`

Setzt das Arbeitsverzeichnis im Image.

Beispiel:

```text
WORKDIR /app
```

**Verwendung:**  
Nachfolgende Befehle werden relativ zu diesem Verzeichnis ausgeführt.

---

### `CMD`

Definiert den Standardbefehl beim Containerstart.

Beispiel:

```text
CMD ["nginx", "-g", "daemon off;"]
```

**Verwendung:**  
Kann beim Start des Containers überschrieben werden.

---

### `ENTRYPOINT`

Definiert den festen Einstiegspunkt des Containers.

Beispiel:

```text
ENTRYPOINT ["python"]
```

**Verwendung:**  
Gut geeignet, wenn der Container wie ein ausführbares Programm funktionieren soll.

---

### `EXPOSE`

Dokumentiert, welche Ports der Container verwendet.

Beispiel:

```text
EXPOSE 80
```

**Verwendung:**  
Öffnet den Port nicht automatisch am Host. Dafür wird beim Start `-p` benötigt.

---

### `ENV`

Setzt Umgebungsvariablen im Image.

Beispiel:

```text
ENV APP_ENV=production
```

**Verwendung:**  
Für Standardkonfigurationen im Container.

---

### `ARG`

Definiert Build-Argumente.

Beispiel:

```text
ARG APP_VERSION=1.0.0
```

**Verwendung:**  
Werte, die nur während des Builds verwendet werden.

---

## 14. Build-Analyse und Fehlerprüfung

### Build mit Debug-Ausgabe

```text
podman build --log-level=debug -t <image-name>:<tag> <pfad>
```

Beispiel:

```text
podman build --log-level=debug -t my-app:latest .
```

**Verwendung:**  
Hilfreich, wenn Build-Probleme genauer untersucht werden sollen.

---

### Image-Historie anzeigen

```text
podman history <image-name-oder-id>
```

**Verwendung:**  
Zeigt die Layer eines Images und deren Größe.

---

### Image detailliert prüfen

```text
podman image inspect <image-name-oder-id>
```

**Verwendung:**  
Zeigt Metadaten, Konfiguration, Layer und Architektur eines Images.

---

## Typischer Build-Ablauf

Image bauen:

```text
podman build -t my-app:latest .
```

Image prüfen:

```text
podman image inspect my-app:latest
```

Image starten:

```text
podman run --name my-app -p 8080:80 my-app:latest
```

Logs prüfen:

```text
podman logs my-app
```

Container löschen:

```text
podman rm -f my-app
```
