# Tagesverlauf einer Tankstelle

## Ziel
Nutzer sehen für eine gefundene Tankstelle, wie sich der Preis typischerweise über den Tag entwickelt, und erkennen, wann Tanken günstig ist.

## Nicht Teil davon
- Keine echten historischen Daten (es wird simuliert, bis Tankerkönig-Archivdaten vorliegen)
- Kein Verlauf über mehrere Tage, kein Vergleich mehrerer Tankstellen
- Keine Datenbank, keine neue API-Route

## Akzeptanzkriterien
- [ ] Jede Tankstelle mit gültigem Preis hat einen Button „Tagesverlauf“; ohne Preis gibt es keinen
- [ ] Klick zeigt ein Liniendiagramm mit 24 Stundenwerten (0–23 Uhr)
- [ ] Der Wert der aktuellen Stunde entspricht dem echten aktuellen Preis
- [ ] Das Diagramm ist sichtbar als „Simulierte Daten“ gekennzeichnet
- [ ] Ein Klick auf eine andere Tankstelle ersetzt das Diagramm (keine Überlagerung)
- [ ] Neue Suche oder Zurücksetzen blendet das Diagramm aus
- [ ] Der Button ist per Tastatur erreichbar und auslösbar

## Technik
Chart.js (nur Liniendiagramm-Teile importiert), Code in `src/main.js`, Bereich in `index.html`. Das Tagesmuster ist ein festes Array mit 24 Aufschlägen in Cent.

## Änderung nach dem Bau
Das erste Muster ging von mehreren Preisanstiegen am Tag aus. Korrigiert auf die seit April 2026 geltende 12-Uhr-Regel (KPAnG): ein Anstieg um 12 Uhr, danach nur Senkungen.
