# Wlfie
Scalable HTML animations and interactive visual effects for modern web applications
# Scalable HTML Animations

A collection of scalable, reusable HTML, CSS, and JavaScript animations designed for modern web applications.

## Features

- Responsive and scalable designs
- Pure HTML, CSS, and JavaScript
- Easy customization
- Lightweight and reusable components
- Modern visual effects and interactions

## Projects

- Rotating Earth Visualization
- Hacker-Style Interfaces
- Particle Effects
- Interactive UI Components
- Experimental Web Animations

## Usage

Clone the repository:

```bash
git clone https://github.com/your-username/scalable-html-animations.git
```

Open any project folder and launch the `index.html` file in your browser.

## Contributing

Contributions, improvements, and new animation ideas are welcome.

## License

MIT License
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Eye - Crimson</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:#000;overflow:hidden}
body{display:flex;align-items:center;justify-content:center;font-family:Consolas,"Courier New",monospace}
#frame{position:relative;width:576px;height:1024px;background:#0b0b0e;overflow:hidden;flex:none;color:#c9c9d1;font-size:11px}

/* ---------- editor ---------- */
.editor{position:absolute;left:0;top:0;width:576px;height:262px;background:#101015;border-bottom:1px solid #1d1d24}
.tabs{height:22px;display:flex;align-items:center;background:#0c0c10;border-bottom:1px solid #1d1d24;font-size:10px;color:#777}
.tab{padding:4px 12px;height:22px}
.tab.on{background:#101015;color:#ddd;border-top:1px solid #e0243a}
.code{padding:6px 0 0 0;line-height:14px;white-space:pre;overflow:hidden;height:236px}
.ln{display:inline-block;width:34px;text-align:right;color:#4a4a55;margin-right:14px;user-select:none}
.k{color:#ff6b7a}.f{color:#8ab4ff}.s{color:#f5b07a}.n{color:#9fd3ff}.c{color:#5d7a52}.v{color:#e6e6ee}.p{color:#b59cff}

/* ---------- eye window ---------- */
.win{position:absolute;left:10px;top:272px;width:556px;height:394px;background:#0a0a0d;border:1px solid #3a3a44;box-shadow:0 0 0 1px #000,0 8px 30px rgba(0,0,0,.7)}
.bar{height:22px;background:#1b1b22;display:flex;align-items:center;justify-content:space-between;padding:0 8px;font-size:10px;color:#bbb}
.btns{color:#888;letter-spacing:10px}
.screen{position:relative;width:556px;height:370px;overflow:hidden}
canvas{display:block;width:556px;height:370px;image-rendering:pixelated}
.scan{position:absolute;inset:0;pointer-events:none;background:repeating-linear-gradient(to bottom,rgba(0,0,0,0) 0,rgba(0,0,0,0) 2px,rgba(0,0,0,.22) 3px);mix-blend-mode:multiply}

/* ---------- terminal ---------- */
.term{position:absolute;left:0;top:684px;width:576px;height:316px;background:#0c0c10;border-top:1px solid #1d1d24}
.ttabs{height:24px;display:flex;gap:16px;align-items:center;padding:0 12px;font-size:10px;color:#666;border-bottom:1px solid #1d1d24}
.ttabs .on{color:#eee;border-bottom:1px solid #e0243a;padding:5px 0}
.tlog{padding:8px 12px;font-size:10.5px;line-height:15px;white-space:pre;height:270px;overflow:hidden}
.err{color:#ff5c6c}.ok{color:#8fd694}.dim{color:#666}

/* ---------- status bar ---------- */
.status{position:absolute;left:0;bottom:0;width:576px;height:22px;background:#15151c;border-top:1px solid #222;font-size:10px;color:#888;display:flex;align-items:center;justify-content:space-between;padding:0 10px}
</style>
</head>
<body>
<div id="frame">

  <!-- Code editor -->
  <div class="editor">
    <div class="tabs">
      <div class="tab">eye_space — crimson_eye.py</div>
      <div class="tab on">crimson_eye.py ×</div>
    </div>
    <div class="code"><span class="ln">128</span><span class="k">class</span> <span class="f">Eye</span>:
<span class="ln">129</span>    <span class="s">"""Procedural eye: iris, pupil, lids and ink-ramp shading."""</span>
<span class="ln">130</span>    <span class="k">def</span> <span class="f">__init__</span>(<span class="v">self</span>, <span class="v">seed</span>: <span class="n">int</span> = <span class="n">7</span>):
<span class="ln">131</span>        <span class="v">self</span>.rng = np.random.default_rng(<span class="v">seed</span>)
<span class="ln">132</span>        <span class="v">self</span>.pupil_scale = <span class="n">0.5</span>
<span class="ln">133</span>        <span class="v">self</span>.lid_open = <span class="n">1.0</span>
<span class="ln">134</span>
<span class="ln">135</span>    <span class="k">def</span> <span class="f">update</span>(<span class="v">self</span>, <span class="v">t</span>: <span class="n">float</span>, <span class="v">target_yaw</span>: <span class="n">float</span>):
<span class="ln">136</span>        <span class="v">self</span>.yaw += (<span class="v">target_yaw</span> - <span class="v">self</span>.yaw) * <span class="n">0.12</span>
<span class="ln">137</span>        <span class="v">base_open</span> = <span class="n">0.5</span> + <span class="n">0.5</span> * np.sin(<span class="v">t</span> * <span class="n">0.9</span>)
<span class="ln">138</span>        <span class="k">return</span> np.clip(<span class="v">base_open</span>, <span class="n">0.02</span>, <span class="n">0.88</span>)
<span class="ln">139</span>
<span class="ln">140</span>    <span class="k">def</span> <span class="f">render_frame</span>(<span class="v">self</span>, <span class="v">t</span>, <span class="v">yaw</span>, <span class="v">pitch</span>, <span class="v">pupil_scale</span>, <span class="v">lid_open</span>, <span class="v">glitch</span>=<span class="n">0.0</span>):
<span class="ln">141</span>        <span class="s">"""Renders the 3D spherical eye as ASCII glyphs (168x74)."""</span>
<span class="ln">142</span>        <span class="c"># iris stripes follow the gaze; lids clip the sphere</span>
<span class="ln">143</span>        <span class="v">ang</span> = np.arctan2(<span class="v">dy</span>, <span class="v">dx</span>)
<span class="ln">144</span>        <span class="v">stripes</span> = <span class="n">0.5</span> + <span class="n">0.5</span> * np.sin(<span class="v">ang</span> * <span class="n">30</span> + <span class="n">2.5</span> * np.sin(<span class="v">rad</span> * <span class="n">9</span>))
<span class="ln">145</span>        <span class="k">return</span> <span class="v">ramp</span>[np.clip(<span class="v">idx</span>, <span class="n">0</span>, <span class="n">9</span>)], <span class="v">rgb</span>
<span class="ln">146</span>
<span class="ln">147</span>    <span class="c"># ---- driver ----</span>
<span class="ln">148</span>    <span class="v">eye</span> = <span class="f">Eye</span>(seed=<span class="n">7</span>)
<span class="ln">149</span>    <span class="k">for</span> <span class="v">t</span> <span class="k">in</span> <span class="f">frames</span>(<span class="n">60.0</span>):
<span class="ln">150</span>        <span class="v">eye</span>.render_frame(<span class="v">t</span>, <span class="n">0.0</span>, <span class="n">0.0</span>, <span class="n">0.5</span>, <span class="n">1.0</span>)</div>
  </div>

  <!-- Eye window -->
  <div class="win">
    <div class="bar"><span>Eye - Crimson</span><span class="btns">–  ▢  ✕</span></div>
    <div class="screen">
      <canvas id="eye" width="556" height="370"></canvas>
      <div class="scan"></div>
    </div>
  </div>

  <!-- Terminal -->
  <div class="term">
    <div class="ttabs">
      <span>Problems</span><span>Output</span><span>Debug Console</span><span>Ports</span><span class="on">Terminal</span><span>Outline</span>
    </div>
    <div class="tlog" id="log"></div>
  </div>

  <div class="status">
    <span>main* ⟳  0 errors  0 warnings</span>
    <span>Ln 138, Col 24 &nbsp; Spaces: 4 &nbsp; UTF-8 &nbsp; Python 3.12</span>
  </div>
</div>

<script>
/* ---------- fit the 576x1024 layout to any screen ---------- */
const frame = document.getElementById('frame');
function fit(){
  const s = Math.min(innerWidth / 576, innerHeight / 1024);
  frame.style.transform = `scale(${s})`;
}
addEventListener('resize', fit); fit();

/* ---------- terminal text ---------- */
const logEl = document.getElementById('log');
const lines = [
  {c:'',  t:'PS G:\\eye_space> python crimson_eye.py'},
  {c:'err', t:'[ENGINE] Eye - Crimson :: 3D Spherical Ink ASCII (12,432 glyphs)'},
  {c:'ok',  t:'[SHADER] Gothic 3-Tone Xerox Ramp | 60.0 FPS | Cursor Hook: ON'},
  {c:'dim', t:'[MOUSE]  x=0.000 y=0.000 | yaw=0.00 pitch=0.00 | pupil=0.50'},
  {c:'dim', t:'[LIDS]   blink every 3.2s | glitch band: idle'},
];
let shown = 0;
function typeLines(){
  if (shown < lines.length){
    const l = lines[shown++];
    logEl.innerHTML += (l.c ? `<span class="${l.c}">` : '<span>') + l.t.replace(/</g,'&lt;') + '</span>\n';
    setTimeout(typeLines, 380);
  }
}
typeLines();

/* ---------- eye canvas ---------- */
const canvas = document.getElementById('eye');
const ctx = canvas.getContext('2d');
const CW = 4, CH = 5, FONT = 6;              // glyph cell size
const COLS = Math.floor(canvas.width / CW);  // 139
const ROWS = Math.floor(canvas.height / CH); // 74
const W0 = COLS * CW, H0 = ROWS * CH;
ctx.font = `bold ${FONT}px Consolas, "Courier New", monospace`;
ctx.textBaseline = 'top';
const RAMP = " .:-=+*#%@";

const S = {
  gx:0, gy:0, tgx:0, tgy:0,     // gaze (current / target), -1..1
  pupil:0.5, tPupil:0.5,
  lid:1, blinkStart:-10, nextBlink:2.4,
  glitchUntil:0, gBand0:0, gBand1:0, gShift:0,
  mx:null, my:null, mouseT:0,
};

// cheap hash noise
function hash(x, y, s){
  const v = Math.sin(x * 127.1 + y * 311.7 + s * 74.7) * 43758.5453;
  return v - Math.floor(v);
}

function render(t){
  const seed = Math.floor(t * 14);          // grain shimmers ~14 Hz
  const R  = W0 * 0.44;                     // eyeball horizontal radius (px)
  const VR = R * 0.5 * (0.08 + 0.92 * S.lid); // vertical radius follows lids
  const ri = R * 0.47;                      // iris radius
  const gx = S.gx * R * 0.26;               // iris offset (gaze)
  const gy = S.gy * VR * 0.3;
  const rp = ri * (0.3 + 0.25 * S.pupil);   // pupil radius
  const glitching = t < S.glitchUntil;

  ctx.fillStyle = '#050506';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  for (let row = 0; row < ROWS; row++){
    let shift = 0;
    if (glitching && row >= S.gBand0 && row <= S.gBand1) shift = S.gShift;
    const py = row * CH + CH / 2 - H0 / 2;

    for (let col = 0; col < COLS; col++){
      const px = col * CW + CW / 2 - W0 / 2 - shift;
      const n  = hash(col, row, seed);
      const ex = px / R, ey = py / VR;
      const e2 = ex * ex + ey * ey;

      let v = 0, r = 0, g = 0, b = 0;      // value and colour of this cell
      if (e2 < 1){
        // spherical shading: brighter toward the centre-top
        const z = Math.sqrt(1 - e2);
        const shade = 0.35 + 0.65 * z * (1 - 0.25 * (ey + 0.6));

        const dx = px - gx, dy = py - gy;
        const dr = Math.hypot(dx, dy);

        if (dr < ri){
          // iris: radial red striations, darker near the pupil
          const ang = Math.atan2(dy, dx);
          const rad = dr / ri;
          const st  = 0.5 + 0.5 * Math.sin(ang * 30 + 2.5 * Math.sin(rad * 9 + t * 0.6));
          const base = (0.35 + 0.65 * st) * (0.45 + 0.55 * rad);
          const k = base * shade;
          r = 70 + 190 * k; g = 6 + 22 * k; b = 14 + 26 * k;
          v = 0.25 + 0.75 * k;
          if (dr < rp){                    // pupil
            v = 0; r = g = b = 0;
          } else if (dr < rp * 1.12){      // pupil edge glint
            v = 0.9 * (n > 0.6 ? 1 : 0.5); r = g = b = 180;
          }
        } else if (dr < ri * 1.07){
          // black limbal ring around the iris
          v = 0.05 + 0.3 * n; r = 10; g = 8; b = 10;
        } else {
          // sclera: pale ink with fine red veins
          const ang = Math.atan2(dy, dx);
          const vein = 0.5 + 0.5 * Math.sin(ang * 70 + n * 3 + Math.sin(t * 0.8) * 2);
          const sc = (0.55 + 0.45 * shade) * (0.85 + 0.15 * n);
          v = sc * (0.6 + 0.4 * vein);
          r = 205 * v + 40 * vein * v; g = 200 * v; b = 205 * v;
        }
        // lid edges: dark outline on the rim of the eyeball
        if (e2 > 0.9){
          const f = 1 - (e2 - 0.9) / 0.1;
          v *= f; r *= f; g *= f; b *= f;
          if (e2 > 0.97){ v = 0.9; r = 20; g = 16; b = 18; }
        }
      } else {
        // background: sparse halftone dust in red and grey
        if (n < 0.1){
          v = 0.25 + 0.5 * n * 5;
          r = 150 * v; g = 60 * v; b = 60 * v;
        }
      }

      if (v <= 0.02) continue;
      // dither the ramp index a little for the ink texture
      let idx = Math.floor(v * (RAMP.length - 1) + (n - 0.5) * 1.6);
      idx = Math.max(0, Math.min(RAMP.length - 1, idx));
      if (idx === 0) continue;
      ctx.fillStyle = `rgb(${r|0},${g|0},${b|0})`;
      ctx.fillText(RAMP[idx], col * CW - shift, row * CH);
    }
  }
}

/* ---------- animation loop ---------- */
let last = performance.now(), t0 = last;
let rnd = (a,b) => a + Math.random() * (b - a);
let nextGaze = 0;

function update(now){
  const t = (now - t0) / 1000;
  const dt = Math.min(0.05, (now - last) / 1000);
  last = now;

  // gaze target: follow the mouse if it was used recently, else wander
  if (S.mx !== null && now - S.mouseT < 2500){
    S.tgx = S.mx; S.tgy = S.my;
  } else if (t > nextGaze){
    S.tgx = rnd(-0.9, 0.9); S.tgy = rnd(-0.6, 0.6);
    nextGaze = t + rnd(0.9, 1.8);
  }
  S.gx += (S.tgx - S.gx) * Math.min(1, dt * 6);
  S.gy += (S.tgy - S.gy) * Math.min(1, dt * 6);

  // pupil breathing
  S.tPupil = 0.35 + 0.3 * (0.5 + 0.5 * Math.sin(t * 0.9)) + 0.1 * Math.sin(t * 2.3);
  S.pupil += (S.tPupil - S.pupil) * Math.min(1, dt * 4);

  // blinks every ~3.2s, 0.28s long
  if (t > S.nextBlink){
    S.blinkStart = t;
    S.nextBlink = t + 2.8 + rnd(0, 0.8);
  }
  const bp = (t - S.blinkStart) / 0.28;
  S.lid = (bp >= 0 && bp <= 1) ? 1 - Math.sin(bp * Math.PI) * 0.97 : 1;

  // occasional glitch band (row shift)
  if (t >= S.glitchUntil && Math.random() < 0.02){
    S.gBand0 = Math.floor(rnd(0, ROWS - 10));
    S.gBand1 = S.gBand0 + Math.floor(rnd(2, 8));
    S.gShift = (Math.random() < 0.5 ? -1 : 1) * Math.floor(rnd(6, 22)) * CW;
    S.glitchUntil = t + 0.12;
  }

  render(t);
  requestAnimationFrame(update);
}
requestAnimationFrame(update);

/* ---------- mouse / touch steers the gaze ---------- */
function setGaze(e){
  const rect = canvas.getBoundingClientRect();
  const cx = (e.clientX - rect.left) / rect.width;
  const cy = (e.clientY - rect.top) / rect.height;
  S.mx = Math.max(-1, Math.min(1, (cx - 0.5) * 2));
  S.my = Math.max(-1, Math.min(1, (cy - 0.5) * 2));
  S.mouseT = performance.now();
}
canvas.addEventListener('mousemove', setGaze);
canvas.addEventListener('pointerdown', setGaze);
canvas.addEventListener('touchmove', e => setGaze(e.touches[0]), {passive:true});

/* ---------- live terminal readout ---------- */
setInterval(() => {
  const m = logEl.querySelectorAll('span')[3];
  if (m) m.textContent = `[MOUSE]  x=${(S.gx).toFixed(3)} y=${(S.gy).toFixed(3)} | yaw=${S.gx.toFixed(2)} pitch=${S.gy.toFixed(2)} | pupil=${S.pupil.toFixed(2)}`;
}, 120);
</script>
</body>
</html>
