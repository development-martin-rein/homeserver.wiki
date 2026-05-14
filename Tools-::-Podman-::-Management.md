Dieses Dokument enthält wichtige Podman-Befehle zum Starten, Stoppen, Löschen und Verwalten von Containern und Images.

---

## 5. Container starten und stoppen

### Neuen Container starten

```text
podman run <image-name>
```

Beispiel:

```text
podman run nginx
```

**Verwendung:**  
Startet einen neuen Container aus einem Image.

---

### Container im Hintergrund starten

```text
podman run -d <image-name>
```

Beispiel:

```text
podman run -d nginx
```

**Verwendung:**  
Startet einen Container im Hintergrund.

---

### Container mit Namen starten

```text
podman run --name <container-name> <image-name>
```

Beispiel:

```text
podman run --name webserver nginx
```

**Verwendung:**  
Vergibt einen festen Namen für einfachere Verwaltung.

---

### Container mit Portweiterleitung starten

```text
podman run -p <host-port>:<container-port> <image-name>
```

Beispiel:

```text
podman run -p 8080:80 nginx
```

**Verwendung:**  
Macht einen Dienst im Container über den Host erreichbar.

---

### Gestoppten Container starten

```text
podman start <container-name-oder-id>
```

**Verwendung:**  
Startet einen bereits existierenden, aber gestoppten Container erneut.

---

### Container stoppen

```text
podman stop <container-name-oder-id>
```

**Verwendung:**  
Stoppt einen laufenden Container kontrolliert.

---

### Container neu starten

```text
podman restart <container-name-oder-id>
```

**Verwendung:**  
Startet einen Container neu.

---

### Container pausieren

```text
podman pause <container-name-oder-id>
```

**Verwendung:**  
Friert Prozesse in einem Container vorübergehend ein.

---

### Container fortsetzen

```text
podman unpause <container-name-oder-id>
```

**Verwendung:**  
Setzt einen pausierten Container wieder fort.

---

## 6. Container löschen

### Gestoppten Container löschen

```text
podman rm <container-name-oder-id>
```

**Verwendung:**  
Löscht einen gestoppten Container.

---

### Laufenden Container erzwingen löschen

```text
podman rm -f <container-name-oder-id>
```

**Verwendung:**  
Stoppt und löscht einen Container sofort.

**Achtung:**  
Nur verwenden, wenn ein normaler Stopp nicht notwendig oder nicht möglich ist.

---

### Alle gestoppten Container löschen

```text
podman container prune
```

**Verwendung:**  
Räumt alte gestoppte Container auf.

---

## 7. Images verwalten

### Image herunterladen

```text
podman pull <image-name>
```

Beispiel:

```text
podman pull nginx
```

**Verwendung:**  
Lädt ein Image aus einer Registry herunter.

---

### Bestimmte Image-Version herunterladen

```text
podman pull <image-name>:<tag>
```

Beispiel:

```text
podman pull nginx:1.27
```

**Verwendung:**  
Lädt eine bestimmte Version eines Images herunter.

---

### Image löschen

```text
podman rmi <image-name-oder-id>
```

**Verwendung:**  
Löscht ein lokales Image.

---

### Unbenutzte Images löschen

```text
podman image prune
```

**Verwendung:**  
Entfernt ungenutzte Images.

---

### Image taggen

```text
podman tag <source-image> <target-image>
```

Beispiel:

```text
podman tag my-app:latest registry.example.com/my-app:1.0.0
```

**Verwendung:**  
Vergibt einen neuen Namen oder Tag für ein Image.

---

### Image in Registry hochladen

```text
podman push <image-name>
```

Beispiel:

```text
podman push registry.example.com/my-app:1.0.0
```

**Verwendung:**  
Lädt ein Image in eine Registry hoch.

---

## 8. In Container hineingehen

### Befehl im Container ausführen

```text
podman exec <container-name-oder-id> <befehl>
```

Beispiel:

```text
podman exec my-container ls
```

**Verwendung:**  
Führt einen einzelnen Befehl in einem laufenden Container aus.

---

### Interaktive Shell öffnen

```text
podman exec -it <container-name-oder-id> sh
```

Falls Bash installiert ist:

```text
podman exec -it <container-name-oder-id> bash
```

**Verwendung:**  
Gut geeignet für manuelle Fehleranalyse im Container.

---

### An laufenden Container anhängen

```text
podman attach <container-name-oder-id>
```

**Verwendung:**  
Verbindet sich mit dem Hauptprozess eines Containers.

**Hinweis:**  
Für Debugging ist meist `podman exec -it` angenehmer und sicherer.

---

## Typischer Ablauf

Image herunterladen:

```text
podman pull nginx
```

Container starten:

```text
podman run -d --name webserver -p 8080:80 nginx
```

Status prüfen:

```text
podman ps
```

Logs anzeigen:

```text
podman logs webserver
```

In Container hineingehen:

```text
podman exec -it webserver sh
```

Container stoppen:

```text
podman stop webserver
```

Container löschen:

```text
podman rm webserver
```
