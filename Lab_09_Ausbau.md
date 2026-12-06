# Lab 09 Ausbau: Container grafisch verwalten mit Arcane

![line](images/banner.png)

> **Status: Entwurf** – Diese Übung ist noch nicht praktisch erprobt. Rückmeldungen zu Fehlern sind willkommen.

> **🧪 Entwurfsstand – Hinweis für die Referenten:** Stellen, die mit **🧪 Testpunkt** markiert sind, beruhen auf der Dokumentation und müssen vor der Freigabe auf einem Testserver durchgespielt werden (Menübezeichnungen, Dateirechte, Proxy-IP). Diese Kästen vor der Veröffentlichung entfernen.

## Berufliche Aufgabenstellung

Das Betriebsteam wächst. Nicht alle neuen Kolleginnen und Kollegen sind auf der Kommandozeile zu Hause, und der Wunsch nach einer **Weboberfläche** für die Container-Dienste wird lauter: Container starten und stoppen, Logs ansehen, eine Compose-Datei anpassen – ohne für jede Kleinigkeit eine SSH-Sitzung zu öffnen.

Zunächst fällt der Name **Portainer**, das bekannteste Werkzeug dieser Art. Bei der Recherche stellt sich jedoch heraus: Die kostenlose Community Edition von Portainer wird nicht mehr weiterentwickelt; neue Funktionen gibt es nur noch in der kostenpflichtigen, nicht quelloffenen Business Edition. Das Betriebsteam entscheidet sich deshalb für **Arcane**, eine quelloffene Alternative unter BSD-Lizenz.

Der Auditor, der die ISO/IEC-27001-Zertifizierung begleitet, stellt eine klare Bedingung: Eine Weboberfläche, über die sich Container anlegen lassen, verfügt faktisch über **Administratorrechte auf dem gesamten Server**. Der Zugang dazu muss deshalb nachweislich geschützt sein – Control **A.8.2 (Privileged Access Rights)** und Control **A.8.5 (Secure Authentication)**. Zusätzlich soll die Oberfläche helfen, Schwachstellen in den verwendeten Images zu erkennen – Control **A.8.8 (Management of Technical Vulnerabilities)**.

---

## Einführung

Bis hierher haben Sie alle Container-Dienste über die Kommandozeile aufgebaut – zuletzt in Lab 09 deklarativ mit Docker Compose. Genau dieses Wissen ist die Voraussetzung für diese Übung: Wer verstanden hat, was `docker compose up` im Hintergrund tut, versteht auch, was ein Klick in einer Weboberfläche auslöst – und welche Risiken damit verbunden sind.

In dieser Übung installieren Sie **Arcane** auf Ihrem Server, greifen über einen **SSH-Tunnel** darauf zu und lassen Arcane anschließend Ihre Compose-Projekte verwalten. Arcane ist dabei **keine Ergänzung nur für ein bestimmtes Projekt**, sondern eine allgemeine Komponente: Es kann die IoT-Pipeline aus Lab 09 verwalten, den Telemetrie-Stack aus Lab 10 oder jede eigene Projektidee, die Sie mit Docker Compose umsetzen.

Die wichtigste Erkenntnis vorweg: Arcane speichert jedes Projekt als ganz normale `compose.yaml` in einem Verzeichnis Ihrer Wahl. Kommandozeile und Weboberfläche arbeiten mit **derselben Datei** – Sie verlieren also nichts von dem, was Sie in Lab 09 gelernt haben.

## Lernziele

- Arcane sicher installieren: Port nur lokal gebunden, festes Versions-Tag, Schlüssel in einer `.env`-Datei
- Den aktuellen Versionsstand einer Software prüfen und die dazu passenden Konfigurationsnamen verwenden
- Über einen SSH-Tunnel auf eine Oberfläche zugreifen, die aus dem Internet nicht erreichbar ist
- Ein neues Compose-Projekt in Arcane anlegen und ein bestehendes Projekt ohne Datenverlust an Arcane übergeben
- Nachvollziehen, dass Kommandozeile und Weboberfläche mit derselben `compose.yaml` arbeiten
- Die beiden Schnittstellen „Browser → Arcane" und „Arcane → Docker" beschreiben und ihre Risiken bewerten
- Die Maßnahmen den ISO-27001-Controls A.8.2, A.8.5 und A.8.8 zuordnen

## Voraussetzungen

| Anforderung | Details |
|---|---|
| **Server** | Debian stable (aktuell Trixie), öffentliche IPv4-Adresse (aus Lab 03) |
| **Docker** | Installiert (aus Lab 05), inklusive Compose-Plugin (aus Lab 09) |
| **Kenntnisse** | `compose.yaml`, `.env`, Volumes und Projektnamen (aus Lab 09) |
| **SSH-Zugriff** | Key-Authentifizierung, SSH-Client auf Ihrem eigenen Rechner (Linux, macOS oder Windows-PowerShell) |
| **Authenticator-App** | Auf dem Smartphone (z. B. eine beliebige TOTP-App) – für die Zwei-Faktor-Anmeldung in Schritt 3 |
| **Compose-Projekt** | Hilfreich, aber nicht zwingend: ein bestehendes Projekt, z. B. `/srv/iot` aus Lab 09, `/srv/telemetry` aus Lab 10 oder ein eigenes |
| **Optional: nginx** | Mit ACME-Modul als Reverse Proxy (aus Lab 06) – nur für die Vertiefung |

---

## Inhalt

