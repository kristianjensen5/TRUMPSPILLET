Vi arbejder på Trumpspillet 2026 - et stort single-file HTML/JS spil.

## Arbejdskontrakt (AI)
Følg WORKFLOW_ANCHORS.md. Disse regler er bindende:
- **Scope:** Ret kun det område vi har bekræftet (anker/funktion/linje). Ingen ændringer uden for scope.
- **Ingen refactors:** Ingen oprydning, omstrukturering eller ekstra ændringer uden eksplicit OK.
- **Før ændring:** Vis præcis placering + relevant kodeudsnit (linjer) og vent på OK.
- **Hvis uklart:** Stop og spørg før du ændrer.
- **Efter ændring:** Kort liste over hvad der blev ændret + hvor i filen.
- **Efter patch/batch:** Tilføj kort resume i `START_PROMPT.md`.
- **Test:** Hvis du ikke kan teste, sig det.
- **Mini‑TOC:** Brug Mini‑TOC til at vælge korrekt anker før ændringer.
- **Anchors:** Ændringer må kun ske mellem `START`/`END`.
- **Input:** Tastatur‑ændringer kun i `INPUT_GLOBAL_KEYDOWN`.
- **Arkitektur:** Scene‑reset/helper ligger i anker; render/update ligger globalt — rør ikke global loop uden eksplicit OK.
- **Anchor‑udsnit:** Hvis jeg indsætter et anker‑udsnit, returnér hele anker‑blokken i fuld længde (kun målrettede ændringer).

## Workflow
- Jeg beskriver en opgave
- Du finder lokationen først (linjenummer + funktion)
- Jeg bekræfter
- Du implementerer

## Seneste ændringer (2026-04-24)

**Filnavn:** `Trumpspillet 2026.html` → `index.html` (for Cloudflare-publicering)

### Deep review gennemført
- Leveret efter brief i `claude_review_brief_trumpspillet_2026_anchor_version.md`
- Executive summary, anchor-based system map, scene map, hotspots, reviewplan
- Identificerede top 12 risici; prioriteret liste med 5 cleanup-opgaver (alle udført i denne session)

### User-observed bugfixes (Golf + fight)
- **Parkeret heli DPR-fix** (~linje 4120 i golfDraw): `setTransform(1,…)` → `setTransform(DPR,…)` — fixede "heli jumper hen i baggrunden" efter landing
- **START HER hit-box** (i golfUpdate approach-branch): cirkel-trigger (radius 26) → AABB-trigger (48×48 halv-bredde) — intro starter nu når Trumps fødder krydser den synlige boks
- **Aim-preview i charging-state**: preview-blok udvidet fra `'aim'` til `'aim' || 'charging'` — stiplet linje vises mens man holder E (længde skalerer med charge.power)
- **Golf Esc = walk til heli + heli-menu**:
  - Ny `GOLF.state = 'leaving'` introduceret (erstatter instant-teleport)
  - golfHandleKeyDown Esc-branch: GOLF.approach fra playerStand, leaveTarget fra parkedHeli (med screen→world coord-konvertering)
  - golfUpdate håndterer 'leaving' (180 px/s walk → exitGolf ved afstand < 14)
  - Ny helper `openHeliTravelMenu()` — samme menu som Greenland's heli-interact
  - Draw-blokke opdateret: `(state === 'approach' || state === 'leaving')` for både Trump-pose og kølle

### Prioriteret oprydning (alle 5 punkter fra deep review)
1. **`r`-reset fall-through** (linje 1227): Kremlin/Epstein kaldte fejlagtigt `resetOval()`. Nu eksplicit else-if for alle fire scener.
2. **Scene-strings → SCENE-constants** (63 steder): `switchScene('greenland')` → `switchScene(SCENE.GREENLAND)` osv. for alle scene-sammenligninger. Forebygger tavse brud ved fremtidig omdøbning. Data-nøgler (fx `addSafe('greenland',...)`, `GS.cleared.greenland`) rørt IKKE.
3. **Fight-bridge oprydning**:
   - Scene-guard `if (scene !== SCENE.GREENLAND) return;` i bridge keydown/keyup
   - Debug-telemetri (6 counters + _debug fields) gatet bag `window.DEBUG_FIGHT_STATE`
   - Misvisende "probe (debug)"-kommentar opdateret (probe er load-bearing for __fightKeysHeld)
