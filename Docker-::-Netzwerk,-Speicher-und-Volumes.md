Dieses Dokument enthält wichtige Docker-Befehle für Netzwerke, Volumes und Mounts.

---

## 9. Docker-Netzwerke anzeigen und verwalten

### Netzwerke anzeigen

```text
docker network ls
```

**Verwendung:**  
Zeigt alle Docker-Netzwerke auf dem Host an.

---

### Netzwerk detailliert prüfen

```text
docker network inspect <network-name>
```

Beispiel:

```text
docker network inspect bridge
```

**Verwendung:**  
Zeigt Details zu Subnetz, Gateway, verbundenen Containern und Netzwerkeinstellungen.

---

### Neues Netzwerk erstellen

```text
docker network create <network-name>
```

Beispiel:

```text
docker network create app-network
```

**Verwendung:**  
Erstellt ein benutzerdefiniertes Docker-Netzwerk.

---

### Netzwerk löschen

```text
docker network rm <network-name>
```

**Verwendung:**  
Löscht ein nicht mehr verwendetes Docker-Netzwerk.

---

### Ungenutzte Netzwerke löschen

```text
docker network prune
```

**Verwendung:**  
Entfernt alle ungenutzten Docker-Netzwerke.

---

### Container mit Netzwerk verbinden

```text
docker network connect <network-name> <container-name-oder-id>
```

**Verwendung:**  
Verbindet einen laufenden Container nachträglich mit einem Netzwerk.

---

### Container vom Netzwerk trennen

```text
docker network disconnect <network-name> <container-name-oder-id>
```

**Verwendung:**  
Trennt einen Container von einem Docker-Netzwerk.

---

## 10. Volumes anzeigen und verwalten

### Volumes anzeigen

```text
docker volume ls
```

**Verwendung:**  
Zeigt alle Docker-Volumes an.

---

### Volume detailliert prüfen

```text
docker volume inspect <volume-name>
```

**Verwendung:**  
Zeigt Details zu einem Volume, zum Beispiel Speicherort und Treiber.

---

### Volume erstellen

```text
docker volume create <volume-name>
```

Beispiel:

```text
docker volume create app-data
```

**Verwendung:**  
Erstellt ein persistentes Docker-Volume.

---

### Volume löschen

```text
docker volume rm <volume-name>
```

**Verwendung:**  
Löscht ein Volume.

**Achtung:**  
Darin gespeicherte Daten gehen verloren.

---

### Ungenutzte Volumes löschen

```text
docker volume prune
```

**Verwendung:**  
Entfernt nicht verwendete Volumes.

**Achtung:**  
Vorher prüfen, ob keine wichtigen Daten darin liegen.

---

## 11. Bind Mounts und Volumes verwenden

### Container mit Volume starten

```text
docker run -v <volume-name>:<container-pfad> <image-name>
```

Beispiel:

```text
docker run -d --name app -v app-data:/data nginx
```

**Verwendung:**  
Speichert Daten persistent in einem Docker-Volume.

---

### Container mit Bind Mount starten

```text
docker run -v <host-pfad>:<container-pfad> <image-name>
```

Beispiel:

```text
docker run -d --name app -v /home/user/app:/app nginx
```

**Verwendung:**  
Bindet einen Ordner vom Host direkt in den Container ein.

---

### Moderne Mount-Schreibweise verwenden

```text
docker run --mount type=volume,source=<volume-name>,target=<container-pfad> <image-name>
```

Beispiel:

```text
docker run --mount type=volume,source=app-data,target=/data nginx
```

**Verwendung:**  
Explizitere Schreibweise für Volumes.

---

### Bind Mount mit moderner Schreibweise verwenden

```text
docker run --mount type=bind,source=<host-pfad>,target=<container-pfad> <image-name>
```

Beispiel:

```text
docker run --mount type=bind,source=/home/user/app,target=/app nginx
```

**Verwendung:**  
Explizitere Schreibweise für Host-Verzeichnisse.

---

## Unterschied zwischen Volume und Bind Mount

### Docker Volume

Ein Docker Volume wird von Docker verwaltet.

Typisch für:

- Datenbanken
- persistente Anwendungsdaten
- produktive Containerdaten

Beispiel:

```text
docker run -v app-data:/data nginx
```

---

### Bind Mount

Ein Bind Mount bindet ein konkretes Verzeichnis vom Host ein.

Typisch für:

- Entwicklung
- lokale Konfigurationsdateien
- direkter Dateiaustausch zwischen Host und Container

Beispiel:

```text
docker run -v /home/user/app:/app nginx
```

---

## Praktische Kurzbefehle

Netzwerke anzeigen:

```text
docker network ls
```

Volumes anzeigen:

```text
docker volume ls
```

Volume prüfen:

```text
docker volume inspect <volume-name>
```

Netzwerk prüfen:

```text
docker network inspect <network-name>
```
