# Premium Ticket Bot V3
Node.js 22.12+ empfohlen. `.env.example` als `.env` kopieren, Token und IDs setzen. Message Content Intent im Developer Portal aktivieren. Bot benötigt View Channel, Send Messages, Read Message History, Manage Channels, Manage Roles (für Overwrites), Attach Files, Embed Links. `npm install`, `npm start`. Slash-Befehle `/ticketpanel`, `/ticketlanguage`. Alte Panels nach Sprachwechsel neu veröffentlichen. Feedback-Kanal optional, sonst Log-Kanal. Ticket-Ersteller kann Schließung bestätigen/ablehnen oder selbst schließen. Bei blockierter DM wird das Transkript im Ticket gepostet. Feedback einmal pro Abschluss, Kommentar optional. JSON-Dateien tickets.json, feedback.json, settings.json sichern. Bestehende tickets.json kann übernommen werden. Administratoren umgehen Discord-Kanalrechte. Syntax geprüft, kein Live-Test. HTML enthält Nachrichten und Anhang-URLs, keine eingebetteten Dateien. Log-Kanal privat halten.

## V3
- `/tickettransfer tester:@User` überträgt Claim und Schreibrechte an einen Tester.
- `/ticketrename name:bug-test` ändert den Kanalnamen.
- `/ticketlimit amount:2` legt offene Tickets pro Nutzer fest (1–20).
- `/ticketautoclose hours:72` schließt nach Inaktivität inklusive Transkript und Feedback; 0 deaktiviert. Prüfung jede Minute. Bei Änderung beginnt die Frist neu. Alte Tickets ohne Zeitstempel erhalten beim ersten Scan eine neue Frist.
- `/ticketblacklist action:add user:@User reason:...` sperrt neue Tickets; remove entsperrt, check prüft. Bestehende Tickets bleiben offen.
- Transfer und Rename: zuständiger Tester oder Sonderrolle. Einstellungen: Sonderrolle, Administrator oder Manage Server.
- V2-Daten und .env behalten; neue Standardwerte: 1 offenes Ticket, 72 Stunden. Einstellungen per Slash-Befehl überschreiben .env.
- Auto-Close erfolgt ohne Bestätigung; manuelle Schließungsanfragen bleiben unverändert.

## V3.5 All-in-One (ohne Web-Dashboard)
Alle bisherigen V3-Befehle bleiben erhalten. Eine Instanz verwaltet einen Discord-Server (GUILD_ID). Node.js 22 empfohlen. .env.example nach .env kopieren, Token und IDs eintragen, npm install und npm start. Message Content Intent aktivieren. Bot braucht Kanalverwaltung, Nachrichten lesen/senden, Verlauf, Anhänge und Berechtigungsverwaltung. Log- und Feedback-Kanäle müssen privat sein, auch bei Konfiguration über .env.

- /ticketcenter: private aktuelle Übersicht mit Navigationsbuttons und Befehlsverweisen
- /ticketsetup: Rollen hinzufügen, Kategorie und private Log-/Feedback-Kanäle setzen
- /ticketcategories: bis zu 25 Kategorien, durch Komma getrennt; Panel anschließend neu veröffentlichen
- /ticketstats: aktuelle Statistik; erste Übernahme statt tatsächlicher Antwortzeit
- /ticketduty: freiwilliger Dienststatus (keine Claim-Sperre)
- /ticketnote und /ticketnotes: private Notizen für zuständigen Tester und Verwaltung
- /ticketpriority: Priorität im Ticket-Panel
- /ticketlist: offene eigene Tickets bzw. alle für Verwaltung
- /ticketforceclose: sofortige Schließung durch Verwaltung
- /ticketbackup: privater JSON-Export der Daten, ohne Token und HTML-Dateien
- Auto-Close: bei mindestens zwei Stunden Frist etwa eine Stunde vorher Warnung

