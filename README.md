# Konzert Song-Sponsoring Plattform

Mobilfreundliche Web-App mit 14 Start-Songs, zentraler PostgreSQL-Datenbank, atomarer Reservierung und passwortgeschützter Administration. **Keine automatische Rechnungserstellung oder E-Mail-Versand** (wie zuletzt gewünscht).

## Inbetriebnahme
1. Node.js 20+ und PostgreSQL bereitstellen (z. B. auf einem Hosting-Server).
2. Datenbank anlegen; `schema.sql` einmal in der Datenbank ausführen, z. B. `psql "$DATABASE_URL" -f schema.sql`.
3. `.env.example` nach `.env` kopieren und `DATABASE_URL`, starkes `ADMIN_PASSWORD` und zufälliges `SESSION_SECRET` (mindestens 32 Zeichen) setzen.
4. `npm install`, danach `npm start`.
5. Website über eine **HTTPS-Domain** öffentlich bereitstellen; aus der finalen URL einen QR-Code erstellen.
6. Unter „Administration“ anmelden, Songnamen, Preise und Konzertangaben konfigurieren.

## Verhalten
- Besucher sehen nur Titel, Preis und Verfügbarkeit, niemals Rechnungsadressen anderer Sponsoren.
- Reservierungen werden in einer Datenbanktransaktion angelegt. Zwei gleichzeitige Buchungen desselben Songs können nicht beide erfolgreich sein.
- Nach erfolgreicher Reservierung schliesst das Pop-up, die Übersicht aktualisiert sich und zeigt „Reserviert“.
- Admin kann Songs hinzufügen, bearbeiten, freie Songs löschen, Reservierungen einsehen, CSV exportieren und Songs wieder freigeben.
- Reservierungsdaten werden beim Freigeben **unwiderruflich gelöscht**.
- Ein Browser-Refresh aktualisiert die Anzeige; zusätzlich wird alle 20 Sekunden neu geladen.

## Wichtige Punkte vor öffentlichem Einsatz
- Noch **nicht öffentlich live geschaltet**. Domain, Hosting, Datenbank und Secrets müssen eingerichtet werden.
- Datenschutztext, Aufbewahrungs- und Löschkonzept, Backups, Monitoring, Spam-/Bot-Schutz und rechtliche Prüfung der Sponsoring-Bedingungen vor Livegang ergänzen.
- Login ist für ein kleines Projekt bewusst einfach gehalten. Für einen langfristigen Livebetrieb zusätzliche Schutzmassnahmen wie MFA, serverseitiges Rate-Limiting und CSRF-Schutz ergänzen.
- Keine automatische Rechnung und kein E-Mail-Versand enthalten.
- Hosting benötigt einen dauerhaft erreichbaren Node.js-Prozess und PostgreSQL. Statische Datei-Hosts allein genügen nicht.
