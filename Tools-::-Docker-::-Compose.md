Dieses Dokument enthält wichtige Docker-Compose-Befehle zum Starten, Verwalten, Aktualisieren und Debuggen von mehrteiligen Docker-Anwendungen.

---

## 15. Docker Compose Grundlagen

### Docker-Compose-Version anzeigen

```text
docker compose version
```

**Verwendung:**  
Prüft, ob Docker Compose verfügbar ist und welche Version verwendet wird.

---

### Compose-Konfiguration prüfen

```text
docker compose config
```

**Verwendung:**  
Validiert die Compose-Datei und zeigt die aufgelöste Konfiguration an.

---

### Anwendung starten

```text
docker compose up
```

**Verwendung:**  
Startet alle Services aus der Compose-Datei im Vordergrund.

---

### Anwendung im Hintergrund starten

```text
docker compose up -d
```

**Verwendung:**  
Startet alle Services im Hintergrund.

---

### Anwendung stoppen und entfernen

```text
docker compose down
```

**Verwendung:**  
Stoppt und entfernt Container, Netzwerke und Standardressourcen der Compose-Anwendung.

---

### Anwendung inklusive Volumes entfernen

```text
docker compose down -v
```

**Verwendung:**  
Entfernt zusätzlich die zugehörigen Volumes.

**Achtung:**  
Dabei können persistente Daten gelöscht werden.

---

## 16. Compose-Management

### Laufende Compose-Services anzeigen

```text
docker compose ps
```

**Verwendung:**  
Zeigt den Status der Services einer Compose-Anwendung.

---

### Logs anzeigen

```text
docker compose logs
```

**Verwendung:**  
Zeigt Logs aller Services.

---

### Logs live verfolgen

```text
docker compose logs -f
```

**Verwendung:**  
Zeigt Logs fortlaufend an.

---

### Logs eines bestimmten Services anzeigen

```text
docker compose logs <service-name>
```

Beispiel:

```text
docker compose logs database
```

**Verwendung:**  
Hilfreich, wenn nur ein bestimmter Service untersucht werden soll.

---

### Compose-Services neu starten

```text
docker compose restart
```

**Verwendung:**  
Startet alle Services neu.

---

### Bestimmten Service neu starten

```text
docker compose restart <service-name>
```

**Verwendung:**  
Startet nur einen bestimmten Service neu.

---

### Services stoppen

```text
docker compose stop
```

**Verwendung:**  
Stoppt Services, ohne sie zu entfernen.

---

### Services starten

```text
docker compose start
```

**Verwendung:**  
Startet zuvor gestoppte Services wieder.

---

## 17. Compose-Builds und Aktualisierung

### Images bauen

```text
docker compose build
```

**Verwendung:**  
Baut Images für Services, die über `build:` definiert sind.

---

### Images ohne Cache bauen

```text
docker compose build --no-cache
```

**Verwendung:**  
Erzwingt vollständigen Neubau der Images.

---

### Images herunterladen

```text
docker compose pull
```

**Verwendung:**  
Lädt aktuelle Images für Services aus einer Registry herunter.

---

### Aktualisiert starten und bei Bedarf bauen

```text
docker compose up -d --build
```

**Verwendung:**  
Startet die Anwendung im Hintergrund und baut Images bei Bedarf neu.

---

### Aktualisierungsablauf für Registry-Images

Images ziehen:

```text
docker compose pull
```

Services neu erstellen:

```text
docker compose up -d
```

Alte ungenutzte Images aufräumen:

```text
docker image prune
```

---

## 18. Compose-Debugging

### Befehl in einem Service ausführen

```text
docker compose exec <service-name> <befehl>
```

Beispiel:

```text
docker compose exec app ls
```

**Verwendung:**  
Führt einen Befehl in einem laufenden Service-Container aus.

---

### Interaktive Shell öffnen

```text
docker compose exec <service-name> sh
```

Falls Bash installiert ist:

```text
docker compose exec <service-name> bash
```

**Verwendung:**  
Gut geeignet für Fehlersuche innerhalb eines Service-Containers.

---

### Einmaligen Container starten

```text
docker compose run <service-name> <befehl>
```

Beispiel:

```text
docker compose run app npm install
```

**Verwendung:**  
Startet einen temporären Container für einen einzelnen Befehl.

---

### Compose-Konfiguration validieren

```text
docker compose config
```

**Verwendung:**  
Zeigt Fehler in der Compose-Datei und die aufgelöste Konfiguration.

---

## Typischer Compose-Ablauf

Konfiguration prüfen:

```text
docker compose config
```

Anwendung starten:

```text
docker compose up -d
```

Status prüfen:

```text
docker compose ps
```

Logs verfolgen:

```text
docker compose logs -f
```

In Service hineingehen:

```text
docker compose exec <service-name> sh
```

Anwendung stoppen:

```text
docker compose down
```
