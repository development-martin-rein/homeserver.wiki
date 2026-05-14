Dieses Dokument enthält wichtige Hinweise und Befehle zu Podman Compose, Podman Pods und Docker-Kompatibilität.

---

## 15. Podman Compose

### Podman-Compose-Version anzeigen

```text
podman compose version
```

**Verwendung:**  
Prüft, ob Podman Compose verfügbar ist.

---

### Anwendung starten

```text
podman compose up
```

**Verwendung:**  
Startet alle Services aus einer Compose-Datei im Vordergrund.

---

### Anwendung im Hintergrund starten

```text
podman compose up -d
```

**Verwendung:**  
Startet alle Services im Hintergrund.

---

### Anwendung stoppen und entfernen

```text
podman compose down
```

**Verwendung:**  
Stoppt und entfernt Container, Netzwerke und Standardressourcen der Compose-Anwendung.

---

### Logs anzeigen

```text
podman compose logs
```

**Verwendung:**  
Zeigt Logs der Compose-Services an.

---

### Logs live verfolgen

```text
podman compose logs -f
```

**Verwendung:**  
Zeigt Logs fortlaufend an.

---

## 16. Pods in Podman

Podman unterstützt Pods ähnlich wie Kubernetes. Ein Pod kann mehrere Container enthalten, die sich bestimmte Namespaces teilen können.

### Pod erstellen

```text
podman pod create --name <pod-name>
```

Beispiel:

```text
podman pod create --name app-pod
```

**Verwendung:**  
Erstellt einen Pod als gemeinsame Umgebung für mehrere Container.

---

### Pods anzeigen

```text
podman pod ls
```

**Verwendung:**  
Zeigt vorhandene Podman-Pods an.

---

### Pod detailliert prüfen

```text
podman pod inspect <pod-name-oder-id>
```

**Verwendung:**  
Zeigt Details zu einem Pod.

---

### Container in einem Pod starten

```text
podman run -d --pod <pod-name> --name <container-name> <image-name>
```

Beispiel:

```text
podman run -d --pod app-pod --name web nginx
```

**Verwendung:**  
Startet einen Container innerhalb eines vorhandenen Pods.

---

### Pod starten

```text
podman pod start <pod-name-oder-id>
```

**Verwendung:**  
Startet alle Container eines Pods.

---

### Pod stoppen

```text
podman pod stop <pod-name-oder-id>
```

**Verwendung:**  
Stoppt alle Container eines Pods.

---

### Pod löschen

```text
podman pod rm <pod-name-oder-id>
```

**Verwendung:**  
Löscht einen Pod.

Falls Container im Pod noch laufen:

```text
podman pod rm -f <pod-name-oder-id>
```

---

## 17. Docker-Kompatibilität

### Docker-Befehl als Alias auf Podman setzen

```text
alias docker=podman
```

**Verwendung:**  
Ermöglicht, viele bekannte Docker-Befehle mit Podman auszuführen.

**Hinweis:**  
Nicht jede Docker-Funktion verhält sich exakt gleich.

---

### Podman-Docker-Kompatibilitätspaket

```text
podman-docker
```

**Verwendung:**  
Einige Linux-Distributionen bieten ein Paket, das den Befehl `docker` auf Podman umleitet.

---

### Docker-ähnliche Befehle

Viele Befehle sind nahezu gleich:

```text
docker ps
podman ps
```

```text
docker run nginx
podman run nginx
```

```text
docker logs <container>
podman logs <container>
```

---

### Wichtige Unterschiede zu Docker

Podman arbeitet häufig ohne zentralen Docker-Daemon.

Docker:

```text
Docker Client -> Docker Daemon -> Container
```

Podman:

```text
Podman -> Container
```

**Auswirkung:**  
Podman kann rootless betrieben werden und benötigt nicht zwingend einen dauerhaft laufenden zentralen Dienst.

---

### Rootless Container

Podman kann Container ohne Root-Rechte ausführen.

**Verwendung:**  
Das kann die Sicherheit verbessern, weil Container nicht zwingend mit administrativen Rechten gestartet werden müssen.

---

### Kein zentraler Docker-Daemon

Podman benötigt keinen klassischen Docker-Daemon.

**Verwendung:**  
Das reduziert eine zentrale Angriffsfläche und passt gut zu lokalen Entwicklungsumgebungen oder Servern, auf denen Container möglichst schlank betrieben werden sollen.

---

## Typischer Ablauf mit Podman Pod

Pod erstellen:

```text
podman pod create --name app-pod -p 8080:80
```

Container im Pod starten:

```text
podman run -d --pod app-pod --name web nginx
```

Pods anzeigen:

```text
podman pod ls
```

Container anzeigen:

```text
podman ps
```

Logs prüfen:

```text
podman logs web
```

Pod stoppen:

```text
podman pod stop app-pod
```

Pod löschen:

```text
podman pod rm app-pod
```
