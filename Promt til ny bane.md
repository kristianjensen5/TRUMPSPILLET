TASK:
Add a data-driven scene template system (SCENE_SPEC) that makes it easy to add new scenes later.
This patch must not change gameplay behavior.

RULES:
- Minimal diffs. No behavior changes.
- Output only find/insert/replace patches with exact anchors.
- Do NOT refactor existing scene reset functions.
- Do NOT alter existing SCENES registry except to optionally reference the new adapter.
- Do NOT modify rendering, physics, or input.
- This patch is only infrastructure + comments + no-op wiring.

PATCH PLAN:

D1.1) INSERT a SCENE_SPEC template block
- Insert a new section header comment "D1. SCENE SPEC TEMPLATE" near the top of the file (or near existing SCENE constants).
- Add a const SCENE_SPEC = { ... } object containing:
  - a fully commented example entry [SCENE.NEW_SCENE_KEY] (as template)
  - do not create a real scene key used by the game (keep it as placeholder)

D1.2) INSERT small helper functions (no behavior change)
Add helpers:
- getSceneSpec(sceneKey) -> returns SCENE_SPEC[sceneKey] || null
- applySceneSpecReset(sceneKey) -> if spec.hooks.resetFn exists, call it

D1.3) OPTIONAL wiring (safe):
If there is a central switchScene() that currently does:
  def.reset()
then extend it in a backwards compatible way:
- after def.reset(), check spec.hooks.resetFn and call it ONLY if it exists
- do not change any existing scene behavior (most scenes will have no spec entry, so no-op)

OUTPUT:
Return patches only.
VALIDATION:
Include a short note: "This introduces SCENE_SPEC but does not affect any existing scenes unless they are added to SCENE_SPEC."