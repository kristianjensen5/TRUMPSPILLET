Opsummering: Flag Drop Sekvens (Genbrugelig)
Her er en komplet guide til at implementere samme "flag falder ned"-effekt i andre baner:

1. State Object (placeres øverst i banen, nær andre FX-variabler)

// [ITEM] drop FX state (triggered when [BOSS] defeated)
let [itemName]Drop = { 
  active: false, 
  y: -80,           // starter over skærmen
  vy: 0,            // vertikal hastighed
  swingPhase: 0,    // pendul-fase
  swingAmp: 0.5     // sving-amplitude (dæmpes over tid)
};

function start[ItemName]Drop(){
  [itemName]Drop.active = true;
  [itemName]Drop.y = -80 * CFG.SCALE;
  [itemName]Drop.vy = 0;
  [itemName]Drop.swingPhase = 0;
  [itemName]Drop.swingAmp = 0.5;
}
2. Trigger (kaldes når sejrsbetingelsen er opfyldt)

// I victory/stop funktion:
if (result && result.winner === 'trump'){
  try { start[ItemName]Drop(); } catch(_){}
}
3. Update + Draw (i game loop, efter sprites er tegnet)

if ([itemName]Drop && [itemName]Drop.active){
  const targetX = player.x;                    // hvor flaget skal lande (x)
  const targetY = player.y - 40*CFG.SCALE;     // hvor flaget skal lande (y)
  
  // Fysik: tyngdekraft + pendul-sving
  [itemName]Drop.vy += 300 * dt * CFG.SCALE;   // acceleration
  [itemName]Drop.y += [itemName]Drop.vy * dt;  // position
  [itemName]Drop.swingPhase += dt * 4;         // sving-hastighed
  [itemName]Drop.swingAmp *= 0.992;            // dæmpning
  const angle = Math.sin([itemName]Drop.swingPhase) * [itemName]Drop.swingAmp;
  
  // Landing check
  if ([itemName]Drop.y >= targetY){
    [itemName]Drop.y = targetY;
    [itemName]Drop.active = false;
    
    // === LANDING EFFEKTER ===
    spawnConfetti(targetX, targetY, 60);
    try { SFX.achievement(); } catch(_){}
    setTimeout(() => { 
      try { say(player, '[VICTORY_QUOTE]', 3000); } catch(_){} 
    }, 600);
  }
  
  // === TEGN FLAGET ===
  ctx.save();
  ctx.translate(targetX, [itemName]Drop.y);
  ctx.rotate(angle);
  
  // [INDSÆT FLAG-TEGNING HER - se eksempler nedenfor]
  
  ctx.restore();
}
Eksempel: Grønlands Flag

const fw = 30*CFG.SCALE, fh = 20*CFG.SCALE;
// Hvid øverst
ctx.fillStyle = '#fff';
ctx.fillRect(-fw/2, -fh/2, fw, fh/2);
// Rød nederst
ctx.fillStyle = '#d00c33';
ctx.fillRect(-fw/2, 0, fw, fh/2);
// Cirkel (hvid/rød) offset til venstre
const cr = 6*CFG.SCALE;
const ccx = -fw/2 + fw*0.38, ccy = 0;
ctx.beginPath(); ctx.arc(ccx, ccy, cr, 0, Math.PI*2); ctx.clip();
ctx.fillStyle = '#d00c33';
ctx.fillRect(ccx-cr, ccy-cr, cr*2, cr);
ctx.fillStyle = '#fff';
ctx.fillRect(ccx-cr, ccy, cr*2, cr);
Eksempel: US Flag (simpel)

const fw = 30*CFG.SCALE, fh = 20*CFG.SCALE;
// Rød/hvid striber
for(let i=0; i<7; i++){
  ctx.fillStyle = i%2===0 ? '#B22234' : '#fff';
  ctx.fillRect(-fw/2, -fh/2 + i*(fh/7), fw, fh/7);
}
// Blå canton + stjerner
ctx.fillStyle = '#3C3B6E';
ctx.fillRect(-fw/2, -fh/2, fw*0.4, fh*0.57);
Prompt-skabelon til andre baner:
"Tilføj en [GENSTAND]-drop sekvens når [BOSS] besejres i [BANE].
Genstanden skal falde ned fra toppen af skærmen med tyngdekraft og pendul-sving,
lande over Trump's hoved, spawne konfetti, afspille achievement-lyd,
og vise quote '[TEKST]' efter 600ms."

