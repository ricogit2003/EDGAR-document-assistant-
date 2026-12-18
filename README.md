# EDGAR — Deine lokale Poststelle

**EDGAR** ist ein privates, sich entwickelndes Projekt für die intelligente Bearbeitung von Papierpost und E-Mails. Ziel ist nicht bloß ein digitales Archiv: EDGAR soll Dokumente **erkennen, einordnen, miteinander verknüpfen** und bei Fristen, Vorgängen und nächsten Schritten unterstützen.

Das Projekt ist ursprünglich aus der Arbeit mit Paperless-ngx entstanden, das bis heute eine zentrale technische Grundlage von EDGAR bildet. Paperless-ngx übernimmt dabei wesentliche Aufgaben der Dokumentenverwaltung, insbesondere die Archivierung, Texterkennung (OCR) und Bereitstellung der Dokumente.

Mit der Zeit entstand der Wunsch, auf dieser bewährten Grundlage aufzubauen und einen Schritt weiterzugehen: Dokumente nicht nur zu archivieren und wiederzufinden, sondern auch ihre Inhalte zu verstehen, Zusammenhänge zwischen verschiedenen Schreiben zu erkennen und daraus mögliche nächste Schritte abzuleiten.

EDGAR ergänzt Paperless-ngx deshalb um eine eigene Benutzeroberfläche, KI-gestützte Auswertung und Funktionen zur Organisation persönlicher Angelegenheiten.

> **Status: frühe Entwicklung / persönlicher Prototyp.**  Die Screenshots zeigen einen laufenden Zwischenstand, keinen fertigen, allgemein installierbaren Dienst. Einige Funktionen sind vorbereitet, andere werden noch entwickelt und getestet.

## Die Idee

Ein Brief wird gescannt, automatisch als Dokument übernommen, per OCR lesbar gemacht und ausgewertet. EDGAR soll ihn einem Thema oder laufenden Vorgang zuordnen und unterscheiden, ob eine Information lediglich archiviert werden kann oder etwas zu tun ist.

Dabei bleibt Paperless-ngx das zugrunde liegende Dokumentenarchiv, während EDGAR die Informationen miteinander verknüpft und für die weitere Bearbeitung nutzbar macht.

Der Mensch behält die Kontrolle über unklare Zuordnungen, Entscheidungen und Fristen.


## Mitmachen & Kontakt

**EDGAR ist ein wachsendes Projekt – und Mitstreiter sind herzlich willkommen!**

Die Idee hinter EDGAR ist eine intelligente, möglichst lokal betriebene Dokumentenverwaltung, die nicht nur archiviert, sondern mitdenkt und den Alltag erleichtert.

Das Projekt befindet sich noch in der Entwicklung. Wer Interesse hat, eigene Ideen einbringen, Funktionen mitgestalten, bei der Entwicklung unterstützen oder einfach Feedback geben möchte, ist herzlich eingeladen.

Dabei sind sowohl Entwickler als auch Menschen willkommen, die sich für intelligente Dokumentenverwaltung, lokale KI und benutzerfreundliche Software interessieren.

**Austausch und Kontakt sind über GitHub Issues und Discussions möglich.**

EDGAR soll nicht nur technisch leistungsfähig sein, sondern vor allem eines: im Alltag wirklich nützlich.

**Geplanter Ablauf:**

```text
Scanner / PDF / E-Mail
          │
          ▼
  Dokumenteneingang
          │
          ▼
 Paperless-ngx + OCR
          │
          ▼
 lokale KI / Prüfregeln
          │
          ├── Ablage, Metadaten, Suche
          ├── Vorgänge, Dokumentbeziehungen
          ├── Rückfragen und Bestätigungen
          └── Aufgaben, Fristen, Kalender
```

## Einblicke in die Oberfläche

### Posteingang und Klärfälle

Dokumente können im Posteingang überprüft und nach dem Grund für offene Rückfragen gefiltert werden. Der gezeigte Entwicklungsstand verfügt unter anderem über Gruppen für Datum, Fristen, Absender und Zuordnung.

![EDGAR Posteingang mit Filter](docs/images/posteingang.webp)

### Dokumente prüfen und bearbeiten

EDGAR erklärt, warum ein Dokument überprüft werden muss. Fehlende Angaben lassen sich ergänzen, Dokumente mit Vorgängen verknüpfen und Aufgaben direkt anlegen. Der integrierte Chat unterstützt bei der Bearbeitung.

![Dokumentenprüfung und Chat](docs/images/edgar-posteingang-detail.webp)

### Infozentrum und Handlungsbedarf

