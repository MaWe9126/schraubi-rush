# Klickfee – Stand im Spiel und Vorgaben für neue Sprites (29.11.2026)

Zum Mitnehmen in Claude Chat für die Überarbeitung der Klickfee (Minion von Fürst Reichweite).

## 1. Warum sie zu grob wirkt

- Die gelieferten Bilder sind klein (Fliegen 1: 52 × 48 px). Das Spiel zeichnet sie auf Wunsch **55 % größer** (Faktor 1,55).
- Dabei werden die Pixel nur vergrößert, nicht verfeinert: Jeder Bildpunkt wird 1–2 Pixel breit (ungleichmäßig). Das wirkt grob und klotzig.
- **Lösung:** Die neuen Bilder gleich in der Größe liefern, in der sie im Spiel erscheinen sollen. Dann zeichnet das Spiel sie 1:1, ohne Vergrößerung, und jedes Detail bleibt fein.

## 2. Zielgröße (neue Pixeldichte 80/48, wie Schraubi und die anderen neuen Gegner)

| Bild | bisher geliefert | **neu liefern** | Hinweis |
| --- | --- | --- | --- |
| Fliegen 1 (Bezug) | 48 px hoch | **ca. 74 px hoch** inkl. Flügel | entspricht der heutigen Größe im Spiel |
| übrige Bilder | 18–52 px | im **selben Maßstab** wie Fliegen 1 | alle 8 Bilder mit einem gemeinsamen Maßstab schneiden |

Zum Größenvergleich: Schraubi ist 80 px hoch, Graf Kostula und Fürst Reichweite stehen 128 px hoch. Die Fee ist also etwas kleiner als Schraubi.

Wenn sie kleiner oder größer sein soll: einfach im Chat die Höhe von Fliegen 1 festlegen. Ich zeichne dann 1:1.

## 3. Benötigte Bilder (8, Reihenfolge = Index im Spiel)

| Nr. | Index | Inhalt | Wie das Spiel es nutzt |
| --- | --- | --- | --- |
| 01 | 0 | Fliegen a | Flügelschlag-Schleife 01 → 02 → 03 → 04, 12 Bilder pro Sekunde |
| 02 | 1 | Fliegen b | siehe 01 |
| 03 | 2 | Fliegen c | siehe 01 |
| 04 | 3 | Fliegen d | siehe 01 |
| 05 | 4 | Treffer | Zerplatzen-Folge 05 → 06 → 07 → 08, je 0,12 s (zusammen ca. 0,5 s) |
| 06 | 5 | Zerplatzen | siehe 05 |
| 07 | 6 | Ausklingen | siehe 05 |
| 08 | 7 | Stift fällt | siehe 05, letztes Bild |

## 4. Ausrichtung und Zuschnitt

- **Blick nach links** (sie fliegt meistens nach links). Fliegt sie in der Kampagne des Fürsten nach rechts, spiegelt das Spiel das Bild.
- Zeichenstift wie eine Lanze **nach vorn (links)**, Flügel hinten oben.
- Waagerecht und senkrecht auf die **Körpermitte** zentriert. Das Spiel setzt die Bildmitte auf die Mitte der Flugbahn, die Bilder müssen also nicht unten bündig sein.
- Transparenter Hintergrund (oder Magenta #FF00FF zum Ausschneiden), keine Bodenlinie, kein Schatten.
- Flügelschlag: Körper und Kopf möglichst ruhig an derselben Stelle, nur die Flügel bewegen sich. Sonst zittert die Fee im Flug.

## 5. Trefferbereich und Flugbahnen (fest im Spiel)

- Trefferbereich: Körper ohne Flügel und Stift, aktuell 40 × 20 Einheiten (tief) bzw. 40 × 34 (hoch). Der Körper sollte also eher breit als hoch sein (liegende Flugpose).
- Zwei Flugbahnen:
  - **tief**, 4–24 Einheiten über dem Boden: man springt drüber oder drauf
  - **hoch**, 84–118 Einheiten über dem Boden: stehend fliegt sie über Schraubi hinweg, ein Sprung führt mitten hinein
- Die Bilder sollten dazu passen: Bei der tiefen Bahn darf die Fee den Boden fast berühren. Sehr lange Flügel nach unten würden in den Boden ragen.

## 6. Stil-Tipps gegen „zu grob“

- Klare Umrisse, eine durchgehende dunkle Kontur, wenige Farben je Fläche.
- Wichtige Merkmale groß und eindeutig: Beanie, dicke Brille, Bart, schwarzer Rollkragen, hellblaue Flügel, Zeichenstift.
- Keine Zwischentöne an den Kanten, also echte Pixel-Art ohne weiche Übergänge. Sonst entstehen beim Ausschneiden helle oder rosa Säume.
- Flügel halbtransparent wirken lassen über hellere Farbe, nicht über echte Transparenz (das Spiel kennt nur „sichtbar“ oder „unsichtbar“).

## 7. Lieferung

- Bitte als Paket wie bisher (`Klickfee/Klickfee_01_fliegen_a.png` … `_08_stift.png`) plus die Magnific-IDs der Originale.
- Dann tausche ich die Bilder aus, setze die Vergrößerung auf 1:1 und prüfe die Flugbahnen im Browser. Die Spiellogik bleibt gleich.
