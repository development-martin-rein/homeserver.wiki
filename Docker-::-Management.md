Dieses Dokument enthält wichtige Docker-Befehle zum Starten, Stoppen, Löschen und Verwalten von Containern und Images.

---

## 5. Container starten und stoppen

### Neuen Container starten

```text
docker run <image-name>
```

Beispiel:

```text
docker run nginx
```

**Verwendung:**  
Startet einen neuen Container aus einem Image.

---

### Container im Hintergrund starten

```text
docker run -d <image-name>
```

Beispiel:

```text
docker run -d nginx
```

**Verwendung:**  
Startet einen Container im Hintergrund.

---

### Container mit Namen starten

```text
docker run --name <container-name> <image-name>
```

Beispiel:

```text
docker run --name webserver nginx
```

**Verwendung:**  
Vergibt einen festen Namen für einfachere Verwaltung.

---

### Container mit Portweiterleitung starten

```text
docker run -p <host-port>:<container-port> <image-name>
```

Beispiel:

```text
docker run -p 8080:80 nginx
```

**Verwendung:**  
Macht einen Dienst im Container über den Host erreichbar.

---

### Gestoppten Container starten

```text
docker start <container-name-oder-id>
```

**Verwendung:**  
Startet einen bereits existierenden, aber gestoppten Container erneut.

---

### Container stoppen

```text
docker stop <container-name-oder-id>
```

**Verwendung:**  
Stoppt einen laufenden Container kontrolliert.

---

### Container neu starten

```text
docker restart <container-name-oder-id>
```

**Verwendung:**  
Startet einen Container neu.

---

### Container pausieren

```text
docker pause <container-name-oder-id>
```

**Verwendung:**  
Friert Prozesse in einem Container vorübergehend ein.

---

### Container fortsetzen

```text
docker unpause <container-name-oder-id>
```

**Verwendung:**  
Setzt einen pausierten Container wieder fort.

---

## 6. Container löschen

### Gestoppten Container löschen

```text
docker rm <container-name-oder-id>
```

**Verwendung:**  
Löscht einen gestoppten Container.

---

### Laufenden Container erzwingen löschen

```text
docker rm -f <container-name-oder-id>
```

**Verwendung:**  
Stoppt und löscht einen Container sofort.

**Achtung:**  
Nur verwenden, wenn ein normaler Stopp nicht notwendig oder nicht möglich ist.

---

### Alle gestoppten Container löschen

```text
docker container prune
```

**Verwendung:**  
Räumt alte gestoppte Container auf.

---

## 7. Images verwalten

### Image herunterladen

```text
docker pull <image-name>
```

Beispiel:

```text
docker pull nginx
```

**Verwendung:**  
Lädt ein Image aus einer Registry herunter.

---

### Bestimmte Image-Version herunterladen

```text
docker pull <image-name>:<tag>
```

Beispiel:

```text
docker pull nginx:1.27
```

**Verwendung:**  
Lädt eine bestimmte Version eines Images herunter.

---

### Image löschen

```text
docker rmi <image-name-oder-id>
```

**Verwendung:**  
Löscht ein lokales Image.

---

### Unbenutzte Images löschen

```text
docker image prune
```

**Verwendung:**  
Entfernt ungenutzte Images.

---

### Image taggen

```text
docker tag <source-image> <target-image>
```

Beispiel:

```text
docker tag my-app:latest registry.example.com/my-app:1.0.0
```

**Verwendung:**  
Vergibt einen neuen Namen oder Tag für ein Image.

---

### Image in Registry hochladen

```text
docker push <image-name>
```

Beispiel:

```text
docker push registry.example.com/my-app:1.0.0
```

**Verwendung:**  
Lädt ein Image in eine Registry hoch.

---

## 8. In Container hineingehen

### Befehl im Container ausführen

```text
docker exec <container-name-oder-id> <befehl>
```

Beispiel:

```text
docker exec my-container ls
```

**Verwendung:**  
Führt einen einzelnen Befehl in einem laufenden Container aus.

---

### Interaktive Shell öffnen

```text
docker exec -it <container-name-oder-id> sh
```

Falls Bash installiert ist:

```text
docker exec -it <container-name-oder-id> bash
```

**Verwendung:**  
Gut geeignet für manuelle Fehleranalyse im Container.

---

### An laufenden Container anhängen

```text
docker attach <container-name-oder-id>
```

**Verwendung:**  
Verbindet sich mit dem Hauptprozess eines Containers.

**Hinweis:**  
Für Debugging ist meist `docker exec -it` angenehmer und sicherer.

---

## Typischer Ablauf

Image herunterladen:

```text
docker pull nginx
```

Container starten:

```text
docker run -d --name webserver -p 8080:80 nginx
```

Status prüfen:

```text
docker ps
```

Logs anzeigen:

```text
docker logs webserver
```

In Container hineingehen:

```text
docker exec -it webserver sh
```

Container stoppen:

```text
docker stop webserver
```

Container löschen:

```text
docker rm webserver
```
