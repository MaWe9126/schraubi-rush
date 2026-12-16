# Schraubi Rush – Hinweise für Claude Code

## Projekt
- Kleines Jump'n'Run von Bossard Deutschland: Spaßspiel für Mitarbeitende und Gag für Messen.
- Spielfigur „Schraubi“: eine Schraube mit blauer Bossard-Kappe.
- Das ganze Spiel steckt in einer Datei: `index.html` (HTML, CSS und JavaScript, Canvas). Die Sprites sind als Bilddaten (data:image) direkt in der Datei eingebettet.
- Es gibt keinen Build-Schritt. `index.html` im Browser öffnen genügt.

## Arbeitsweise
- Der Projektinhaber programmiert nur rudimentär. Erkläre Änderungen deshalb kurz und verständlich auf Deutsch, ohne Fachjargon.
- Ändere nur, was ausdrücklich gewünscht ist. Mach vor größeren Umbauten einen kurzen Plan und frag nach.
- Halte das Spiel als eine einzige `index.html`, solange nichts anderes vereinbart ist.
- Nach jeder Änderung: in einem Satz zusammenfassen, was sich für Spielerinnen und Spieler ändert.

## Feste Regeln
- **Sprites nicht verändern oder ersetzen.** Die bestehenden Schraubi-Sprites bleiben, wie sie sind. Sprites werden nur getauscht, wenn der Projektinhaber es ausdrücklich verlangt und die neuen Dateien selbst liefert.
- Grafiken entstehen außerhalb dieses Projekts (Magnific, Pixel-Werkstatt). Erzeuge keine eigenen Ersatzgrafiken.
- Bossard-Begriffe exakt schreiben, z. B. „SmartBin“, „Bossard“.
- Bilddaten (lange data:image-Zeichenketten) beim Bearbeiten nie kürzen, umformatieren oder neu kodieren.

## Projektnotizen

