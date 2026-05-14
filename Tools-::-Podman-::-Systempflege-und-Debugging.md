Dieses Dokument enthält wichtige Podman-Befehle zur Speicherprüfung, Bereinigung und Fehleranalyse.

---

## 18. Speicherplatz prüfen

### Podman-Speicherverbrauch anzeigen

```text
podman system df
```

**Verwendung:**  
Zeigt Speicherverbrauch durch Images, Container und Volumes.

---

## 19. Aufräumen

### Ungenutzte Podman-Objekte entfernen

```text
podman system prune
```

**Verwendung:**  
Entfernt gestoppte Container, ungenutzte Netzwerke, ungenutzte Images und Build-Cache.

---

### Ungenutzte Images entfernen

```text
podman image prune
```

**Verwendung:**  
Entfernt ungenutzte Images.

---

### Gestoppte Container entfernen

```text
podman container prune
```

**Verwendung:**  
Löscht alle gestoppten Container.

---

### Ungenutzte Volumes entfernen

```text
podman volume prune
```

**Verwendung:**  
Löscht nicht verwendete Volumes.

**Achtung:**  
Volumes können wichtige persistente Daten enthalten.

---

### Ungenutzte Netzwerke entfernen

```text
podman network prune
```

**Verwendung:**  
Löscht nicht verwendete Podman-Netzwerke.

---

## 20. Fehleranalyse

### Container detailliert prüfen

```text
podman inspect <container-name-oder-id>
```

**Verwendung:**  
Zeigt Konfiguration, Netzwerk, Mounts, Status und Umgebungsvariablen eines Containers.

---

### Image detailliert prüfen

```text
podman image inspect <image-name-oder-id>
```

**Verwendung:**  
Zeigt Metadaten und Konfiguration eines Images.

---

### Logs anzeigen

```text
podman logs <container-name-oder-id>
```

**Verwendung:**  
Zeigt die Ausgabe eines Containers.

---

### Logs live verfolgen

```text
podman logs -f <container-name-oder-id>
```

**Verwendung:**  
Hilfreich beim Starten oder Debuggen eines Containers.

---

### Podman-Events beobachten

```text
podman events
```

**Verwendung:**  
Zeigt Podman-Ereignisse live an, zum Beispiel Starts, Stops, Netzwerkänderungen und Fehler.

---

### Ressourcenverbrauch prüfen

```text
podman stats
```

**Verwendung:**  
Zeigt laufend Prozessor-, Speicher-, Netzwerk- und Eingabe-Ausgabe-Verbrauch von Containern.

---

### In Container hineingehen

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

### Prozesse im Container anzeigen

```text
podman top <container-name-oder-id>
```

**Verwendung:**  
Zeigt Prozesse, die im Container laufen.

---

## Typischer Debugging-Ablauf

Container anzeigen:

```text
podman ps -a
```

Logs prüfen:

```text
podman logs <container-name-oder-id>
```

Container-Details prüfen:

```text
podman inspect <container-name-oder-id>
```

Ressourcenverbrauch prüfen:

```text
podman stats <container-name-oder-id>
```

In Container hineingehen:

```text
podman exec -it <container-name-oder-id> sh
```

---

## Sicheres Aufräumen

Speicherverbrauch prüfen:

```text
podman system df
```

Gestoppte Container entfernen:

```text
podman container prune
```

Ungenutzte Images entfernen:

```text
podman image prune
```

Ungenutzte Netzwerke entfernen:

```text
podman network prune
```

Volumes nur nach Prüfung löschen:

```text
podman volume ls
```

```text
podman volume prune
```
