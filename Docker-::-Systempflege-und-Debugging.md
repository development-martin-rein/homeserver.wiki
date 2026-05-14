Dieses Dokument enthält wichtige Docker-Befehle zur Speicherprüfung, Bereinigung und Fehleranalyse.

---

## 19. Speicherplatz prüfen

### Docker-Speicherverbrauch anzeigen

```text
docker system df
```

**Verwendung:**  
Zeigt Speicherverbrauch durch Images, Container, Volumes und Build-Cache.

---

### Detaillierten Speicherverbrauch anzeigen

```text
docker system df -v
```

**Verwendung:**  
Zeigt detaillierter, welche Images, Container und Volumes Speicher belegen.

---

## 20. Aufräumen

### Ungenutzte Docker-Objekte entfernen

```text
docker system prune
```

**Verwendung:**  
Entfernt gestoppte Container, ungenutzte Netzwerke, ungenutzte Images und Build-Cache.

---

### Umfangreicher aufräumen

```text
docker system prune -a
```

**Verwendung:**  
Entfernt zusätzlich alle Images, die aktuell von keinem Container verwendet werden.

**Achtung:**  
Danach müssen entfernte Images bei Bedarf erneut heruntergeladen oder gebaut werden.

---

### Ungenutzte Images entfernen

```text
docker image prune
```

**Verwendung:**  
Entfernt ungenutzte Images.

---

### Alle ungenutzten Images entfernen

```text
docker image prune -a
```

**Verwendung:**  
Entfernt alle Images, die aktuell von keinem Container verwendet werden.

---

### Gestoppte Container entfernen

```text
docker container prune
```

**Verwendung:**  
Löscht alle gestoppten Container.

---

### Ungenutzte Volumes entfernen

```text
docker volume prune
```

**Verwendung:**  
Löscht nicht verwendete Volumes.

**Achtung:**  
Volumes können wichtige persistente Daten enthalten.

---

### Ungenutzte Netzwerke entfernen

```text
docker network prune
```

**Verwendung:**  
Löscht nicht verwendete Docker-Netzwerke.

---

### Build-Cache entfernen

```text
docker builder prune
```

**Verwendung:**  
Löscht ungenutzten Build-Cache.

---

## 21. Fehleranalyse

### Container detailliert prüfen

```text
docker inspect <container-name-oder-id>
```

**Verwendung:**  
Zeigt Konfiguration, Netzwerk, Mounts, Status und Umgebungsvariablen eines Containers.

---

### Image detailliert prüfen

```text
docker image inspect <image-name-oder-id>
```

**Verwendung:**  
Zeigt Metadaten und Konfiguration eines Images.

---

### Logs anzeigen

```text
docker logs <container-name-oder-id>
```

**Verwendung:**  
Zeigt die Ausgabe eines Containers.

---

### Logs live verfolgen

```text
docker logs -f <container-name-oder-id>
```

**Verwendung:**  
Hilfreich beim Starten oder Debuggen eines Containers.

---

### Docker-Events beobachten

```text
docker events
```

**Verwendung:**  
Zeigt Docker-Ereignisse live an, zum Beispiel Starts, Stops, Netzwerkänderungen und Fehler.

---

### Ressourcenverbrauch prüfen

```text
docker stats
```

**Verwendung:**  
Zeigt laufend Prozessor-, Speicher-, Netzwerk- und Eingabe-Ausgabe-Verbrauch von Containern.

---

### In Container hineingehen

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

### Prozesse im Container anzeigen

```text
docker top <container-name-oder-id>
```

**Verwendung:**  
Zeigt Prozesse, die im Container laufen.

---

## Typischer Debugging-Ablauf

Container anzeigen:

```text
docker ps -a
```

Logs prüfen:

```text
docker logs <container-name-oder-id>
```

Container-Details prüfen:

```text
docker inspect <container-name-oder-id>
```

Ressourcenverbrauch prüfen:

```text
docker stats <container-name-oder-id>
```

In Container hineingehen:

```text
docker exec -it <container-name-oder-id> sh
```

---

## Sicheres Aufräumen

Speicherverbrauch prüfen:

```text
docker system df
```

Gestoppte Container entfernen:

```text
docker container prune
```

Ungenutzte Images entfernen:

```text
docker image prune
```

Ungenutzte Netzwerke entfernen:

```text
docker network prune
```

Volumes nur nach Prüfung löschen:

```text
docker volume ls
```

```text
docker volume prune
```