### Stand 27.11.2026: neue Sprites (Schraubi, Gegner, Objekte)
- **Pixeldichte 80/48:** Alle neuen Sprites werden mit `naturalWidth × 1,5 × 48/80 = × 0,9` gezeichnet (Konstante `PXW`, Funktion `sk(img)`; neue Bilder sind über `PXW_SPRITES` markiert). Noch nicht ersetzte alte Sprites (Rohr, Düse, Tropfen, Blitz, Einschlag, Bodenkante, Eisberg, Förderband) behalten × 1,5. Hitboxen unverändert.
- **Spielraster feiner:** Die Spielebene wird mit 1 Bildpunkt = 0,9 Welteinheiten gezeichnet (vorher 1,5), damit die neuen Sprites ihre Details behalten. Die Hallenbilder sind dafür aus den Magnific-Originalen in derselben Dichte neu aufbereitet: Kachel 563 × 315, Bodenlinie Zeile 262 (`HALL_LINE`), Wald 537 × 300 (`WALD_Y` 250), Säule 52 × 522.
- **Schraubi:** 28 Bilder aus `schraubi_cut.py` mit Zielhöhe 80 px.
- **Entfernt:** Kaffeepfütze (`SPR.coffee`, Rutschen/`slipT`, Spawn im Büro) und Power-up-Boxen (`SPR.box`, `SPR.mtbox`, `SPR.calbox`, `hitBox`). Power-ups fallen weiter von oben. Das Büro hat vorerst kein Ersatz-Hindernis.
- **Umfärbungen an (`RECOLOR=true`):** Bei MTCON wird Schraubis Kappe gelb. Mit jedem Korrosionstreffer wird Schraubi einheitlich brauner (nur Tönung, keine Flecken), in jedem Bild außer den eigenen Rost-Bildern 18 und 19.
- **Paletten-Hitbox = Grafik:** Stapelhöhen `PAL_HS` 12,6 / 24,3 / 36 / 47,7 und Breite `PAL_W` 63 (Bildmaße × 0,9).
- **Muttern:** `SPR.nuts[0]` silber (`nut`), `SPR.nuts[2]` gold (`nutG`, auch Symbol in der Punkteanzeige). `SPR.nuts[1]` (`nutB`) kommt im Spiel nicht vor und ist noch das alte Bild.
- **Eisblock-Ablauf (Kalkulon):** Schraubi zeichnen, dann `kfx.ice` halbtransparent darüber (mittig, unten bündig) → in den letzten 0,45 s `kfx.icecrack`, zitternd → `kfx.icebreak` mittig über Schraubi (0,3 s) → `kfx.puff2` an den Füßen (0,35 s).
- **Besiegt-Bilder (27.11.2026, reine Seitenansicht):** `boss[7]` 160 × 91, `worker[5]` 137 × 47, `office[5]` 125 × 42, `ice[2]` 69 × 22, aus den Magnific-Originalen XmitLCTBfo, LwmUWSgswO, huzE7QnvqL, jUtSYN3LD0. Unterste Bildzeile = Bodenkontakt, kein Y-Versatz. Bei einem Neuschnitt mit `gegner_cut.py` diese vier nicht überschreiben.
- **Power-up-Effekte (im Code gezeichnet, keine Sprites):** TufLok® = blaue, runde Energieblase um Schraubi (`drawShield`), MTCON = gelbes Energiefeld hinter Schraubi, Schein plus fein gezackte Energie, die vom Fuß aus nach oben fächert, dazu Funken (`drawAura`); beide flackern in der letzten 1,5 s. Lassen sich später durch Sprites ersetzen.
- **Trefferanzeige:** Schraubi, Gegner und Bosse werden bei Treffern 0,16 s ganz weiß und zittern (`FLASH`, `whiteOf`, `jit`). Boss-Leiste ploppt bei Treffern kurz auf und zittert, verlorene Energie wird kurz als weißer Balken gezeigt (`B.hpLag`). Kalkulons Wut-Farbe der Leiste ist dafür blau statt weiß.
- **Power-up-Töne:** TufLok®-Schild tiefes Brummen, MTCON summendes Elektro-Sirren als Dauerton nur solange aktiv (`Loops`, `updateLoops`); MTCON-Blitz zusätzlich mit knisternder Entladung (`zapSound`). Ton-aus schaltet beide ab.
- **Schieben:** Wird Schraubi vom linken Bildrand geschoben, dreht er sich nach links und zeigt das Schieben-Bild gegen den Bildlauf.
- **Lautstärke:** Power-up-Dauertöne und Blitz-Entladung am 27.11.2026 halbiert. Kalkulon: Eissplitter und Schneeball mit eisigem Klirren (`icySound`). Eingefroren kann Schraubi keinen Blitz schießen.
- **Ferox-Sounds:** Luftholen gurgelt, Spucken platscht, Absprung wuchtet, Landung dumpfer Aufprall (`rustSound`). MTCON-Sirren nochmals leiser (Lautstärke .011), Schild-Brummen unverändert (.08).
- **Banner und Boss-Leiste (90er-Arcade-Stil):** Statusmeldungen (Tutorial, ACHTUNG! Boss naht, Boss-Name + KAMPF!, BESIEGT!, TEMPO STEIGT! mit doppeltem Vorspul-Pfeil) kommen als Banner oben mittig (`banner`, `drawBanners`): krachen mit Zoom rein, zittern, fliegen nach links raus. Schrift ist echte Pixel-Typo: klein gezeichnet, in harte Pixel umgewandelt, mit Farbbändern, Kontur und Schatten (`pixelText`, `PIX_STYLES`). Boss-Leiste neu im selben Stil, segmentiert (`drawBossBar`). Die zweite Boss-Warnung entfällt.
- **Pixel-Schrift überall:** „Press Start 2P“ (SIL Open Font License 1.1) als woff2 eingebettet, gilt für Menüs, Tasten, Banner, Tutorial-Hinweise, Meldungen und Punkteanzeige. Canvas-Schriftgrößen sind dafür auf 62 % umgerechnet, Banner-Text wird auf dem 8-Pixel-Raster der Schrift gezeichnet. Hauptmenü heroisch: drehender Strahlenkranz, Titel mit Pixel-Extrusion und Einschlag-Animation, RUSH pulsierend in Gelb, Highscore im Arcade-Rahmen.
- **Hauptmenü-Link:** Untertitel entfernt; darunter gelber Link-Button „Mehr aus Schraubis Welt der Verbindungstechnik ↗“ zu https://www.bossard.com/de-de/ (neuer Tab, startet das Spiel beim Antippen nicht). Tutorial-Hinweise weiß auf dunklem Kasten mit gelbem Rahmen, umbrochen. TEMPO-STEIGT-Banner am Handy kleiner.
- **27.11.2026, Feinschliff:** Tutorial-Hinweise fest in der Bildmitte. Start-Hinweis und Steuerungskarte im selben Kasten-Stil (`hintBox`). Punktezahlen in Münzfarben (`COIN_SILVER` für Silbermutter, sonst `COIN_GOLD`). Link-Button kleiner unter dem Highscore.
- **Kästen einheitlich im Highscore-Stil** (dunkelblauer Grund, gelber Rahmen, dunkle Außenkante, Schatten): Hinweise, Steuerungskarte, Punkteanzeige, Pause, Spielende, Sieg. Link-Button so breit wie der Highscore. Titel „SCHRAUBIRUSH“ ohne Abstand. Kalkulon besiegt: 8 Bildpunkte tiefer gezeichnet, Körper liegt auf dem Boden. „Support!“ in hellem Rot.
- **Hauptmenü/HUD-Feinschliff:** RUSH im selben Stil wie SCHRAUBI in #ffd21a (kein Schrägstellen, kein Pulsieren). Highscore und Link-Button exakt gleich breit (`box-sizing:border-box`). Mehr Platz für START DRÜCKEN. Punktekasten im Spiel größer. Steuer- und Start-Hinweise kleiner (12 px).
- **Titel und Banner-Streifen (27.11.2026):** Hauptmenü-Titel als Pixel-Typo wie die Spielmeldungen (`drawTitle`, Canvas `#titlePix`): SCHRAUBI blau-weiß (`tBlue`), RUSH gelb (`tGold`). Banner-Streifen mit drehendem Strahlenkranz wie im Hauptmenü, rot oder blau je nach Meldung.
- **Hauptmenü-Schraubi:** `sch[19]` (zwinkernd, Faust hoch) statt `sch[20]`. Bild 20 (Jubel) hat ein fehlerhaftes linkes Auge und muss in der Pixel-Werkstatt neu gemacht werden. BESIEGT!-Banner mit goldenem Strahlenkranz.
- **Power-ups, Texte, Tutorial (27.11.2026):** Power-ups seltener (Mindestabstände TufLok® 6500, MTCON 8500, Kalender 8000, Herz 9000). Texte zu Power-ups, Checkpoint („Prozesssicher!“) und SmartBin („Nachschub!“) nur noch im Tutorial (`inTut`). Tutorial um 350 länger (`TUT_LEN` 4910) mit voller SmartBin (Bonus) und Checkpoint samt Hinweis. Alle Meldungen einfarbig in der Farbe des auslösenden Objekts (`TXT`), dunkle Kontur mit Schatten, vor dem Spielfeld gezeichnet.
- **Tutorial-Texte und Kalender (27.11.2026):** Power-ups noch seltener (TufLok® 10000, MTCON 13000, Kalender 12000, Herz 13500). Kalender im Tutorial (`TUT_LEN` 5310). Erklär-Hinweise: „SmartBin versorgt dich mit Nachschub“, „Prozesssicherheit sichert Qualität“, „Schraubensicherung macht dich unverwundbar“, „Powerelemente ermöglichen Energieattacken“, „Kalender für besseres Zeitmanagement“. Herz bleibt ohne Tutorial.
- **Tutorial ohne Produktnamen:** TufLok® und MTCON werden in Spieltexten nicht mehr genannt („Schraubensicherung …“, „Powerelement …“). Checkpoint-Hinweis: „Prozesssicherheit für anhaltende Qualität“.
- **Tutorial-Hinweise gekürzt:** Power-ups nur „[Name] einsammeln!“ (Schraubensicherung, Powerelement, Kalender), danach der Erklärsatz. Keine Hinweise für Gegner und Abgründe; leerer Hinweis `hint(x,'')` blendet den Kasten aus. Blitz-Hinweis neutral „Blitz schießen!“.
- **Highscore-Eingabe mobil:** Namensfeld mindestens 16 px groß und `maximum-scale=1`, damit das iPhone beim Tippen nicht heranzoomt; nach der Eingabe wird die Ansicht zurückgesetzt.
- **Tutorial nach Tests (27.11.2026):** Tempo 60 statt 80 (`TUT_SPEED`). Hinweise erscheinen der Reihe nach und bleiben je mindestens 3,5 s (`HINT_MIN`, `L.hintIdx`). Kurztexte (max. ca. 25 Zeichen): „Spring auf die SmartBin!“, „SmartBin = Nachschub!“, „Spring auf Gegner!“ (Ausnahme beim ersten Rost), „Tropfen meiden: Rost!“, „Checkpoint: Prozesssicher!“, „Schraubensicherung einsammeln!“, „Jetzt unverwundbar!“, „Powerelement einsammeln!“, „Jetzt mit Energieattacke!“, „Blitz schießen!“, „Kalender einsammeln!“, „Mehr Zeit!“, „Jetzt wird es ernst!“.
- **Tutorial im festen Tempo:** Im Tutorial folgt das Bild Schraubi nicht, Schraubi kann höchstens bis 45 % der Bildbreite laufen (`tutRun`). Erst danach kann er wieder vorauslaufen. Hinweise: „Spring über Hindernisse!“, „Grüner SmartBin: Nachschub!“ (volle SmartBin hat grüne Anzeige), Energieattacke-Hinweis gestrichen, direkt „A: Blitz schießen!“.