4. **Golf state-dokumentation + dead code**:
   - 40-linjers kommentarblok i top af SCENE_GOLF (state-maskine + flags + entry/exit points)
   - `GOLF.introShown` fjernet (3 skrivninger, 0 læsninger)
   - `GOLF.arrival` fjernet (3 skrivninger som altid `{active:false}`, 0 læsninger — `state === 'arrival'` gør arbejdet)
5. **FightEngine.stop() symmetrisk**:
   - Rydder nu `player.walking`/`walkCycle`, `this.keys.clear()`, `window.__fightKeysHeld.clear()`
   - Dev-invariant bag `DEBUG_FIGHT_STATE`: `console.warn` hvis post-stop state lækker

### Bonus — scene-reset taleboble-oprydning
- `player.speakingUntil = 0; player.say = '';` tilføjet i resetGreenland, resetOval, resetKremlin, resetEpstein
- Forhindrer gamle talebobler hænger ved efter 'r'-reset / scene-skift

---

## Tidligere ændringer
- **Scene routing refactor (minimal):**
  - SCENE constants + SCENES registry indsat ved `scene` state
  - `switchScene(to)` bruger nu SCENES hooks (reset/onLeave/uiPlacement)
  - Heli‑choice handlers bruger `SCENE.*` i stedet for strings (kun i heli‑menus)
- **Golf tutorial overlay (nyt):**
  - `GOLF.tutorial` state tilføjet (active/dismissReady)
  - Tutorial aktiveres i `golfStartCourse()` + delay til dismiss (300ms)
  - Tutorial overlay tegnes før intro (always‑win)
  - Input blokeres/dismisses via `golfHandleKeyDown`
- **Full restart helpers (centraliseret):**
  - `fullRestartRun()` + `fullRestartToIntro()` tilføjet i reset‑sektionen
  - Shift+R (game over) kalder nu `fullRestartToIntro(...)`
  - Shift+R (ingame) kalder nu `fullRestartRun(...)`
- **Patch C — golf via SCENES:**
  - `switchScene(to, params)` kalder nu `def.enter(params)` efter reset
  - `SCENES[SCENE.GOLF].enter` kalder `golfEnter(entry, opts)`
  - `startGolf(...)` wrapper → `switchScene(SCENE.GOLF, {entry, opts})`
  - `golfEnter(...)` indeholder tidligere startGolf‑krop (scene‑assign fjernet)
- **Golf tutorial overlay (bugfix):**
  - `GOLF.tutorialShown` nulstilles i `golfStartCourse()`
  - Overlay blokke bruger igen `W/H` (fjernet canvas resize) for at undgå DPR/transform-reset
- **Golf tutorial timing (flow):**
  - Tutorial aktiveres først når Trump rammer start‑området (approach → intro)
  - StartCourse sætter tutorial inactive + flytter dismiss‑delay til approach‑trigger
- **Golf tutorial centering (DPR):**
  - Overlay‑blokke bruger `ctx.setTransform(DPR,0,0,DPR,0,0)` + `canvas.width/DPR` til center
- **Golf Biden offsets + par:**
  - `GOLF_HOLE_CONFIG` med bidenDx/bidenDy + par override (hole 2 = 5)
  - Biden draw/bubbles bruger per‑hole offsets + tail peger mod hoved (via golfBubble tailTarget)
- **Greenland Lars‑dialog → fight trigger (placeholder):**
  - `startGreenlandLarsDialogue` + `finishGreenlandLarsDialogue` med onComplete callback
  - `startGreenlandFight` placeholder (idempotent; sætter flag + TODO‑caption)
  - Lars‑dialog sætter onComplete og kalder finish på sidste linje
- **Fight overlay mode (debug):**
  - `FightEngine` object med start/stop/update/draw + key handlers
  - Keydown/keyup routes til FightEngine når aktiv
  - Freeze normal movement når fight er aktiv
  - Fight overlay tegnes og returnerer før entryHeli/missile overlays
