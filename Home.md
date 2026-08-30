# NIS2 Quick-Check

Ein kostenloser, **vollständig lokal laufender** Selbstcheck, um eine grobe Einschätzung
des eigenen Umsetzungsstands zu den zehn Maßnahmenbereichen aus Art. 21(2) der
NIS2-Richtlinie zu bekommen.

- Kein Server, kein Backend, kein Tracking — alles läuft im Browser (`index.html`
  direkt öffnen oder per `python3 -m http.server` bereitstellen)
- 10 Maßnahmenbereiche × 5 Fragen (50 Fragen insgesamt), Reifegrad-Skala 0–4
- Grobe automatische Einordnung Essential/Important nach Sektor und Unternehmensgröße
- Ergebnis-Dashboard: Balkendiagramm, Radar-Diagramm, Gap-Analyse mit Prioritäten
- Länderinformationen für alle 27 EU-Mitgliedstaaten (zuständige Behörde, nationales
  Umsetzungsgesetz, Umsetzungsstatus)
- JSON-Export/Import zum Speichern, Teilen und Fortsetzen einer Bewertung
- PDF-Export über die Druckfunktion des Browsers
- Automatisches Autosave im Browser (`localStorage`)
- Vollständig übersetzt in alle 24 offiziellen EU-Amtssprachen

## Weitere Seiten in diesem Wiki

- **[FAQ](FAQ)** — häufige Fragen zu Datenschutz, Genauigkeit und Haftung
- **[Methodik & Bewertungslogik](Methodik)** — wie Klassifizierung und Reifegrad-Score
  zustande kommen
- **[Sprachen & Länderdaten](Sprachen-und-Laenderdaten)** — Übersetzungsstand und Quelle/
  Aktualität der Länderdaten

## Wichtiger Hinweis

Dieses Tool ersetzt **keine Rechtsberatung**. Es bietet eine unverbindliche Orientierung.
Die verbindliche Einstufung und die konkreten Umsetzungspflichten hängen von der jeweiligen
nationalen Umsetzung der NIS2-Richtlinie ab und ändern sich laufend — bitte vor
verbindlichen Entscheidungen die zuständige nationale Behörde oder fachkundige Rechtsberatung
konsultieren.

## Verwandtes Projekt

Vom selben Autor: **[ISMS Builder](https://github.com/coolstartnow/isms-builder)** — eine
selbst gehostete, quelloffene ISMS-Plattform für ISO 27001, NIS2, DSGVO und BSI
IT-Grundschutz. Der Quick-Check eignet sich als guter erster Schritt, bevor man ein
vollständiges ISMS aufbaut.

---
© 2026 Claude Hecker — [AGPL-3.0](https://github.com/coolstartnow/nis2-quickcheck/blob/main/LICENSE)
