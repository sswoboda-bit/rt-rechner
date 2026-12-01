# RT-Helper (Durchstrahlungsprüfung, DIN EN ISO 17636-1)

Sprache: Deutsch. Der Nutzer ist ZfP-Praktiker (Durchstrahlungsprüfung), kein Programmierer.
Kurze, direkt nutzbare Antworten, keine Fachbegriffe aus der Programmierung ohne Erklärung.

## Was das ist
- Web-App für das Handy (iPhone, „Zum Home-Bildschirm“), veröffentlicht über **GitHub Pages** aus `main` (Root).
- `index.html` – die ganze App in einer Datei: HTML, CSS, Vanilla JS, keine Bibliotheken, kein Build.
  Ca. 1,1 MB, weil alle Bilder als base64 eingebettet sind.
- `apple-touch-icon.png` – Home-Bildschirm-Symbol (180 px): TÜV-Austria-Logo + Schriftzug „RT-Helper“.
- Das TÜV-Austria-Logo im Kopf der App ist die offizielle Datei des Nutzers (base64-SVG). Nicht nachzeichnen oder verändern.

## Tabs der App
1. **Belichtungsrechner** – Belichtungszeit aus Isotop, Filmsystem, Aktivität, Schwärzung, Wanddicke, FFA.
   Aktivität wird immer von Hand eingegeben (Strahlerliste/Google Sheet wurde bewusst entfernt – nicht wieder einbauen).
   Kennwerte: `SL`, `FF`, `FM`, `BC` im JS.
   Referenzfall zum Testen: Ir-192, D5, 50 Ci, Schwärzung 3,7, 20 mm, FFA 700 mm → **00:09:14**.
2. **Norm-Check** (ISO 17636-1) – Prüfklasse, Aufnahmeanordnung (Skizze direkt unter dem Dropdown), Isotop, Werkstoff,
   Strahlergröße, Wanddicke, Rohr, IQI-Lage. Ausgabe in drei Karten: Kennwerte (Kacheln), Hinweise, Strahlenquelle und Film.
   Praxisregeln (nicht aus der Norm, vom Nutzer gewünscht): Bild 13 ohne Zuschlag; Feld `ef` „Eingestellter FFA“
   (leer = Mindest-FFA), muss ≥ Mindest-FFA und > De sein, Aufnahmeanzahl damit.
   Bild 14: tatsächlicher FFA = De + Abstand Strahler–Rohroberfläche (Kollimator, Feld `ab`, Standard 15 mm);
   Aufnahmeanzahl mit diesem FFA; ist der Mindest-FFA größer → Fehlerhinweis „Bild 13 nutzen“.
   Rohr und Aufnahmeanordnung gekoppelt: unter DN 80 (De < 88,9) nur Bild 11/12; DN 80 alles; über DN 80 (De > 100) kein Bild 11/12.
   Unzulässige Einträge in beiden Dropdowns gesperrt; bei Individuell rote Sperrkarte, übrige Eingaben ausgegraut.
3. **Fehler** (ISO 10675-1, ISO 5817, ISO 6520-1) – Zulässigkeitsstufe 1/2/3, Zusatz X, Fehlerart, Messwerte → Bewertung.
   Reihenfolge im Ergebnis: Stufe mit Normbezug → Normstelle → Bewertung → Hinweise → Knöpfe „Skizzen“ / „Vergleichsaufnahmen“
   (beide standardmäßig ausgeblendet). Warnung, wenn im Norm-Check Prüfklasse A gewählt wurde und Stufe 1/2 bewertet wird
   (ISO 10675-1, Tabelle 2; erst nach bewusster Auswahl, Flag `PKU`).

## Aufbau des JavaScript (wichtigste Namen)
- `run()` rechnet Belichtung und Norm-Check, ruft am Ende `kb()` (Fehler-Tab) auf. Jede Eingabe löst `run()` aus.
- `T` / `wire()` – Drahtsteg-Tabellen (IQI), `qp()` – Quellenprüfung, `DN` – Rohrliste, `BI` / `IM` – Aufnahmeanordnungen + Skizzen.
- `T2` – Liste aller Fehlerarten: `k` Nummer, `t` Text, `f` benötigte Eingabefelder, `r(i,x)` Grenzwerte
  (`i = 3 - Stufe`), `im` Skizzen-Schlüssel, `ph` Foto-Schlüssel, `lo` Untergrenze 0,5 mm.
  Jeder Wert, den `r()` benutzt, muss auch in `f` stehen (sonst fehlt das Eingabefeld und der Wert ist 0).
- `KF` Feldbeschriftungen, `LV` Stufentexte, `RF` Fundstellen ISO 5817, `IC`/`IM5` Skizzen, `PC`/`PH` Vergleichsfotos.
- Flags: `VS` Skizzen sichtbar, `VP` Fotos sichtbar, `PKU` Prüfklasse bewusst gewählt.

## Arbeitsregeln
- **Datei nie komplett ausgeben oder lesen**: Zeilen mit den base64-Bildern sind bis zu 550 000 Zeichen lang.
  Gezielt suchen (grep) und mit exakten Ersetzungen ändern.
- **Normwerte nur aus dem Normtext**, nie aus dem Gedächtnis: DIN EN ISO 17636-1:2022-10, 10675-1:2022-03,
  5817:2023-07, 6520-1:2007-11. Die Normen liegen nicht im Repository. Wenn Grenzwerte oder Normtexte betroffen sind,
  den Nutzer um die betreffende Normseite/Tabelle bitten.
- **Keine Normen-PDFs oder Auszüge aus Normen ins Repository** (Urheberrecht DIN/ISO). Das Repository ist öffentlich.
- Im UI immer „Schwärzung“, nie „Dichte“.
- Mobil zuerst: Tab-Leiste unten, helles und dunkles Design über CSS-Variablen in `:root`. Änderungen auf 375 px Breite prüfen.
- Nach jeder Änderung testen: Skript auf Syntaxfehler prüfen und den Referenzfall (00:09:14) nachrechnen; bei Änderungen
  am Fehler-Tab alle Fehlerarten in allen drei Stufen durchspielen (keine Ausgabe „NaN“ oder „undefined“).
- Am Ende dem Nutzer in einfachen Worten sagen, was sich geändert hat und dass die Seite nach dem Merge
  1–2 Minuten zum Aktualisieren braucht.

## Offen
- Röntgenröhren im Belichtungsrechner: braucht das Belichtungsdiagramm des Herstellers (Punkte kV / Wanddicke / mA·min).
