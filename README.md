<div align="center">

# 🎫 Premium Ticket Bot

### Dein professionelles All-in-One Discord-Ticketsystem

![Version](https://img.shields.io/badge/Version-4.1.10-blue?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-22+-green?style=for-the-badge)
![Discord.js](https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge)
![Downloads](https://img.shields.io/github/downloads/dennisdiez/Ticket-Discord-Bot/total?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-DE%20%7C%20EN-orange?style=for-the-badge)
![Developer](https://img.shields.io/badge/Developer-Dennis%20Diez-red?style=for-the-badge)
[![Uptime](https://hafenbothosting.de/badge.php?b=108-62776e38318a&t=uptime&d=30)](https://hafenbothosting.de) [![Status](https://hafenbothosting.de/badge.php?b=108-62776e38318a&t=status)](https://hafenbothosting.de)

**Modern • Benutzerfreundlich • Individuell • Ohne Web-Dashboard**

[📥 Download](https://github.com/dennisdiez/Ticket-Discord-Bot/releases) • [🐛 Fehler melden](https://github.com/dennisdiez/Ticket-Discord-Bot/issues)

</div>

---

## 📖 Über das Projekt

Der Premium Ticket Bot ist ein umfangreiches Discord-Ticketsystem, das speziell für Communitys, Gaming-Server, Roleplay-Projekte, Entwickler und Support-Teams entwickelt wurde.

Dank des interaktiven Ticket Setup Centers lässt sich der Bot direkt über Discord konfigurieren. Ein zusätzliches Web-Dashboard oder eine externe Datenbank wird nicht benötigt.

Dieses Projekt wird privat von Dennis Diez entwickelt und ist unabhängig von Hosting-Anbietern.

---

## ✨ Funktionen

### 🎫 Ticketsystem

- Modernes Ticket-Panel mit Components V2
- Individuell einstellbare Panel-Texte und Farben
- Dropdown-Menü zur Kategorieauswahl
- Bis zu 25 individuelle Ticket-Kategorien
- Kategoriespezifische Support-Rollen
- Automatische Benachrichtigung des Support-Teams
- Individuelle Ticket-Formulare
- Private Ticket-Kanäle
- Ticket-Umbenennung
- Ticket-Weiterleitung
- Ticket-Prioritäten
- Ticket-Eskalation
- Zusätzliche Teilnehmer hinzufügen und entfernen

### 👥 Claim-System

- Manuelle Ticket-Übernahme per Button
- Automatische Übernahme beim Schreiben
- Ticket-Freigabe durch Unclaim
- Individuelle Schreibberechtigungen
- Einstellbares Claim-Limit
- Weiterleitung an andere Supporter
- Eigene Tickets durch Administratoren zu Testzwecken übernehmen
- Separate Verwaltungsrollen

Nach der Übernahme erhalten grundsätzlich der Ticket-Ersteller, der zuständige Supporter und berechtigte Verwaltungsrollen Schreibzugriff. Zusätzlich freigegebene Teilnehmer können ebenfalls schreiben.

Discord-Administratoren können Kanalberechtigungen umgehen.

### 🔒 Schließungssystem

- Schließungsanfragen
- Bestätigung durch den Ticket-Ersteller
- Ablehnung einer Schließungsanfrage
- Sofortige Schließung durch die Verwaltung
- Automatische Schließung bei Inaktivität
- Warnung vor automatischer Schließung
- Geschlossene Tickets erneut öffnen, solange der Kanal besteht
- Automatische Kanal-Löschung nach erfolgreicher Transkript-Zustellung

### 📄 HTML-Transkripte

- HTML-Transkript beim Ticket-Abschluss
- Versand per Direktnachricht an den Ticket-Ersteller
- Speicherung im privaten Log-Kanal
- Nachrichtenverlauf und Anhang-Links
- Schutz vor öffentlicher Veröffentlichung vertraulicher Ticket-Inhalte

Bei fehlgeschlagener Zustellung kann der geschlossene Ticket-Kanal aus Sicherheitsgründen bestehen bleiben.

### ⭐ Feedback-System

- Bewertung mit 1–5 Sternen
- Optionale Bewertungskommentare
- Anonyme Bewertungen
- Öffentliche Feedback-Kanäle
- Supporter-Bewertungen
- Bewertungsdurchschnitt
- Schutz vor mehrfachen Bewertungen pro Ticket-Abschluss
- Modernes Components V2 Design

### 🎛️ Interactive Setup Center

Die wichtigsten Einstellungen können direkt über Discord vorgenommen werden.

- Support-Team-Rollen
- Verwaltungsrollen
- Ticket-Kategorien
- Log-Kanal
- Feedback-Kanal
- Panel-Text und Panel-Farbe
- Ticket-Limits
- Claim-Limits
- Auto-Close
- Spracheinstellungen
- Ticket-Formulare
- Blacklist
- Wartungsmodus

**Setup-Befehl:** `/ticketcenter`

### 🛡️ Sicherheit & Verwaltung

- Ticket-Blacklist
- Individuelle Ticket-Limits
- Ticket-Cooldown
- Wartungsmodus
- Einstellbare Supportzeiten
- Private Support-Notizen
- Ticket-Historie
- Ticket-Statistiken
- Freiwilliger Support-Dienststatus
- Lokale Datenspeicherung
- Tägliche lokale Backups
- Manueller Backup-Export
- Wiederherstellung gespeicherter Tickets nach Neustarts

---

## 📥 Download

Die aktuellen Versionen findest du unter:

👉 [GitHub Releases](https://github.com/dennisdiez/Ticket-Discord-Bot/releases)

Lade die bereitgestellte ZIP-Datei herunter und entpacke sie auf deinem Computer oder Server.

---

## 📋 Voraussetzungen

| Software | Voraussetzung |
|---|---|
| Node.js | 22.12 oder neuer empfohlen |
| Discord.js | Version 14 |
| npm | Erforderlich |
| Discord Bot | Erforderlich |
| Datenbank | Nicht erforderlich |
| Web-Dashboard | Nicht erforderlich |
| Betriebssystem | Windows oder Linux |

Eine Bot-Instanz ist für einen Discord-Server vorgesehen.

---

## ⚙️ Installation

### 1. Discord Bot erstellen

Besuche das Discord Developer Portal:

https://discord.com/developers/applications

- Erstelle eine neue Application.
- Richte den Bot ein.
- Kopiere deinen Bot-Token.
- Aktiviere den Message Content Intent.
- Lade den Bot auf deinen Discord-Server ein.

Verwende beim Einladungslink die Scopes `bot` und `applications.commands`.

### 2. Abhängigkeiten installieren

```bash
npm install
```

### 3. Umgebungsvariablen konfigurieren

Kopiere die Datei `.env.example` und benenne die Kopie in `.env` um.

```env
TOKEN=DEIN_DISCORD_BOT_TOKEN

GUILD_ID=DEINE_SERVER_ID

CATEGORY_ID=DEINE_TICKET_KATEGORIE_ID

TESTER_ROLE_IDS=DEINE_SUPPORT_ROLLEN_IDS
SPECIAL_ROLE_IDS=DEINE_VERWALTUNGSROLLEN_IDS

LOG_CHANNEL_ID=DEIN_LOG_KANAL
FEEDBACK_CHANNEL_ID=DEIN_FEEDBACK_KANAL

LANGUAGE=de

TICKET_LIMIT=1
AUTO_CLOSE_HOURS=72

# Optionaler dauerhafter Speicherpfad
# DATA_DIR=/path/to/persistent/storage
```

### Erklärung der Variablen

| Variable | Beschreibung |
|---|---|
| TOKEN | Discord-Bot-Token |
| GUILD_ID | Discord-Server-ID |
| CATEGORY_ID | Kategorie für Ticket-Kanäle |
| TESTER_ROLE_IDS | Support-Team-Rollen |
| SPECIAL_ROLE_IDS | Verwaltungsrollen |
| LOG_CHANNEL_ID | Privater Transkript-Kanal |
| FEEDBACK_CHANNEL_ID | Feedback-Kanal |
| LANGUAGE | de oder en |
| TICKET_LIMIT | Maximale offene Tickets pro Benutzer |
| AUTO_CLOSE_HOURS | Automatische Schließung nach Inaktivität |
| DATA_DIR | Optionales dauerhaftes Speicherverzeichnis |

Mehrere Rollen-IDs werden durch Kommas getrennt.

Alternativ wird `DISCORD_TOKEN` als Token-Variable unterstützt.

**Wichtig:** Veröffentliche niemals deinen Bot-Token oder deine ausgefüllte `.env` auf GitHub!

### 4. Bot starten

```bash
npm start
```

Alternativ:

```bash
node index.js
```

### 5. Ticketsystem einrichten

Führe auf deinem Discord-Server folgenden Befehl aus:

```text
/ticketcenter
```

Konfiguriere anschließend deine Rollen, Kanäle und Ticket-Einstellungen.

Veröffentliche danach das Ticket-Panel mit:

```text
/ticketpanel
```

---

## 🤖 Slash-Befehle

### 🎛️ Einrichtung & Konfiguration

| Befehl | Beschreibung |
|---|---|
| /ticketcenter | Interaktives Setup Center öffnen |
| /ticketsetup | Ticketsystem konfigurieren |
| /ticketpanel | Ticket-Panel veröffentlichen |
| /ticketpanelstyle | Panel-Text und Farbe ändern |
| /ticketcategories | Ticket-Kategorien einstellen |
| /ticketcategoryrole | Kategorie-Rollen einstellen |
| /ticketform | Ticket-Formular konfigurieren |
| /ticketlanguage | Sprache ändern |

### 🎫 Ticket-Verwaltung

| Befehl | Beschreibung |
|---|---|
| /tickettransfer | Ticket an einen Supporter weiterleiten |
| /ticketrename | Ticket umbenennen |
| /ticketadd | Benutzer hinzufügen |
| /ticketremove | Benutzer entfernen |
| /ticketping | Ticket-Benachrichtigung |
| /ticketmove | Ticket verschieben |
| /ticketpriority | Ticket-Priorität ändern |
| /ticketescalate | Ticket eskalieren |
| /ticketforceclose | Ticket sofort schließen |
| /ticketlist | Tickets anzeigen |

### 👥 Support-Team

| Befehl | Beschreibung |
|---|---|
| /ticketduty | Support-Dienststatus einstellen |
| /ticketnote | Private Notiz hinzufügen |
| /ticketnotes | Private Notizen anzeigen |
| /tickethistory | Ticket-Historie anzeigen |
| /ticketstats | Ticket-Statistiken anzeigen |

### 🛡️ Administration

| Befehl | Beschreibung |
|---|---|
| /ticketlimit | Ticket-Limit einstellen |
| /ticketclaimlimit | Claim-Limit einstellen |
| /ticketautoclose | Auto-Close konfigurieren |
| /ticketcooldown | Ticket-Cooldown einstellen |
| /ticketblacklist | Blacklist verwalten |
| /ticketmaintenance | Wartungsmodus einstellen |
| /tickethours | Supportzeiten einstellen |
| /ticketbackup | Backup exportieren |

---

## 🔐 Benötigte Discord-Berechtigungen

Der Bot benötigt unter anderem folgende Berechtigungen:

- Kanäle ansehen
- Kanäle verwalten
- Rollen verwalten
- Nachrichten senden
- Nachrichtenverlauf anzeigen
- Links einbetten
- Dateien anhängen

Für die Konfiguration des Ticketsystems wird die Berechtigung „Server verwalten“ benötigt.

Administratorrechte sind nicht grundsätzlich erforderlich.

---

## 📁 Dateistruktur

```text
premium-ticket-bot/
├── index.js
├── package.json
├── .env.example
├── .env
├── README.md
├── tickets.json
├── settings.json
├── feedback.json
├── archive.json
├── duty.json
├── notes.json
└── backups/
```

Die Datendateien und Backup-Ordner werden bei Bedarf durch den Bot erstellt.

---

## 💾 Datenspeicherung & Backups

Der Premium Ticket Bot verwendet lokale JSON-Dateien.

Eine MySQL-, MongoDB- oder SQLite-Datenbank wird nicht benötigt.

Bei einem Update müssen die vorhandenen JSON-Dateien erhalten bleiben.

Bei Hosting-Anbietern mit temporären Dateisystemen sollte `DATA_DIR` auf ein dauerhaftes Speicherverzeichnis gesetzt werden.

Backups und Transkripte können vertrauliche Informationen enthalten und dürfen nicht öffentlich zugänglich sein.

---

## 🌍 Unterstützte Sprachen

| Sprache | Status |
|---|---|
| 🇩🇪 Deutsch | Unterstützt |
| 🇬🇧 Englisch | Unterstützt |

Die Sprache kann über das Setup Center oder `/ticketlanguage` geändert werden.

Bestehende öffentliche Ticket-Panels müssen nach einem Sprachwechsel erneut veröffentlicht werden.

---

## 🔄 Changelog

### V4.1.10 – Stability Update

- Schließungslogik überarbeitet
- Unnötige Berechtigungsaktualisierungen reduziert
- Zusätzliche Fehlerdiagnose
- Verarbeitung von Schließungsanfragen verbessert

### V4.1.x – Interactive Setup & Recovery

- Interaktives Setup Center
- Öffentliche Feedback-Kanäle
- Anonyme Bewertungen
- Verbesserte Support-Rollen
- Automatische Support-Benachrichtigungen
- Verbesserte Claim-Berechtigungen
- Automatische Ticket-Löschung
- Ticket-Wiederherstellung
- Verbesserte Schließungsanfragen

### V4.0 – All-in-One Update

- Umfangreiche Ticket-Verwaltung
- Supportzeiten
- Ticket-Eskalation
- Wartungsmodus
- Kategorie-Rollen
- Individuelle Ticket-Formulare
- Panel-Anpassungen
- Lokale Backups

---

## 🐛 Fehler melden

Du hast einen Fehler gefunden oder möchtest eine Verbesserung vorschlagen?

Erstelle ein Issue auf GitHub:

👉 https://github.com/dennisdiez/Ticket-Discord-Bot/issues

Bitte gib bei einer Fehlermeldung folgende Informationen an:

- Bot-Version
- Node.js-Version
- Beschreibung des Fehlers
- Schritte zur Reproduktion
- Konsolen-Fehlermeldung
- Optional einen Screenshot

Veröffentliche dabei keine Tokens oder vertraulichen Ticket-Inhalte.

---

## ⚠️ Entwicklungsstatus

Der Premium Ticket Bot wird weiterentwickelt.

Die aktuelle Version enthält umfangreiche Fehlerbehebungen. Nicht alle Funktionen wurden bereits vollständig unter Live-Bedingungen getestet.

Die Nutzung erfolgt eigenverantwortlich. Regelmäßige Backups werden empfohlen.

---

## ❤️ Unterstütze das Projekt

Wenn dir der Premium Ticket Bot gefällt, unterstütze das Projekt gerne:

- ⭐ Gib dem Repository einen Stern.
- 🐛 Melde gefundene Fehler.
- 💡 Schlage neue Funktionen vor.
- 📢 Teile das Projekt mit anderen Discord-Serverbesitzern.

---

<div align="center">

## 👨‍💻 Developed by Dennis Diez

**Premium Ticket Bot – Private Development Project**

![GitHub](https://img.shields.io/badge/GitHub-dennisdiez-181717?style=for-the-badge&logo=github)

[GitHub-Profil](https://github.com/dennisdiez)

Made with ❤️ for the Discord Community.

**© 2026 Dennis Diez**

</div>