### Stand 28.11.2026: dritter Boss Leadinator, Klickfeen, Zone Messestand
- **Sprites (Fuerst_Reichweite_Paket.zip, Pixeldichte 80/48, in `PXW_SPRITES`):** `SPR.fuerst[0..11]` (0/1 stehen/atmen, 2/3 laufen, 4 Katalog holen, 5 Wurf, 6 Kampagne laden, 7 Kampagne los, 8 Sprung, 9 Treffer, 10 Wut, 11 besiegt), `SPR.ffx.catalog[0..3]` (0–2 Flug, 3 Papierwolke), `SPR.fairy[0..7]` (0–3 Flug, 4–7 Zerplatzen). Figuren auf Körpermitte zentriert, unten bündig; Boss blickt nach rechts (wird gespiegelt), Klickfee blickt nach links (nie spiegeln).
- **Zone 4 Messestand (`HALL_KEYS[4]='messe'`):** Messestand und Marketing-Studio im Wechsel, Kacheln 563 × 315 wie das Büro (Bodenlinie 262, Fenster transparent, Magenta-Saum entsättigt). Nur über die Boss-Ankündigung erreichbar (Zonenhalt), danach weiter ab Wareneingang. Inhalte wie im Büro (SmartBins, Plattformen, Büromitarbeiterinnen, keine Tropfen). Arena immer der Messestand (`BOSS_ROOM.fuerst`), freie Fläche ohne Rost-Plattformen wie bei Kalkulon.
- **Boss-Wechsel:** `BOSS_KINDS` rost/kostula/fuerst, nie zweimal derselbe; der nächste zufällig aus den beiden anderen (`rollBoss`).
- **Leadinator (`updateFuerst`, `drawFuerst`):** 14 LP (Sprung 2, Blitz 1), Hitbox 78 × 126. Läuft auf Schraubi zu, springt gelegentlich. Katalogwurf: Bild 4 (0,5 s) → 5, Katalog im Bogen wie Kalkulons Schneeball, Treffer −100 Punkte „Streuverluste!“, Papierwolke bei Treffer und am Boden. Kampagnenstart: Bild 6 (0,6 s) → 7, 3–4 Klickfeen ab rechtem Bildrand, abwechselnd hoch/tief. Wut ab 7 LP: einmal Bild 10 für 1 s mit „Rebranding!“, danach kürzere Pausen. Boss-Leiste Umhang-Beige, in Wut Schal-Rot; Name in Stil `info`.
- **Klickfeen (`makeFairy`, `killFairy`, `drawFairy`):** Ersetzen die Bodenminions, solange Leadinator der nächste Boss ist. Warten rechts außerhalb, fliegen ab dem rechten Bildrand mit 1,6 × Bildtempo nach links. Tief = Fußhöhe (springen), hoch = Kopfhöhe (ducken, am Handy überspringen). Hitbox 26 × 20. Berührung = Treffer; Draufspringen oder Blitz: Zerplatzen, +50 (mit Schutzschild +100).
- **Standard-Meldung:** `addText(…, TXT.std, true)` = weiß mit Bossard-blauer Kontur (für „Streuverluste!“, „Rebranding!“).
- **Tutorial ohne unsichtbare Wand (28.11.2026):** Schraubi kann sich im ganzen Bild bewegen; nur der rechte Bildrand begrenzt, damit er den Bildlauf nicht anschiebt (`tutRun`). Hinweise richten sich nach dem Bildlauf (`camX+W*0,45`), nicht nach Schraubis Position.
- **Tutorial in Grundtempo (28.11.2026):** `TUT_SPEED = SPEED0` (langsamste Spielstufe, 150). Tutorial neu verteilt (`TUT_LEN` 6620, Abgründe bei 1350–1450 und 3900–4000, nicht unter Säulen), Hinweise im Abstand von ~470, `HINT_MIN` 3 s; Dauer ca. 44 s.
- **Klickfeen langsamer:** auf dem Bildschirm 1,6 × Bildtempo (vorher 2,6 ×, weil der Bildlauf dazukam).
- **Klickfeen 28.11.2026 (2):** auf dem Bildschirm 1,2 × Bildtempo; 20 % größer gezeichnet (`FAIRY_K` 1,2), Hitbox 31 × 20 (Höhe unverändert wegen Ducken).
- **Mitarbeiter-Bewegung:** Laufbilder nur, wenn sie sich wirklich bewegen, Schrittfolge passend zur Strecke (`e.ph`); am Ende ihres Bereichs stehen sie mit Bild 0 und schauen zu Schraubi (`e.face`); Zugreifen (Bild 4) nur im Lauf. Es fehlt ein eigenes Standbild (Bild 0 ist ein Laufbild).
- **Mitarbeiter als Minions (28.11.2026):** immer in Bewegung. Bereich = ganzes Bodenstück (`addWorker`), verfolgen Schraubi bis an den Rand, drehen dort kurz ab (`turnT`) und kommen zurück; direkt bei Schraubi laufen sie durch statt zu zappeln. Klickfeen 25 % größer (`FAIRY_K` 1,25, Hitbox 32 × 20).
- **Klickfeen (3):** 40 % größer (`FAIRY_K` 1,4, Hitbox 36 × 20), auf dem Bildschirm 1,1 × Bildtempo. Kampagne des Leadinators: Feen starten nacheinander (0,38 s) am Leadinator und fliegen in seine Blickrichtung (`e.dir`, nach rechts gespiegelt).
- **Paket 28.11.2026, 12:25 Uhr (kompakte Boss-Fassung):** `SPR.fuerst` neu (Stehen 100 × 128 px wie Kalkulon, Besiegt 129 × 39 flach), Messestand-Kachel neu (größere Kopfblende mit Bossard-Logo über den Fenstern bleibt erhalten, kein Lager-Dach darüber). Katalog, Klickfee und Marketing-Studio unverändert. Hitbox wie Kalkulon 76 × 112. Besiegt: liegt sofort flach mit unterster Zeile auf der Bodenoberkante, keine Fallgeschwindigkeit, kein Wackeln (`B.flat`).
- **Größen 28.11.2026 (4):** Klickfeen `FAIRY_K` 1,55 (Hitbox 40 × 20), Leadinator `FUERST_K` 1,1 (Hitbox 84 × 123).
- **Abgleich mit „Fürst Reichweite – Übergabe für Claude Code.md“ (28.11.2026):** Kampagne: Klickfeen starten an der 360°-Kamera vorn am Selfie-Stick (Bild 7, ca. 59 vor und 55 über dem Fuß) und gleiten auf ihre Flughöhe (`e.yc`). Katalog-Hitbox 20 × 20 wie der Schneeball.
- **Messe-Kacheln aus den Magnific-Originalen** (TdOFiWPVNR 2752 × 1536, rg8Zzs7xtc 1376 × 768) statt der 1024-px-Vorschauen geschnitten; Bodenlinie 262.
- **Montagemitarbeiter neu gehen (28.11.2026, Montagemitarbeiter_gehen_neu.zip):** `SPR.worker[0..3]` = Montagemitarbeiter_01…04_gehen (64 × 96, Fassung ohne dunklen Fleck am Bein), `worker[4]` Greifen und `worker[5]` Besiegt unverändert. Auf und Ab steckt in den Bildern (2 und 4 sind 3 px höher), keine zusätzliche Y-Bewegung. Bildwechsel nach Strecke: `WORKER_STEP` 14 Welteinheiten je Bild (gemessen: aufgesetzter Fuß wandert im Mittel 15 Bildpunkte je Bild), Stillstand = Bild 0. **Bei einem Neuschnitt mit `gegner_cut.py` die vier Gehen-Bilder nicht überschreiben.**
- **Keine Büromitarbeiterin mehr:** in allen Zonen nur Montagemitarbeiter (`officeFor` immer false). `SPR.office` bleibt eingebettet, wird aber nicht genutzt.
- **Boss-Testumgebung:** Code in `index.html` (`BT`, `btStart`, `btShow`), nur aktiv mit `window.BOSS_TEST=true`. Test-Kopie = `index.html` mit dieser einen Zeile am Anfang des Skripts (eigenes Artefakt „Schraubi Rush Boss-Test“). Boss-Wahl (Ferox, Kalkulon, Leadinator), Optionen Unendlich Leben, Powerelement dauerhaft, Wut-Phase sofort; Start direkt vor der Arena in der Boss-Zone; kein Highscore; Knopf „BOSS-WAHL“ oben.