EDGAR unterscheidet Informationen von Dokumenten mit Handlungsbedarf. Zusammenfassungen lassen sich aufklappen, Informationen als gelesen markieren und bei Bedarf Aufgaben erstellen.

![Infozentrum und Aktionen](docs/images/edgar-infozentrum-detail.webp)

### Kalender

Ein integrierter Kalender zeigt Termine und bestätigte Fristen an. Eine CalDAV-Anbindung ist im Projekt vorgesehen beziehungsweise in Erprobung; Aufgaben bleiben in EDGAR selbst abhakbar.

![EDGAR Kalender](docs/images/kalender.webp)

### Scanner-Anbindung

Der Canon-Netzwerkscanner wird über eSCL/AirScan erkannt. Der bestehende SMB-Import bleibt zusätzlich vorgesehen. Die Oberfläche zeigt Scanquellen und einen Stapelmodus für mehrseitige Vorgänge.

![EDGAR Scannerverwaltung](docs/images/scanner.webp)

### Dokumentverarbeitung und KI

Dokumenttitel, OCR-Einstellungen und Modellrollen lassen sich zentral verwalten. Lokale Modelle sind über Ollama angebunden; die bloße Erreichbarkeit eines Modells ist noch kein Nachweis für zuverlässige inhaltliche Auswertung.

![EDGAR Dokumenteneinstellungen](docs/images/dokumente-einstellungen.webp)

![EDGAR KI-Verwaltung](docs/images/ki-verwaltung.webp)

### Mehrere KI-Wege mit getrennten Rollen

EDGAR verfolgt einen modularen KI-Ansatz, bei dem nicht jedes Modell dieselben Aufgaben oder Berechtigungen erhält:

- **Lokales Hauptmodell (Ollama):** übernimmt die primäre Dokumentauswertung. Die Anbindung und Modellauswahl sind vorhanden; die inhaltliche Zuverlässigkeit wird weiter geprüft.
- **Lokales Zweitmodell:** ist für eine separate Gegenprüfung vorgesehen und in der Modellverwaltung eingerichtet. Zwei übereinstimmende KI-Antworten gelten dabei nicht automatisch als Beweis für Richtigkeit.
- **Claude API:** ist als zusätzlicher Verarbeitungsweg vorbereitet, jedoch noch nicht vollständig ausgearbeitet.
- **Claude MCP / Paperless:** ein lesender Zugang zu Dokumenten im Archiv ist eingerichtet. Claude darf darüber suchen und Dokumente lesen, aber **keine Archivdaten verändern, löschen oder E-Mails versenden**. Bei Nutzung von Claude können gelesene Inhalte an Anthropic übertragen werden.
- **Claude Desktop auf macOS über Tailscale:** eine Verbindung zum Fedora-Rechner ist vorgesehen und im persönlichen Setup nutzbar. Die Oberfläche bietet einen Einrichtungsdownload; die Verbindung benötigt keine öffentlich erreichbare MCP-Schnittstelle.

**Später denkbar:** Claude erkennt zusammengehörige Vorgänge und übergibt **strukturierte Vorschläge** an EDGAR. EDGAR prüft sie und übernimmt Änderungen erst nach ausdrücklicher Bestätigung. Dieser Übergabeweg ist **noch nicht umgesetzt**; der derzeitige MCP-Zugang bleibt rein lesend.

### Sicherung und Wiederherstellung

Die Konfigurationsoberfläche für Backups ist vorbereitet. Die zuverlässige NAS-Sicherung, Wiederherstellung und Verifikation sind **noch nicht abgeschlossen**.

![EDGAR Sicherungseinstellungen](docs/images/sicherung.webp)

## Funktionsstand

| Bereich | Aktueller Stand |
| --- | --- |
| Dokumentenarchiv / OCR | Paperless-ngx angebunden; Archivierung und Texterkennung nutzbar |
| Posteingang / Rückfragen | Oberfläche und Filter für Klärfälle vorhanden; Qualität der Zuordnung wird weiter verbessert |
| Scanner | Netzwerkscanner-Erkennung und SMB-Eingang vorhanden; Stapelabläufe werden erweitert |
| Lokale KI | Hauptmodell und separates Gegenprüfungsmodell eingerichtet; Qualitätssicherung in Arbeit |
| Claude / MCP | Lesender Paperless-MCP-Zugang eingerichtet; Mac-Zugriff über Tailscale im persönlichen Setup nutzbar |
| Claude API | Konfiguration vorbereitet; weitergehende Integration noch offen |
| Dokumenttitel / Metadaten | Korrektur- und Benennungsfunktionen vorhanden; verlässliche Automatik wird verbessert |
| Vorgänge und Aufgaben | Erste Ansichten und Verknüpfungen vorhanden; übergreifende Logik in Entwicklung |
| Kalender | Oberfläche vorhanden; CalDAV-Abgleich wird weiter erprobt |
| E-Mail | Eingang und lokales Archiv vorhanden; zusätzliche IMAP-Importwege in Entwicklung |
| Backup | Einstellungen vorbereitet; echter Sicherungs- und Restore-Test ausstehend |

