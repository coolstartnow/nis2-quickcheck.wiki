# FAQ

### Ist das eine verbindliche NIS2-Betroffenheitsprüfung?

Nein. Der Quick-Check gibt eine **grobe Orientierung**, keine rechtsverbindliche
Einstufung. Ob ein Unternehmen tatsächlich unter NIS2 fällt und ob es als "wesentlich"
(essential) oder "wichtig" (important) eingestuft wird, hängt von der jeweiligen
nationalen Umsetzung der Richtlinie und von exakten Schwellenwerten laut NIS2 Anhang I/II
ab. Für eine verbindliche Einordnung bitte die zuständige nationale Behörde oder
fachkundige Rechtsberatung konsultieren (siehe auch die Länderübersicht unter
[Sprachen & Länderdaten](Sprachen-und-Laenderdaten)).

### Verlassen meine Daten den Browser?

Nein. Der Quick-Check läuft **vollständig lokal** — es gibt keinen Server, kein Backend,
keine Analytics, kein Tracking. Alle Eingaben bleiben ausschließlich im Browser. Autosave
speichert lediglich in `localStorage` des Browsers, nichts wird irgendwohin übertragen.

### Wie speichere ich eine Bewertung oder mache an einem anderen Gerät weiter?

Über **JSON-Export** (Download-Button) und **JSON-Import** (Button mit 📂-Icon auf der
Startseite). Die exportierte Datei enthält den kompletten Bewertungsstand und kann
beliebig gesichert, geteilt oder auf einem anderen Gerät wieder importiert werden.

### Wie bekomme ich ein PDF meines Ergebnisses?

Über die PDF-Export-Funktion auf der Ergebnisseite — sie nutzt die Druckfunktion des
Browsers, es wird kein separates PDF-Tool benötigt.

### Warum wird meine Firma als "out-of-scope-likely" statt eindeutig "nicht betroffen"
eingestuft?

Weil die Klassifizierung im Tool bewusst als **vereinfachte Heuristik** gebaut ist (siehe
[Methodik](Methodik)) — sie berücksichtigt Sektor und grobe Größenklasse, aber nicht alle
Detailkriterien und Ausnahmen der NIS2-Richtlinie und der jeweiligen nationalen Umsetzung.
"Out-of-scope-likely" heißt: nach dieser groben Heuristik wahrscheinlich nicht betroffen —
für Grenzfälle bitte trotzdem fachkundig prüfen lassen.

### Ich habe einen Fehler gefunden oder eine Sprache stimmt nicht — wo melde ich das?

Bitte als [GitHub Issue](https://github.com/coolstartnow/nis2-quickcheck/issues) im
Repository melden — möglichst mit betroffenem Bereich (Domain/Frage/Sprache/Land) und,
falls möglich, welcher Browser verwendet wurde.

### Wird das Tool weiterentwickelt?

Ja, siehe [Changelog im README](https://github.com/coolstartnow/nis2-quickcheck#changelog)
für den aktuellen Versionsstand.
