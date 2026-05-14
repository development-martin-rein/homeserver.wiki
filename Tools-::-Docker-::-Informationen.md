Dieses Dokument enthält wichtige Docker-Befehle, um Informationen über Docker, Container, Images, Logs und laufende Prozesse abzufragen.

---

## 1. Allgemeine Docker-Informationen

### Docker-Version anzeigen

```text
docker version
```

Zeigt die Version des Docker-Clients und des Docker-Servers an.

**Verwendung:**  
Nützlich, um zu prüfen, ob Docker installiert ist und ob der Client mit dem Docker-Dienst kommunizieren kann.

---

### Docker-Systeminformationen anzeigen

```text
docker info
```

Zeigt ausführliche Informationen zur Docker-Installation an.

**Verwendung:**  
Hilfreich, um Treiber, Laufzeitumgebung, Speicherorte, aktive Container, Images und Systemdetails zu prüfen.

---

### Docker-Speicherverbrauch anzeigen

```text
docker system df
```

Zeigt an, wie viel Speicherplatz Container, Images, Volumes und Build-Cache verwenden.

**Verwendung:**  
Gut geeignet, um Speicherverbrauch durch Docker zu analysieren.

---

### Docker-Hilfe anzeigen

```text
docker help
```

Zeigt allgemeine Hilfe zu Docker an.

Für einen bestimmten Befehl:

```text
docker help <befehl>
```

Beispiel:

```text
docker help run
```

**Verwendung:**  
Praktisch, um Befehlsoptionen direkt in der Kommandozeile nachzuschlagen.

---

## 2. Container anzeigen und prüfen

### Laufende Container anzeigen

```text
docker ps
```

Zeigt alle aktuell laufenden Container an.

**Verwendung:**  
Standardbefehl, um zu prüfen, welche Container gerade aktiv sind.

---

### Alle Container anzeigen

```text
docker ps -a
```

Zeigt alle Container an, auch gestoppte.

**Verwendung:**  
Nützlich, wenn ein Container beendet wurde oder nicht sichtbar ist.

---

### Container detailliert untersuchen

```text
docker inspect <container-name-oder-id>
```

**Verwendung:**  
Zeigt sehr detaillierte Informationen zu einem Container, zum Beispiel Netzwerk, Mounts, Umgebungsvariablen und Status.

---

### Live-Ressourcenverbrauch anzeigen

```text
docker stats
```

Zeigt laufend Ressourcenverbrauch von Containern an.

**Verwendung:**  
Hilfreich, um Prozessor-, Speicher- und Netzwerkverbrauch zu beobachten.

Für einen bestimmten Container:

```text
docker stats <container-name-oder-id>
```

---

### Prozesse in einem Container anzeigen

```text
docker top <container-name-oder-id>
```

**Verwendung:**  
Zeigt laufende Prozesse innerhalb eines Containers aus Sicht des Hosts.

---

## 3. Images anzeigen und prüfen

### Docker-Images anzeigen

```text
docker images
```

Zeigt lokal vorhandene Images an.

Alternative:

```text
docker image ls
```

**Verwendung:**  
Nützlich, um zu prüfen, welche Images lokal gespeichert sind.

---

### Image detailliert untersuchen

```text
docker image inspect <image-name-oder-id>
```

**Verwendung:**  
Zeigt Details zu einem Image, zum Beispiel Layer, Architektur, Labels und Konfiguration.

---

### Image-Historie anzeigen

```text
docker history <image-name-oder-id>
```

**Verwendung:**  
Zeigt die Layer eines Images und hilft zu verstehen, wodurch ein Image groß geworden ist.

---

## 4. Logs und Prozesse prüfen

### Logs eines Containers anzeigen

```text
docker logs <container-name-oder-id>
```

**Verwendung:**  
Zeigt die Standardausgabe und Fehlerausgabe eines Containers.

---

### Logs live verfolgen

```text
docker logs -f <container-name-oder-id>
```

**Verwendung:**  
Gut geeignet, wenn man den Start oder Fehler eines Containers live beobachten möchte.

---

### Nur die letzten Log-Zeilen anzeigen

```text
docker logs --tail <anzahl> <container-name-oder-id>
```

Beispiel:

```text
docker logs --tail 100 my-container
```

**Verwendung:**  
Praktisch bei sehr langen Logs.

---

### Container-Prozesse anzeigen

```text
docker top <container-name-oder-id>
```

**Verwendung:**  
Zeigt, welche Prozesse im Container laufen.

---

### Docker-Events anzeigen

```text
docker events
```

**Verwendung:**  
Zeigt Live-Ereignisse von Docker an, zum Beispiel Container-Start, Stop, Netzwerkänderungen oder Volume-Aktionen.

---

## Praktische Kurzbefehle

Alle Container anzeigen:

```text
docker ps -a
```

Alle Images anzeigen:

```text
docker image ls
```

Speicherverbrauch prüfen:

```text
docker system df
```

Container-Logs verfolgen:

```text
docker logs -f <container-name-oder-id>
```

Container detailliert prüfen:

```text
docker inspect <container-name-oder-id>
```
