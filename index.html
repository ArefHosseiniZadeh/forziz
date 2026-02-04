<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>I LOVE YOU ZIZ</title>
  <style>
    html, body { margin: 0; height: 100%; background:#02030a; overflow:hidden; }
    canvas { display:block; width:100vw; height:100vh; }
    .hint {
      position: fixed; left: 14px; bottom: 12px;
      color: rgba(180,200,255,.75);
      font: 12px/1.4 ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;
      user-select:none;
      text-shadow: 0 0 12px rgba(60,120,255,.35);
    }
    .hint b { color: rgba(210,230,255,.92); }
  </style>
</head>
<body>
  <canvas id="c"></canvas>
  <div class="hint"><b>Click</b> to replay • <b>Space</b> to fast-forward</div>

<script>
(() => {
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d', { alpha: false });

  // Offscreen canvas for sampling shapes/text into target points
  const off = document.createElement('canvas');
  const octx = off.getContext('2d');

  // DPR sizing
  let W=0, H=0, DPR=1;
  function resize() {
    DPR = Math.min(2, window.devicePixelRatio || 1);
    W = Math.floor(innerWidth * DPR);
    H = Math.floor(innerHeight * DPR);
    canvas.width = W; canvas.height = H;
    off.width = W; off.height = H;
  }
  window.addEventListener('resize', resize);
  resize();

  // Particle config
  const PARTICLES = Math.floor(Math.min(2800, Math.max(1400, (W*H) / (DPR*DPR) / 420)));
  const particles = [];
  const stars = [];

  // “Little blue dots or stars”
  const blueA = [90, 150, 255];   // main blue
  const blueB = [120, 210, 255];  // glow blue

  // RNG
  const rand = (a,b) => a + Math.random()*(b-a);
  const clamp = (v,a,b)=>Math.max(a,Math.min(b,v));
  const easeInOut = t => t<.5 ? 2*t*t : 1 - Math.pow(-2*t+2,2)/2;
  const easeOut = t => 1 - Math.pow(1-t, 3);

  function makeStars() {
    stars.length = 0;
    const count = Math.floor(Math.min(900, Math.max(240, (W*H)/(DPR*DPR)/2600)));
    for (let i=0;i<count;i++){
      stars.push({
        x: Math.random()*W,
        y: Math.random()*H,
        z: Math.random(), // depth-ish
        r: rand(0.6, 1.6) * DPR,
        tw: rand(0, Math.PI*2),
      });
    }
  }

  // Particle class-ish
  function resetParticles() {
    particles.length = 0;
    for (let i=0;i<PARTICLES;i++){
      const x = Math.random()*W;
      const y = Math.random()*H;
      particles.push({
        x, y,
        vx: rand(-0.25,0.25)*DPR,
        vy: rand(-0.25,0.25)*DPR,
        tx: x, ty: y,   // target
        // “dot / star” look
        r: rand(0.8, 1.9) * DPR,
        a: rand(0.55, 1.0),
        tw: rand(0, Math.PI*2),
        tws: rand(0.006, 0.02),
        // how strongly it moves to target
        k: rand(0.012, 0.03),
      });
    }
  }

  makeStars();
  resetParticles();

  // Build target points from drawing something on offscreen canvas
  function samplePointsFromOffscreen(alphaThreshold=20, step=4) {
    const img = octx.getImageData(0,0,W,H).data;
    const pts = [];
    // sample grid
    for (let y=0; y<H; y+=step) {
      for (let x=0; x<W; x+=step) {
        const a = img[(y*W + x)*4 + 3];
        if (a > alphaThreshold) pts.push({x, y});
      }
    }
    // shuffle for more organic mapping
    for (let i=pts.length-1;i>0;i--){
      const j = (Math.random()*(i+1))|0;
      const t = pts[i]; pts[i]=pts[j]; pts[j]=t;
    }
    return pts;
  }

  // Draw a simple spaceship silhouette
  function drawShipToOffscreen() {
    octx.clearRect(0,0,W,H);

    const cx = W*0.5, cy = H*0.48;
    const s = Math.min(W,H) * 0.38;

    octx.save();
    octx.translate(cx, cy);
    octx.scale(s, s);

    octx.fillStyle = "rgba(255,255,255,1)";

    // Body (teardrop-ish)
    octx.beginPath();
    octx.moveTo(0, -0.65);
    octx.bezierCurveTo(0.36, -0.35, 0.38, 0.25, 0, 0.62);
    octx.bezierCurveTo(-0.38, 0.25, -0.36, -0.35, 0, -0.65);
    octx.closePath();
    octx.fill();

    // Cockpit window
    octx.globalCompositeOperation = "destination-out";
    octx.beginPath();
    octx.ellipse(0, -0.12, 0.16, 0.22, 0, 0, Math.PI*2);
    octx.fill();

    // Reset to draw fins as solid again
    octx.globalCompositeOperation = "source-over";
    octx.fillStyle = "rgba(255,255,255,1)";

    // Fins
    octx.beginPath();
    octx.moveTo(-0.23, 0.12);
    octx.quadraticCurveTo(-0.55, 0.28, -0.46, 0.52);
    octx.quadraticCurveTo(-0.24, 0.42, -0.12, 0.22);
    octx.closePath();
    octx.fill();

    octx.beginPath();
    octx.moveTo(0.23, 0.12);
    octx.quadraticCurveTo(0.55, 0.28, 0.46, 0.52);
    octx.quadraticCurveTo(0.24, 0.42, 0.12, 0.22);
    octx.closePath();
    octx.fill();

    // Engine flame cutout to make it look cooler
    octx.globalCompositeOperation = "destination-out";
    octx.beginPath();
    octx.moveTo(0, 0.62);
    octx.bezierCurveTo(0.10, 0.72, 0.12, 0.88, 0, 0.97);
    octx.bezierCurveTo(-0.12, 0.88, -0.10, 0.72, 0, 0.62);
    octx.closePath();
    octx.fill();

    octx.restore();
    octx.globalCompositeOperation = "source-over";
  }

  // Draw text "I LOVE YOU ZIZ"
  function drawTextToOffscreen(text) {
    octx.clearRect(0,0,W,H);

    const size = Math.floor(Math.min(W,H) * 0.12);
    octx.save();
    octx.fillStyle = "rgba(255,255,255,1)";
    octx.textAlign = "center";
    octx.textBaseline = "middle";
    octx.font = `800 ${size}px ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial`;

    // Subtle warp: draw twice with small offset for thickness
    const x = W*0.5, y = H*0.5;
    octx.fillText(text, x, y);
    octx.fillText(text, x+1*DPR, y+1*DPR);
    octx.restore();
  }

  // Assign targets to particles from sampled points
  function assignTargets(points) {
    // If fewer points than particles, we reuse points
    const n = points.length;
    for (let i=0;i<particles.length;i++){
      const p = particles[i];
      const pt = points[i % n];
      p.tx = pt.x;
      p.ty = pt.y;
    }
  }

  // Scene timeline
  // 0: roam
  // 1: converge to ship
  // 2: hold + subtle swirl
  // 3: explode + converge to text
  // 4: hold text
  let phase = 0;
  let phaseT = 0; // 0..1 within phase

  // Precompute point clouds
  function computeShipTargets() {
    drawShipToOffscreen();
    // step relative to DPR; smaller step => more detailed, but heavier
    const step = Math.max(3, Math.floor(4 * DPR));
    return samplePointsFromOffscreen(10, step);
  }
  function computeTextTargets() {
    drawTextToOffscreen("I LOVE YOU ZIZ");
    const step = Math.max(3, Math.floor(4 * DPR));
    return samplePointsFromOffscreen(10, step);
  }

  let shipPts = computeShipTargets();
  let textPts = computeTextTargets();

  function restart() {
    phase = 0;
    phaseT = 0;
    makeStars();
    resetParticles();
    shipPts = computeShipTargets();
    textPts = computeTextTargets();
  }

  function fastForward() {
    // jump to phase 3 quickly
    if (phase < 3) {
      phase = 3;
      phaseT = 0;
      assignTargets(textPts);
      // give an outward burst
      for (const p of particles) {
        const ang = Math.atan2(p.y - H/2, p.x - W/2);
        const sp = rand(1.0, 4.5) * DPR;
        p.vx += Math.cos(ang) * sp;
        p.vy += Math.sin(ang) * sp;
      }
    }
  }

  window.addEventListener('click', restart);
  window.addEventListener('keydown', (e) => {
    if (e.code === 'Space') { e.preventDefault(); fastForward(); }
  });

  // Background drawing
  function drawBackground(t) {
    // slight gradient wash
    const g = ctx.createLinearGradient(0,0,W,H);
    g.addColorStop(0, "#02030a");
    g.addColorStop(1, "#030518");
    ctx.fillStyle = g;
    ctx.fillRect(0,0,W,H);

    // stars
    ctx.save();
    for (const s of stars) {
      s.tw += 0.008 + s.z*0.01;
      const tw = (Math.sin(s.tw)+1)/2; // 0..1
      const a = 0.15 + tw*0.45;
      const drift = 0.05 * DPR * (0.3 + s.z);
      s.x -= drift;
      if (s.x < -10) { s.x = W+10; s.y = Math.random()*H; s.z = Math.random(); }

      ctx.globalAlpha = a;
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r * (0.7 + tw*0.9), 0, Math.PI*2);
      ctx.fillStyle = `rgb(${blueB[0]},${blueB[1]},${blueB[2]})`;
      ctx.fill();
    }
    ctx.restore();

    // subtle nebula “fog”
    ctx.save();
    ctx.globalAlpha = 0.08;
    for (let i=0;i<4;i++){
      const x = W*(0.15 + 0.7*Math.sin(t*0.00015 + i));
      const y = H*(0.20 + 0.6*Math.cos(t*0.00011 + i*1.7));
      const r = Math.min(W,H) * (0.22 + 0.05*i);
      const rg = ctx.createRadialGradient(x,y, 0, x,y, r);
      rg.addColorStop(0, "rgba(80,150,255,0.45)");
      rg.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = rg;
      ctx.beginPath();
      ctx.arc(x,y,r,0,Math.PI*2);
      ctx.fill();
    }
    ctx.restore();
  }

  // Main loop
  let last = performance.now();
  function frame(now) {
    const dt = clamp((now - last) / 16.666, 0.2, 2.0);
    last = now;

    drawBackground(now);

    // phase control (durations in seconds-ish)
    const roamDur = 2.5;
    const toShipDur = 2.8;
    const holdShipDur = 1.6;
    const toTextDur = 3.2;
    const holdTextDur = 999;

    // advance phaseT
    let speed = 1 / 60 * dt; // ~60fps normalized
    phaseT += speed;

    // switch phases
    if (phase === 0 && phaseT >= roamDur) {
      phase = 1; phaseT = 0;
      assignTargets(shipPts);
    } else if (phase === 1 && phaseT >= toShipDur) {
      phase = 2; phaseT = 0;
    } else if (phase === 2 && phaseT >= holdShipDur) {
      phase = 3; phaseT = 0;
      assignTargets(textPts);
      // burst outward for dramatic “transfer”
      for (const p of particles) {
        const ang = Math.atan2(p.y - H/2, p.x - W/2);
        const sp = rand(0.8, 3.8) * DPR;
        p.vx += Math.cos(ang) * sp;
        p.vy += Math.sin(ang) * sp;
      }
    } else if (phase === 3 && phaseT >= toTextDur) {
      phase = 4; phaseT = 0;
    } else if (phase === 4 && phaseT >= holdTextDur) {
      phaseT = 0;
    }

    // motion tuning per phase
    let targetStrength = 0.0;
    let swirl = 0.0;

    if (phase === 0) {
      targetStrength = 0.0; // just roam
    } else if (phase === 1) {
      targetStrength = easeInOut(phaseT / toShipDur);
    } else if (phase === 2) {
      targetStrength = 1.0;
      swirl = 0.35;
    } else if (phase === 3) {
      targetStrength = easeInOut(phaseT / toTextDur);
      swirl = 0.15;
    } else if (phase === 4) {
      targetStrength = 1.0;
      swirl = 0.05;
    }

    // draw & update particles
    ctx.save();
    ctx.globalCompositeOperation = "lighter"; // glow-y

    for (let i=0;i<particles.length;i++){
      const p = particles[i];

      // gentle roaming drift
      p.tw += p.tws * dt;
      const nx = Math.cos(p.tw) * 0.12 * DPR;
      const ny = Math.sin(p.tw*1.3) * 0.12 * DPR;

      // attraction to target
      const ax = (p.tx - p.x) * p.k * targetStrength;
      const ay = (p.ty - p.y) * p.k * targetStrength;

      // swirl around center for “spaceship vibe”
      if (swirl > 0) {
        const cx = W*0.5, cy = H*0.5;
        const dx = p.x - cx, dy = p.y - cy;
        const dist = Math.max(40*DPR, Math.hypot(dx,dy));
        const sx = (-dy / dist) * swirl * 0.9 * DPR;
        const sy = ( dx / dist) * swirl * 0.9 * DPR;
        p.vx += sx * 0.08 * dt;
        p.vy += sy * 0.08 * dt;
      }

      // integrate velocity
      p.vx += (ax + nx) * dt;
      p.vy += (ay + ny) * dt;

      // damping
      const damp = phase === 0 ? 0.985 : (phase === 3 ? 0.94 : 0.92);
      p.vx *= damp;
      p.vy *= damp;

      p.x += p.vx * dt;
      p.y += p.vy * dt;

      // wrap edges (space!)
      if (p.x < -10) p.x = W+10;
      if (p.x > W+10) p.x = -10;
      if (p.y < -10) p.y = H+10;
      if (p.y > H+10) p.y = -10;

      // color + glow
      const tw = (Math.sin(p.tw*2)+1)/2;
      const a = p.a * (0.55 + tw*0.45);

      // Dot-star: small cross sparkle sometimes
      ctx.globalAlpha = a;

      // core dot
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r*(0.75 + tw*0.45), 0, Math.PI*2);
      ctx.fillStyle = `rgb(${blueA[0]},${blueA[1]},${blueA[2]})`;
      ctx.fill();

      // glow halo
      ctx.globalAlpha = a*0.45;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r*(2.1 + tw*1.2), 0, Math.PI*2);
      ctx.fillStyle = `rgb(${blueB[0]},${blueB[1]},${blueB[2]})`;
      ctx.fill();

      // occasional “star” spikes
      if (tw > 0.86) {
        ctx.globalAlpha = a*0.35;
        ctx.beginPath();
        ctx.moveTo(p.x - p.r*3.2, p.y);
        ctx.lineTo(p.x + p.r*3.2, p.y);
        ctx.moveTo(p.x, p.y - p.r*3.2);
        ctx.lineTo(p.x, p.y + p.r*3.2);
        ctx.strokeStyle = `rgb(${blueB[0]},${blueB[1]},${blueB[2]})`;
        ctx.lineWidth = 1.1 * DPR;
        ctx.stroke();
      }
    }

    ctx.restore();

    // subtle “title” glow when in text phase
    if (phase >= 3) {
      const appear = phase === 3 ? easeOut(phaseT / toTextDur) : 1;
      ctx.save();
      ctx.globalAlpha = 0.10 * appear;
      ctx.fillStyle = "rgba(80,150,255,1)";
      ctx.font = `700 ${Math.floor(Math.min(W,H)*0.02)}px ui-sans-serif, system-ui`;
      ctx.textAlign = "center";
      ctx.fillText("I LOVE YOU ZIZ", W/2, H*0.5 + Math.min(W,H)*0.12);
      ctx.restore();
    }

    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

})();
</script>
</body>
</html>
