# TSV Wacker 50 Neutraubling · Platzbelegung

Platz- und Kabinenbelegung der Abteilung Fußball des TSV Wacker 50 e.V. Neutraubling (Sportpark, Am Sportpark 1): Kabinenzuordnung, Serientermine, Sperren, Genehmigungs-Ampel und E-Mail-Benachrichtigungen. Abgeleitet von der Platzbelegung des FC Tegernheim (Stand 05.09.2026).

## Testbetrieb

`data.json` enthält `"testbetrieb": true`. Dann gilt:

* Oben erscheint der Hinweis „Testbetrieb – Belegungen sind noch nicht verbindlich“.
* Postfach und Kontakte sind in der App ausgeblendet. Es werden keine Kontaktdaten gespeichert und keine E-Mails verschickt. Die Workflows laufen trotzdem fehlerfrei durch: Die Benachrichtigung schreibt die Ereignisse nur ins Log. Die monatliche Sicherung legt die Datei nur als Artefakt ab.
* `index.html` setzt `noindex`, damit der Plan nicht in Suchmaschinen erscheint.

Echtbetrieb: `"testbetrieb": false` setzen. Danach Postfach und Kontakte wie unten beschrieben einrichten.

## Plätze, Kabinen, Mannschaften

* Plätze stehen in `data.json` unter `config.plaetze` (`id`, `name`, optional `"klein": true` für die verkleinerte Kleinfeld-Grafik). Die Anzahl ist frei. Der Wochenplan passt seine Spalten an. Eine `id` nach dem Anlegen von Buchungen nicht mehr ändern.
* Kabinen und Mannschaften pflegt die Leitung in der App unter „Stammdaten“. Kabinen mit „Heim …“ bzw. „Gast …“ am Anfang und die Kabine „Schiedsrichter“ werden bei Spielen automatisch vorgeschlagen.
* Die Startwerte für Kabinen (je 3 Heim und Gast) sind eine **Annahme**. Bitte mit dem Verein abgleichen.

## Gestaltung

Vereinsfarben aus dem Theme von tsv-neutraubling.de: Rot `#c30007`, Verlauf `#ec2027`. Schrift: Lato, lokal unter `fonts/` (SIL Open Font License). Das Wappen kommt von der Vereinsseite.

In `index.html` sind die Farben getrennt:
* `--verein…`: Vereinsfarbe für Kopf, Schaltflächen und Spiele
* `--rot…`: Signalrot für Sperren und Warnungen

Sperren bleiben so erkennbar, auch wenn sich die Vereinsfarbe ändert.

## Datenschutz (bitte lesen)

Das Repo ist öffentlich, damit der Belegungsplan ohne Anmeldung angezeigt werden kann. Deshalb gilt:

* **`data.json` enthält keine Personendaten.** Gespeichert werden nur Platz, Datum, Uhrzeit, Art, Mannschaft, Kabinen, Status, Sperren und eine optionale Notiz (z. B. Gastverein). Es gibt kein Trainer-Feld und keine Platzverantwortlichen mehr; alte Datenstände werden beim Laden automatisch bereinigt.
* **Keine Namen in Freitext.** Notiz, Ablehnungs- und Sperrgrund sind öffentlich sichtbar. Die App weist im Formular darauf hin.
* **Kontakte nur verschlüsselt.** Ansprechpartner (Name, optional) und E-Mail-Adressen je Mannschaft liegen AES-256-GCM-verschlüsselt in `data.json`; der Schlüssel liegt nur bei der Abteilungsleitung (Leitungs-Passwort) und als GitHub Secret `KONTAKT_SCHLUESSEL` für den Mailversand.
* **Impressum und Datenschutzerklärung** sind in der App über die Fußzeile erreichbar (Angaben nach www.tsv-neutraubling.de, in `app.js` unter `VEREIN`; das Registergericht ist noch zu klären). Bei Änderungen der Vereinsangaben dort nachziehen.
* **Mailversand** nur über ein Vereinspostfach (Auftragsverarbeitung geregelt), nicht über private Konten.
* Die Vereinsdokumente (Verzeichnis der Verarbeitungstätigkeiten, Trainer-Information, Löschkonzept, TOM) liegen beim Verein.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Seite, Gestaltung und Sicherheitsrichtlinie (Content-Security-Policy) |
| `app.js` | Oberfläche, Laden und Speichern über GitHub, Zugänge, Verschlüsselung |
| `logik.js` | Fachlogik: Datenmodell, Datumsrechnung, Serientermine, Sperren, Konflikte. Ohne Oberfläche, deshalb testbar |
| `data.json` | Belegungsdaten: Konfiguration, Buchungen, Serien, Sperren, verschlüsselte Zugänge und Kontakte. Wird von der App gepflegt |
| `fonts/` | Lato (Vereinsschrift), lokal eingebunden |
| `qrcode.min.js`, `nacl-fast.min.js` | QR-Codes bzw. Verschlüsselung für GitHub Secrets (lokal eingebunden, keine CDN) |
| `manifest.webmanifest`, `icon-*.png` | Symbol und Name beim Speichern auf dem Home-Bildschirm (iOS über apple-touch-icon, Android über das Manifest) |
| `test/` | Automatische Tests für `logik.js` (JavaScript) und `benachrichtigung.py` (Python) |
| `.github/workflows/tests.yml` | Führt die Tests bei jedem Push aus |
| `.github/workflows/benachrichtigung.yml`, `.github/scripts/benachrichtigung.py` | E-Mails bei Änderungen an `data.json` |
| `.github/workflows/sicherung.yml`, `.github/scripts/sicherung.py` | Monatliche Sicherung der Datendatei per E-Mail |

