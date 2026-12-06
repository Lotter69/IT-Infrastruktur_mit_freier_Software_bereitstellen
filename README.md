# IT-Infrastruktur mit freier Software bereitstellen

![line](images/banner.png)

Laborübungen zum Aufbau und sicheren Betrieb von IT-Diensten auf Linux-Servern mit freier Software – von der lokalen Bereitstellung eines Webdienstes über Reverse Proxy, Docker und Docker Compose bis zur eigenen Monitoring-Pipeline, durchgehend mit Bezug zu ISO/IEC 27001.

## Übersicht der Labs

| Lab | Thema | Status |
|---|---|---|
| [Lab 01](Lab_01.md) | Lokale Bereitstellung eines webbasierten Dienstes | erprobt |
| [Lab 01 Ausbau](Lab_01_Ausbau.md) | Ausbaustufe | erprobt |
| [Lab 02](Lab_02.md) | systemd Unit-Dateien erstellen und verstehen | erprobt |
| [Lab 03](Lab_03.md) | Linux-Server in der Cloud bereitstellen und sicher erreichbar machen | erprobt |
| [Lab 04](Lab_04.md) | Dienste sicher veröffentlichen mit Caddy als Reverse Proxy | erprobt |
| [Lab 05](Lab_05.md) | Webdienste als Docker-Container bereitstellen | erprobt |
| [Lab 06](Lab_06.md) | Reverse Proxy mit nginx und nativem ACME-Modul für die ISO-27001-Zertifizierung | erprobt |
| [Lab 07](Lab_07.md) | Vom transparenten Proxy zur transparenten Netzwerktrennung (ISO/IEC 27001) | erprobt |
| [Lab 08](Lab_08.md) | Eigene Docker-Images mit Dockerfile bauen | erprobt |
| [Lab 08 Ausbau](Lab_08_Ausbau.md) | Weitere eigene Images auf Basis von debian:trixie-slim ([Beispiellösung](Lab_08_Ausbau_Beispiellösung.md)) | erprobt |
| [Lab 09](Lab_09.md) | Multi-Container-Anwendungen mit Docker Compose verwalten | erprobt |
| [Lab 09 Ausbau](Lab_09_Ausbau.md) | Container grafisch verwalten mit Arcane | **Entwurf** |
| [Lab 10](Lab_10.md) | Eigene Monitoring-Pipeline für Netzwerktelemetrie ([Troubleshooting-Cheat-Sheet](Lab_10_Troubleshooting_Cheatsheet.md)) | erprobt |

## Entstehung und Kennzeichnung

<a href="https://0rwx.com"><img src="images/0rwx_AI-W.svg" width="48px" alt="0rwx AI:W – KI-Kollaboration"></a>

Konzeption, fachliche Anforderungen und Verantwortung für alle Inhalte liegen bei **Michael Lotter** und **Florian Reichl**.

Die Ausarbeitung erfolgte **mit KI-Unterstützung** durch Claude Opus 5.5 (Anthropic): Textentwürfe der Übungen, Recherchen im Netz und Vorschläge zu Aufbau und Gestaltung. Die Autoren haben die Inhalte vorgegeben, die Entscheidungen getroffen und die Ergebnisse geprüft.

Nach dem [0rwx-Framework](https://0rwx.com), das den KI-Anteil an einer Arbeit in Anlehnung an die Unix-Dateirechte in vier Stufen beschreibt (0 – R – W – X), tragen alle Labs die Stufe **AI:W („AI collaboration“)**: Die KI hat mitgelesen und mitgeschrieben, die Autoren haben jedes Ergebnis nachvollzogen, geprüft und korrigiert. Die Stufe sagt nichts über den Teststatus aus – dieser wird gesondert ausgewiesen.

Jedes Lab weist im Abschnitt „Autoren und Urheberrecht" seinen Status aus:

- **inhaltlich geprüft und praktisch erprobt** – die Übung wurde vollständig durchgespielt.
- **Entwurf – noch nicht praktisch erprobt** – die Übung ist ausgearbeitet, aber noch nicht durchgespielt. Solche Labs tragen zusätzlich einen Hinweis direkt unter dem Titel und eine Versionsnummer unter 1.0.

Rückmeldungen zu Fehlern sind willkommen.

## Lizenz

Siehe [LICENSE](LICENSE).

Das 0rwx-Logo (`images/0rwx_AI-W.svg`) stammt von [0rwx.com](https://0rwx.com), Namtao Productions, und ist gemeinfrei (CC0).

![line](images/banner.png)
<p align="center">
<a href="Lab_01.md"><img src="images/next.png" width="150px"></a>
</p>