### Stand 29.11.2026: Leadinator, Paket 14:50 Uhr (Laufzyklus mit 3 Bildern)
- **Neuschnitt aus Magnific-Originalen:** Alle Leadinator-, Katalog- und Klickfee-Bilder mit den Paket-Skripten (`marketing_cut.py` → `besiegt_flach.py` → `gang_neu.py`) aus den 2048-px-PNG-Originalen geschnitten (79uV0lWJAL, MBPxBJvDCm, ovRjrdb829, SyfcYl5Ub8, Bh3xUmAoQR, jUtAT3pLD0, ovRxwkS829, lJvnDArgv9). Vorgehen: Original mit BOX auf 1024 × 1024 verkleinern (die Skripte sind auf 1024-px-Bogen eingestellt), dann Skripte unverändert. Einzige Korrektur: in `marketing_cut.py` `s_boss=128/idle.height` statt 147 (Stehen 128 px laut Übergabe). Ergebnis bis auf 1–2 px gleich groß wie das Paket, sauberer (keine JPEG-Spuren).
- **`SPR.fuerst[0..12]`:** 13 Bilder, Laufzyklus `FUERST_WALK=[2,3,12]` ohne Stehen-Bild dazwischen, Bildwechsel nach Strecke (`FUERST_STEP` = 13 Bildpunkte ≈ 12,9 Welteinheiten), Lauftempo 86 (≈ 150 ms je Bild), in Wut 120. Stehen/Atmen 0/1 nur im Stand.
- **Kampagne:** Klickfeen starten wieder am Bildschirmrand, und zwar hinter dem Leadinator, und fliegen in seine Blickrichtung auf Schraubi zu (mehr Zeit zum Reagieren). Nacheinander im Abstand von 0,38 s.
- **Klickfeen-Tempo:** auf dem Bildschirm 1,4 × Weltgeschwindigkeit (`FAIRY_SPEED`), im Bosskampf gleich schnell wie davor (Tempo beim Kampfstart gemerkt, `L.fightSp`).
- **Kampagne und Flughöhen (29.11.2026, 2):** Leadinator bleibt während der Kampagne stehen (erst Bild 7, dann Stehen/Atmen), bis alle Kampagnen-Feen (`e.camp`) weg sind. 2 Feen, nach dem Rebranding 3. Zwei Flughöhen überall (Spielwelt und Bosskampf): tief 4–24 über dem Boden (drüber oder drauf springen), hoch 84–118 (`FAIRY_HH` 34): stehend fliegt sie über Schraubi hinweg, jeder Sprung führt mitten hinein (voller Sprung hebt die Füße ~129). Ducken ist dafür nicht mehr nötig.

