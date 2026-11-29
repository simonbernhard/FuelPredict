# Regeln für KI-Agents in FuelPredict

## Vorgehen
- Ursache beheben statt Symptom umgehen (z. B. Lockdatei committen statt `npm ci` durch `npm install` ersetzen).
- „Fertig“ erst nach einem Test auf der Live-URL – auch die API, nicht nur die statische Seite.
- Fachliche Annahmen mit Quelle belegen (z. B. Spritpreisregeln: seit April 2026 Erhöhung nur um 12 Uhr).

## Was du nicht tust
- Keine Befehle, die Ordner löschen oder überschreiben (`rm -rf`, `npm ci` lokal), ohne vorher zu fragen.
- Keine Dateien, die online gebraucht werden, außerhalb von `public/` ablegen (sonst fehlen sie im Build).
