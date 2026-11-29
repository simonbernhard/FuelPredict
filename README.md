# FuelPredict

FuelPredict ist eine Webanwendung zum Vergleichen von Tankstellenpreisen. Über Ort, Kraftstoffart und Suchradius lassen sich Tankstellen suchen. Geplant sind außerdem Preisverläufe und Prognosen zur Preisentwicklung.

![FuelPredict: Suchformular und Ergebnisliste mit Live-Preisen für Karlsruhe](docs/app-screenshot.png)

## Funktionen

- Tankstellen nach Ort oder aktuellem Standort suchen.
- Kraftstoff und Suchradius auswählen.
- Ergebnisse nach Preis oder Entfernung sortieren.
- Nach geöffneten Tankstellen filtern und eine Route öffnen.

## Projekt

- **Team:** Simon Bernhard (Einzelprojekt)
- **Datenquelle:** [Tankerkönig](https://creativecommons.tankerkoenig.de/)
- **Technik:** HTML, JavaScript, Tailwind CSS, Vite, Chart.js; Backend als Vercel Serverless Function
- **Repository:** [FuelPredict](https://github.com/simonbernhard/FuelPredict)

## API

Preise und Tankstellen kommen von der [Tankerkönig-API](https://creativecommons.tankerkoenig.de/) (Lizenz CC BY 4.0). Ortsnamen und Postleitzahlen werden über Open-Meteo Geocoding und Zippopotam in Koordinaten umgewandelt (beide ohne Key).

- **Key:** nötig und geheim (darf laut Tankerkönig nicht veröffentlicht werden). Er liegt nur in der Vercel-Funktion `api/stations.js`; der Browser ruft `/api/stations` auf.
- **Limit:** eine Anfrage pro Minute, nur auf Nutzeraktion. Das Backend wartet 60 s zwischen Abfragen, speichert Ergebnisse 65 s zwischen und fasst gleichzeitige gleiche Anfragen zusammen.
- **CORS:** erlaubt (`Access-Control-Allow-Origin: *`), wegen des geheimen Keys aber nicht genutzt – das Frontend fragt nur die eigene Domain.
- **Wichtigste Felder:** `price`, `dist`, `name`.

## Bibliothek: Chart.js

Geprüft am 29.11.2026: ca. 16,7 Mio. Downloads/Woche, Version 4.6.2 (23.11.2026), 70,6 kB gzip (bundlephobia), Lizenz MIT.
Entscheidung: eingebaut für den Tagesverlauf. Es werden nur die Teile für ein Liniendiagramm importiert; der gesamte JS-Bundle liegt damit bei 54,7 kB gzip. Bis echte historische Daten vorliegen, zeigt das Diagramm **simulierte** Preise (typisches Tagesmuster, ausgehend vom aktuellen Preis).

## Projektideen

1. **FuelPredict:** Tankstellen und Kraftstoffpreise vergleichen. Datenquelle: Tankerkönig.
2. **WeatherCompare:** Wetter verschiedener Orte vergleichen. Datenquelle: Open-Meteo.
3. **BikeStationFinder:** Verfügbare Leihfahrräder und Stationen anzeigen. Datenquelle: GBFS.
4. **AirQualityMap:** Luftqualitätswerte verschiedener Messstationen vergleichen. Datenquelle: OpenAQ.
5. **PublicHolidayPlanner:** Feiertage nach Land und Jahr anzeigen. Datenquelle: Nager.Date.

### Auswahl

Ich habe mich für FuelPredict entschieden, weil ich Tankpreise im Alltag selbst vergleichen möchte und sich die Daten gut für Filter, Preisverläufe und spätere Prognosen eignen.

- **WeatherCompare:** Wetterinformationen sind bereits in vielen Apps gut verfügbar.
- **BikeStationFinder:** Die Daten hängen stark vom jeweiligen Standort und Verleihsystem ab.
- **AirQualityMap:** Die verschiedenen Messwerte sind schwieriger auszuwerten und zu vergleichen.
- **PublicHolidayPlanner:** Feiertage ändern sich selten und bieten weniger Möglichkeiten für Auswertungen.

## Maschinenlesbarkeit

Die Datei `llms.txt` beschreibt das Projekt. In `index.html` sind strukturierte Daten nach `schema.org/WebApplication` eingebunden.

### Google Rich Results Test

Am 22.10.2026 hat der Google Rich Results Test ein gültiges Software-App-Element erkannt. Es wurden keine kritischen Probleme festgestellt.

![Google Rich Results Test](docs/richtest.png)

## Gestaltung

Die Oberfläche verwendet eine gemeinsame Farbpalette, abgerundete Karten und ein responsives Raster. Navigation und Aktionsleiste nutzen Flexbox, die Seitenaufteilung CSS Grid. Ab 768 px werden die Inhalte zweispaltig dargestellt.

Wiederverwendete Bausteine:
- **Buttons:** Suche und Zurücksetzen im Formular (`.btn`).
- **Karten:** Suche, Ergebnisse und Infobereiche (`.card`).
- **Navigation:** Links im Kopfbereich (`nav a`).

### CSS und Tailwind

Unter „Karten im Vergleich“ stehen eine mit `.compare-card` gestaltete Karte und eine Karte mit Tailwind-Utilities. Beispielsweise entsprechen `p-4` dem Innenabstand, `rounded-xl` den abgerundeten Ecken und `border` dem Rahmen.

### CSS-Kaskade

Die Regeln `nav a` und `nav a:hover` treffen beim Darüberfahren denselben Link. `nav a:hover` gewinnt aufgrund der höheren Spezifität (0-1-2 gegenüber 0-0-2).

## Online-Version

Vercel: https://fuel-predict.vercel.app/

Vercel baut und veröffentlicht die Seite automatisch nach jedem Push auf `main`; der Tankerkönig-Key ist dort als Umgebungsvariable hinterlegt. GitHub Actions führt bei jedem Push Tests und Build aus.

### Browser-Tests

Die veröffentlichte Version wurde im Browser mit Lighthouse und dem Network-Tab geprüft.

| Lighthouse-Kategorie | Ergebnis |
| --- | ---: |
| Leistung | 100/100 |
| Barrierefreiheit | 96/100 |
| Best Practices | 100/100 |
| SEO | 90/100 |
| Agentisches Browsing | 2/2 |

Damit ist die geforderte Barrierefreiheitsbewertung von mindestens 90 Punkten erreicht.

![Lighthouse-Ergebnis](docs/lighthouse.png)

Im Network-Tab waren beim dokumentierten Seitenaufruf keine HTTP-Fehler (4xx oder 5xx) sichtbar. Das HTML-Dokument antwortete mit 304 (nicht verändert), JavaScript und CSS mit 200 (OK).

![Network-Tab](docs/network.png)

### Lokal und live prüfen

- Vite baut die Dateien nach `dist/`; online wird nur dieser Build ausgeliefert, nicht der Quellordner.
- Dateien wie `robots.txt` und `sitemap.xml` müssen in `public/` liegen, sonst fehlen sie im Build (live 404).
- Die Tankstellensuche benötigt zusätzlich das serverseitige `/api/stations`-Backend; GitHub Pages allein kann dieses nicht ausführen.

Ein eigener Server ist nötig, wenn geheime API-Schlüssel oder serverseitige Verarbeitung benötigt werden. GitHub Pages reicht für statische HTML-, CSS- und JavaScript-Dateien.

## Entwicklung

```bash
npm install
npm run dev
npm run build
```

`npm run dev` startet nur das Frontend. Für die Suche mit Live-Daten `.env.example` nach `.env` kopieren, den eigenen Key eintragen und `npx vercel dev` starten.

Vite erstellt beim Build den Ordner `dist/` mit den für die Veröffentlichung benötigten Dateien. `node_modules/` und `dist/` sind in `.gitignore` eingetragen. Die Styles werden mit Tailwind CSS 4 und dem Vite-Plugin erzeugt; nur verwendete Utility-Klassen werden in die gebaute CSS-Datei übernommen.

## Fehlersuche (Baustein t6-fehlersuche)

1. Klick lädt die Seite neu, keine Meldung → Ereignis `"sumbit"` existiert nicht → `"submit"`.
2. `TypeError` beim Lesen von `value` → `#eingabe` findet nichts, das Feld heißt `id="halt"` → Selektor `#halt`.
3. `TypeError` bei `appendChild` → `#Liste` findet nichts, IDs unterscheiden Groß-/Kleinschreibung → `#liste`.
4. Leere Prüfung greift nie → `name.length = 0` ist eine Zuweisung, kein Vergleich → `name.length === 0`.
5. Zähler zeigt „undefined Haltestellen“ → Tippfehler `lenght` → `length`.

## Sicherheit

1. **Keine Geheimnisse:** Der Tankerkönig-Key steht nur in `.env` (in `.gitignore`) und in den Vercel-Einstellungen. Eine Suche nach dem Key in der Git-Historie (`git log -p -S`) ergab keinen Treffer.
2. **Fremde Daten als Text:** API-Daten werden per `textContent` ausgegeben, nicht per `innerHTML`. Die Eingabe `<img src=x onerror=alert(1)>` öffnet kein Fenster.
3. **Eingaben prüfen:** Im Browser per `required`/`minlength`, im Backend zusätzlich Kraftstoff, Radius, Länge und Koordinaten. Ungültige Werte ergeben eine verständliche Meldung (HTTP 400).
4. **HTTPS:** Die Live-URL und alle API-Aufrufe (Tankerkönig, Zippopotam, Open-Meteo) laufen über `https://`.
5. **GitHub gehärtet:** 2FA im Account, Dependabot-Alerts und Secret Scanning im Repo aktiviert.
6. **Saubere Fehler:** Nutzer sehen kurze Meldungen ohne Stacktrace oder interne Details.

## KI-Log

| Werkzeug | Wofür benutzt |
| --- | --- |
| Codex | Suchlogik, Filter/Sortierung, Speicherung der Einstellungen, API-Funktion mit Cache, Tests |
| Claude Code | Umstellung auf Vercel, Tagesverlauf mit Chart.js, README-Abschnitte (API, Bibliothek, Sicherheit, Fehlersuche), Spec, AGENTS.md, Fehler 2–5 der Fehlersuche benannt, Erklärungen zu npm, Git und Vite |

**KI hat geholfen:** `robots.txt` und `llms.txt` lieferten live 404. Claude erklärte, dass Vite nur Dateien aus `public/` in den Build kopiert; nach dem Verschieben waren sie erreichbar.

**KI lag falsch:** Claude ging beim Tagesverlauf von mehreren Preiserhöhungen pro Tag aus. Ich habe auf die 12-Uhr-Regel (seit April 2026) hingewiesen; das Muster wurde korrigiert.

**Weitere Einträge:**

- 17.11.2026 – ChatGPT: Abgleich mit Übungsblatt 5 und 6, Auslagerung der Suchlogik und Speicherung der Filtereinstellungen. Die Änderungen wurden im Repository überprüft, ein Browser-Test steht noch aus.
- 17.11.2026 – ChatGPT stufte das Deployment zunächst als erledigt ein. Beim Lesen des Quellcodes fiel auf, dass `/api/stations` serverseitig ausgeführt werden muss und GitHub Pages dies nicht unterstützt. Die Bewertung gilt deshalb nur für die statische Oberfläche, nicht für die gesamte Anwendung.