### Stand 29.11.2026, abends: Leadinator v2 und Klickfee v2 (Paket v2, 21:25 Uhr)
- **Neuschnitt:** `fuerst2_cut.py` aus dem Paket, aus den Magnific-Originalen (N2Kqe496D9, WDwgfYYcXe, jUtoAjDLD0, VXy7HXtMMU, LwmIiuiswO, 8aZilEzIrU, nVSsaTaYQD, tCARLEhmZJ); das Skript verkleinert selbst mit BOX auf 1024 px Breite, nur die Dateinamen in `SRC` angepasst. Ergebnis bis auf 1–3 px wie das Paket.
- **`SPR.fuerst[0..13]`:** 14 Bilder, neu Index 13 = Laufen 4. Laufzyklus `FUERST_WALK=[2,3,12,13]`, Bildwechsel nach Weg `FUERST_WALK_PX=[12,37,12,37]` Bildpunkte (× 0,9 × 1,1), `fuerstWalkFrame(B.wd)`. Bild 5 (Katalogwurf) zeigt nur die leere Hand.
- **`SPR.fairy[0..7]`:** in Spielgröße (Fliegen 01–04 auf gemeinsamer Leinwand 100 × 84), `FAIRY_K=1` (1:1). Bildmitte auf die Mitte der Flugbahn. Hinweis: Auf der tiefen Bahn (Mitte 14 über dem Boden) reichen Stift und Beine ca. 17 Einheiten unter die Bodenkante; Flügel bleiben oben.
- **Flughöhen neu (30.11.2026):** tief 23–43 über dem Boden (Fee fliegt knapp über dem Boden, Stift und Füße ca. 2 darüber; drüber oder drauf springen), hoch 103–137 (stehend frei, jeder Sprung trifft). Draufspringen zerplatzt nur die tiefe Fee; die hohe kann man nur mit dem Blitz (oder Schutzschild) besiegen.
- **Laufzyklus Leadinator v2:** Bild 14 (Laufen 4) zeigt dasselbe Standbein wie Bild 04 (nahes Bein steht, fernes schwingt). Für einen sauberen Wechsel fehlt ein Durchschwing-Bild, in dem das ferne Bein steht und das nahe vorbeischwingt. Reihenfolge [2,3,12,13] unverändert, bis ein korrigiertes Bild geliefert wird.
- **Laufzyklus Leadinator, Reihenfolge getauscht (30.11.2026, Wunsch Markus):** `FUERST_WALK=[2,3,13,12]` (03 → 04 → 14 → 13), Weg je Bild `[12,37,37,12]`. Übergangslösung, bis ein Durchschwing-Bild mit fernem Standbein geliefert wird (Prompt in `Prompt-Leadinator-Laufbild-14.md`).

