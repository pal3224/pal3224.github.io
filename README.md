# Adventkalender-Website

Ordnerinhalt: `index.html` (Kalender), `impressum.html`, `datenschutz.html`, `css/style.css`, `js/script.js`, `fonts/` (Cormorant Garamond und Inter, lokal eingebunden, Lizenz SIL OFL).
Standardpasswort: `Advent2026`. Ändere es vor der Veröffentlichung.

## Plan zur Veröffentlichung

**Schritt 1: Rechtstexte abschließen (5 Minuten)**
Impressum und Datenschutz sind mit deinen Daten befüllt. Offen sind in `datenschutz.html` nur die zwei markierten Stellen `[SPEICHERDAUER]` und `[HOSTING-ANBIETER, ANSCHRIFT, SERVERSTANDORT]`. Trage sie ein, sobald du den Hoster gewählt hast (Angaben stehen in dessen Datenschutz- bzw. AVV-Dokumenten).

**Schritt 2: Passwort ändern (2 Minuten)**
Terminal: `printf %s "DeinNeuesPasswort" | shasum -a 256`. Den Hash in `js/script.js` bei `PASSWORD_HASH` eintragen. Es bleibt ein Sichtschutz, kein echter Zugriffsschutz.

**Schritt 3: Lokal testen (5 Minuten)**
Im Ordner `python3 -m http.server`, dann `http://localhost:8000` öffnen. Teste Passwort, „Alle Türchen testen“ und die Handy-Ansicht.

**Schritt 4: Online stellen (5 Minuten)**
Einfachste Variante: https://app.netlify.com/drop öffnen und den Ordner hineinziehen. Du erhältst sofort einen https-Link. Alternativen: GitHub Pages oder Cloudflare Pages. Danach Schritt 1 abschließen.

**Schritt 5: Vor dem Teilen**
`ALLOW_PREVIEW` in `js/script.js` auf `false` setzen, neu hochladen, einmal am Handy prüfen, dann Link und Passwort verschicken.

**Schritt 6: Nach Weihnachten**
Seite löschen oder offline nehmen.

## Zeitplan

| Datum | Aufgabe |
|---|---|
| Sa 28.11. | Schritte 1 und 2 vorbereiten |
| So 29.11. (1. Advent) | Schritte 3 und 4 |
| Mo 30.11. | Testlauf, Schritt 5 |
| Di 1.12. | Link verschicken, Türchen 1 ist offen |

## Rechtliches (Österreich, kein Rechtsrat)

- Offenlegung nach § 25 Mediengesetz gilt für alle Webseiten, auch private. Dein Impressum enthält zusätzlich Anschrift und Kontakt.
- Datenschutzerklärung nach DSGVO ist nötig, weil der Hoster IP-Adressen verarbeitet.
- Kein Cookie-Banner nötig: keine Cookies, kein lokaler Speicher, keine Tracker, keine Google-Schriften.
