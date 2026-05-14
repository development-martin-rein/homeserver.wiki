Dieses Dokument beschreibt, warum Visual Studio Code beziehungsweise die GitLab-Erweiterung eine GitLab-Instanz erreichen kann, während `git clone` trotzdem mit einem Zertifikatsfehler fehlschlägt. Außerdem wird gezeigt, wie Git so konfiguriert wird, dass für eine lokale GitLab-Instanz der Windows-Zertifikatsspeicher genutzt wird, während für alle anderen Git-Verbindungen weiterhin OpenSSL verwendet wird.

---

## Ausgangssituation

Die GitLab-Instanz ist im Browser erreichbar:

```text
https://gitlab.home.lan
```

Auch die GitLab Programmierschnittstelle ist erreichbar:

```powershell
curl.exe -I https://gitlab.home.lan/api/v4/version
```

Eine mögliche Antwort ist:

```text
HTTP/1.1 401 Unauthorized
```

Diese Antwort ist grundsätzlich positiv. Sie bedeutet:

```text
Die GitLab-Instanz ist über HTTPS erreichbar, erwartet aber eine Authentifizierung.
```

Wenn die GitLab-Erweiterung in Visual Studio Code den Personal Access Token akzeptiert, funktioniert die Authentifizierung der Erweiterung grundsätzlich.

Trotzdem kann der eigentliche Git-Zugriff fehlschlagen, zum Beispiel:

```powershell
git clone https://gitlab.home.lan/experimental/testinggitllab.git c:\Users\Martin.Rein\Documents\VisualStudioCode.Projects\testinggitllab --progress
```

Fehlermeldung:

```text
fatal: unable to access 'https://gitlab.home.lan/experimental/testinggitllab.git/': SSL certificate OpenSSL verify result: unable to get local issuer certificate (20)
```

---

## Ursache

Visual Studio Code, die GitLab-Erweiterung, der Browser und Git selbst verwenden nicht zwangsläufig denselben Zertifikatsspeicher.

Der Browser und Visual Studio Code können dem importierten Zertifikat bereits vertrauen, während Git für Windows weiterhin OpenSSL nutzt.

Wenn Git OpenSSL verwendet, prüft Git Zertifikate normalerweise gegen eine eigene Zertifikatsdatei, zum Beispiel:

```text
D:/ProgramData/Git/mingw64/etc/ssl/certs/ca-bundle.crt
```

Ein in Windows importiertes lokales Root-Zertifikat wird dann nicht automatisch genutzt.

Deshalb kann folgende Situation entstehen:

```text
Browser: funktioniert
Visual Studio Code GitLab-Erweiterung: Token wird akzeptiert
Git clone: schlägt wegen Zertifikatsprüfung fehl
```

---

## Wichtige Begriffe

## OpenSSL

OpenSSL ist eine eigene Bibliothek für Transport Layer Security und Zertifikatsprüfung. Git kann OpenSSL verwenden und prüft Zertifikate dann gegen eine eigene Zertifikatsdatei.

Typisch bei Git für Windows:

```text
http.sslbackend=openssl
http.sslcainfo=D:/ProgramData/Git/mingw64/etc/ssl/certs/ca-bundle.crt
```

## Schannel

Schannel ist die Windows-eigene Schnittstelle für Transport Layer Security und Zertifikatsprüfung.

Wenn Git `schannel` verwendet, greift Git auf den Windows-Zertifikatsspeicher zu.

Das ist besonders praktisch, wenn ein eigenes Root-Zertifikat bereits in Windows unter den vertrauenswürdigen Stammzertifizierungsstellen importiert wurde.

---

## Aktuelle Git-Konfiguration prüfen

## Global gesetztes SSL Backend prüfen

```powershell
git config --global --get http.sslBackend
```

Wenn nichts ausgegeben wird, ist in der Benutzerkonfiguration kein SSL Backend gesetzt.

## Effektiv verwendetes SSL Backend mit Herkunft prüfen

```powershell
git config --show-origin --get http.sslBackend
```

Beispielausgabe:

```text
file:D:/ProgramData/Git/etc/gitconfig   openssl
```

Bedeutung:

```text
Git verwendet OpenSSL. Die Einstellung stammt aus der systemweiten Git-Konfiguration.
```

## Alle SSL-bezogenen Git-Einstellungen anzeigen

```powershell
git config --show-origin --list | findstr ssl
```

Beispielausgabe:

```text
file:D:/ProgramData/Git/etc/gitconfig   http.sslbackend=openssl
file:D:/ProgramData/Git/etc/gitconfig   http.sslcainfo=D:/ProgramData/Git/mingw64/etc/ssl/certs/ca-bundle.crt
```

Bedeutung:

```text
Git nutzt OpenSSL und verwendet die angegebene Zertifikatsdatei.
```

## GitLab-spezifische Sonderregel prüfen

```powershell
git config --global --get http.https://gitlab.home.lan.sslBackend
```

Mit Herkunft:

```powershell
git config --show-origin --get http.https://gitlab.home.lan.sslBackend
```

Wenn nichts ausgegeben wird, gibt es noch keine Sonderregel für `https://gitlab.home.lan`.

---

## Zielkonfiguration