### Stand 03.12.2026: Umbau nach „Anweisungen_Schraubi_Rush.docx“ (Spielwelt.zip, Gegner.zip)
- **Neue Hallen:** `SPR.hall` = `we` (4), `lager` (5), `montage` (4), `buero` (4), `marketing` (3, auf ca. 76 % Sättigung entsättigt), `boss` [Montage 5, Büro 4, Marketing 2]; neuer Wald und neue Säule (103 × 522). Kachel 563 × 315, Bodenlinie 262 wie bisher. Die alte Zone „Messestand“ gibt es nicht mehr.
- **Weltablauf (`WORLD_KEYS`, `planStart`, `planExtend`, `planTile`, `planAfterBoss`):** Plan je Hallenkachel `L.plan[k]={z,v}`. Jeder Lauf: Wareneingang (deckt auch das Tutorial ab) → Lager → Welt des nächsten Bosses (`BOSS_WORLD`: Ferox Montage, Kalkulon Büro, Leadinator Marketing) → Arena (`BOSS_TILE`). Je Welt mindestens 6 Kacheln (`WORLD_TILES`), alle Varianten in zufälliger Reihenfolge mindestens einmal, nie dasselbe Bild doppelt. Nach dem Sieg zufällig Wareneingang/Lager, dann die Welt des nächsten Bosses. ACHTUNG-Banner beim Betreten der Boss-Welt (`L.bossStartX`), Arena am Ende der Boss-Welt (`L.bossEndX`). Der alte Punkte-Auslöser (`nextBoss`) und das Zonensystem (`zmap`, `zoneAt`, `scheduleZone`) sind entfernt.
- **Gegner je Welt:** Wareneingang nur Montagemitarbeiter; Montage Rostklumpen, Büro Eiswürfel (`makeIce`, Hitbox 44 × 40), Marketing Marketing-Feen, Lager die Minions des nächsten Bosses. Mitarbeiter zusätzlich. Nie zwei Mitarbeiter hintereinander ohne Hindernis (Palette, SmartBin, Förderband) oder Abgrund dazwischen (`workerRule`, `pitBetween`); im Abschnitt „workers“ steht dafür eine Palette zwischen zwei Mitarbeitern. Das Tutorial (Wareneingang) behält seine zwei Rostklumpen zum Üben.
- **Minion-Bilder:** `SPR.rust`, `SPR.ice`, `SPR.fairy` je [Gehen 1, Gehen 2, Besiegt]. Fee blickt nach rechts und wird beim Flug nach links gespiegelt; Flugbahnen und Tempo wie bisher.
- **Bosse (`BDEF`, `SPR.bs[kind]` mit idle/walk/throw/beam/summon/jump/hit/wut/dead/rage, Effekte `SPR.bfx`):** gemeinsamer Ablauf Idle → Gehen → kurz Idle (`BOSS_IDLE_PRE` 0,3 s) → Angriff → Idle. Ferox: Wurf (Rostkugel, Korrosion) und Sprung. Kalkulon: Eis-Beam (`kosSpear`, friert ein), Schneeball (−200), Sprung. Leadinator: Katalogwurf (−100, Papierwolke), Beschwörung (2 Feen, im Wutmodus 3, Abstand `SUMMON_GAP` 0,76 s, er wartet, bis alle weg sind), Sprung; schwebt, Bild liegt auf der Grundlinie, 10 % größer. Wurfbilder-Dauer `THROW_T`. Treffer: kurz weiß, dann Treffer-Bild (`B.hitT`). Besiegt: liegt sofort flach.
- **Atmen:** Bosse werden abwechselnd minimal gestreckt/gestaucht, unten bündig (Grundlinie bleibt).
- **Wutmodus (ab halber Energie):** 1,2 s Wut-Bild, Boss zittert, Schrei „Wroa“ (`wroaSound`, je Boss andere Tonlage), danach bleibt er rötlich (`redOf`) und die Wutanzeige pulsiert in zwei Größen auf Kopfhöhe. Leadinator ruft weiter „Rebranding!“.
- **Landung nach Sprung:** Spielwelt zittert (`shake` 0,4) bei allen Bossen.
- **Arena:** jede Arena hat eine niedrige, schwebende Plattform (y 385, `bossPlat`), beim Ferox rostig; die hohe Plattform ist entfallen.
- **SmartBin:** Bonus-SmartBin wird beim Draufspringen kurz gestaucht (`s.sqT`) und macht „ka-tching“ (`kachingSound`).
- **Nicht genutzt (laut Projektinhaber):** „but theres no …“, „icicles punch out“, „just some ice“, „less shine on armor“. „magnific-seperate-top-right“ = Eiswürfel Gehen 2.
- Behoben: Text-Kontur der Meldungen war durch einen Kommentar verschluckt.

### Stand 03.12.2026, Anpassungen nach Test
- **Wareneingang:** Wareneingang- und Lagerbilder im Wechsel (`worldBlock(0)`, Lagerkacheln mit `key:'lager'`, zählen aber als Wareneingang). Nie zwei Wareneingang-Bilder hintereinander, Lager auch zweimal. Danach die Welt Lager wie bisher.
- **SmartBin:** sofort flach (0,05 s), dann einmal kurz nachfedern (`BIN_SQ` 0,3 s); dazu „ka-tching“ und dumpfer Knall wie die Boss-Landung (`rustSlam`).
- **Wutmodus:** Rotfärbung und Wutanzeige nur beim Übergang (1,2 s), danach normale Farbe.
- **Checkpoint:** immer das Bild ohne Häkchen (`SPR.sfa[0]`, kein Versatz mehr); erreicht = grüner Bildschirm mit selbst gesetztem Pixel-Häkchen (`cpOnImg`, `CP_TICK`). `SPR.sfa[1]` wird nicht mehr genutzt.
- **Boss-Sounds einheitlich (`bossSound`):** Wurf `boss_throw`, Beam `boss_beam` (Woosh), Beschwörung `boss_summon` (Zauber), Aufprall der Wurfgeschosse `boss_impact`; Absprung `rustJump`, Landung `rustSlam` (dumpfer Knall) für alle. Leadinator: Düsen-Dauerton beim Gehen und Springen (`Loops.jet`, Lautstärke .06).
- **Kalkulons Eis-Beam:** nur noch eine Höhe, aus der Hand (63 über dem Boden, `BEAM_HAND`): springen oder ducken. Bild doppelt so groß (`BEAM_K` 2), Hitbox 80 × 16.
- **Aufprall-Bilder** (Rost, Schnee, Papier) alle gleich hoch (`PUFF_H` 50), ohne Wachsen.

