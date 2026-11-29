# Fürst Reichweite – Stand im Spiel (29.11.2026)

Zum Mitnehmen in Claude Chat für die Überarbeitung (weniger Details). Gegenüber „Fürst Reichweite – Übergabe für Claude Code.md“ (29.11.2026, 14:50 Uhr) ist im Spiel einiges anders. Die Abweichungen sind mit **Abweichung** markiert.

## 1. Was die neuen Bilder erfüllen müssen

| Punkt | Stand im Spiel |
| --- | --- |
| Pixeldichte | Neue Dichte (80/48), gezeichnet mit Faktor 0,9 wie alle neuen Gegner |
| Zielgröße Stehen | 128 px hoch inkl. Antenne und Kamera (wie Graf Kostula), ca. 100 px breit |
| **Abweichung Größe** | Der Fürst wird zusätzlich **10 % größer** gezeichnet als Graf Kostula (Faktor 1,1), damit er einschüchtert. Auf dem Bildschirm wirkt er also wie ein ca. 141 px hohes Bild. |
| Ausrichtung | Blick nach **rechts** (das Spiel spiegelt nach links). Waagerecht auf die Körpermitte zentriert, Füße in der untersten Bildzeile. Ausnahme Besiegt-Bild: nur zugeschnitten, Unterkante gerade. |
| Trefferbereich | Fest im Spiel, unabhängig vom Bild: 84 × 123 Einheiten am Körper (ohne Stab). Neue Bilder dürfen also schlanker oder breiter sein, der Körper sollte aber etwa gleich groß bleiben. |
| Detailgrad | Bei 128 px Höhe gehen feine Details (Muskelplatten, Prospekte, Stoffwicklungen am Stab) im Spiel verloren. Tipp für die Überarbeitung: große, klare Flächen, wenige Farben, dicke Kontur, Gesicht/Visier gut lesbar. |

## 2. Benötigte Bilder (13, Reihenfolge = Index im Spiel)

| Nr. (Datei) | Index | Inhalt | Wie das Spiel es nutzt |
| --- | --- | --- | --- |
| 01 | 0 | Stehen | Stand, im Wechsel mit 02 (Atmen), ca. 2,5 Wechsel pro Sekunde |
| 02 | 1 | Atmen | siehe 01 |
| 03 | 2 | Laufen 1 (Kontakt) | Laufzyklus 03 → 04 → 13 in Schleife, ohne Stehen-Bild dazwischen |
| 04 | 3 | Laufen 2 (Abdrücken) | siehe 03 |
| 05 | 4 | Katalog holen | 0,5 s vor dem Wurf |
| 06 | 5 | Katalogwurf | 0,45 s nach dem Wurf |
| 07 | 6 | Kampagne laden | 0,6 s vor dem Kampagnenstart |
| 08 | 7 | Kampagne los | 0,5 s, danach steht er (01/02), bis die Feen vorbei sind |
| 09 | 8 | Sprung | ganze Zeit in der Luft |
| 10 | 9 | Treffer | kurz nach jedem Treffer |
| 11 | 10 | Wut (Arme hoch) | 1 s beim „Rebranding!“, außerdem Wut-Pose |
| 12 | 11 | Besiegt | flach, Seitenansicht, Unterkante gerade = Bodenlinie |
| 13 | 12 | Laufen 3 (Durchschwingen) | siehe 03 |

Laufen: Das Spiel schaltet **nach zurückgelegter Strecke** ein Bild weiter, je ca. 13 Bildpunkte Weg. Beim normalen Lauftempo steht jedes Bild ca. 150 ms, in der Wut-Phase ca. 110 ms. Damit der Standfuß nicht rutscht, sollte das aufgesetzte Bein von Bild zu Bild um ca. 13 Bildpunkte nach hinten wandern. Beide Beine gleich hell.

