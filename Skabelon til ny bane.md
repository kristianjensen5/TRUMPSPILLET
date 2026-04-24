// ╔════════════════════════════════════════════════════════════════════════════╗
// ║                         D1. SCENE SPEC TEMPLATE                             ║
// ║  Single source of truth for new scenes (data-first).                         ║
// ╚════════════════════════════════════════════════════════════════════════════╝

const SCENE_SPEC = {
  // Example: new scene key
  [SCENE.NEW_SCENE_KEY]: {
    id: SCENE.NEW_SCENE_KEY,
    title: 'New Scene Title',
    version: 1,

    // Optional: if scene uses a background image / palette
    art: {
      bg: null,              // e.g. 'assets/bg_new.png'
      palette: null,         // optional
    },

    // Spawn / camera defaults
    spawn: {
      x: 120, y: 0,          // world coords
      face: 1,               // 1 right, -1 left
    },
    camera: {
      lock: null,            // optional: { xMin, xMax, yMin, yMax }
    },

    // Collision/world setup (keep it thin—just references)
    world: {
      floorY: null,          // optional override
      // Optional: references to pre-existing collider sets
      colliderKey: null,
    },

    // Pickups / rewards (data only; implementation uses existing systems)
    pickups: [
      // { type:'coin', x:..., y:... }
      // { type:'medal', id:'medal_epstein', x:..., y:... }
    ],

    // Triggers: zone rectangles that do something
    triggers: [
      // {
      //   id: 'to_greenland',
      //   type: 'route',
      //   rect: { x: 900, y: 0, w: 120, h: 200 },
      //   to: SCENE.GREENLAND,
      //   reason: 'exit_right'
      // },
      // {
      //   id: 'show_rules',
      //   type: 'overlay',
      //   rect: { x: 320, y: 0, w: 140, h: 200 },
      //   overlayKey: 'RULES_NEW_SCENE'
      // }
    ],

    // Overlays (simple text panels, optional)
    overlays: {
      // RULES_NEW_SCENE: {
      //   title: 'Sådan spiller du',
      //   lines: ['...', '...'],
      //   dismiss: 'anyKey'
      // }
    },

    // UI behavior / metadata
    ui: {
      showHud: true,          // your HUD is canvas-drawn; keep always true typically
      placement: null,        // if you later support scene-specific overlay placement
    },

    // Lifecycle hooks (thin wrappers)
    hooks: {
      resetFn: null,          // e.g. resetNewScene
      enterFn: null,          // optional: (params)=>{}
      leaveFn: null,          // optional: cleanup listeners
    },
  }
};