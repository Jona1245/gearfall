# public/ui – Oberflächen-Bilder (Paket 5, Look M2, Blender)

Quelle: `Gearfall Design-Entwuerfe/blender-probe/ui_icons.py` (Motive `ui_motifs.py`, `ui_research.py`),
Nachbearbeitung `ui_post.py` (Umriss, 96 px, WebP). Kopien der Skripte: `design/blender-probe/`.
Im Spiel (Nachtlauf 3 / Z1): Adressen nur über `src/ui/ui-images.ts` (`./ui/<datei>?v=<Inhalts-Hash>`, Hash vom
Vite-Plugin `uiImagesPlugin` in `scripts/vite-pwa.ts`, der Service Worker listet dieselben Adressen). Symbole: `icons.ts`
nimmt automatisch `icons/<name>.webp`; Forschung: `researchArt` (features/research); Rahmen/Knöpfe: `src/ui/kit-frames.css`.
Neues Bild = Datei hier ablegen (gleicher Name), kein Code nötig; ein neuer Symbol-Name braucht einen Eintrag in `icons.ts`.

## icons/ – Symbole der Oberfläche (96 × 96, transparent)

Ein Bild je Name aus `src/ui/icons.ts` (`icons/<name>.webp`), gleiche Namen wie dort, dazu:

| Datei | Zweck |
|---|---|
| `currency` | Währung: Messing-Mutter mit Glutkern (Weltbibel) |
| `power` · `research` · `build` · `storage` (= `box`) · `stats` · `settings` | Strom (Blitz), Forschung (Kolben), Bauen (Hammer), Lager (Kiste), Statistik, Einstellungen (Zahnrad) |
| `close` · `back` · `check` · `minus` · `arrowUp` · `arrowRight` | Schließen, Zurück, OK, Minus, Pfeile |
| alle übrigen | wie in `src/ui/icons.ts` (sun, moon, moonZ, battery, core, blueprint, map, eye, layers, heat, drop, lock, clock, warning, info, …) |

B2 (`ui_rest.py` + `ui_rest_post.py`, Prüfbogen `nachtlauf/paket5/pruefbogen_rest.png`): `star` · `starEmpty` (Lager merken),
`mirror` (⇋ Spiegeln). Gebäude haben hier KEIN Symbol: `src/render/building-symbol.ts` malt es aus dem Welt-Bild (M13-N5, Test `symbol.test.ts`).

## signs/ – Zeichen in der Welt über Gebäuden (96 × 96, B2)

`warn` (Warndreieck: Förderer leer, Band an falscher Seite) · `nopower` (kein Strom) · Engpass-Ansicht und -Legende:
`running` (▶ läuft) · `starved` (○ wartet auf Material) · `blocked` (■ Ausgang voll) · `idle` (– schläft). Gezeichnet über
`signImage` in `src/render/sprites/signs.ts`, hinter dem Ladebild vorgeladen; fehlt ein Bild, wird nichts gezeichnet.

## research/ – Forschungs-Symbole (96 × 96, `research/<id>.webp`, je Forschung eins)

Ids aus `src/content/research.ts`, `research-endless.ts`, `research-future.ts`. Gruppen mit gleichem Grundmotiv:
`direct_build_7…10` = Kessel + Hammer mit Stufen-Plakette (Zahl, Farbe Bronze/Silber/Gold/Glutrot);
`endless_*` = Motiv des Bereichs + grüner Aufwärtspfeil; `future_*` = Vorschau-Motive.
`fixed_tunnels` = aufgeschnittener Boden, langer Weg zwischen zwei Hauben; `fixed_arms` = Greifarm mit drei gleichen Waren (N28).

## frame/ – Rahmen und Knöpfe (9-Teil-Bilder für CSS `border-image`)

Ränder in px: oben rechts unten links (`border-image-slice`). Mitte dehnen (`stretch`), Blaupause kacheln (`round`).

| Datei | Größe | 9-Teil-Ränder | Zweck |
|---|---|---|---|
| `frame_brass.webp` | 160 × 160 | 32 32 32 32 | Messingrahmen mit Nieten, Mitte leer |
| `frame_wood.webp` | 160 × 160 | 36 36 36 36 | Holzrahmen, Messing-Eckbeschläge, Mitte leer |
| `panel_paper.webp` | 160 × 160 | 20 20 20 20 | Panel-Hintergrund Papier |
| `panel_blueprint.webp` | 160 × 160 | 16 16 16 16 | Panel-Hintergrund Blaupause, Gitter 16 px (Mitte `round`) |
| `btn_normal.webp` | 128 × 64 | 22 24 28 24 | Knopf normal (Bernstein, Messingrand, Lippe unten) |
| `btn_pressed.webp` | 128 × 64 | 22 24 28 24 | Knopf gedrückt (ohne Lippe, tiefer) |
| `btn_disabled.webp` | 128 × 64 | 22 24 28 24 | Knopf gesperrt (grau) |
| `btn_green.webp` | 128 × 64 | 22 24 28 24 | Knopf Bestätigen (grün) |
| `tab_active.webp` | 96 × 56 | 20 20 0 20 | Reiter aktiv (Papier), unten offen |
| `tab_inactive.webp` | 96 × 56 | 20 20 0 20 | Reiter inaktiv (Holz), unten offen |
