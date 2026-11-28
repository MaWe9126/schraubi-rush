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
- **Eisblock-Ablauf (Graf Kostula):** Schraubi zeichnen, dann `kfx.ice` halbtransparent darüber (mittig, unten bündig) → in den letzten 0,45 s `kfx.icecrack`, zitternd → `kfx.icebreak` mittig über Schraubi (0,3 s) → `kfx.puff2` an den Füßen (0,35 s).
- **Besiegt-Bilder (27.11.2026, reine Seitenansicht):** `boss[7]` 160 × 91, `worker[5]` 137 × 47, `office[5]` 125 × 42, `ice[2]` 69 × 22, aus den Magnific-Originalen XmitLCTBfo, LwmUWSgswO, huzE7QnvqL, jUtSYN3LD0. Unterste Bildzeile = Bodenkontakt, kein Y-Versatz. Bei einem Neuschnitt mit `gegner_cut.py` diese vier nicht überschreiben.
- **Power-up-Effekte (im Code gezeichnet, keine Sprites):** TufLok® = blaue, runde Energieblase um Schraubi (`drawShield`), MTCON = gelbes Energiefeld hinter Schraubi, Schein plus fein gezackte Energie, die vom Fuß aus nach oben fächert, dazu Funken (`drawAura`); beide flackern in der letzten 1,5 s. Lassen sich später durch Sprites ersetzen.
- **Trefferanzeige:** Schraubi, Gegner und Bosse werden bei Treffern 0,16 s ganz weiß und zittern (`FLASH`, `whiteOf`, `jit`). Boss-Leiste ploppt bei Treffern kurz auf und zittert, verlorene Energie wird kurz als weißer Balken gezeigt (`B.hpLag`). Graf Kostulas Wut-Farbe der Leiste ist dafür blau statt weiß.
- **Power-up-Töne:** TufLok®-Schild tiefes Brummen, MTCON summendes Elektro-Sirren als Dauerton nur solange aktiv (`Loops`, `updateLoops`); MTCON-Blitz zusätzlich mit knisternder Entladung (`zapSound`). Ton-aus schaltet beide ab.
- **Schieben:** Wird Schraubi vom linken Bildrand geschoben, dreht er sich nach links und zeigt das Schieben-Bild gegen den Bildlauf.
- **Lautstärke:** Power-up-Dauertöne und Blitz-Entladung am 27.11.2026 halbiert. Graf Kostula: Eissplitter und Schneeball mit eisigem Klirren (`icySound`). Eingefroren kann Schraubi keinen Blitz schießen.
- **Rostbaron-Sounds:** Luftholen gurgelt, Spucken platscht, Absprung wuchtet, Landung dumpfer Aufprall (`rustSound`). MTCON-Sirren nochmals leiser (Lautstärke .011), Schild-Brummen unverändert (.08).
- **Banner und Boss-Leiste (90er-Arcade-Stil):** Statusmeldungen (Tutorial, ACHTUNG! Boss naht, Boss-Name + KAMPF!, BESIEGT!, TEMPO STEIGT! mit doppeltem Vorspul-Pfeil) kommen als Banner oben mittig (`banner`, `drawBanners`): krachen mit Zoom rein, zittern, fliegen nach links raus. Schrift ist echte Pixel-Typo: klein gezeichnet, in harte Pixel umgewandelt, mit Farbbändern, Kontur und Schatten (`pixelText`, `PIX_STYLES`). Boss-Leiste neu im selben Stil, segmentiert (`drawBossBar`). Die zweite Boss-Warnung entfällt.
- **Pixel-Schrift überall:** „Press Start 2P“ (SIL Open Font License 1.1) als woff2 eingebettet, gilt für Menüs, Tasten, Banner, Tutorial-Hinweise, Meldungen und Punkteanzeige. Canvas-Schriftgrößen sind dafür auf 62 % umgerechnet, Banner-Text wird auf dem 8-Pixel-Raster der Schrift gezeichnet. Hauptmenü heroisch: drehender Strahlenkranz, Titel mit Pixel-Extrusion und Einschlag-Animation, RUSH pulsierend in Gelb, Highscore im Arcade-Rahmen.
- **Hauptmenü-Link:** Untertitel entfernt; darunter gelber Link-Button „Mehr aus Schraubis Welt der Verbindungstechnik ↗“ zu https://www.bossard.com/de-de/ (neuer Tab, startet das Spiel beim Antippen nicht). Tutorial-Hinweise weiß auf dunklem Kasten mit gelbem Rahmen, umbrochen. TEMPO-STEIGT-Banner am Handy kleiner.
- **27.11.2026, Feinschliff:** Tutorial-Hinweise fest in der Bildmitte. Start-Hinweis und Steuerungskarte im selben Kasten-Stil (`hintBox`). Punktezahlen in Münzfarben (`COIN_SILVER` für Silbermutter, sonst `COIN_GOLD`). Link-Button kleiner unter dem Highscore.
- **Kästen einheitlich im Highscore-Stil** (dunkelblauer Grund, gelber Rahmen, dunkle Außenkante, Schatten): Hinweise, Steuerungskarte, Punkteanzeige, Pause, Spielende, Sieg. Link-Button so breit wie der Highscore. Titel „SCHRAUBIRUSH“ ohne Abstand. Graf Kostula besiegt: 8 Bildpunkte tiefer gezeichnet, Körper liegt auf dem Boden. „Support!“ in hellem Rot.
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

