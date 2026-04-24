# AI_INDEX — Trumpspillet 2026 (kort indgangsfil)

Formål: Hurtig onboarding for AI. Detaljer findes i:
- `WORKFLOW_ANCHORS.md` (anchors, Mini‑TOC, workflow‑regler)
- `START_PROMPT.md` (arbejdskontrakt + status)

## Filer (kort)
- `Trumpspillet 2026.html` — alt spil (HTML/CSS/JS, scenes, input, render)
- `WORKFLOW_ANCHORS.md` — anchors + workflow
- `START_PROMPT.md` — arbejdskontrakt + seneste ændringer

## Hot zones (ændr kun med eksplicit OK)
- Global render/update loop (scene‑gated)
- `INPUT_GLOBAL_KEYDOWN` (alt tastaturinput)
- Save/load/localStorage‑logik

## Scene/State‑API (koncept)
- `resetScene()`‑funktioner initierer scene‑state
- Update/render sker i global loop med `if (scene === ...)`
- Scene‑specifik UI/hints kaldes betinget på `scene`

## Globals (må ikke omdøbes)
- `CFG`, `GAME_CONSTANTS`, `GS`, `GL`, `OV`, `KR`, `EP`, `GOLF`

## Anchors (navne)
- `SCENE_GREENLAND`, `SCENE_OVAL`, `SCENE_KREMLIN`, `SCENE_EPSTEIN`, `SCENE_GOLF`
- `INPUT_GLOBAL_KEYDOWN`