### Stand 03.12.2026, Töne und Feinschliff
- **Boss-Angriffstöne lauter** (Wurf .42, Beam .42, Beschwörung .2, Aufprall .38). **Düsen von Leadinator** nur dezent (Lautstärke .014).
- **Beam-Ton** wie Schraubis Blitz: Phaser von hoch nach tief mit Flattern plus knisternde Entladung, etwas länger.
- **Kalkulons Eis-Beam** 10 % kleiner (`BEAM_K` 1,8, Hitbox 72 × 14).
- **Aufprall-Bilder** wachsen wieder: Grundhöhe `PUFF_H` 46, wachsen von 70 % auf eine je Aufprall zufällige Endgröße 95–140 % (`mx`).
- **Minion-Bewegungston** (`stepSound`, dezent, Lautstärke nach Abstand): Rostklumpen schmatzt, Eiswürfel klirrt, Marketing-Fee flattert, Mitarbeiter tritt auf. Immer nur der nächste sichtbare Minion, alle 0,3–0,38 s (`L.stepT`).
- **Lande-Ton für Schraubi** (`landSound`) als Gegenstück zum Sprung, Lautstärke nach Fallhöhe.
- **Power-up eingesammelt:** „Wahoo!“-artige Retro-Stimme (`wahooSound`, zwei Silben über Formant-Filter) plus das bisherige Arpeggio.
- **Säule:** wieder das bisherige, schmale Bild (52 × 522) statt der neuen 103 px breiten Fassung.

### Stand 03.12.2026, Töne (2) und Beschwörung
- **„Wahoo!“ gestrichen:** Power-ups wieder nur mit dem bisherigen Arpeggio (`powerupSound`).
- **Checkpoint-Ton „Check!“** (`checkSound`): zwei kurze, helle Rechteck-Töne aufwärts mit kleinem Echo. „TEMPO STEIGT!“ behält den alten `cp`-Ton.
- **Düsen von Leadinator:** Lautstärke .005, nur beim Gehen (tatsächliche Bewegung) und Springen, blendet in ca. 0,1 s aus. Fehler behoben: das Flattern hing am Ausgang und war deshalb auch im Stand noch hörbar.
- **Beschwörung kürzer:** Leadinator steht nach der Beschwörung nur noch, bis die letzte Fee losgeflogen ist (2 Feen 1,1 s, 3 Feen 1,8 s), dann 0,5 s Idle und weiter.

### Stand 03.12.2026, Bosse schneller und schwerer
- **Leadinator** nicht mehr 10 % größer: `k` 1,0 (wie Kalkulon), Hitbox 80 × 112 (vorher 84 × 123), damit man über ihn springen kann.
- **Feen 10 % kleiner:** `FAIRY_K` 0,9, Hitbox 36 × 18 (hoch 36 × 31).
- **Bosse schneller:** Laufen Ferox 95/145, Kalkulon 85/135, Leadinator 105/140 (normal/Wut); Pause nach Angriff/Landung `BOSS_REST` 0,75 / 0,45 s; kurzes Idle vor dem Angriff 0,18 s; Gehen 0,6–1,1 s; Ausholen kürzer (`THROW_T`, Beam 0,5 + 0,35 s, Beschwörung 0,45 s).
- **Kein Dauer-Draufhüpfen mehr:** Sprungtreffer zählt nur von oben, wenn der Boss nicht gerade hochspringt. Danach prallt Schraubi seitlich ab (`P.kbT` 0,3 s ohne Steuerung), der Boss weicht am Boden schnell zur Seite aus (`dodge`, 0,38 s, Laufbilder) und greift sofort an. Während der Unverwundbarkeit schüttelt der Boss Schraubi ab statt getroffen zu werden. Springt der Boss von unten gegen Schraubi, wird Schraubi verletzt (vorher Treffer für Schraubi). Abwehr nach oben: schwebt Schraubi direkt über dem Boss, springt er nach 0,22 s (Wut 0,12 s) entgegen (`B.aaT`). Test mit perfekt folgendem Spieler: 3–4 Treffer, aber 3–5 Verletzungen in 12 s.
- **Vereisen** länger: 1,9 s statt 1,5 s.

### Stand 03.12.2026, Ausweichen, Feen, Boss-Musik
- **Ausweichen nach Sprungtreffer kürzer:** nur noch ein kleiner Rutscher: 200 Tempo für 0,12 s (`BOSS_DODGE`), ca. 24 Einheiten. Doppelte Sprünge direkt hintereinander zählen weiter nicht (Boss nach Sprungtreffer 1 s unverwundbar, schüttelt Schraubi ab).
- **Abwehr nach oben gestrichen** (`B.aaT` entfernt). Weiter gilt: Treffer nur von oben, Abprallen, Abschütteln während der Unverwundbarkeit.
- **Power-up in der Arena (korrigiert):** läuft aus der Arena hinaus; die Arena-Tore (`t:'gate'`) halten Power-ups nicht auf, kein Hin und Her.
- **Wutanzeige am Hinterkopf:** gegen die Blickrichtung versetzt (`-B.face*w*.12`, näher zur Kopfmitte), verdeckt nicht mehr das Gesicht.
- **Feen nochmals 10 % kleiner:** `FAIRY_K` 0,81, Hitbox 32 × 16 (hoch 32 × 28).
- **Boss-Musik:** böser Retro-Metal (`TRACKS.boss.metal`, `metalStep`, `mGtr`): E-Phrygisch, 172 BPM, verzerrte Sägezahn-Powerchords mit Palm-Mute-Chugs, lang ausklingende Akkorde im vierten Takt, Doublebass am Taktende, Snare auf 3, Lead ab Takt 3, Becken je Durchlauf.