Gewünscht ist:

```text
Für alle normalen Git-Verbindungen: OpenSSL
Für https://gitlab.home.lan: Schannel beziehungsweise Windows-Zertifikatsspeicher
```

Das ist sinnvoll, wenn Git standardmäßig weiterhin OpenSSL verwenden soll, aber die lokale GitLab-Instanz ein Zertifikat nutzt, das im Windows-Zertifikatsspeicher hinterlegt ist.

---

## Konfiguration setzen

## Standard auf OpenSSL setzen

```powershell
git config --global http.sslBackend openssl
```

Damit wird OpenSSL als Standard für den Benutzer gesetzt.

Das ist nur notwendig, wenn der Standard ausdrücklich in der Benutzerkonfiguration stehen soll. Wenn OpenSSL bereits systemweit gesetzt ist, ist dieser Schritt nicht zwingend erforderlich.

## Für die lokale GitLab-Instanz Schannel setzen

```powershell
git config --global http.https://gitlab.home.lan.sslBackend schannel
```

Damit gilt für diese URL:

```text
Git soll für https://gitlab.home.lan den Windows-Zertifikatsspeicher verwenden.
```

Für andere Git-Server bleibt weiterhin der Standard aktiv, also OpenSSL.

---

## Ergebnis prüfen

Nach der Konfiguration:

```powershell
git config --show-origin --list | findstr ssl
```

Erwartete Ausgabe ungefähr:

```text
file:D:/ProgramData/Git/etc/gitconfig       http.sslbackend=openssl
file:D:/ProgramData/Git/etc/gitconfig       http.sslcainfo=D:/ProgramData/Git/mingw64/etc/ssl/certs/ca-bundle.crt
file:C:/Users/Martin.Rein/.gitconfig        http.sslbackend=openssl
file:C:/Users/Martin.Rein/.gitconfig        http.https://gitlab.home.lan.sslbackend=schannel
```

Wichtig ist diese Zeile:

```text
http.https://gitlab.home.lan.sslbackend=schannel
```

Sie bedeutet:

```text
Für diese GitLab-Instanz wird Schannel genutzt.
```

---

## Git-Zugriff testen

Danach kann das Repository erneut geklont werden:

```powershell
git clone https://gitlab.home.lan/experimental/testinggitllab.git c:\Users\Martin.Rein\Documents\VisualStudioCode.Projects\testinggitllab --progress
```

Wenn das Zertifikat korrekt im Windows-Zertifikatsspeicher importiert wurde, sollte der OpenSSL-Zertifikatsfehler nicht mehr auftreten.

---

## Warum der Personal Access Token trotzdem akzeptiert werden konnte

Die GitLab-Erweiterung in Visual Studio Code nutzt für die Anmeldung die GitLab Programmierschnittstelle.

Der eigentliche Git-Befehl, zum Beispiel `git clone`, wird aber von Git für Windows ausgeführt.

Deshalb können diese zwei Dinge unterschiedlich reagieren:

```text
GitLab-Erweiterung: Token wird akzeptiert
Git clone: Zertifikatsfehler
```

Das liegt nicht am Token, sondern an der Zertifikatsprüfung von Git.

---

## Rückgängig machen

## GitLab-Sonderregel entfernen

```powershell
git config --global --unset http.https://gitlab.home.lan.sslBackend
```

Danach verwendet Git für `https://gitlab.home.lan` wieder den allgemeinen Standard.

## Globales SSL Backend aus Benutzerkonfiguration entfernen

```powershell
git config --global --unset http.sslBackend
```

Danach greift wieder die systemweite Git-Konfiguration, falls dort ein Wert gesetzt ist.

## Prüfen

```powershell
git config --show-origin --list | findstr ssl
```

---

## Unsichere Testvariante

Nur zum Testen kann die Zertifikatsprüfung deaktiviert werden:

```powershell
git config --global http.sslVerify false
```

Wenn der Klonvorgang danach funktioniert, ist bestätigt, dass die Ursache die Zertifikatsprüfung ist.

Diese Einstellung sollte nicht dauerhaft aktiv bleiben.

Wieder aktivieren:

```powershell
git config --global http.sslVerify true
```

---

## Empfohlener Endzustand

Für dieses Setup ist folgender Zustand sinnvoll:

```text
Standard: OpenSSL
Lokale GitLab-Instanz: Schannel
```

Dazu reichen normalerweise diese Befehle:

```powershell
git config --global http.sslBackend openssl
git config --global http.https://gitlab.home.lan.sslBackend schannel
```

Prüfen:

```powershell
git config --show-origin --list | findstr ssl
```

Danach Visual Studio Code vollständig schließen und neu öffnen.

---

## Kurzfassung

Das Problem entsteht, weil Git für Windows mit OpenSSL nicht automatisch dem Windows-Zertifikatsspeicher vertraut.

Die Lösung ist eine URL-spezifische Git-Konfiguration:

```powershell
git config --global http.https://gitlab.home.lan.sslBackend schannel
```

Damit nutzt Git nur für die lokale GitLab-Instanz den Windows-Zertifikatsspeicher. Für alle anderen Git-Verbindungen bleibt OpenSSL aktiv.
