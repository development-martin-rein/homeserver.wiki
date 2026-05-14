Dieses Dokument enthält wichtige Podman-Befehle für Netzwerke, Volumes und Mounts.

---

## 9. Podman-Netzwerke anzeigen und verwalten

### Netzwerke anzeigen

```text
podman network ls
```

**Verwendung:**  
Zeigt alle Podman-Netzwerke auf dem Host an.

---

### Netzwerk detailliert prüfen

```text
podman network inspect <network-name>
```

Beispiel:

```text
podman network inspect podman
```

**Verwendung:**  
Zeigt Details zu Subnetz, Gateway, verbundenen Containern und Netzwerkeinstellungen.

---

### Neues Netzwerk erstellen

```text
podman network create <network-name>
```

Beispiel:

```text
podman network create app-network
```

**Verwendung:**  
Erstellt ein benutzerdefiniertes Podman-Netzwerk.

---

### Netzwerk löschen

```text
podman network rm <network-name>
```

**Verwendung:**  
Löscht ein nicht mehr verwendetes Podman-Netzwerk.

---

### Ungenutzte Netzwerke löschen

```text
podman network prune
```

**Verwendung:**  
Entfernt alle ungenutzten Podman-Netzwerke.

---

### Container mit Netzwerk verbinden

```text
podman network connect <network-name> <container-name-oder-id>
```

**Verwendung:**  
Verbindet einen laufenden Container nachträglich mit einem Netzwerk.

---

### Container vom Netzwerk trennen

```text
podman network disconnect <network-name> <container-name-oder-id>
```

**Verwendung:**  
Trennt einen Container von einem Podman-Netzwerk.

---

## 10. Volumes anzeigen und verwalten

### Volumes anzeigen

```text
podman volume ls
```

**Verwendung:**  
Zeigt alle Podman-Volumes an.

---

### Volume detailliert prüfen

```text
podman volume inspect <volume-name>
```

**Verwendung:**  
Zeigt Details zu einem Volume, zum Beispiel Speicherort und Treiber.

---

### Volume erstellen

```text
podman volume create <volume-name>
```

Beispiel:

```text
podman volume create app-data
```

**Verwendung:**  
Erstellt ein persistentes Podman-Volume.

---

### Volume löschen

```text
podman volume rm <volume-name>
```

**Verwendung:**  
Löscht ein Volume.

**Achtung:**  
Darin gespeicherte Daten gehen verloren.

---

### Ungenutzte Volumes löschen

```text
podman volume prune
```

**Verwendung:**  
Entfernt nicht verwendete Volumes.

**Achtung:**  
Vorher prüfen, ob keine wichtigen Daten darin liegen.

---

## 11. Bind Mounts und Volumes verwenden

### Container mit Volume starten

```text
podman run -v <volume-name>:<container-pfad> <image-name>
```

Beispiel:

```text
podman run -d --name app -v app-data:/data nginx
```

**Verwendung:**  
Speichert Daten persistent in einem Podman-Volume.

---

### Container mit Bind Mount starten

```text
podman run -v <host-pfad>:<container-pfad> <image-name>
```

Beispiel:

```text
podman run -d --name app -v /home/user/app:/app nginx
```

**Verwendung:**  
Bindet einen Ordner vom Host direkt in den Container ein.

---

### Moderne Mount-Schreibweise verwenden

```text
podman run --mount type=volume,source=<volume-name>,target=<container-pfad> <image-name>
```

Beispiel:

```text
podman run --mount type=volume,source=app-data,target=/data nginx
```

**Verwendung:**  
Explizitere Schreibweise für Volumes.

---

### Bind Mount mit moderner Schreibweise verwenden

```text
podman run --mount type=bind,source=<host-pfad>,target=<container-pfad> <image-name>
```

Beispiel:

```text
podman run --mount type=bind,source=/home/user/app,target=/app nginx
```

**Verwendung:**  
Explizitere Schreibweise für Host-Verzeichnisse.

---

## Unterschied zwischen Volume und Bind Mount

### Podman Volume

Ein Podman Volume wird von Podman verwaltet.

Typisch für:

- Datenbanken
- persistente Anwendungsdaten
- produktive Containerdaten

Beispiel:

```text
podman run -v app-data:/data nginx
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
podman run -v /home/user/app:/app nginx
```

---

## Praktische Kurzbefehle

Netzwerke anzeigen:

```text
podman network ls
```

Volumes anzeigen:

```text
podman volume ls
```

Volume prüfen:

```text
podman volume inspect <volume-name>
```

Netzwerk prüfen:

```text
podman network inspect <network-name>
```