### Stand 03.12.2026, Bosskampf wie im Boss-Test, Würfe nach vorn
- **Bosse im Spiel gleich schwer wie im Boss-Test:** Boss-Werte hängen nicht vom Spieltempo ab. Einziger Unterschied waren die Feen der Beschwörung (Tempo vom Kampfstart, `L.fightSp`). Jetzt fliegen Feen im Bosskampf immer im Grundtempo (`SPEED0`), wie im Boss-Test. In der Spielwelt werden sie weiter mit dem Tempo schneller.
- **Würfe immer in Blickrichtung** (alle Bosse, `bossRelease`): steht Schraubi hinter dem Boss, fliegt das Geschoss kurz nach vorn (mindestens 90 Tempo, je weiterem Geschoss +60) statt nach hinten.
- **Umdrehen vor dem Angriff:** Vor Wurf, Eis-Beam und Beschwörung dreht sich der Boss zu Schraubi um (`B.face` beim Auslösen), damit Angriffe nie ins Leere nach hinten gehen.
- **Beta und `main`:** Stand vom 03.12.2026 in die Beta-Version übernommen und in `main` zusammengeführt.

### Stand 04.12.2026, hohe Feen zerstörbar
- **Draufspringen zerstört jede Fee:** auch die hohe Fee platzt, wenn Schraubi von oben auf sie springt (z. B. von der Plattform im Bosskampf). Von unten oder seitlich gibt es weiter Schaden; vom Boden aus erreicht ein Sprung die Oberkante der hohen Fee praktisch nicht.
- **Kein Hochspringen in Schraubi (alle Bosse):** Abprallen und Durchspringen wieder entfernt, Kontaktregeln wie vorher. Stattdessen springt der Boss nicht ab, solange Schraubi in seiner Nähe in der Luft ist (waagrecht weniger als halbe Bossbreite + 140, `bossAttack`); er nimmt dann seinen ersten anderen Angriff (Wurf). Ursache war vor allem der sofortige Gegenangriff nach dem Ausweichen, der oft ein Sprung genau unter Schraubi war.

### Stand 10.12.2026, Kontrast, Tempo, Decke
- **Hintergrund ruhiger:** Hallen, Säulen und Decke werden um 70 % entsättigt (`BG_DESAT`, Überblendung „saturation“) und leicht kühl abgedunkelt (`BG_DARK` #bfc3ca, „multiply“). Die frühere Aufhellung (`BG_LIGHT`, `BG_BRILL`) ist entfernt. Vordergrund (SmartBins, Paletten, Gegner, Schraubi) bleibt unverändert farbig und hebt sich dadurch ab.
- **Decke ohne Streifen:** Über den Hallenbildern wird nicht mehr die oberste Bildzeile gestreckt, sondern ein glatter Verlauf gezeichnet: oben dunkel (`CEIL_TOP`), unten Hallenwand-Grau (`CEIL_LOW`), läuft in 46 Bildpunkten weich ins Hallenbild aus. Ein Kabelkanal-Sprite für die Kante kann später ergänzt werden.
- **Tempo später und langsamer:** Nach dem Tutorial erst 3000 Einheiten Grundtempo (`TEMPO_GRACE`), danach steigt das Tempo halb so schnell wie vorher (`TEMPO_RATE` .013 statt .026). Erste „TEMPO STEIGT!“-Meldung ca. 6500 Einheiten nach dem Tutorial (vorher ca. 1700), Stufen etwa doppelt so weit auseinander.

### Stand 10.12.2026, Bossnamen und Arena-Säulen
- **Neue Bossnamen (nur Anzeige, `BOSSNAME`):** Rostbaron → „Ferox“, Graf Kostula → „Kalkulon“, Fürst Reichweite → „Leadinator“. Gilt für Ankündigung (ACHTUNG! … NAHT!), Kampf-Banner, Boss-Leiste, BESIEGT!-Meldung und die Boss-Wahl im Boss-Test. Interne Schlüssel (`rost`, `kostula`, `fuerst`, `SPR.fuerst`, `rollBoss` usw.) und Code-Kommentare bleiben unverändert. Alle Notizen und Projektdateien sind auf die neuen Namen umgestellt; Original-Dateinamen der Pakete (z. B. Fuerst_Reichweite_Paket.zip, „Fürst Reichweite – Übergabe für Claude Code.md“) bleiben.
- **Arena-Grenzen als Säulen:** Die gestreiften Trennwände (`t:'gate'`) werden jetzt mit dem Säulen-Sprite gezeichnet, gespiegelt wie im Hintergrund, vom Boden bis zur Decke, mit Bossard-Dunkelblau deutlich abgedunkelt (`gatePillar`, `GATE_DARK` rgba(0,16,42,.62)). Kollision unverändert.

### Stand 16.12.2026, Schonfrist im Bosskampf, Boss-Glossar
- **Schonfrist (`BOSS_GRACE` 2 s, `L.bossGrace`):** In den ersten 2 Sekunden nach Kampfbeginn kostet eine Boss-Berührung kein Leben. Schraubi prallt stattdessen zurück (`P.kbT` 0,3 s, 380 Tempo) und blinkt (`P.inv` 0,8 s). Grund: Testspieler rannten bei hohem Tempo direkt in den Boss. Gilt nur für Berührung, nicht für Geschosse.
- **Boss-Glossar im Startmenü (`GLOSS`, `glShow`, `glFlip`):** ←/→ (mobil Steuerkreuz) blättert Top 10 → Ferox → Kalkulon → Leadinator → Top 10; Top 10 ist Standardseite (beim Zurück ins Menü). Je Boss eine Seite: Stehen-Pose groß (`SPR_SRC.bs[kind].idle[0]`, unverändert), Name als Pixel-Typo im Standard-Meldungsdesign (`PIX_STYLES.std`: weiß, Kontur #007ac3), Text am Rechner lang, mobil kurz (`isTouch`). Leertaste/START startet von jeder Seite. Annahmen bis zur Entscheidung: alle Bosse sofort sichtbar, nur Deutsch.
