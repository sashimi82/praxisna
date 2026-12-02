# PA-Treffen – Schulergänzende Betreuung

Gleiche App wie `/studis`, für die Treffen mit den Praxisausbildenden (PA).
Code, Gestaltung, Bilder und Denkaufgaben kommen aus `/studis`; hier liegen nur `config.js` (Gruppe «pa», Titel, Fragen) und die zwei Seiten.

- Moderation: `moderation.html` (gleiches Login wie praxisNA Live)
- Teilnehmende: `index.html?c=CODE`

Daten: gleiche Supabase-Tabellen wie `/studis` (`sb_*`), unterschieden über die Spalte `gruppe`.
