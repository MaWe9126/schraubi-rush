# Nachtrag zu „Schraubi Rush – Projektübergabe.md“ (28.11.2026)

## Dritter Boss: Fürst Reichweite
- **Grundlage:** „Fürst Reichweite – Übergabe für Claude Code.md“ und Fuerst_Reichweite_Paket.zip (Stand 29.11.2026, 14:50 Uhr, kompakte Boss-Fassung mit flachem Besiegt-Bild und Laufzyklus mit 3 Bildern). Alle Figurenbilder sind mit den Paket-Skripten aus den Magnific-Originalen in voller Auflösung neu geschnitten.
- **Sprites:** 12 Bilder Fürst Reichweite, 4 Bilder Katalog, 8 Bilder Klickfee, alle in der Pixeldichte 80/48 eingebettet.
- **Ankündigung:** „ACHTUNG! FÜRST REICHWEITE NAHT!“. Danach wechselt die Strecke in die Zone Messestand und bleibt dort bis zur Arena.
- **Laufen:** Laufzyklus aus 3 Bildern ohne Stehen-Bild dazwischen, Bildwechsel nach Strecke (kein Rutschen, kein Tippeln).
- **Kampf:** 14 Lebenspunkte (Draufspringen 2, Blitz 1), Wut-Phase ab der Hälfte.
  - *Katalogwurf:* Der Katalog fliegt im Bogen. Ein Treffer kostet 100 Punkte („Streuverluste!“).
  - *Kampagnenstart:* 2 Klickfeen, nach dem Rebranding 3, kommen nacheinander vom Bildschirmrand hinter dem Fürsten und fliegen in seine Blickrichtung, abwechselnd hoch und tief. Der Fürst bleibt stehen, bis sie vorbei sind.
  - *Wut-Phase:* einmal „Rebranding!“, danach greift er schneller an.
- **Besiegt:** Er liegt sofort flach auf dem Boden, auch wenn er im Sprung getroffen wird (kein Fallen, kein Wackeln).
- **Nach dem Sieg:** Es geht weiter mit dem normalen Zonenkreislauf ab Wareneingang.

## Klickfeen (Minions)
- Erscheinen in allen Zonen, solange Fürst Reichweite der nächste Boss ist. Sie ersetzen dann Rostklumpen bzw. Eisblöcke.
- Fliegen von rechts nach links mit 1,4-facher Weltgeschwindigkeit (auch im Bosskampf), tief (drüber oder drauf springen) oder hoch (stehen bleiben: jeder Sprung führt mitten hinein). 40 % größer gezeichnet.
- Beim Kampagnenstart kommen sie vom Bildschirmrand hinter dem Fürsten und fliegen in seine Blickrichtung.
- Berührung kostet ein Leben. Draufspringen oder Blitz bringt +50 Punkte.

## Neue Zone: Messestand
- Hintergründe: Messestand und Marketing-Studio im Wechsel. Die Arena ist immer der Messestand. Die Kopfblende mit dem Bossard-Logo ragt über die Fenster und bleibt vollständig sichtbar. Beide Kacheln sind aus den Magnific-Originalen geschnitten (TdOFiWPVNR, rg8Zzs7xtc).
- Inhalte wie im Großraumbüro: SmartBins, Plattformen, Büromitarbeiterinnen, keine Wassertropfen.

## Boss-Reihenfolge
- Drei Bosse: Rostbaron (Montage), Graf Kostula (Großraumbüro), Fürst Reichweite (Messestand).
- Nie zweimal derselbe Boss hintereinander. Der nächste wird zufällig aus den beiden anderen gewählt.

## Überarbeitete Fassung v2 (29.11.2026, 21:25 Uhr)
- Fürst Reichweite v2: weniger Details, kein Schal, keine Antenne, Kamera im Insta360-Stil, große Katalogtasche. 14 Bilder, neuer Laufzyklus mit 4 Phasen (Kontakt, Durchschwingen, Kontakt, Durchschwingen), Bildwechsel nach Weg 12, 37, 12, 37 Bildpunkte. Beim Katalogwurf zeigt der Fürst nur die leere Hand, der Katalog fliegt als eigenes Bild.
- Klickfee v2: direkt in Spielgröße gezeichnet (Fliegen 74 px hoch), im Spiel 1:1 ohne Vergrößerung, Körper beim Flügelschlag ruhig.
- Alle Bilder mit `fuerst2_cut.py` aus den Magnific-Originalen geschnitten. Spiellogik unverändert.
- Flugbahnen ab 30.11.2026: Die tiefe Fee fliegt knapp über dem Boden (drüber oder drauf springen), die hohe entsprechend höher (stehend frei, jeder Sprung trifft; Draufspringen geht nur bei der tiefen).