## Leitprinzipien

- **Berechtigungen bewusst begrenzen:** KI-Zugänge erhalten nur die tatsächlich benötigten Rechte. Claude MCP ist derzeit beispielsweise ausdrücklich **read-only**; Analysevorschläge sollen nicht automatisch zu Archivänderungen werden.

- **Lokal zuerst:** Dokumente liegen auf einer dedizierten SSD des Fedora-Rechners. Ein NAS soll ausschließlich Sicherungsziel sein.
- **Nachvollziehbar:** Daten, Fristen und Klassifizierungen sollen aus den Originaldokumenten belegbar sein; Unsicherheit führt zu Rückfragen statt erfundenen Angaben.
- **Menschen entscheiden:** Unklare Dokumentzuordnungen und wichtige Folgeaktionen brauchen überprüfbare Bestätigung.
- **Zusammenhänge statt Einzeldateien:** Rechnungen, Mahnungen, Antworten und Bescheide sollen als Vorgänge erkennbar werden.
- **Alltagstauglich:** Klare Navigation, schnelle Filter, mobile Bedienung und möglichst wenig technische Handarbeit.

## Geplante Weiterentwicklung

- Verknüpfung zusammengehöriger Schreiben zu langfristigen Vorgängen.
- Optionaler, kontrollierter Vorschlagskanal von Claude zu EDGAR – ohne direkte Schreibrechte für Claude.
- Erkennung von Handlungsbedarf und Fristen, mit Textbelegen und manueller Bestätigung.
- Flexible Dokumentfilter nach Kategorie, Unterkategorie, Jahr, Quartal und Absender – einschließlich expliziter Filteroption **„Ohne“** für fehlende Metadaten.
- Sichere Aufgabenwarteschlange mit Fortsetzung nach Neustart oder Stromausfall.
- Ressourcenintensive Arbeit beim Spielen pausieren und anschließend fortsetzen.
- Herunterfahrwarnungen bei aktiven Verarbeitungs- oder Sicherungsaufträgen.
- Manuelle oder zeitgesteuerte NAS-Backups inklusive Integritätsprüfung und getesteter Wiederherstellung; vollständige Offline-Laufwerksabbilder als gesonderter Notfallweg.

## Technischer Rahmen

Der aktuelle Prototyp nutzt **Fedora**, **Paperless-ngx**, **Ollama / lokale Sprachmodelle** sowie eine eigene Weboberfläche. Ergänzend werden **Claude MCP** (lesend), eine vorbereitete **Claude-API-Anbindung** und **Tailscale** für einen privaten Remote-Zugriff eingesetzt beziehungsweise erprobt. Scannerzugriff erfolgt je nach Anwendungsfall über **SMB** oder **eSCL/AirScan**; Kalenderintegration erfolgt über **CalDAV**. Weitere Komponenten sind in Erprobung.

Dies ist eine Projektvorstellung, **noch keine Installationsanleitung**. Installationsvoraussetzungen, Quellcode-Struktur, Tests, Sicherheitskonzept und Lizenzinformationen sollen ergänzt werden, sobald ein veröffentlichbarer Stand vorliegt.

## Mitmachen & Kontakt
**EDGAR ist ein wachsendes Projekt – und Mitstreiter sind herzlich willkommen!**

Die Idee hinter EDGAR ist eine intelligente, möglichst lokal betriebene Dokumentenverwaltung, die nicht nur archiviert, sondern mitdenkt und den Alltag erleichtert.

Das Projekt befindet sich noch in der Entwicklung. Wer Interesse hat, eigene Ideen einbringen, Funktionen mitgestalten, bei der Entwicklung unterstützen oder einfach Feedback geben möchte, ist herzlich eingeladen.

Dabei sind sowohl Entwickler als auch Menschen willkommen, die sich für intelligente Dokumentenverwaltung, lokale KI und benutzerfreundliche Software interessieren.

**Austausch und Kontakt sind über GitHub Issues und Discussions möglich.**

EDGAR soll nicht nur technisch leistungsfähig sein, sondern vor allem eines: im Alltag wirklich nützlich.

---

*Screenshots: Entwicklungsstand Dezember 2026. Browserleisten entfernt; interne Adressen und private Informationen wurden ausgespart bzw. verdeckt. Beispielansichten und reale Funktionen sind nicht gleichbedeutend mit Produktionsreife.*