- **Fight overlay input tweak:**
  - Q‑stop accepterer nu både `key==='q'` og `code==='KeyQ'`
- **Fight overlay input capture:**
  - FightEngine tilføjer/remover keydown/keyup listeners i capture‑fasen under start/stop
- **Fight overlay movement fix:**
  - Nulstiller walkTween og walkCycle ved fight start
  - Spring stepWalkTween over når FightEngine er aktiv (forhindrer auto‑walk override)
- **Fight overlay movement fix (entry heli):**
  - Deaktiverer entryHeli ved fight start så entry‑heli ikke overskriver player.x/y
- **Fight input repeat filter removed:**
  - Tillader keydown repeats i fight input bridge (for at undgå fastlåst movement)
- **Fight debug overlay:**
  - `window.DEBUG_FIGHT_STATE = true` viser dx/dy, position og aktive keys på fight overlay
  - Viser også seneste keydown (last: k/code)
  - Viser også fokusstatus (document.hasFocus + activeElement tag)
  - Viser også `gkeys` (global keys-set) som fallback
  - Viser også keydown counts (bridge/any) + lastAny
  - Viser også bridgeSeen + activeLast (om bridge handleren kører + om FE.active var true)
  - Viser også keydown‑tid FE.active / overlayActive (keyFE/keyOverlay)
- **Fight key hold fallback:**
  - Global keydown/keyup probe vedligeholder `window.__fightKeysHeld`, som fight‑update kan bruge til movement
- **Fight overlay key passthrough:**
  - Under fight overlay tilføjes keys også til global `keys` set i keydown‑probe (og fjernes på keyup)
- **FightEngine instance unification:**
  - Main loop + input bridge bruger `window.FightEngine` som kilde, for at undgå multiple instances
- **Fix intro crash:**
  - Fjernet dobbelt `const FE` i `step()` for at undgå SyntaxError
- **Fight bridge fallback:**
  - Input‑bridge bruger `window.FightEngine || FightEngine` for at undgå mismatch mellem instance og bridge
- **Fight bridge auto‑activate:**
  - Hvis `GL.state.larsFightRequested` er true, tvinges `FE.active = true` i bridge‑handleren
- **Fight overlay active flag:**
  - `window.__fightOverlayActive` sættes i FightEngine.start/stop og bruges i bridge‑routing
- **Oval Office "Presidential Decisions" mini-game** - komplet redesign:
  - OVAL_GUESTS data med 3 gæster: ~linje 4133-4171 (journalist, MAGA supporter, scientist)
  - resetOval() med 3 knapper (JA/NEJ/SURPRISE): ~linje 4173-4237
  - updateOvalDecisions() auto-walk + gæste-logik: ~linje 4249-4342
  - startNextGuest() + resumeCurrentGuest(): ~linje 4344-4372
  - handleOvalAnswer() med approval rating + breaking news: ~linje 4374-4404
  - drawOvalGuest() i Trump-stil med gående ben: ~linje 7384-7477
  - drawOvalWallScreen() med Breaking News + MAGA Dashboard: ~linje 7253-7378
- MAGA supporter kommer altid sidst (guestOrder): ~linje 4233
- Selvbruner-check: Uden tan → session pauses, Trump må købe selvbruner og vende tilbage
- Surprise-knap trigger ALTID atombombe: ~linje 5303-5312

## Vigtige lokationer
- Scene anchors: SCENE_GREENLAND (4062-4129), SCENE_OVAL (4131-4404), SCENE_KREMLIN (4406-4423), SCENE_EPSTEIN (4425+), SCENE_GOLF (2331-4033)
- OV state objekt: ~linje 2273-2296
- Oval render loop: ~linje 8680-8720
- Knap-interaktion oval: ~linje 5294-5328
- drawOvalDesk(): ~linje 7318-7382
- Hint-tegning: ~7930
- Render greenland: ~8522
- Interaktionssystem: ~5016
- drawMette(): ~6500
- drawTrumpFallback(): ~6507

## Fil
/Users/kristian.jensen/Documents/CODE/Masterversioner/Trumpspillet Master 2026/index.html
