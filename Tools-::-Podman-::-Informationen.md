Dieses Dokument enthält wichtige Podman-Befehle, um Informationen über Podman, Container, Images, Logs und laufende Prozesse abzufragen.

Podman ist eine mögliche Alternative zu Docker. Viele Befehle sind sehr ähnlich oder identisch aufgebaut. Ein wichtiger Unterschied ist, dass Podman ohne zentralen Docker-Daemon arbeiten kann und häufig rootless verwendet wird.

---

## 1. Allgemeine Podman-Informationen

### Podman-Version anzeigen

```text
podman version
```

Zeigt die Version des Podman-Clients und der verwendeten Komponenten an.

**Verwendung:**  
Nützlich, um zu prüfen, ob Podman installiert ist und welche Version verwendet wird.

---

### Podman-Systeminformationen anzeigen

```text
podman info
```

Zeigt ausführliche Informationen zur Podman-Installation an.

**Verwendung:**  
Hilfreich, um Speicherorte, Registries, Rootless-Modus, Netzwerk-Backend und Systemdetails zu prüfen.

---

### Podman-Speicherverbrauch anzeigen

```text
podman system df
```

Zeigt an, wie viel Speicherplatz Container, Images und Volumes verwenden.

**Verwendung:**  
Gut geeignet, um Speicherverbrauch durch Podman zu analysieren.

---

### Podman-Hilfe anzeigen

```text
podman help
```

Zeigt allgemeine Hilfe zu Podman an.

Für einen bestimmten Befehl:

```text
podman help <befehl>
```

Beispiel:

```text
podman help run
```

**Verwendung:**  
Praktisch, um Befehlsoptionen direkt in der Kommandozeile nachzuschlagen.

---

## 2. Container anzeigen und prüfen

### Laufende Container anzeigen

```text
podman ps
```

Zeigt alle aktuell laufenden Container an.

**Verwendung:**  
Standardbefehl, um zu prüfen, welche Container gerade aktiv sind.

---

### Alle Container anzeigen

```text
podman ps -a
```

Zeigt alle Container an, auch gestoppte.

**Verwendung:**  
Nützlich, wenn ein Container beendet wurde oder nicht sichtbar ist.

---

### Container detailliert untersuchen

```text
podman inspect <container-name-oder-id>
```

**Verwendung:**  
Zeigt sehr detaillierte Informationen zu einem Container, zum Beispiel Netzwerk, Mounts, Umgebungsvariablen und Status.

---

### Live-Ressourcenverbrauch anzeigen

```text
podman stats
```

Zeigt laufend Ressourcenverbrauch von Containern an.

**Verwendung:**  
Hilfreich, um Prozessor-, Speicher- und Netzwerkverbrauch zu beobachten.

Für einen bestimmten Container:

```text
podman stats <container-name-oder-id>
```

---

### Prozesse in einem Container anzeigen

```text
podman top <container-name-oder-id>
```

**Verwendung:**  
Zeigt laufende Prozesse innerhalb eines Containers aus Sicht des Hosts.

---

## 3. Images anzeigen und prüfen

### Podman-Images anzeigen

```text
podman images
```

Zeigt lokal vorhandene Images an.

Alternative:

```text
podman image ls
```

**Verwendung:**  
Nützlich, um zu prüfen, welche Images lokal gespeichert sind.

---

### Image detailliert untersuchen

```text
podman image inspect <image-name-oder-id>
```

**Verwendung:**  
Zeigt Details zu einem Image, zum Beispiel Layer, Architektur, Labels und Konfiguration.

---

### Image-Historie anzeigen

```text
podman history <image-name-oder-id>
```

**Verwendung:**  
Zeigt die Layer eines Images und hilft zu verstehen, wodurch ein Image groß geworden ist.

---

## 4. Logs und Prozesse prüfen

### Logs eines Containers anzeigen

```text
podman logs <container-name-oder-id>
```

**Verwendung:**  
Zeigt die Standardausgabe und Fehlerausgabe eines Containers.

---

### Logs live verfolgen

```text
podman logs -f <container-name-oder-id>
```

**Verwendung:**  
Gut geeignet, wenn man den Start oder Fehler eines Containers live beobachten möchte.

---

### Nur die letzten Log-Zeilen anzeigen

```text
podman logs --tail <anzahl> <container-name-oder-id>
```

Beispiel:

```text
podman logs --tail 100 my-container
```

**Verwendung:**  
Praktisch bei sehr langen Logs.

---

### Container-Prozesse anzeigen

```text
podman top <container-name-oder-id>
```

**Verwendung:**  
Zeigt, welche Prozesse im Container laufen.

---

### Podman-Events anzeigen

```text
podman events
```

**Verwendung:**  
Zeigt Live-Ereignisse von Podman an, zum Beispiel Container-Start, Stop, Netzwerkänderungen oder Volume-Aktionen.

---

## Praktische Kurzbefehle

Alle Container anzeigen:

```text
podman ps -a
```

Alle Images anzeigen:

```text
podman image ls
```

Speicherverbrauch prüfen:

```text
podman system df
```

Container-Logs verfolgen:

```text
podman logs -f <container-name-oder-id>
```

Container detailliert prüfen:

```text
podman inspect <container-name-oder-id>
```
