# FuelPredict

Webanwendung zum Vergleichen von Tankstellenpreisen – Suche nach Ort, Kraftstoff und Radius. Geplant: Preisverläufe und Prognosen.

![FuelPredict: Suchformular und Ergebnisliste mit Live-Preisen für Karlsruhe](docs/app-screenshot.png)

## Funktionen

- Suche nach Ort oder aktuellem Standort, mit Kraftstoff und Radius
- Sortierung nach Preis oder Entfernung
- Filter „nur geöffnet“ und Route öffnen

## Projekt

- **Team:** Simon Bernhard (Einzelprojekt)
- **Technik:** HTML, JavaScript, Tailwind CSS, Vite, Chart.js; Backend als Vercel Serverless Function
- **Repository:** [FuelPredict](https://github.com/simonbernhard/FuelPredict)
- **Live:** https://fuel-predict.vercel.app/

## API

Preise und Tankstellen liefert die [Tankerkönig-API](https://creativecommons.tankerkoenig.de/) (CC BY 4.0). Ortsnamen und PLZ werden über Open-Meteo Geocoding und Zippopotam (ohne Key) in Koordinaten umgewandelt.

- **Key:** geheim; liegt nur in der Vercel-Funktion `api/stations.js`, der Browser ruft `/api/stations` auf.
- **Limit:** 1 Anfrage/Minute, nur auf Nutzeraktion. Das Backend wartet 60 s zwischen Abfragen, cacht 65 s und bündelt gleichzeitige gleiche Anfragen.
- **CORS:** erlaubt, wird wegen des Keys aber nicht genutzt.
- **Wichtigste Felder:** `price`, `dist`, `name`.

## Bibliothek: Chart.js

Geprüft am 29.11.2026: ca. 16,7 Mio. Downloads/Woche, Version 4.6.2 (23.11.2026), 70,6 kB gzip, MIT-Lizenz.
Eingebaut für den Tagesverlauf; importiert werden nur die Teile fürs Liniendiagramm (gesamter JS-Bundle: 54,7 kB gzip). Bis echte historische Daten vorliegen, zeigt das Diagramm **simulierte** Preise auf Basis des aktuellen Preises.

## Projektideen

| Idee | Datenquelle | Warum nicht |
| --- | --- | --- |
| **FuelPredict** ✅ | Tankerkönig | – |
| WeatherCompare | Open-Meteo | Wetter gibt es schon in vielen Apps |
| BikeStationFinder | GBFS | Daten stark abhängig von Ort und Verleiher |
| AirQualityMap | OpenAQ | Messwerte schwer vergleichbar |
| PublicHolidayPlanner | Nager.Date | Wenig Auswertungsmöglichkeiten |

FuelPredict, weil ich Tankpreise im Alltag selbst vergleiche und sich die Daten gut für Filter, Verläufe und Prognosen eignen.

## Maschinenlesbarkeit

`llms.txt` beschreibt das Projekt; `index.html` enthält strukturierte Daten (`schema.org/WebApplication`). Der Google Rich Results Test erkannte am 22.10.2026 ein gültiges Software-App-Element ohne kritische Probleme.

![Google Rich Results Test](docs/richtest.png)

## Gestaltung

Gemeinsame Farbpalette, abgerundete Karten, responsives Raster: Flexbox für Navigation und Aktionsleiste, CSS Grid für das Layout, ab 768 px zweispaltig.

Wiederverwendete Bausteine: Buttons (`.btn`), Karten (`.card`), Navigation (`nav a`).

- **CSS vs. Tailwind:** Unter „Karten im Vergleich“ steht eine `.compare-card` neben einer Tailwind-Karte (`p-4` = Innenabstand, `rounded-xl` = Ecken, `border` = Rahmen).
- **Kaskade:** Beim Hover gewinnt `nav a:hover` gegen `nav a` durch höhere Spezifität (0-1-2 vs. 0-0-2).

## Deployment und Tests

Vercel baut und veröffentlicht nach jedem Push auf `main`; der Tankerkönig-Key ist dort als Umgebungsvariable hinterlegt. GitHub Actions führt bei jedem Push Tests und Build aus.

| Lighthouse | Ergebnis |
| --- | ---: |
| Leistung | 100/100 |
| Barrierefreiheit | 96/100 |
| Best Practices | 100/100 |
| SEO | 90/100 |
| Agentisches Browsing | 2/2 |

Die geforderten ≥ 90 Punkte Barrierefreiheit sind erreicht.

![Lighthouse-Ergebnis](docs/lighthouse.png)

Im Network-Tab keine 4xx/5xx-Fehler: HTML 304, JavaScript und CSS 200.

![Network-Tab](docs/network.png)

**Hinweise:**
- Online wird nur der Vite-Build aus `dist/` ausgeliefert. Dateien wie `robots.txt` und `sitemap.xml` gehören deshalb nach `public/`, sonst live 404.
- Die Suche braucht das Backend `/api/stations`. GitHub Pages reicht nur für statische Dateien, nicht für geheime Keys oder serverseitige Logik.

## Entwicklung

```bash
npm install
npm run dev     # nur Frontend
npm run build   # erzeugt dist/
```

Für Live-Daten `.env.example` nach `.env` kopieren, Key eintragen und `npx vercel dev` starten. Tailwind CSS 4 läuft über das Vite-Plugin und übernimmt nur verwendete Klassen. `node_modules/` und `dist/` stehen in `.gitignore`.

## Fehlersuche (Baustein t6-fehlersuche)

1. Klick lädt die Seite neu → `"sumbit"` statt `"submit"`.
2. `TypeError` bei `value` → Feld heißt `id="halt"`, nicht `#eingabe` → `#halt`.
3. `TypeError` bei `appendChild` → IDs sind case-sensitiv → `#liste` statt `#Liste`.
4. Leere Prüfung greift nie → `name.length = 0` ist Zuweisung → `=== 0`.
5. „undefined Haltestellen“ → Tippfehler `lenght` → `length`.

## Sicherheit

1. **Keine Geheimnisse:** Key nur in `.env` (gitignored) und Vercel; `git log -p -S` findet ihn nicht in der Historie.
2. **Fremde Daten als Text:** Ausgabe per `textContent` statt `innerHTML`; `<img src=x onerror=alert(1)>` wird nicht ausgeführt.
3. **Eingaben prüfen:** Im Browser per `required`/`minlength`, im Backend zusätzlich Kraftstoff, Radius, Länge und Koordinaten (sonst HTTP 400 mit Meldung).
4. **HTTPS:** Live-URL und alle API-Aufrufe.
5. **GitHub gehärtet:** 2FA, Dependabot-Alerts, Secret Scanning.
6. **Saubere Fehler:** kurze Meldungen ohne Stacktrace oder Interna.

## KI-Log

| Werkzeug | Wofür benutzt |
| --- | --- |
| ChatGPT | Suchlogik, Filter/Sortierung, Speicherung der Einstellungen, API-Funktion mit Cache, Tests |
| Claude Code | Umstellung auf Vercel, Tagesverlauf mit Chart.js, |

**KI hat geholfen:** `robots.txt` und `llms.txt` lieferten live 404. Claude erklärte, dass Vite nur Dateien aus `public/` in den Build kopiert; nach dem Verschieben waren sie erreichbar.

**KI lag falsch:** Claude ging beim Tagesverlauf von mehreren Preiserhöhungen pro Tag aus. Ich habe auf die 12-Uhr-Regel (seit April 2026) hingewiesen; das Muster wurde korrigiert.
