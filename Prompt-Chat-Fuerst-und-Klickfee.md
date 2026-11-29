# Prompt für Claude Chat: Fürst Reichweite und Klickfee überarbeiten

Den Block unten komplett in Claude Chat einfügen. Hänge dazu an:
- `Fuerst-Reichweite-Stand-im-Spiel.md`
- `Klickfee-Stand-im-Spiel.md`
- Screenshots aus dem Spiel, falls vorhanden

```
Wir überarbeiten für Schraubi Rush (Jump'n'Run von Bossard Deutschland, 16-Bit-Pixel-Art) den Boss „Fürst Reichweite“ und seinen Minion „Klickfee“. Grund: Beide sind zu detailliert bzw. wirken im Spiel zu grob. Neue Bilder entstehen in Magnific (Space „Schraubi Rush“). Am Ende brauche ich ein Paket und eine Übergabe für Claude Code. Die Spiellogik bleibt unverändert, es werden nur die Bilder getauscht.

Angehängt sind „Fürst Reichweite – Stand im Spiel“ und „Klickfee – Stand im Spiel“. Sie beschreiben, wie beide Figuren heute im Spiel funktionieren. Wo sie vom alten Übergabe-Dokument abweichen, gilt der Stand im Spiel.

ZIEL
- Fürst Reichweite: gleicher Charakter (gedrungener Android, großer Kapuzenkopf mit orange leuchtendem Visier und kleiner Antenne, weiß-hellgraue Rüstung mit Bossard-blauen Akzenten, sandfarbener zerlumpter Umhang, rostroter Schal, Selfie-Stick mit 360°-Kamera, Messeausweis), aber deutlich weniger Details: große, klare Flächen, wenige Farben je Fläche, durchgehende dunkle Kontur, Visier und Schal als starke Erkennungszeichen. Keine kleinen Muskelplatten, keine Prospekte, keine Stoffwicklungen am Stab.
- Klickfee: gleicher Charakter (kleine männliche Fee als Grafikdesigner: Beanie, dicke Brille, Bart, schwarzer Rollkragen, Sneakers, hellblaue Flügel, Zeichenstift als Lanze), aber feiner aufgelöst. Grund: Bisher 48 px hoch geliefert, das Spiel vergrößert sie um 55 %, das wirkt klotzig. Deshalb gleich in Spielgröße zeichnen.

FESTE VORGABEN (nicht ändern)
Gemeinsam:
- Pixel-Art im Stil der übrigen Figuren (SNES-Ära), harte Pixel, keine weichen Kanten, keine Halbtransparenz, Hintergrund einfarbig Magenta #FF00FF zum Ausschneiden, keine Bodenlinie, kein Schatten.
- Seitenansicht.

Fürst Reichweite, 13 Bilder in genau dieser Reihenfolge:
01 Stehen, 02 Atmen, 03 Laufen 1 (Kontakt), 04 Laufen 2 (Abdrücken), 05 Katalog holen, 06 Katalogwurf, 07 Kampagne laden (Stick über dem Kopf), 08 Kampagne los (Stick nach vorn), 09 Sprung, 10 Treffer, 11 Wut (Arme hoch), 12 Besiegt (flach auf dem Rücken, reine Seitenansicht, Unterkante gerade, Stab vor dem Körper auf derselben Linie), 13 Laufen 3 (Durchschwingen).
- Blick nach RECHTS. Stehen-Bild 128 px hoch inkl. Antenne und Kamera, ca. 100 px breit, alle Bilder im selben Maßstab.
- Auf die Körpermitte zentriert, Füße in der untersten Bildzeile (Besiegt nur zugeschnitten).
- Laufzyklus 03 → 04 → 13 in Schleife: beide Beine gleich hell gepanzert, der aufgesetzte Fuß wandert je Bild ca. 13 px nach hinten, gleichmäßiger Schritt ohne Stolpern.
- Körpergröße etwa wie bisher (der Trefferbereich im Spiel ist fest), Stab darf herausragen.

Klickfee, 8 Bilder in genau dieser Reihenfolge:
01–04 Fliegen (Flügelschlag-Schleife), 05 Treffer, 06 Zerplatzen, 07 Ausklingen, 08 Stift fällt.
- Blick nach LINKS, Stift wie eine Lanze nach vorn (links).
- Fliegen 1 ca. 74 px hoch inkl. Flügel, alle 8 Bilder im selben Maßstab.
- Auf die Körpermitte zentriert (nicht unten bündig).
- Liegende Flugpose: Körper eher breit als hoch. Flügel hinten oben, keine langen Flügel nach unten (die Fee fliegt auch knapp über dem Boden).
- Beim Flügelschlag bleiben Körper und Kopf ruhig an derselben Stelle, nur die Flügel bewegen sich.
- Flügel „durchscheinend“ nur über hellere Farbe darstellen.

ABLAUF
1. Zuerst je eine Grundpose (Fürst Stehen, Klickfee Fliegen 1) zur Freigabe zeigen.
2. Danach die Sprite Sheets generieren (Fürst z. B. 2 × 2 Posen je Sheet, Klickfee 2 × 2), auf Magenta, gleiche Kamera, gleicher Maßstab.
3. Zuschneiden mit den bisherigen Skripten (marketing_cut.py, gang_neu.py, besiegt_flach.py). Wichtig: In marketing_cut.py muss der Boss auf 128 px skaliert werden (s_boss=128/idle.height, nicht 147). Für die Klickfee Zielhöhe Fliegen 1 = 74 px statt 48 px.
4. Credits vorher kurz schätzen und nennen.

LIEFERUNG
- Paket Fuerst_Reichweite_Paket.zip mit FuerstReichweite/FuerstReichweite_01_stehen.png … _13_laufen_3.png und Klickfee/Klickfee_01_fliegen_a.png … _08_stift.png, dazu groessen.json und die Skripte. Katalog und Hintergründe bleiben wie sie sind.
- Übergabe-Dokument für Claude Code mit Stand (Datum, Uhrzeit), Bildliste, Maßen und den Magnific-IDs aller Originale.
- Kurzer Übergabeprompt für Claude Code. Inhalt: Bilder tauschen, Klickfee jetzt 1:1 zeichnen (keine Vergrößerung mehr), Fürst weiter 10 % größer als Graf Kostula, Spiellogik unverändert, danach im Browser prüfen (Laufzyklus, Kampagne, Flughöhen, Besiegt flach).
```