Dazu gehören (bleiben, wenn nicht neu gewünscht): Katalog 4 Bilder (3× Flug, 1× Papierwolke, Blick nach rechts, ca. 40 px breit), Klickfee 8 Bilder (4× Fliegen, 4× Zerplatzen/Ausklingen/Stift, Blick nach **links**, Fliegen 1 = 48 px hoch).

## 3. Verhalten im Spiel (für Posen-Ideen)

- **Laufen:** läuft ständig auf Schraubi zu (normal 86, in Wut 120 Einheiten/s), springt gelegentlich, flüchtet nach einem Sprungtreffer zur Seite.
- **Katalogwurf:** wie im Dokument; Katalog fliegt im Bogen auf Schraubi, Treffer −100 Punkte, „Streuverluste!“. In der Wut-Phase 2 Kataloge.
- **Kampagnenstart – Abweichung:**
  - **2 Klickfeen**, nach dem Rebranding **3** (nicht 3–4).
  - Die Feen kommen **vom Bildschirmrand hinter dem Fürsten** und fliegen in seine Blickrichtung auf Schraubi zu. Sie starten **nicht an der Kamera** des Selfie-Sticks und fliegen nicht immer nach links.
  - Der Fürst **bleibt stehen**, bis alle Feen vorbei sind.
- **Wut-Phase:** ab 7 Lebenspunkten einmal „Rebranding!“ mit Bild 11, danach kürzere Pausen.
- **Besiegt:** liegt sofort flach auf dem Boden, auch wenn er im Sprung getroffen wird.

## 4. Klickfeen im Spiel – Abweichungen

| Punkt | Dokument | Spiel |
| --- | --- | --- |
| Größe | Fliegen 1 = 48 px | **55 % größer** gezeichnet (Details besser sichtbar) |
| Tempo | 1,6 × Bildtempo | **1,4 × Weltgeschwindigkeit**, im Bosskampf gleich schnell wie davor |
| Hohe Bahn | trifft Kopf, Ducken weicht aus | **84–118 über dem Boden:** stehend fliegt sie über Schraubi hinweg, **jeder Sprung führt mitten hinein**. Darüber springen geht nicht (Schraubis voller Sprung hebt die Füße ca. 129). Ducken ist nicht nötig. |
| Tiefe Bahn | Fußhöhe, überspringen | unverändert: 4–24 über dem Boden, drüber oder drauf springen |
| Richtung | nur nach links | in der Spielwelt nach links; in der Kampagne in Blickrichtung des Fürsten (nach rechts gespiegelt) |

## 5. Arena und Zone

- **Zone Messestand:** Messestand und Marketing-Studio im Wechsel, beide aus den Magnific-Originalen (TdOFiWPVNR, rg8Zzs7xtc).
- **Kachelformat – Abweichung:** 563 × 315 mit Bodenlinie in Zeile 262 statt 568 × 314, kein Dach aus der Lager-Kachel. Die Kopfblende mit dem Bossard-Logo bleibt sichtbar.
- **Arena:** freie Fläche ohne Plattformen, immer der Messestand.
- **Ankündigung und Anzeige:** „FÜRST REICHWEITE“; Boss-Leiste Umhang-Beige, in Wut Schal-Rot.

## 6. Hinweise für den nächsten Schnitt

- `marketing_cut.py` im Paket rechnet den Boss noch auf **147 px** herunter (`s_boss=147/idle.height`). Richtig ist **128** (`s_boss=128/idle.height`).
- Die Skripte arbeiten mit 1024-px-Bogen. Ich habe die 2048-px-Originale vorher sauber (BOX) auf 1024 px verkleinert und die Skripte dann unverändert laufen lassen. Das ist besser als die Vorschau-JPGs, weil es keine JPEG-Spuren gibt.
- Wenn die überarbeitete Fassung wieder 13 Bilder in derselben Reihenfolge, Ausrichtung und Größe liefert, kann ich sie ohne Änderungen an der Spiellogik austauschen.