### Stand 28.11.2026: dritter Boss Fürst Reichweite, Klickfeen, Zone Messestand
- **Sprites (Fuerst_Reichweite_Paket.zip, Pixeldichte 80/48, in `PXW_SPRITES`):** `SPR.fuerst[0..11]` (0/1 stehen/atmen, 2/3 laufen, 4 Katalog holen, 5 Wurf, 6 Kampagne laden, 7 Kampagne los, 8 Sprung, 9 Treffer, 10 Wut, 11 besiegt), `SPR.ffx.catalog[0..3]` (0–2 Flug, 3 Papierwolke), `SPR.fairy[0..7]` (0–3 Flug, 4–7 Zerplatzen). Figuren auf Körpermitte zentriert, unten bündig; Boss blickt nach rechts (wird gespiegelt), Klickfee blickt nach links (nie spiegeln).
- **Zone 4 Messestand (`HALL_KEYS[4]='messe'`):** Messestand und Marketing-Studio im Wechsel, Kacheln 563 × 315 wie das Büro (Bodenlinie 262, Fenster transparent, Magenta-Saum entsättigt). Nur über die Boss-Ankündigung erreichbar (Zonenhalt), danach weiter ab Wareneingang. Inhalte wie im Büro (SmartBins, Plattformen, Büromitarbeiterinnen, keine Tropfen). Arena immer der Messestand (`BOSS_ROOM.fuerst`), freie Fläche ohne Rost-Plattformen wie bei Kostula.
- **Boss-Wechsel:** `BOSS_KINDS` rost/kostula/fuerst, nie zweimal derselbe; der nächste zufällig aus den beiden anderen (`rollBoss`).
- **Fürst Reichweite (`updateFuerst`, `drawFuerst`):** 14 LP (Sprung 2, Blitz 1), Hitbox 78 × 126. Läuft auf Schraubi zu, springt gelegentlich. Katalogwurf: Bild 4 (0,5 s) → 5, Katalog im Bogen wie Kostulas Schneeball, Treffer −100 Punkte „Streuverluste!“, Papierwolke bei Treffer und am Boden. Kampagnenstart: Bild 6 (0,6 s) → 7, 3–4 Klickfeen ab rechtem Bildrand, abwechselnd hoch/tief. Wut ab 7 LP: einmal Bild 10 für 1 s mit „Rebranding!“, danach kürzere Pausen. Boss-Leiste Umhang-Beige, in Wut Schal-Rot; Name in Stil `info`.
- **Klickfeen (`makeFairy`, `killFairy`, `drawFairy`):** Ersetzen die Bodenminions, solange Fürst Reichweite der nächste Boss ist. Warten rechts außerhalb, fliegen ab dem rechten Bildrand mit 1,6 × Bildtempo nach links. Tief = Fußhöhe (springen), hoch = Kopfhöhe (ducken, am Handy überspringen). Hitbox 26 × 20. Berührung = Treffer; Draufspringen oder Blitz: Zerplatzen, +50 (mit Schutzschild +100).
- **Standard-Meldung:** `addText(…, TXT.std, true)` = weiß mit Bossard-blauer Kontur (für „Streuverluste!“, „Rebranding!“).