Bestehende JSON-Dateien aus V3 übernehmen. Zusätzliche Dateien werden automatisch erstellt. Statistik für abgeschlossene Tickets beginnt mit diesem Update. Rollenänderungen gelten bei der nächsten Aktualisierung eines Tickets; bestehende Panels nach Sprach-/Kategorieänderung neu veröffentlichen. Kein Live-Test; nur JavaScript-Syntaxprüfung. Kein Webserver, keine MySQL-Abhängigkeit, kein automatischer Backup-Import. Discord-Administratoren umgehen Kanalrechte. Daten und Transkripte vertraulich behandeln.

## V4.0 – Developed by Dennis Diez (privates Projekt)

Neue Befehle: `/ticketadd`, `/ticketremove`, `/ticketping`, `/ticketmove`, `/ticketescalate`, `/tickethistory`, `/ticketcooldown`, `/ticketclaimlimit`, `/ticketmaintenance`, `/tickethours`, `/ticketform`, `/ticketcategoryrole`, `/ticketpanelstyle`.
Supportzeiten gelten täglich in Europe/Berlin. Gleiche Start- und Endstunde = rund um die Uhr. Formulare unterstützen eine Frage je Kategorie. Kategorie-Rollen werden bei der nächsten Berechtigungsaktualisierung wirksam. Ticket-Panels können mehrfach veröffentlicht werden, teilen aber die globale Konfiguration. Teilnehmer erhalten Schreibzugriff als ausdrückliche Ausnahme. Cooldown wird im Arbeitsspeicher gehalten. Tägliche lokale Backups im Ordner backups; Zugriff auf den Ordner beschränken. Audit-Logs erfassen neue V4-Befehle, nicht sämtliche bisherigen Aktionen. Kein Web-Dashboard. Kein Live-Test durchgeführt.

## V4.0.1
Startup fix: clientReady, GUILD_ID validation, explicit guild fetch and error handling. TOKEN or DISCORD_TOKEN supported.

## V4.1 Setup Center
`/ticketcenter` öffnet das private Menü (Server verwalten erforderlich). Rollen, Kanäle, Panel, Limits, Sprache, Kategorien, Formulare, Blacklist und Wartung sind dort konfigurierbar. Kategorie-Rollen und Blacklist verwenden IDs. Änderungen an bestehenden Tickets greifen bei der nächsten Aktualisierung; alte öffentliche Panels neu veröffentlichen.


## V4.1.2
Konkrete Fehlermeldungen bei falschen Kanaltypen und oeffentlichen Log-/Feedback-Kanaelen. Datenschutzpruefung bleibt aktiv.


## V4.1.3
Feedback channel may be public; transcript logs remain private. Ratings use Components V2, optional public comments and anonymous author by default.


## V4.1.9
Manual self-claim for server owners and administrators; specific claim errors.

## V4.1.9
Support role notification on ticket creation; clearer role labels. Existing settings keys unchanged.


V4.1.9: Closed tickets are deleted after five seconds when both private log and DM delivery succeed. Otherwise the closed channel is retained for safety.

V4.1.9: Close request confirmation and rejection buttons; staff can resend pending requests.


V4.1.10: Fix: Schließen hing nach der Bestätigung (Kanal-Thema/Rechte-Updates konnten am Discord-Ratelimit blockieren und hielten die Sperre). Thema wird nur noch bei Änderung und ohne Warten gesetzt, Löschung läuft per Timer, Wiederherstellung alle 30 s ohne Geister-Tickets. Kein Live-Test.

V4.1.11: Log-Nachricht als Embed mit Ticket-ID, Kategorie, Ersteller, Zuständigem, Schließer und Zeitpunkt.

V4.1.12: Status-Log im privaten Log-Kanal bei Start, Neustart, Stopp (SIGINT/SIGTERM), Absturz und unsauberem Ende. Zustand in runtime.json. Neustart = Start innerhalb von 5 Minuten nach einem sauberen Stopp.
