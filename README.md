# matveytip
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#050507">
<title>matvey tip1 — портфолио</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;900&family=Manrope:wght@500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#050507; --ink:#f3efe6; --muted:#9a98a6;
    --display:"Unbounded","Arial Black",system-ui,sans-serif;
    --text:"Manrope",system-ui,-apple-system,sans-serif;
  }
  *{box-sizing:border-box;margin:0}
  html{scroll-behavior:smooth;background:var(--bg)}
  body{background:transparent;color:var(--ink);font-family:var(--text);-webkit-tap-highlight-color:transparent;overflow-x:hidden}
  canvas{position:fixed;inset:0;width:100%;height:100%;display:block;pointer-events:none;z-index:0}

  header{
    position:fixed;top:0;left:0;right:0;z-index:5;
    display:flex;align-items:center;justify-content:space-between;gap:12px;
    padding:calc(env(safe-area-inset-top,0px) + 14px) 18px 14px;
    background:linear-gradient(#050507d9,#05050700);
  }
  .logo{font:500 13px var(--display);letter-spacing:-.02em;color:var(--ink);text-decoration:none}
  nav{display:flex;align-items:center;gap:16px}
  nav a{color:var(--muted);text-decoration:none;font-size:11px;letter-spacing:.14em;text-transform:uppercase}
  nav a.btn{
    background:var(--ink);color:#111;padding:9px 16px;border-radius:99px;
    font-size:12px;font-weight:500;letter-spacing:0;text-transform:none;
  }
  a:focus-visible{outline:2px solid #fff;outline-offset:3px}

  .hero{
    position:relative;min-height:100svh;z-index:2;pointer-events:none;
    display:flex;flex-direction:column;align-items:center;justify-content:flex-start;
    text-align:center;padding:calc(env(safe-area-inset-top,0px) + 17svh) 16px 0;
  }
  h1{
    font:900 clamp(2.7rem,15.5vw,8.5rem)/.95 var(--display);
    letter-spacing:-.045em;color:var(--ink);
    text-shadow:0 0 40px rgba(255,255,255,.18),0 2px 0 rgba(0,0,0,.4);
    animation:rise 1.4s cubic-bezier(.2,.7,.2,1) both;
  }
  h1 span{display:block}
  .sub{
    margin-top:22px;max-width:30ch;color:var(--muted);font-size:14px;line-height:1.5;
    animation:rise 1.4s .25s cubic-bezier(.2,.7,.2,1) both;
  }
  @media (min-width:760px){
    h1 span{display:inline}
    h1{font-size:clamp(4rem,9.5vw,9rem)}
    .hero{padding-top:20svh}
  }
  @keyframes rise{from{opacity:0;transform:translateY(18px);filter:blur(8px)}to{opacity:1;transform:none;filter:none}}
  @media (prefers-reduced-motion:reduce){h1,.sub{animation:none}}

  /* ---------- секции ---------- */
  section.blk{position:relative;z-index:2;padding:15vh 18px 6vh;max-width:1100px;margin:0 auto}
  h2{font:900 clamp(2rem,9vw,4.2rem)/1 var(--display);letter-spacing:-.04em;margin-bottom:34px}
  .center{text-align:center}
  .cards{display:grid;gap:14px}
  @media (min-width:760px){.cards{grid-template-columns:repeat(3,1fr)}}
  .card{
    background:rgba(255,255,255,.045);border:1px solid rgba(255,255,255,.09);
    border-radius:22px;padding:12px 12px 20px;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  }
  .thumb{height:170px;border-radius:14px;margin-bottom:16px;position:relative;overflow:hidden}
  .thumb::before,.thumb::after{content:"";position:absolute;width:42%;height:70%;top:15%;border-radius:10px;opacity:.85}
  .thumb::before{left:14%;transform:rotate(-7deg)}
  .thumb::after{right:14%;transform:rotate(6deg)}
  .t1{background:radial-gradient(circle at 30% 20%,#3a2a8a,#0c0a1f)}
  .t1::before{background:linear-gradient(145deg,#7b5cff,#1c1050)} .t1::after{background:linear-gradient(145deg,#c9b8ff,#4a2fb8)}
  .t2{background:radial-gradient(circle at 70% 20%,#2a3a4a,#0a0d12)}
  .t2::before{background:linear-gradient(145deg,#e8eef5,#6b7a8c)} .t2::after{background:linear-gradient(145deg,#9fb4c9,#2c3846)}
  .t3{background:radial-gradient(circle at 50% 10%,#5a2a3a,#12080c)}
  .t3::before{background:linear-gradient(145deg,#ff8fa8,#6b1f38)} .t3::after{background:linear-gradient(145deg,#ffd0a8,#a8503a)}
  .card small{display:block;color:var(--muted);font-size:12px;margin:0 6px 6px}
  .card h3{font:900 17px var(--display);letter-spacing:-.03em;margin:0 6px 8px}
  .card p{color:var(--muted);font-size:13.5px;line-height:1.5;margin:0 6px}

  .rows{border-top:1px solid rgba(255,255,255,.1)}
  .row{
    display:grid;grid-template-columns:1fr auto;gap:2px 16px;align-items:center;
    padding:20px 0;border-bottom:1px solid rgba(255,255,255,.1);
  }
  .row b{font:900 17px var(--display);letter-spacing:-.03em}
  .row span{grid-column:1;color:var(--muted);font-size:13px;line-height:1.45;max-width:46ch}
  .row em{grid-column:2;grid-row:1;font-style:normal;font-size:14px;text-align:right}
  .row a{grid-column:2;grid-row:2;color:var(--muted);font-size:12px;text-align:right;text-decoration:none}
  @media (min-width:760px){
    .row{grid-template-columns:200px 1fr 120px 90px}
    .row span,.row em,.row a{grid-column:auto;grid-row:auto}
  }

  .steps{display:grid;gap:26px}
  @media (min-width:760px){.steps{grid-template-columns:repeat(4,1fr)}}
  .step{border-top:1px solid rgba(255,255,255,.18);padding-top:14px}
  .step i{font:900 26px var(--display);font-style:normal;letter-spacing:-.04em}
  .step b{display:block;margin:12px 0 6px;font-size:15px}
  .step p{color:var(--muted);font-size:13.5px;line-height:1.5}

  .cta{min-height:80svh;display:flex;flex-direction:column;justify-content:center;align-items:center}
  .cta h2{font-size:clamp(2.4rem,13vw,6.5rem);margin-bottom:18px}
  .cta p{color:var(--muted);font-size:14px;margin-bottom:28px}
  .pills{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
  .pill{background:var(--ink);color:#111;padding:13px 22px;border-radius:99px;font-size:14px;font-weight:500;text-decoration:none}
  .pill.alt{background:rgba(255,255,255,.12);color:var(--ink)}
  footer{position:relative;z-index:2;text-align:center;color:var(--muted);font-size:12px;padding:0 0 calc(env(safe-area-inset-bottom,0px) + 24px)}
</style>
</head>
<body>
<canvas id="c" aria-hidden="true"></canvas>

<header>
  <a class="logo" href="#">matvey tip1</a>
  <nav>
    <a href="#works">работы</a>
    <a href="#prices">цены</a>
    <a class="btn" href="https://t.me/ТВОЙ_НИК" target="_blank" rel="noopener">Написать</a>
  </nav>
</header>

<main class="hero">
  <h1>matvey <span>tip1</span></h1>
  <p class="sub">портфолио. Работы скоро появятся здесь.</p>
</main>

<section class="blk" id="works">
  <h2 class="center">мои работы</h2>
  <div class="cards">
    <article class="card">
      <div class="thumb t1"></div>
      <small>0 работ</small>
      <h3>Категория 1</h3>
      <p>Короткое описание: что входит в эту категорию работ.</p>
    </article>
    <article class="card">
      <div class="thumb t2"></div>
      <small>0 работ</small>
      <h3>Категория 2</h3>
      <p>Короткое описание: что входит в эту категорию работ.</p>
    </article>
    <article class="card">
      <div class="thumb t3"></div>
      <small>0 работ</small>
      <h3>Категория 3</h3>
      <p>Короткое описание: что входит в эту категорию работ.</p>
    </article>
  </div>
</section>

<section class="blk" id="prices">
  <h2>сколько стоит</h2>
  <div class="rows">
    <div class="row"><b>услуга 1</b><span>Что входит и в какие сроки делаю.</span><em>от 000 ₽</em><a href="https://t.me/ТВОЙ_НИК">заказать</a></div>
    <div class="row"><b>услуга 2</b><span>Что входит и в какие сроки делаю.</span><em>от 000 ₽</em><a href="https://t.me/ТВОЙ_НИК">заказать</a></div>
    <div class="row"><b>услуга 3</b><span>Что входит и в какие сроки делаю.</span><em>от 000 ₽</em><a href="https://t.me/ТВОЙ_НИК">заказать</a></div>
    <div class="row"><b>своя идея</b><span>Расскажи, что нужно, и я назову цену.</span><em>по запросу</em><a href="https://t.me/ТВОЙ_НИК">заказать</a></div>
  </div>
</section>

<section class="blk" id="process">
  <h2>как я работаю</h2>
  <div class="steps">
    <div class="step"><i>01</i><b>Заявка</b><p>Пишешь мне в Telegram, что нужно сделать.</p></div>
    <div class="step"><i>02</i><b>Предоплата</b><p>Обсуждаем детали, срок и цену, потом предоплата.</p></div>
    <div class="step"><i>03</i><b>Эскиз и правки</b><p>Показываю результат, вношу правки.</p></div>
    <div class="step"><i>04</i><b>Готовые файлы</b><p>Отдаю итоговые файлы в нужном формате.</p></div>
  </div>
</section>

<section class="blk cta" id="contact">
  <h2 class="center">есть проект?</h2>
  <p class="center">Напиши, что нужно, и я отвечу с ценой и сроками.</p>
  <div class="pills">
    <a class="pill" href="https://t.me/ТВОЙ_НИК" target="_blank" rel="noopener">Написать в Telegram</a>
  </div>
</section>
<footer>matvey tip1</footer>

<script>
(() => {
  const cv = document.getElementById('c');
  const ctx = cv.getContext('2d');
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  let W, H, DPR, F;

  // ---------- спрайты цветков ----------
  const tints = ['#ffffff','#ece6ff','#cfe4ff','#f7e4ff','#dff5e8','#ffe9f1'];
  const SZ = 96;
  function makeSprite(tint){
    const s = document.createElement('canvas'); s.width = s.height = SZ;
    const g = s.getContext('2d'); g.translate(SZ/2, SZ/2);
    for(let i=0;i<5;i++){
      g.save(); g.rotate(i*Math.PI*2/5);
      const gr = g.createRadialGradient(0,-18,2,0,-22,26);
      gr.addColorStop(0,'#ffffff'); gr.addColorStop(1,tint);
      g.fillStyle = gr;
      g.beginPath(); g.ellipse(0,-22,12,24,0,0,Math.PI*2); g.fill();
      g.restore();
    }
    g.fillStyle = 'rgba(40,36,60,.55)';
    g.beginPath(); g.arc(0,0,5,0,Math.PI*2); g.fill();
    return s;
  }
  const sprites = tints.map(makeSprite);

  // ---------- частицы ----------
  const N = Math.min(1300, Math.round((innerWidth*innerHeight)/380) + 500);
  const XR = 11, ZMIN = 2.2, ZMAX = 17;
  const P = [];
  for(let i=0;i<N;i++){
    const z = ZMIN + Math.pow(Math.random(),.8)*(ZMAX-ZMIN);
    P.push({
      x:(Math.random()*2-1)*XR, z,
      yo:(Math.random()-.35)*1.5,
      sp:.6+Math.random()*.8,
      ph:Math.random()*6.28,
      r:Math.random()*6.28, rs:(Math.random()-.5)*.8,
      s:.09+Math.random()*.09,
      k:(Math.random()*sprites.length)|0,
      ox:0, oy:0, vx:0, vy:0
    });
  }
  P.sort((a,b)=>b.z-a.z); // дальние рисуются первыми

  // ---------- управление ----------
  const ptr = {x:-999,y:-999,active:false,tx:0,ty:0,px:0,py:0};
  let yaw=0, pitch=0, tyaw=0, tpitch=0;
  function setPtr(e){
    const t = e.touches ? e.touches[0] : e;
    ptr.x = t.clientX; ptr.y = t.clientY; ptr.active = true;
    tyaw = (t.clientX/W - .5) * -0.55;
    tpitch = (t.clientY/H - .5) * 0.35;
  }
  function endPtr(){ ptr.active=false; ptr.x=ptr.y=-999; tyaw=0; tpitch=0; }
  addEventListener('pointermove', setPtr, {passive:true});
  addEventListener('pointerdown', setPtr, {passive:true});
  addEventListener('touchmove', setPtr, {passive:true});
  addEventListener('touchstart', setPtr, {passive:true});
  addEventListener('pointerup', endPtr);
  addEventListener('touchend', endPtr);
  addEventListener('pointerleave', endPtr);

  function resize(){
    DPR = Math.min(devicePixelRatio||1, 2);
    W = innerWidth; H = innerHeight;
    cv.width = W*DPR; cv.height = H*DPR;
    ctx.setTransform(DPR,0,0,DPR,0,0);
    F = Math.max(H*.75, W*1.1);
  }
  addEventListener('resize', resize); resize();

  // ---------- кадр ----------
  let last = performance.now(), T = 0;
  function frame(now){
    const dt = Math.min(.05,(now-last)/1000); last = now;
    if(!reduce) T += dt;

    // плавная камера + лёгкое покачивание
    const idleYaw = Math.sin(T*.2)*.08, idlePitch = Math.sin(T*.15+1)*.03;
    yaw += (tyaw+idleYaw-yaw)*Math.min(1,dt*3);
    pitch += (tpitch+idlePitch-pitch)*Math.min(1,dt*3);
    const cy_=Math.cos(yaw), sy_=Math.sin(yaw), cp=Math.cos(pitch), sp_=Math.sin(pitch);

    cv.style.opacity = Math.max(.2, 1 - scrollY/(H*.9));
    ctx.clearRect(0,0,W,H);
    // лёгкая подсветка у горизонта
    const hg = ctx.createRadialGradient(W/2,H*.7,10,W/2,H*.7,W*.9);
    hg.addColorStop(0,'rgba(120,110,200,.10)'); hg.addColorStop(1,'rgba(0,0,0,0)');
    ctx.fillStyle = hg; ctx.fillRect(0,0,W,H);

    const cx = W/2, cy = H*.62 - scrollY*.15;
    const R = 130;                   // радиус «отталкивания» от пальца

    for(let i=0;i<N;i++){
      const p = P[i];
      if(!reduce){
        p.x += p.sp*.22*dt;
        if(p.x>XR) p.x -= XR*2;
        p.r += p.rs*dt;
      }
      // волна
      const wave = Math.sin(p.x*.45 + T*.7 + p.z*.25)*.5 + Math.sin(p.x*.2 - T*.4 + p.ph)*.25;
      let X = p.x, Y = -1.35 + wave + p.yo + Math.sin(T*.8+p.ph)*.05, Z = p.z;

      // поворот камеры (yaw вокруг Y, pitch вокруг X)
      let x1 = X*cy_ + (Z-8)*sy_, z1 = -X*sy_ + (Z-8)*cy_ + 8;
      let y1 = Y*cp - (z1-8)*sp_, z2 = Y*sp_ + (z1-8)*cp + 8;
      if(z2 < .8) continue;

      const k = F/z2;
      let sx = cx + x1*k + p.ox, sy = cy - y1*k + p.oy;

      // отталкивание от пальца
      if(ptr.active){
        const dx = sx-ptr.x, dy = sy-ptr.y, d2 = dx*dx+dy*dy;
        if(d2 < R*R){
          const d = Math.sqrt(d2)||1, f = (1-d/R)*(1-d/R)*900*dt;
          p.vx += dx/d*f; p.vy += dy/d*f;
        }
      }
      p.vx += -p.ox*18*dt; p.vy += -p.oy*18*dt;
      p.vx *= .92; p.vy *= .92;
      p.ox += p.vx*dt*60*.5; p.oy += p.vy*dt*60*.5;

      const size = p.s*k*2;
      if(sx<-size||sx>W+size||sy<-size||sy>H+size) continue;
      const a = Math.max(.12, Math.min(1, 1.25 - z2/ZMAX));
      ctx.globalAlpha = a;
      ctx.save();
      ctx.translate(sx,sy); ctx.rotate(p.r);
      ctx.drawImage(sprites[p.k], -size/2, -size/2, size, size);
      ctx.restore();
    }
    ctx.globalAlpha = 1;
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
})();
</script>
</body>
</html>