- [Hintergrundwissen](#hintergrundwissen)
  - [Portainer, Arcane und der Lebenszyklus von Software](#portainer-arcane-und-der-lebenszyklus-von-software)
  - [Zwei Schnittstellen](#zwei-schnittstellen)
  - [Der Docker-Socket ist ein Generalschlüssel](#der-docker-socket-ist-ein-generalschlüssel)
  - [Projekte in Arcane sind Ordner mit einer compose.yaml](#projekte-in-arcane-sind-ordner-mit-einer-composeyaml)
- [Aufgaben](#aufgaben)
  - [Schritt 1: Verzeichnisse und Rechte vorbereiten](#schritt-1-verzeichnisse-und-rechte-vorbereiten)
  - [Schritt 2: Arcane installieren](#schritt-2-arcane-installieren)
  - [Schritt 3: Erster Zugang über den SSH-Tunnel](#schritt-3-erster-zugang-über-den-ssh-tunnel)
  - [Schritt 4: Ein neues Projekt in Arcane anlegen](#schritt-4-ein-neues-projekt-in-arcane-anlegen)
  - [Schritt 5: Ein bestehendes Projekt an Arcane übergeben](#schritt-5-ein-bestehendes-projekt-an-arcane-übergeben)
  - [Schritt 6: Gegenprobe – Kommandozeile und Oberfläche](#schritt-6-gegenprobe--kommandozeile-und-oberfläche)
  - [Schritt 7: Sicherheitsfunktionen nutzen](#schritt-7-sicherheitsfunktionen-nutzen)
- [Vertiefung (optional): Arcane über nginx veröffentlichen](#vertiefung-optional-arcane-über-nginx-veröffentlichen)
- [Reflexion und weiterführende Fragen](#reflexion-und-weiterführende-fragen)
- [Rückblick und Zusammenfassung](#rückblick-und-zusammenfassung)
- [Aufräumarbeiten](#aufräumarbeiten)
- [Autoren und Urheberrecht](#autoren-und-urheberrecht)

---

## Hintergrundwissen

### Portainer, Arcane und der Lebenszyklus von Software

**Portainer** war viele Jahre die Standardantwort auf die Frage nach einer Docker-Weboberfläche. Im September 2026 kündigte der Hersteller an, dass Portainer 3.0 sich vorrangig auf Kubernetes konzentriert und **keine Community Edition 3.x** erscheinen wird. Die kostenlose Community Edition bleibt auf der Versionslinie 2.x stehen; ihre letzte Version **2.45 LTS** erhält laut Hersteller noch bis **Mai 2027** Fehlerkorrekturen und Sicherheitsupdates – neue Funktionen kommen nicht mehr hinzu. Wer Portainer 3.x kostenlos nutzen will, kann das nur über ein auf drei Knoten begrenztes Angebot der Business Edition, die nicht quelloffen ist.

**Arcane** ist eine quelloffene Weboberfläche für Docker, geschrieben in Go, veröffentlicht unter der **BSD-3-Clause-Lizenz**. Anders als Portainer kennt Arcane keine kostenpflichtige Variante mit zusätzlichen Funktionen; das Projekt finanziert sich über Sponsoren. Im November 2026 erschien Version 3.0, seitdem kommen im Abstand weniger Tage neue Versionen heraus.

> **Warum ist das für Sie relevant?**  
> Die Wahl eines Werkzeugs ist immer auch eine Wette auf dessen Zukunft. Lizenzmodell, Finanzierung und Entwicklungsaktivität sind deshalb ebenso Auswahlkriterien wie der Funktionsumfang – eine der Reflexionsfragen greift das auf.

> **Version 3 und Anleitungen aus dem Netz:** Mit Version 3.0 hat Arcane die Namen seiner Konfigurationsvariablen geändert – alle beginnen jetzt mit `ARCANE_` (aus `APP_URL` wurde z. B. `ARCANE_APP_URL`). Viele Anleitungen im Netz beschreiben noch Version 2. Wer eine solche Anleitung mit einem aktuellen Image kombiniert, erlebt einen Container, der **gar nicht erst startet**. Prüfen Sie bei jeder Anleitung zuerst, für welche Version sie geschrieben wurde.

### Zwei Schnittstellen

Bei Arcane gibt es zwei getrennte Schnittstellen, die Sie bewusst gestalten müssen:

```mermaid
flowchart LR
    Browser(["Browser<br/>(Ihr Rechner)"])
    Arcane["Arcane<br/>(Container auf dem Server)"]
    Docker["Docker<br/>(/var/run/docker.sock)"]

    Browser -->|"① Wer kommt an die Oberfläche?"| Arcane
    Arcane -->|"② Was darf Arcane bei Docker auslösen?"| Docker
```

| Schnittstelle | Frage | Gestaltung in dieser Übung |
|---|---|---|
| **① Browser → Arcane** | Wer kommt überhaupt an die Anmeldeseite? | Port nur an `127.0.0.1` gebunden, Zugriff über einen **SSH-Tunnel**; in der Vertiefung zusätzlich über nginx mit TLS und IP-Beschränkung |
| **② Arcane → Docker** | Was darf Arcane bei Docker auslösen? | Direkter Zugriff auf den Docker-Socket; alternative Gestaltung mit einem **Socket-Proxy** wird in der Reflexion betrachtet |

### Der Docker-Socket ist ein Generalschlüssel

Arcane steuert Docker über die Datei `/var/run/docker.sock`. Wer diesen Socket benutzen darf, kann Docker **jeden** Befehl geben – auch diesen:

```bash
# NUR ZUR VERANSCHAULICHUNG - nicht ausfuehren noetig
docker run -it --rm -v /:/host debian chroot /host
```

Dieser Befehl startet einen Container, hängt das komplette Dateisystem des Servers ein und öffnet darin eine Shell – mit vollen Root-Rechten auf dem Host. Deshalb gilt: **Zugriff auf den Docker-Socket = Root-Rechte auf dem Server.**

Für Arcane bedeutet das: Wer die Weboberfläche übernimmt – durch ein erratenes Passwort oder eine Sicherheitslücke –, kann genau so einen Container per Mausklick anlegen und besitzt danach den ganzen Server. Der Schutz von Schnittstelle ① ist deshalb das wichtigste Thema dieser Übung.

### Projekte in Arcane sind Ordner mit einer compose.yaml

Was Portainer „Stack" nennt, heißt bei Arcane **Projekt**. Ein Projekt ist nichts anderes als ein Unterordner im **Projektverzeichnis**, der eine `compose.yaml` (und ggf. eine `.env`) enthält:

```
/srv/projects/
├── testseite/
│   └── compose.yaml
└── iot/
    ├── compose.yaml
    ├── .env
    ├── mosquitto/
    └── portal/
```

Daraus folgt dreierlei:

- Arcane erkennt auch Ordner, die Sie **von Hand** in das Projektverzeichnis legen.
- Sie können jede Datei weiterhin mit `nano` bearbeiten und mit `docker compose` auf der Kommandozeile arbeiten – Arcane und CLI teilen sich dieselbe Datei.
- Es gelten alle Regeln aus Lab 09: Der **Ordnername bestimmt den Projektnamen**, und der Projektname steht vor den Namen der Volumes und Netzwerke.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

## Aufgaben

### Schritt 1: Verzeichnisse und Rechte vorbereiten

Arcane selbst und die von Arcane verwalteten Projekte bekommen getrennte Verzeichnisse:

| Verzeichnis | Inhalt |
|---|---|
| `/srv/arcane` | Die `compose.yaml` und `.env` von Arcane selbst |
| `/srv/projects` | Das Projektverzeichnis – hier liegen alle Projekte, die Arcane verwalten soll |

> **Warum liegt Arcane nicht selbst im Projektverzeichnis?**  
> Läge Arcane in `/srv/projects`, würde es sich selbst als Projekt verwalten – ein Klick auf „Stop" würde die Oberfläche beenden, mit der Sie gerade arbeiten. Getrennte Verzeichnisse vermeiden, dass Sie sich den Ast absägen, auf dem Sie sitzen.

Arcane legt Dateien im Projektverzeichnis mit einer festen Benutzer- und Gruppen-ID an (`PUID`/`PGID`). Damit diese Dateien nicht einem beliebigen, womöglich gar nicht existierenden Benutzer gehören, legen Sie dafür einen eigenen **Systembenutzer** an – ohne Login, ohne Home-Verzeichnis:

```bash
useradd --system --no-create-home --shell /usr/sbin/nologin arcane
id arcane
```

Die Ausgabe zeigt die vergebene UID und GID, z. B. `uid=998(arcane) gid=998(arcane)`.

Legen Sie die Verzeichnisse an und übergeben Sie das Projektverzeichnis an den neuen Benutzer:

```bash
mkdir -p /srv/arcane /srv/projects
chown arcane:arcane /srv/projects
ls -la /srv
```

`/srv/projects` muss jetzt dem Benutzer `arcane` gehören, `/srv/arcane` weiterhin `root`.

> **⚠️ Wichtig:** Gehört das Projektverzeichnis `root`, schlägt später das Anlegen eines Projekts in Arcane mit der Meldung `permission denied` fehl – einer der häufigsten Stolpersteine bei der Einrichtung.

> **🧪 Testpunkt:** Prüfen, ob Arcane mit einer System-UID (< 1000) als `PUID` problemlos arbeitet, und ob Arcane eine `.env` mit Rechten `600` (Besitzer `arcane`) lesen und im Editor bearbeiten kann. Falls nicht: Alternative mit UID 1000 bzw. dem Benutzer aus Lab 03 dokumentieren.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 2: Arcane installieren

#### 2.1 Aktuelle Version ermitteln

Arcane erscheint in schneller Folge in neuen Versionen. Öffnen Sie auf Ihrem Rechner die Release-Seite des Projekts:

```
https://github.com/getarcaneapp/arcane/releases
```

Notieren Sie das oberste mit **Latest** gekennzeichnete Release, z. B. `v3.2.1`. Diese Version tragen Sie gleich fest in die `compose.yaml` ein.

> **Warum kein `latest`?**  
> Aus Lab 08 kennen Sie die Falle: `latest` ist kein Versprechen, sondern nur ein Etikett, das sich jederzeit auf eine neue Version verschieben kann. Bei Arcane ist das besonders heikel – ein unbemerkter Sprung über eine Hauptversion kann dazu führen, dass Ihre Konfiguration nicht mehr passt. Mit einem festen Tag entscheiden **Sie**, wann aktualisiert wird.

#### 2.2 Schlüssel erzeugen und in der .env ablegen

Arcane verschlüsselt gespeicherte Zugangsdaten (z. B. für Registries) mit einem eigenen Schlüssel. Erzeugen Sie ihn und schreiben Sie ihn direkt in die `.env`-Datei, ohne ihn auf dem Bildschirm anzuzeigen. Ergänzen Sie gleich die IDs des Benutzers `arcane` aus Schritt 1:

```bash
cd /srv/arcane
echo "ARCANE_ENCRYPTION_KEY=$(openssl rand -hex 32)" > .env
echo "ARCANE_UID=$(id -u arcane)" >> .env
echo "ARCANE_GID=$(id -g arcane)" >> .env
chmod 600 .env
ls -l .env
```

| Teil | Bedeutung |
|---|---|
| `openssl rand -hex 32` | Erzeugt 32 zufällige Bytes als Hexadezimalzahl (64 Zeichen) |
| `$( ... )` | Command Substitution: Die Ausgabe des Befehls wird an dieser Stelle eingesetzt |
| `>` / `>>` | Datei neu schreiben / an die Datei anhängen |
| `id -u arcane` / `id -g arcane` | UID bzw. GID des Benutzers `arcane` |
| `chmod 600 .env` | Nur der Besitzer (root) darf lesen und schreiben – wie in Lab 09 (A.5.17) |

> **⚠️ Wichtig:** Bewahren Sie diesen Schlüssel sicher auf (z. B. im Passwortmanager). Geht er verloren, kann Arcane die damit verschlüsselten Zugangsdaten nicht mehr entschlüsseln.

#### 2.3 Die compose.yaml für Arcane

```bash
nano compose.yaml
```

Ersetzen Sie `<VERSION>` durch das Tag aus Schritt 2.1:

```yaml
services:
  arcane:
    image: ghcr.io/getarcaneapp/manager:<VERSION>   # z. B. v3.2.1 - festes Tag, kein latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:3552:3552"                       # nur lokal: Zugriff spaeter per SSH-Tunnel
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock   # Schnittstelle 2: Arcane -> Docker
      - arcane-data:/app/data                       # Datenbank, Benutzer, Einstellungen
      - /srv/projects:/srv/projects                 # Projektverzeichnis, gleicher Pfad innen wie aussen
    environment:
      ARCANE_APP_URL: http://localhost:3552
      ARCANE_ENCRYPTION_KEY: ${ARCANE_ENCRYPTION_KEY}
      ARCANE_PROJECTS_DIRECTORY: /srv/projects
      ARCANE_ANALYTICS_ENABLED: "false"
      PUID: ${ARCANE_UID}
      PGID: ${ARCANE_GID}
      TZ: Europe/Berlin
    cgroup: host

volumes:
  arcane-data:
```

| Zeile | Bedeutung |
|---|---|
| `image: ghcr.io/getarcaneapp/manager:<VERSION>` | Das Arcane-Image aus der GitHub Container Registry. `manager` ist die Weboberfläche samt API (daneben gibt es ein `agent`-Image für entfernte Server, das hier nicht gebraucht wird). |
| `127.0.0.1:3552:3552` | Port nur auf der lokalen Schnittstelle – wie in Lab 05 gelernt, würde ein Port ohne IP-Präfix an ufw vorbei aus dem Internet erreichbar sein |
| `/var/run/docker.sock` | Gibt Arcane Zugriff auf Docker – und damit faktisch Root-Rechte (siehe Hintergrundwissen) |
| `arcane-data:/app/data` | Benanntes Volume für Arcanes eigene Datenbank |
| `/srv/projects:/srv/projects` | Bind Mount des Projektverzeichnisses. **Innen und außen derselbe Pfad**, damit relative Pfade in den Projekten (z. B. `./mosquitto/...`) für Arcane und Docker dasselbe bedeuten |
| `ARCANE_APP_URL` | Die Adresse, unter der Sie Arcane im Browser öffnen – über den Tunnel ist das `http://localhost:3552` |
| `ARCANE_PROJECTS_DIRECTORY` | Wo Arcane nach Projekten sucht und neue Projekte anlegt |
| `ARCANE_ANALYTICS_ENABLED: "false"` | Schaltet die anonyme tägliche Statusmeldung an die Entwickler ab |
| `PUID` / `PGID` | Besitzer der Dateien, die Arcane im Projektverzeichnis anlegt (aus der `.env`) |
| `cgroup: host` | Erlaubt Arcane, seine eigene Container-ID zuverlässig zu ermitteln – wichtig, wenn Arcane sich später selbst aktualisiert |

> **Was passiert hier?**  
> Die Datei folgt exakt den Regeln aus Lab 09: Geheimnisse stehen nur in der `.env`, die `compose.yaml` enthält ausschließlich `${...}`-Verweise. Prüfen Sie vor dem Start, wie Compose die Datei auflöst:

```bash
docker compose config
```

#### 2.4 Arcane starten und prüfen

```bash
docker compose up -d
docker compose ps
docker compose logs arcane
```

Der Dienst muss als `running` (bzw. `Up`) erscheinen. Prüfen Sie anschließend die Port-Bindung:

```bash
ss -tlnp | grep 3552
```

Die Ausgabe muss `127.0.0.1:3552` zeigen – **nicht** `0.0.0.0:3552`.

Machen Sie zur Sicherheit die Gegenprobe von **Ihrem eigenen Rechner** aus (wie im Troubleshooting-Cheat-Sheet aus Lab 10):

```bash
nc -vz <SERVER-IP> 3552      # Linux/macOS
```

```powershell
Test-NetConnection <SERVER-IP> -Port 3552     # Windows-PowerShell
```

Die Verbindung muss **scheitern**. Arcane ist aus dem Internet nicht erreichbar.

> **Tipp zur Fehlerbehebung:** Beendet sich der Container sofort wieder, lesen Sie `docker compose logs arcane`. Häufigste Ursache: Variablennamen aus einer Anleitung für Version 2 (`APP_URL`, `ENCRYPTION_KEY`, `PROJECTS_DIRECTORY` ohne `ARCANE_`-Präfix). Version 3 verweigert mit diesen Namen den Start.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 3: Erster Zugang über den SSH-Tunnel

#### 3.1 Tunnel aufbauen

Das Prinzip kennen Sie aus Lab 10, Schritt 4: Ein SSH-Tunnel leitet einen Port Ihres eigenen Rechners verschlüsselt auf den Server weiter. Öffnen Sie auf **Ihrem eigenen Rechner** ein Terminal:

```bash
ssh -L 3552:127.0.0.1:3552 <benutzer>@<SERVER-IP>
```

| Teil | Bedeutung |
|---|---|
| `-L 3552:` | Lokaler Port 3552 auf Ihrem Rechner |
| `127.0.0.1:3552` | Ziel aus Sicht des **Servers**: der nur lokal gebundene Arcane-Port |
| `<benutzer>@<SERVER-IP>` | Ihre normale SSH-Anmeldung |

Lassen Sie dieses Terminal geöffnet, solange Sie mit Arcane arbeiten. Rufen Sie im Browser auf Ihrem Rechner auf:

```
http://localhost:3552
```

> **Warum ist hier `http` ohne TLS in Ordnung?**  
> Die Verbindung zwischen Browser und `localhost` verlässt Ihren Rechner nicht. Ab dort transportiert SSH die Daten verschlüsselt zum Server. Der Tunnel übernimmt hier die Rolle, die sonst TLS spielt.

#### 3.2 Erstanmeldung

Arcane 3 hat **kein** festes Standardpasswort. Beim ersten Start mit leerer Datenbank erzeugt es ein Zufallspasswort und legt es in einer Datei im Container ab. Da das Arcane-Image keine Shell enthält, kopieren Sie die Datei mit `docker compose cp` heraus – auf dem **Server**, in einer zweiten SSH-Sitzung:

```bash
cd /srv/arcane
docker compose cp arcane:/app/data/initial-admin-password .
cat initial-admin-password
```

Melden Sie sich im Browser mit dem Benutzernamen `arcane` und diesem Passwort an. Arcane verlangt sofort ein neues Passwort; halten Sie sich an die angezeigten Anforderungen und verwenden Sie ein langes, einzigartiges Passwort aus Ihrem Passwortmanager.

Löschen Sie die kopierte Datei anschließend:

```bash
rm initial-admin-password
```

> **⚠️ Wichtig:** Die Datei `initial-admin-password` wird nur beim allerersten Start mit leerem Volume `arcane-data` erzeugt. Löschen Sie das Volume, beginnt die Ersteinrichtung von vorn – mit neuem Zufallspasswort.

#### 3.3 Zwei-Faktor-Anmeldung einrichten

Ein Passwort allein genügt für eine Oberfläche mit Root-Rechten nicht. Aktivieren Sie in Ihrem Benutzerprofil die **Zwei-Faktor-Authentifizierung** (TOTP): Arcane zeigt einen QR-Code, den Sie mit Ihrer Authenticator-App scannen; anschließend bestätigen Sie mit dem sechsstelligen Code aus der App. Speichern Sie die angezeigten Wiederherstellungscodes im Passwortmanager.

Melden Sie sich zum Test ab und wieder an: Nach dem Passwort muss Arcane den Code aus der App verlangen.

> **🧪 Testpunkt:** Genaue Menübezeichnung für MFA/TOTP in der gepinnten Version ermitteln (Profil bzw. Einstellungen → Sicherheit) und hier eintragen. Prüfen, ob Arcane Wiederherstellungscodes anbietet.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 4: Ein neues Projekt in Arcane anlegen

Bevor Sie ein bestehendes Projekt übergeben, legen Sie zunächst ein kleines Testprojekt direkt in der Oberfläche an. So sehen Sie, was Arcane auf dem Server tatsächlich erzeugt.

1. Öffnen Sie in Arcane den Bereich **Projects** und wählen Sie **Create Project**.
2. Name: `testseite`
3. Tragen Sie als Compose-Inhalt ein:

```yaml
services:
  web:
    image: nginx:1.28-alpine
    restart: unless-stopped
    ports:
      - "127.0.0.1:8090:80"
```

4. Speichern Sie das Projekt. Es erscheint zunächst als gestoppt – starten Sie es über die entsprechende Schaltfläche (**Up** bzw. **Deploy**).

> **🧪 Testpunkt:** Schaltflächenbezeichnungen in der gepinnten Version prüfen und angleichen.

Prüfen Sie das Ergebnis auf dem **Server**:

```bash
ls -la /srv/projects/testseite
cat /srv/projects/testseite/compose.yaml
curl http://127.0.0.1:8090
```

> **Was passiert hier?**  
> Arcane hat einen gewöhnlichen Ordner `testseite` mit einer gewöhnlichen `compose.yaml` angelegt – Besitzer ist der Benutzer `arcane` aus Schritt 1. `curl` liefert die nginx-Startseite. Auch dieses Projekt folgt den Kursregeln: festes Image-Tag, Port nur lokal gebunden. Eine Weboberfläche ändert nichts daran, **was** Sie in eine Compose-Datei schreiben sollten.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 5: Ein bestehendes Projekt an Arcane übergeben

Jetzt übergeben Sie ein Compose-Projekt, das Sie bisher auf der Kommandozeile betrieben haben. Welches, entscheiden Sie selbst – zum Beispiel:

- die IoT-Pipeline aus Lab 09 (`/srv/iot`),
- den Telemetrie-Stack aus Lab 10 (`/srv/telemetry`),
- ein eigenes Projekt.

Haben Sie (noch) kein bestehendes Projekt, überspringen Sie diesen Schritt und kehren später zurück – Arcane kann jederzeit weitere Projekte aufnehmen.

Jedes Projekt ist anders aufgebaut. Statt einer festen Befehlsfolge arbeiten Sie deshalb mit einer **Checkliste**. Im Folgenden steht `<projekt>` für den Ordnernamen Ihres Projekts (z. B. `iot`).

#### 5.1 Bestandsaufnahme vor der Übergabe

```bash
cd /srv/<projekt>
docker compose ps                       # welche Dienste laufen?
docker compose config --volumes         # welche Volumes verwendet das Projekt?
docker volume ls                        # unter welchen Namen existieren sie tatsaechlich?
ls -la                                  # Dateien, inkl. .env und Rechte
```

Beantworten Sie anhand der Ausgaben die Fragen der Checkliste:

| Prüfpunkt | Worauf achten? | Warum? |
|---|---|---|
| **Ordnername** | Der Ordner muss im Projektverzeichnis **genau so heißen wie bisher** (z. B. `iot`). | Der Ordnername ist der Projektname, und der Projektname steht vor den Volume-Namen (`iot_influxdb-data`). Ändert er sich, legt Compose **neue, leere** Volumes an – die Anwendung startet, als wäre sie frisch installiert. |
| **`external`-Volumes** | Sind Volumes mit `external: true` deklariert (z. B. `nodered-data` in Lab 09)? | Diese werden unabhängig vom Projektnamen gefunden – hier droht kein Datenverlust. |
| **Relative Pfade** | Bind Mounts wie `./mosquitto/...` oder `build: ./portal` | Sie funktionieren weiter, **wenn** die Dateien mit dem Ordner umziehen. |
| **Absolute Pfade** | Verweise wie `/srv/<projekt>/...` in `compose.yaml` oder Konfigurationsdateien | Diese zeigen nach dem Verschieben ins Leere und müssen angepasst werden. |
| **`.env`** | Liegt eine `.env` im Projektordner? | Sie zieht mit um und muss danach weiterhin restriktive Rechte haben (A.5.17). |
| **Externe Bezüge** | Skripte, Cronjobs, Notizen, die `cd /srv/<projekt>` enthalten | Diese müssen auf den neuen Pfad umgestellt werden. |

Notieren Sie sich außerdem einen **Kontrollwert**, an dem Sie nach der Übergabe erkennen, dass die Daten noch da sind – z. B. die Messwerte einer InfluxDB-Abfrage aus Lab 09, ein Grafana-Dashboard oder eine bekannte Datei in einem Volume.

#### 5.2 Übergabe

```bash
cd /srv/<projekt>
docker compose down                     # Container + Netzwerk entfernen - OHNE -v !
cd /srv
mv /srv/<projekt> /srv/projects/<projekt>
chown -R arcane:arcane /srv/projects/<projekt>
chmod 600 /srv/projects/<projekt>/.env  # nur falls eine .env existiert
ls -la /srv/projects/<projekt>
```

> **⚠️ Wichtig:** Verwenden Sie hier **niemals** `docker compose down -v`. Die Option `-v` löscht die vom Projekt verwalteten Volumes – und damit Ihre Daten.

> **Was passiert hier?**  
> `docker compose down` entfernt nur Container und Netzwerk; die Volumes bleiben unangetastet (Lab 09, Schritt 7). Nach dem Verschieben gehört der Ordner dem Benutzer `arcane`. Die `.env` bleibt auf `600` beschränkt – lesen darf sie nur ihr Besitzer `arcane` (sowie `root`).

#### 5.3 Projekt in Arcane starten

Wechseln Sie in die Arcane-Oberfläche: Das Projekt `<projekt>` erscheint nach wenigen Sekunden in der Projektliste – zunächst als gestoppt. Starten Sie es über die Oberfläche.

Prüfen Sie auf dem Server:

```bash
cd /srv/projects/<projekt>
docker compose ps
docker volume ls
```

- Alle Dienste laufen?
- Gibt es in `docker volume ls` **keine** neuen, doppelt vorhandenen Volumes?
- Ist Ihr **Kontrollwert** aus 5.1 unverändert vorhanden?
- Sind veröffentlichte Dienste (z. B. über nginx-vhosts) weiterhin erreichbar? Die Host-Ports haben sich nicht geändert, die vhosts müssen also nicht angepasst werden.

> **Tipp zur Fehlerbehebung:** Sind Daten scheinbar verschwunden, vergleichen Sie `docker volume ls` mit Ihrer Bestandsaufnahme. Existiert neben `iot_influxdb-data` plötzlich ein zweites, leeres Volume mit anderem Präfix, stimmt der Ordnername nicht. Stoppen Sie das Projekt, benennen Sie den Ordner korrekt und starten Sie erneut – das alte Volume mit Ihren Daten ist nicht verloren.

> **🧪 Testpunkt:** Übergabe mit `/srv/iot` aus Lab 09 durchspielen: `build: ./portal`, `external`-Volume `nodered-data`, `.env` mit `600`/Besitzer `arcane`. Prüfen, ob Arcane die `.env` lesen kann und `${INFLUX_TOKEN}` korrekt eingesetzt wird.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 6: Gegenprobe – Kommandozeile und Oberfläche

In Lab 09 war die `compose.yaml` der Audit-Nachweis (A.5.37). Prüfen Sie jetzt, ob dieser Nachweis auch dann gilt, wenn jemand über die Oberfläche arbeitet.

**Richtung 1 – Änderung in Arcane, Prüfung auf der Kommandozeile:**

1. Öffnen Sie in Arcane das Projekt `testseite` und bearbeiten Sie die Compose-Datei: Ändern Sie den Host-Port von `8090` auf `8091`.
2. Speichern Sie und wenden Sie die Änderung an (Projekt neu starten bzw. neu ausrollen).
3. Prüfen Sie auf dem Server:

```bash
cat /srv/projects/testseite/compose.yaml
cd /srv/projects/testseite
docker compose ps
curl http://127.0.0.1:8091
```

**Richtung 2 – Änderung auf der Kommandozeile, Prüfung in Arcane:**

```bash
cd /srv/projects/testseite
nano compose.yaml        # Port wieder auf 8090 zuruecksetzen
docker compose up -d
```

Öffnen Sie das Projekt in Arcane erneut: Der Editor zeigt den Port `8090`, und die Containerübersicht zeigt den neu erstellten Container.

> **Was passiert hier?**  
> Es gibt nur **eine** Wahrheit: die Datei im Projektordner. Arcane ist eine zweite Oberfläche für dieselbe Datei, kein eigener, verborgener Datenbestand. Der Audit-Nachweis aus Lab 09 bleibt damit gültig – egal ob jemand mit `nano` oder im Browser arbeitet.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

### Schritt 7: Sicherheitsfunktionen nutzen

#### 7.1 Images auf Schwachstellen prüfen (A.8.8)

Arcane enthält den Schwachstellenscanner **Trivy**. Öffnen Sie in Arcane die Übersicht der **Images** und starten Sie für ein Image einen Scan – zum Beispiel für `nginx:1.28-alpine` aus Schritt 4 oder ein selbst gebautes Image wie Ihr Portal aus Lab 08.

> **Hinweis:** Beim ersten Scan lädt Trivy seine Schwachstellendatenbank herunter. Das kann einige Minuten dauern.

Betrachten Sie das Ergebnis:

- Wie viele Schwachstellen werden gefunden, und wie sind sie nach Schweregrad verteilt?
- Für welche gibt es bereits eine korrigierte Version („fix available")?
- Vergleichen Sie, wenn möglich, ein schlankes Image (`-alpine`, `-slim`) mit einem größeren. Erinnern Sie sich an Lab 08: Weniger installierte Software bedeutet weniger Angriffsfläche.

> **🧪 Testpunkt:** Ort und Bezeichnung der Scan-Funktion in der gepinnten Version prüfen; Dauer des ersten Scans (Datenbank-Download) auf dem Kursserver messen.

#### 7.2 Benutzer mit eingeschränkter Rolle anlegen (A.8.2)

Nicht jede Person im Team braucht alle Rechte. Arcane arbeitet mit Rollen (RBAC – Role-Based Access Control).

1. Legen Sie in der Benutzerverwaltung von Arcane einen zweiten Benutzer an, z. B. `kollege`.
2. Weisen Sie ihm eine Rolle zu, die Projekte bearbeiten und ausrollen darf, aber **keinen Shell-Zugriff** in Container hat.
3. Öffnen Sie ein privates Browserfenster (der Tunnel bleibt dabei bestehen), melden Sie sich als `kollege` an und prüfen Sie: Welche Funktionen sind sichtbar, welche nicht? Lässt sich ein Terminal in einem Container öffnen?

> **🧪 Testpunkt:** Rollennamen in der gepinnten Version prüfen (Rolle „Editor ohne Shell" o. ä.) und hier eintragen.

> **Was passiert hier?**  
> Eine Rolle ohne Shell-Zugriff verhindert, dass jemand per Weboberfläche beliebige Befehle in laufenden Containern ausführt. Bedenken Sie aber die Grenze: Wer Compose-Dateien bearbeiten und ausrollen darf, kann auch einen Container mit eingehängtem Host-Dateisystem anlegen (siehe Hintergrundwissen). Rollen verringern das Risiko von Versehen und Missbrauch, ersetzen aber nicht die sorgfältige Auswahl der Personen, die überhaupt Zugang bekommen.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

## Vertiefung (optional): Arcane über nginx veröffentlichen

Der SSH-Tunnel ist sicher, aber unbequem – und für Kolleginnen und Kollegen ohne SSH-Zugang nicht nutzbar. In dieser Vertiefung veröffentlichen Sie Arcane wie Grafana in Lab 09 als eigene Subdomain mit TLS und sichern den Zugang zusätzlich ab.

> **⚠️ Wichtig:** Damit steht die Anmeldeseite einer Oberfläche mit Root-Rechten im Internet. Führen Sie diese Vertiefung nur aus, wenn die Zwei-Faktor-Anmeldung aus Schritt 3.3 aktiv ist, und beschränken Sie den Zugriff zusätzlich auf bekannte IP-Adressen.

**DNS prüfen** (Wildcard aus Lab 06):

```bash
dig arcane.<IHRE-DOMAIN> +short
```

**Eigene öffentliche IP-Adresse ermitteln** – auf **Ihrem Rechner**, nicht auf dem Server (siehe Troubleshooting-Cheat-Sheet aus Lab 10, Abschnitt 2):

```bash
curl -4 ifconfig.me
```

**nginx-vhost anlegen** (Aufbau wie `portal.conf` aus Lab 09, ergänzt um die Anforderungen von Arcane):

```bash
nano /etc/nginx/conf.d/arcane.conf
```

```nginx
server {
    listen 443 ssl;
    server_name arcane.<IHRE-DOMAIN>;

    acme_certificate letsencrypt;
    ssl_certificate $acme_certificate;
    ssl_certificate_key $acme_certificate_key;
    ssl_certificate_cache max=2;

    # Zugriff nur von freigegebenen Adressen
    allow <IHRE-OEFFENTLICHE-IP>;
    deny all;

    # Platz fuer Sitzungs-Cookies
    large_client_header_buffers 4 16k;

    location / {
        proxy_pass http://127.0.0.1:3552;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

| Zeile | Bedeutung |
|---|---|
| `allow` / `deny all` | Nur die angegebene Adresse darf zugreifen, alle anderen erhalten `403 Forbidden` – noch bevor sie die Anmeldeseite sehen |
| `large_client_header_buffers` | Erhöht den Platz für Anfrage-Header; ohne ausreichenden Platz kann die Anmeldung an zu großen Sitzungs-Cookies scheitern |
| `X-Real-IP`, `X-Forwarded-For` | Geben die echte IP-Adresse des Browsers an Arcane weiter – Arcane braucht sie, um fehlgeschlagene Anmeldeversuche pro Client zu begrenzen |
| `X-Forwarded-Proto` | Teilt Arcane mit, dass der Browser HTTPS verwendet |
| `Upgrade` / `Connection` | WebSocket-Weiterleitung – Arcane aktualisiert die Oberfläche darüber live (wie Node-RED und Grafana in Lab 06/09) |

```bash
nginx -t
systemctl reload nginx
```

**Arcane die neue Adresse und den Proxy mitteilen:**

Arcane muss wissen, unter welcher Adresse es jetzt erreichbar ist, und welchem Proxy es die weitergereichte Client-IP glauben darf. Ermitteln Sie zunächst, von welcher Adresse aus Arcane die Anfragen von nginx sieht. Da nginx auf dem Host über den Docker-Port zugreift, ist das in der Regel das Gateway des Docker-Netzwerks von Arcane:

```bash
docker network inspect arcane_default --format '{{(index .IPAM.Config 0).Gateway}}'
```

> **🧪 Testpunkt:** Verifizieren, welche Quell-IP Arcane bei Zugriff über nginx tatsächlich sieht (Arcane-Log bei Anmeldung prüfen), und ob das Gateway der richtige Wert für `ARCANE_TRUSTED_PROXIES` ist.

Passen Sie in `/srv/arcane/compose.yaml` den Abschnitt `environment:` an:

```yaml
      ARCANE_APP_URL: https://arcane.<IHRE-DOMAIN>
      ARCANE_TRUSTED_PROXIES: <GATEWAY-IP>/32
```

```bash
cd /srv/arcane
docker compose up -d
```

Rufen Sie `https://arcane.<IHRE-DOMAIN>` auf: Gültiges Zertifikat, Anmeldung mit Passwort **und** Zwei-Faktor-Code.

> **Was passiert hier?**  
> `ARCANE_APP_URL` nimmt **eine** Adresse auf – genau wie `GF_SERVER_ROOT_URL` bei Grafana in Lab 09. Für den Tunnelzugriff stand dort `http://localhost:3552`, jetzt die öffentliche Adresse. Möchten Sie zum reinen Tunnelbetrieb zurückkehren, stellen Sie den Wert wieder um, entfernen den vhost und laden nginx neu.

> **Gegenprobe:** Rufen Sie die Adresse von einem anderen Netz aus auf (z. B. über das Mobilfunknetz Ihres Smartphones). nginx muss mit `403 Forbidden` antworten.

[↑ Zum Inhaltsverzeichnis](#inhalt)

---

## Reflexion und weiterführende Fragen

**Zu Schnittstelle ① – Browser → Arcane:**

- Vergleichen Sie den Zugang über den SSH-Tunnel mit der Veröffentlichung über nginx. Welche Variante passt zu einem einzelnen Administrator, welche zu einem Team? Welche würde ein Auditor bei Control A.8.2 bevorzugen – und mit welcher Begründung?
- Welche Schutzschichten liegen in der nginx-Variante hintereinander (IP-Beschränkung, TLS, Passwort, Zwei-Faktor-Code)? Welche davon fällt im Tunnelbetrieb weg, und warum ist das dort vertretbar?

**Zu Schnittstelle ② – Arcane → Docker:**

- Wie kann die Schnittstelle zwischen Arcane und Docker gestaltet werden? Neben dem direkten Zugriff auf den Docker-Socket gibt es die Möglichkeit, einen **Socket-Proxy** dazwischenzuschalten – einen kleinen Container, der nur freigegebene Docker-Befehle weiterreicht.
- Warum schützt ein solcher Socket-Proxy ein Monitoring-Werkzeug, das nur lesen muss, sehr wirksam, eine Verwaltungsoberfläche wie Arcane aber kaum? Welche Maßnahmen schützen Arcane stattdessen?
- Vergleichen Sie mit dem InfluxDB-Token aus Lab 09: Wo stößt das Prinzip der minimalen Rechte (Least Privilege) an seine Grenzen?

**Zu Versionen und Anleitungen:**

- Woran erkennen Sie, ob eine Anleitung aus dem Netz zu der Softwareversion passt, die Sie einsetzen? Welche Rolle spielt dabei ein festes Image-Tag?
- Arcane erscheint im Abstand weniger Tage in neuen Versionen. Wie würden Sie Updates organisieren, damit Sie Sicherheitskorrekturen zeitnah erhalten, ohne von Änderungen überrascht zu werden?

**Zu Lebenszyklus und Lizenzen:**

- Was lehrt das Beispiel Portainer über die Auswahl von Werkzeugen? Welche Kriterien neben dem Funktionsumfang sollten in eine Entscheidung einfließen?
- Neben Arcane gibt es weitere Alternativen, z. B. **Dockge** (sehr schlank), **Dockhand** (unter der *Business Source License*, die von der Open Source Initiative nicht als Open-Source-Lizenz anerkannt ist) und **Komodo** (für viele Server). Recherchieren Sie Lizenz und Entwicklungsaktivität und begründen Sie, welches Werkzeug Sie für Ihr Betriebsteam wählen würden.

**Zur Dokumentation:**

- Schritt 6 hat gezeigt, dass Arcane mit derselben `compose.yaml` arbeitet wie die Kommandozeile. Was fehlt trotzdem noch, damit ein Auditor nachvollziehen kann, **wer** **wann** **was** geändert hat?
- **Ausblick:** Arcane kann Compose-Dateien auch aus einem Git-Repository beziehen und Änderungen automatisch ausrollen (GitOps). Was würde ein Auditor im Hinblick auf Control A.8.32 (Change Management) dadurch gewinnen? Dieses Thema wird in einem eigenen Kurs zu CI/CD-Pipelines vertieft.

---

## Rückblick und Zusammenfassung

### Was Sie erreicht haben

- Den aktuellen Versionsstand von Arcane ermittelt und ein festes Image-Tag verwendet
- Arcane mit eigenem Systembenutzer, eigenem Projektverzeichnis und Schlüssel in einer rechteeingeschränkten `.env` installiert
- Den Arcane-Port ausschließlich lokal gebunden und die Erreichbarkeit von außen gezielt geprüft
- Über einen SSH-Tunnel auf die Oberfläche zugegriffen und die Anmeldung mit Zwei-Faktor-Authentifizierung abgesichert
- Ein neues Projekt in Arcane angelegt und ein bestehendes Compose-Projekt ohne Datenverlust übergeben
- Nachgewiesen, dass Kommandozeile und Oberfläche mit derselben `compose.yaml` arbeiten
- Images mit Trivy auf Schwachstellen geprüft und einen Benutzer mit eingeschränkter Rolle angelegt
- Die beiden Schnittstellen „Browser → Arcane" und „Arcane → Docker" bewertet und den Controls A.8.2, A.8.5 und A.8.8 zugeordnet

### Zentrale Befehle dieser Übung

| Befehl | Bedeutung |
|---|---|
| `useradd --system --no-create-home --shell /usr/sbin/nologin <name>` | Systembenutzer ohne Login anlegen |
| `id -u <name>` / `id -g <name>` | UID bzw. GID eines Benutzers anzeigen |
| `openssl rand -hex 32` | Zufälligen Schlüssel erzeugen |
| `ss -tlnp \| grep <port>` | Prüfen, an welcher Adresse ein Port lauscht |
| `nc -vz <host> <port>` | Erreichbarkeit eines Ports von außen testen |
| `ssh -L <lokal>:127.0.0.1:<remote> <benutzer>@<server>` | SSH-Tunnel zu einem nur lokal gebundenen Dienst |
| `docker compose cp <service>:<pfad> .` | Datei aus einem Container kopieren (auch ohne Shell im Image) |
| `docker compose config --volumes` | Volumes eines Compose-Projekts auflisten |
| `docker compose down` (ohne `-v`) | Projekt stoppen, Daten in Volumes behalten |
| `docker network inspect <netz>` | Details eines Docker-Netzwerks, z. B. das Gateway |

---

## Aufräumarbeiten

Arcane ist als dauerhaftes Werkzeug gedacht – es empfiehlt sich, es **weiterlaufen zu lassen** und künftige Projekte darüber zu verwalten.

Das Testprojekt aus Schritt 4 können Sie entfernen:

```bash
cd /srv/projects/testseite
docker compose down
cd /srv/projects
rm -rf /srv/projects/testseite
```

Falls Sie Arcane vollständig entfernen möchten:

```bash
cd /srv/arcane
docker compose down -v          # Arcane-Container und Volume arcane-data (Benutzer, Einstellungen) entfernen
cd /srv
rm -rf /srv/arcane

# nur falls die Vertiefung durchgefuehrt wurde
rm /etc/nginx/conf.d/arcane.conf
nginx -t
systemctl reload nginx
```

> **Hinweis:** Ihre Projekte in `/srv/projects` sind davon **nicht** betroffen. Sie laufen weiter und lassen sich wie gewohnt auf der Kommandozeile verwalten (`cd /srv/projects/<projekt> && docker compose ...`). Möchten Sie auch den Benutzer `arcane` entfernen, geben Sie die Projektordner vorher an `root` zurück (`chown -R root:root /srv/projects`) und löschen ihn anschließend mit `userdel arcane`.

[↑ Zum Inhaltsverzeichnis](#inhalt)

## Autoren und Urheberrecht

<a href="https://0rwx.com"><img src="images/0rwx_AI-W.svg" width="48px" alt="0rwx AI:W – KI-Kollaboration"></a>

- Konzeption, fachliche Anforderungen und Verantwortung: Michael Lotter, Florian Reichl
- Ausarbeitung mit KI-Unterstützung: Claude Opus 5.5 (Anthropic) – Textentwürfe, Recherche, Gestaltungsvorschläge; Kennzeichnung nach [0rwx](https://0rwx.com): **AI:W** („AI collaboration“)
- Status: Entwurf – noch nicht praktisch erprobt
- Datum: 12/2026
- Version: v0.9 (Entwurf)

![line](images/banner.png)
<p align="center">
<a href="Lab_09.md"><img src="images/previous.png" width="150px"></a>
<a href="Lab_10.md"><img src="images/next.png" width="150px"></a>
</p>
