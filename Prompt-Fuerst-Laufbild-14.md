# Prompt: Fürst Reichweite – korrigiertes Laufbild 14 (Durchschwingen, anderes Standbein)

Für Claude Chat bzw. Magnific. Anhängen bzw. als Referenz verwenden:
- @img1 = FuerstReichweite_04_laufen_2.png (oder Zelle 2 aus LwmIiuiswO)
- @img2 = FuerstReichweite_03_laufen_1.png (Kontakt)
- optional die Gang-Vorlage ksBdyq216B (Gliederpuppe, 4 Phasen)

## Problem (kurz für den Chat)

Im Laufzyklus 03 → 04 → 13 → 14 steht in Bild 04 und in Bild 14 dasselbe Bein: das **nahe** (vordere, zum Betrachter zeigende) Bein steht senkrecht, das **ferne** schwingt. Für einen sauberen Wechsel braucht der zweite Schritt das Gegenstück: **fernes Bein steht, nahes Bein schwingt vorbei**. Sonst scheint immer dasselbe Bein zu stehen, und die Beine kreuzen sich falsch.

## Prompt für Magnific (Bildbearbeitung mit Referenz)

```
{
  "task": "edit: redraw the walking sprite @img1 of the boss Fuerst Reichweite EXACTLY (same character, same scale, same pixel size, same outline, same colors, same pose of head, body, arms, cloak, catalog bag, badge and the carried stick with the Insta360-style camera) and change ONLY the legs",
  "references": {
    "@img1": "walk frame 'passing' (Durchschwingen): the NEAR leg (closer to the viewer) stands vertical, the FAR leg swings behind. This is the image to copy",
    "@img2": "walk frame 'contact' of the same character for leg shape, armor plates and knee pads"
  },
  "change": "mirror the leg roles of @img1: now the FAR leg (further from the viewer, partly hidden behind the body and cloak) is the vertical standing leg with the foot flat on the ground directly under the hip, and the NEAR leg (closer to the viewer, drawn IN FRONT of the far leg) is bent and swings forward past the standing leg: knee raised and pointing forward (to the right), foot lifted about one foot-height off the ground, toes pointing down. The near leg overlaps the far leg at the knee, so it is clearly in front",
  "legs": "both legs in the same light grey and white armor with the same Bossard blue knee pads, no darker or grey colored leg",
  "keep": ["facing RIGHT, pure side view", "same height as @img1: hood top to sole", "the body does not move: hood, visor, torso, arms, stick and camera at exactly the same position as in @img1", "solid flat magenta (#FF00FF) background", "no ground line, no shadow"],
  "style": "16-bit SNES-era pixel art, clean square pixels, no anti-aliasing, low detail level like @img1",
  "avoid": ["changing the upper body", "both legs straight", "the near leg behind the far leg", "a grey or dark leg", "extra legs", "motion lines", "text"]
}
```

## Prompt für Claude Chat (Auftrag zum Weiterleiten)

```
Bitte erstelle für Fürst Reichweite v2 ein korrigiertes Laufbild 14 (Durchschwingen) mit vertauschten Beinrollen: In Bild 04 steht das nahe Bein und das ferne schwingt hinten. In Bild 14 soll das ferne Bein senkrecht stehen und das nahe Bein angewinkelt vorn am Standbein vorbeischwingen, und zwar vor dem fernen Bein. Oberkörper, Kopf, Arme, Umhang, Tasche, Stab und Kamera genau wie in Bild 04, beide Beine gleich hell. Magenta-Hintergrund, Blick nach rechts.
Danach mit fuerst2_cut.py genau wie Bild 04 schneiden (gleiche Höhe Kapuze bis Sohle, auf die Visiermitte zentriert, unten bündig) und als FuerstReichweite_14_laufen_4.png liefern, dazu die Magnific-ID.
Prüfe vor der Lieferung: Im Zyklus 03 → 04 → 13 → 14 muss das Standbein von 04 nach 14 wechseln (04 nahes Bein steht, 14 fernes Bein steht).
```

## Was ich danach im Spiel mache

- Neues Bild 14 einsetzen und die Reihenfolge wieder auf 03 → 04 → 13 → 14 stellen. Weg je Bild: 12, 37, 12, 37 Bildpunkte.
- Im Browser prüfen, ob die Beine abwechselnd stehen und der Standfuß nicht rutscht.
