
# 🎫 All-in-One Premium Ticket Bot

![Version](https://img.shields.io/badge/Version-3.5.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-22-green)
![Discord.js](https://img.shields.io/badge/Discord.js-v14-blue)
![Languages](https://img.shields.io/badge/Language-DE%20%7C%20EN-orange)

## 📖 Über den Bot

Der All-in-One Premium Ticket Bot ist ein modernes und umfangreiches Ticket- und Support-System für Discord.

Durch automatische Ticket-Übernahmen, individuelle Rollenberechtigungen, ein integriertes Feedback-System und moderne Discord Components V2 bietet der Bot eine professionelle Verwaltung für Communitys, Support-Teams und Tester.

Die gesamte Verwaltung erfolgt direkt über Discord. Ein externes Web-Dashboard wird nicht benötigt.

---

## 🚀 Funktionen

### 🎫 Ticket-System

- Modernes Components-V2-Design
- Individuelle Ticket-Kategorien
- Ticket-Erstellung per Dropdown-Menü
- Automatische Ticket-Nummerierung
- Manuelles Claim-System
- Automatischer Claim beim Schreiben
- Unclaim-System
- Ticket-Weiterleitung
- Ticket-Umbenennung
- Individuelles Ticket-Limit
- Ticket-Prioritäten
- Ticket erneut öffnen
- Ticket löschen
- Dauerhafte Datenspeicherung

### 🔐 Berechtigungssystem

- Individuelle Tester-Rollen
- Individuelle Sonderrollen
- Automatische Verwaltung der Schreibrechte
- Ticket-Ersteller darf schreiben
- Zuständiger Tester darf schreiben
- Berechtigte Sonderrollen dürfen schreiben
- Andere Tester besitzen nach dem Claim nur Leserechte
- Schutz vor mehrfacher Ticket-Übernahme

### 🔒 Schließungssystem

- Schließungsanfrage durch Tester
- Ticket-Ersteller kann die Anfrage annehmen
- Ticket-Ersteller kann die Anfrage ablehnen
- Sofortige Schließung durch die Verwaltung
- Automatische Schließung bei Inaktivität
- Warnung vor automatischer Schließung
- Individuell einstellbare Inaktivitätszeit

### ⭐ Feedback-System

- Bewertung mit 1 bis 5 Sternen
- Optionaler Feedback-Kommentar
- Feedback-Anfrage nach Ticket-Schließung
- Separater Feedback-Kanal
- Bewertung des zuständigen Testers
- Durchschnittliche Sternebewertung
- Schutz vor mehrfacher Bewertung

### 📄 HTML-Transkript

- Automatische HTML-Transkripte
- Versand per Privatnachricht an den Ticket-Ersteller
- Speicherung im Ticket-Log-Kanal
- Gesprächsverlauf
- Benutzerinformationen
- Zeitstempel
- Links zu Anhängen
- Alternative Bereitstellung bei deaktivierten Privatnachrichten

### 👨‍💻 Tester-Management

- Automatische Ticket-Übernahme
- Ticket-Weiterleitung an andere Tester
- Freiwilliges Dienstsystem
- Dienst anmelden und abmelden
- Interne Teamnotizen
- Individuelle Tester-Berechtigungen
- Ticket-Statistiken
- Übersicht offener Tickets

### 🛡️ Sicherheit

- Ticket-Blacklist
- Benutzer vom Ticketsystem ausschließen
- Individueller Sperrgrund
- Benutzer entsperren
- Blacklist-Status überprüfen
- Ticket-Limit gegen Ticket-Spam
- Berechtigungsprüfung
- JSON-Datensicherung

### 📊 Control Center

- Zentrales Discord-Verwaltungspanel
- Übersicht offener Tickets
- Übersicht übernommener Tickets
- Ticket-Statistiken
- Feedback-Auswertung
- Tester-Verwaltung
- Ticket-Einstellungen
- Blacklist-Verwaltung
- Navigation über Buttons und Befehle

### 🌍 Sprachsystem

Der Bot unterstützt folgende Sprachen:

- 🇩🇪 Deutsch
- 🇬🇧 Englisch

Die Sprache kann direkt über einen Slash-Befehl geändert werden.

---

## 📋 Slash-Befehle

| Befehl | Beschreibung |
| --- | --- |
| /ticketpanel | Ticket-Panel erstellen |
| /ticketcenter | Verwaltungspanel öffnen |
| /ticketsetup | Rollen und Kanäle konfigurieren |
| /ticketcategories | Ticket-Kategorien einstellen |
| /tickettransfer | Ticket weiterleiten |
| /ticketrename | Ticket umbenennen |
| /ticketlimit | Ticket-Limit einstellen |
| /ticketautoclose | Auto-Close konfigurieren |
| /ticketblacklist | Blacklist verwalten |
| /ticketlanguage | Bot-Sprache ändern |
| /ticketstats | Ticket-Statistiken anzeigen |
| /ticketduty | Tester-Dienst verwalten |
| /ticketnote | Interne Notiz hinzufügen |
| /ticketnotes | Interne Notizen anzeigen |
| /ticketpriority | Ticket-Priorität ändern |
| /ticketbackup | JSON-Datensicherung erstellen |
| /ticketforceclose | Ticket sofort schließen |
| /ticketlist | Offene Tickets anzeigen |

---

## ⚙️ Voraussetzungen

- Node.js 22.12 oder neuer
- Discord-Bot-Token
- Discord-Server
- Entsprechende Bot-Berechtigungen
- Aktivierter Message Content Intent

Es wird kein Webserver und keine MySQL-Datenbank benötigt.

---

## 📦 Installation

1. ZIP-Datei herunterladen und entpacken.
2. Die Datei .env.example in .env umbenennen.
3. Bot-Token und Discord-IDs eintragen.
4. Abhängigkeiten installieren:

    npm install

5. Bot starten:

    npm start

6. Ticket-System über /ticketsetup konfigurieren.
7. Ticket-Panel mit /ticketpanel veröffentlichen.

---

## 🔧 Konfiguration

Folgende Einstellungen stehen in der .env zur Verfügung:

    TOKEN=DEIN_BOT_TOKEN
    GUILD_ID=DEINE_SERVER_ID
    CATEGORY_ID=DEINE_KATEGORIE_ID

    TESTER_ROLE_IDS=
    SPECIAL_ROLE_IDS=

    LOG_CHANNEL_ID=
    FEEDBACK_CHANNEL_ID=

    LANGUAGE=de
    TICKET_LIMIT=1
    AUTO_CLOSE_HOURS=72

Mehrere Rollen-IDs können durch Kommas getrennt werden.

AUTO_CLOSE_HOURS=0 deaktiviert die automatische Schließung.

---

## 🔑 Bot-Berechtigungen

Der Bot benötigt folgende Discord-Berechtigungen:

- Kanäle ansehen
- Kanäle verwalten
- Rollen verwalten
- Nachrichten senden
- Nachrichtenverlauf anzeigen
- Dateien anhängen
- Links einbetten

Zusätzlich muss der Message Content Intent im Discord Developer Portal aktiviert werden.

Discord-Administratoren können die normalen Kanalberechtigungen umgehen.

---

## 💾 Datenspeicherung

Der Bot speichert seine Daten lokal in JSON-Dateien.

Gespeichert werden unter anderem:

- Tickets
- Ticket-Einstellungen
- Blacklist-Einträge
- Feedback
- Tester-Daten
- Statistiken
- Interne Notizen

Über /ticketbackup können die JSON-Daten exportiert werden.

Ein automatischer Backup-Import ist aktuell nicht enthalten.

---

## 🔄 Changelog

### Version 3.5.0

- Discord Control Center
- Tester-Dienstsystem
- Interne Teamnotizen
- Ticket-Prioritäten
- Individuelle Ticket-Kategorien
- Erweiterte Statistiken
- JSON-Backup-Export
- Auto-Close-Warnungen

### Version 3.0.0

- Ticket-Weiterleitung
- Ticket-Limit
- Ticket-Blacklist
- Auto-Close
- Ticket-Umbenennung

### Version 2.0.0

- Deutsch und Englisch
- Schließungsanfragen
- Feedback-System
- HTML-Transkripte per DM

### Version 1.0.0

- Ticket-System
- Claim-System
- Automatischer Claim
- Individuelle Schreibrechte
- Discord Components V2

---

## 📌 Wichtige Hinweise

- Eine Bot-Instanz verwaltet aktuell einen Discord-Server.
- Das Dienstsystem ist freiwillig.
- Nach Sprach- oder Kategorieänderungen müssen bestehende Ticket-Panels neu veröffentlicht werden.
- Log- und Feedback-Kanäle müssen vertraulich behandelt werden.
- HTML-Transkripte enthalten Links zu Anhängen, keine eingebetteten Anhangsdateien.
- Der Bot wurde auf JavaScript-Syntaxfehler geprüft.
- Ein vollständiger Live-Test auf Discord steht noch aus.

---


## 👨‍💻 Entwickler & Projektinformationen

**Entwickler:** Dennis Diez  
**Projekt:** All-in-One Premium Ticket Bot  
**Version:** 3.5.0  
**Projektart:** Privates Entwicklerprojekt  
**Entwicklungsjahr:** 2026  

Der All-in-One Premium Ticket Bot wurde eigenständig
von Dennis Diez entwickelt und ist ein unabhängiges
privates Softwareprojekt.

Das Projekt steht in keiner Verbindung zu einem
Hosting-Unternehmen.

---

## 💎 Developed by Dennis Diez

Made with ❤️ and passion for Discord Development.

© 2026 Dennis Diez – All rights reserved.