Kein Build-Schritt: Dateien hochladen, fertig. Beim Aktualisieren der App `data.json` **nicht** mit hochladen, sonst werden Buchungen überschrieben.

## Laden und Speichern

* Die App speichert im Browser unter Schlüsseln mit dem Präfix `wacker_`. Dadurch kommt sie nicht mit anderen Apps unter derselben `github.io`-Adresse durcheinander, z. B. der Tegernheimer Platzbelegung (`fct_`).

* Die Ansicht ohne Anmeldung liest `data.json` direkt von der Pages-Adresse. Das unterliegt keiner Anfragebegrenzung; die GitHub-API erlaubt anonym nur 60 Aufrufe je Stunde und IP-Adresse. Angemeldete Nutzer lesen und schreiben über die API mit ihrem Token.
* Ist ein Repo konfiguriert, aber nicht erreichbar, zeigt die App den zuletzt geladenen Stand mit Uhrzeit an. Speichern meldet dann einen Fehler und verwirft die Änderung. Der lokale Modus (Speichern nur auf dem Gerät) gilt nur, wenn kein Repo konfiguriert ist.

## Sicherheitsrichtlinie

`index.html` setzt eine Content-Security-Policy: Skripte nur aus eigenen Dateien, Verbindungen nur zur eigenen Adresse und zu `api.github.com`. Eingeschleuster Code, etwa aus einer manipulierten Notiz, wird dadurch nicht ausgeführt. Deshalb gilt beim Weiterentwickeln: keine Inline-Skripte und keine `onclick`-Attribute. Schaltflächen tragen `data-fn="funktion"` und optional `data-args='[…]'` (JSON); Änderungs-Ereignisse nutzen `data-fn-change`, die Eingabetaste `data-enter`. Die Funktion muss in `AKTIONEN` am Ende von `app.js` eingetragen sein.

## Tests

Lokal: `npm test` (Syntaxprüfung und JavaScript-Tests) und `python3 -m unittest discover -s test -p "test_*.py"`. Bei jedem Push laufen beide unter GitHub → Actions → Tests. Ein rotes Kreuz am Commit heißt: erst nachsehen, dann live schalten. Jeder im Betrieb gefundene Fehler wird zuerst als Testfall nachgebaut und dann behoben.

## Sicherung

Der Workflow „Sicherung“ schickt `data.json` am 1. jedes Monats (05:00 UTC) als Anhang an die Adressen der Leitung und optional an das Secret `SICHERUNG_AN` (mehrere Adressen mit Komma). Zusätzlich liegt die Datei 90 Tage als Artefakt im Actions-Lauf. Aus der App: „QR & Zugang“ → „Sicherung jetzt senden“. Wiederherstellen: den Anhang als `data.json` ins Repo hochladen. Unabhängig davon einmal im Jahr das ganze Repo über „Code → Download ZIP“ sichern.

## Tokens

Fine-grained Tokens im Vereinskonto: Trainer nur *Contents: Read and write*; Leitung zusätzlich *Secrets* und *Actions: Read and write*. Das Ablaufdatum der Tokens im Kalender vermerken; nach Ablauf scheitern Speichern und Secrets-Verwaltung. Zum Hochladen von Workflow-Dateien per Git braucht das Token zusätzlich *Workflows*; beim Hochladen über die Weboberfläche nicht.
