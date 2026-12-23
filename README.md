<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#070b1e">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Для Азалии ❤️</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Marck+Script&display=swap" rel="stylesheet">

<style>
:root{
  --navy:#070b1e;
  --gold:#d4af6a;
  --gold-2:#f0d090;
  --cream:#f6f1e8;
  --muted:rgba(246,241,232,.72);
  --serif:'Cormorant Garamond', Georgia, 'Times New Roman', serif;
  --script:'Marck Script', 'Caveat', 'Segoe Script', 'Bradley Hand', cursive;
}

*{ margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }

html,body{
  height:100%;
  overflow:hidden;
  background:var(--navy);
  color:var(--cream);
  font-family:var(--serif);
  -webkit-font-smoothing:antialiased;
  -webkit-text-size-adjust:100%;
}

body{
  position:fixed;
  inset:0;
  overflow:hidden;
  overscroll-behavior:none;
  user-select:none;
  -webkit-user-select:none;
}

#app{ position:fixed; inset:0; overflow:hidden; }

/* ────────── Фон ────────── */
.bg{
  position:absolute;
  inset:0;
  z-index:0;
  background:
    radial-gradient(ellipse 120% 70% at 50% 0%, #1c2550 0%, #0d1330 40%, #070b1e 72%, #04060f 100%);
}

.city-glow{
  position:absolute;
  left:0; right:0; bottom:0;
  height:46%;
  z-index:1;
  pointer-events:none;
  background: radial-gradient(ellipse 90% 100% at 50% 100%,
    rgba(212,175,106,.20) 0%,
    rgba(212,175,106,.07) 38%,
    rgba(212,175,106,0) 72%);
}

.city{
  position:absolute;
  left:0; bottom:0;
  width:100%;
  height:auto;
  z-index:1;
  pointer-events:none;
  display:block;
}

.win{ animation: twinkle 3.2s ease-in-out infinite; }
@keyframes twinkle{
  0%,100%{ opacity:.30; }
  50%    { opacity:.95; }
}

#snow{
  position:absolute; inset:0;
  z-index:2;
  pointer-events:none;
  display:block;
}

#fx{
  position:absolute; inset:0;
  z-index:4;
  pointer-events:none;
  display:block;
}

/* ────────── Экраны ────────── */
.screens{ position:absolute; inset:0; z-index:3; }

.screen{
  position:absolute;
  inset:0;
  display:flex;
  overflow-y:auto;
  -webkit-overflow-scrolling:touch;
  opacity:0;
  pointer-events:none;
  transform: translateY(22px);
  transition: opacity .85s cubic-bezier(.22,1,.36,1),
              transform .85s cubic-bezier(.22,1,.36,1);
}
.screen.active{
  opacity:1;
  pointer-events:auto;
  transform: translateY(0);
}

.screen-inner{
  margin:auto;
  width:100%;
  max-width:480px;
  padding: calc(92px + env(safe-area-inset-top)) 26px calc(104px + env(safe-area-inset-bottom));
  text-align:center;
}

/* ────────── Типографика ────────── */
.kicker{
  font-family:var(--serif);
  font-size:.78rem;
  letter-spacing:.34em;
  text-transform:uppercase;
  color:var(--gold);
  opacity:.8;
  margin-bottom:24px;
}

.script-name{
  font-family:var(--script);
  font-weight:400;
  color:var(--gold-2);
  font-size: clamp(2.4rem, 11vw, 3.4rem);
  line-height:1.05;
  margin-bottom:10px;
  text-shadow: 0 4px 30px rgba(240,208,144,.22);
}

.big-title{
  font-family:var(--script);
  color:var(--cream);
  font-size: clamp(2.1rem, 9.2vw, 3.1rem);
  line-height:1.2;
  text-wrap:balance;
  text-shadow: 0 4px 34px rgba(240,208,144,.26);
}

.lead{
  font-family:var(--serif);
  font-size: clamp(1.15rem, 5vw, 1.42rem);
  line-height:1.5;
  color:var(--cream);
  margin-bottom:26px;
  text-wrap:balance;
}

.text{
  font-family:var(--serif);
  font-size: clamp(1.02rem, 4.3vw, 1.16rem);
  line-height:1.68;
  letter-spacing:.008em;
  color:var(--muted);
  margin:0 auto 26px;
  max-width:34ch;
}

.text + .text{ margin-top:-6px; }

.heart{
  display:inline-block;
  animation: beat 1.7s ease-in-out infinite;
  transform-origin:center;
}
@keyframes beat{
  0%,100%{ transform: scale(1); }
  45%    { transform: scale(1.22); }
}

.divider{
  width:64px;
  height:1px;
  margin:26px auto;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  opacity:.6;
}

/* ────────── Кнопки ────────── */
.btn{
  font-family:var(--serif);
  font-size: clamp(1rem, 4.2vw, 1.08rem);
  letter-spacing:.05em;
  color:var(--cream);
  background: linear-gradient(180deg, rgba(212,175,106,.16), rgba(212,175,106,.05));
  border: 1px solid rgba(212,175,106,.5);
  border-radius:999px;
  padding: 15px 32px;
  cursor:pointer;
  display:inline-block;
  position:relative;
  overflow:hidden;
  -webkit-backdrop-filter: blur(8px);
  backdrop-filter: blur(8px);
  transition: transform .22s ease, box-shadow .35s ease, background .35s ease, border-color .35s ease;
  box-shadow: 0 6px 24px rgba(0,0,0,.28);
}
.btn:active{ transform: scale(.955); }

.btn.primary{
  background: linear-gradient(180deg, #f4d79b, #d4af6a 55%, #b8934a);
  color:#2a1a06;
  font-weight:600;
  border-color: rgba(250,225,175,.9);
  box-shadow: 0 10px 34px rgba(212,175,106,.38), inset 0 1px 0 rgba(255,255,255,.6);
}

.btn.ghost{
  background: rgba(255,255,255,.04);
  border-color: rgba(212,175,106,.35);
  color: var(--muted);
}

.btn .shine{
  position:absolute;
  top:0; left:-60%;
  width:45%; height:100%;
  background: linear-gradient(100deg, transparent, rgba(255,255,255,.55), transparent);
  transform: skewX(-18deg);
  animation: shimmer 4.2s ease-in-out infinite;
  pointer-events:none;
}
@keyframes shimmer{
  0%,55%{ left:-60%; }
  85%,100%{ left:130%; }
}

.btn-row{
  display:flex;
  flex-direction:column;
  gap:14px;
  align-items:center;
  margin-top:8px;
}

/* ────────── Верхняя панель ────────── */
.top-bar{
  position:absolute;
  top: calc(12px + env(safe-area-inset-top));
  left:16px; right:16px;
  z-index:20;
  display:flex;
  justify-content:space-between;
  pointer-events:none;
}

.icon-btn{
  pointer-events:auto;
  width:44px; height:44px;
  display:flex; align-items:center; justify-content:center;
  border-radius:50%;
  background: rgba(10,14,34,.5);
  border:1px solid rgba(212,175,106,.32);
  color: var(--gold-2);
  cursor:pointer;
  -webkit-backdrop-filter: blur(10px);
  backdrop-filter: blur(10px);
  transition: background .3s, transform .2s, border-color .3s;
}
.icon-btn:active{ transform:scale(.9); background: rgba(212,175,106,.18); }
.icon-btn svg{ width:21px; height:21px; }

#soundToggle .ic-off{ display:none; }
#soundToggle.muted .ic-on{ display:none; }
#soundToggle.muted .ic-off{ display:block; }

/* ────────── Конверт ────────── */
.stage{ position:relative; width:100%; }

.invitation{
  opacity:0;
  transform: scale(.9);
  pointer-events:none;
  transition: opacity .8s cubic-bezier(.22,1,.36,1), transform .8s cubic-bezier(.22,1,.36,1);
}
.invitation.show{
  opacity:1;
  transform: scale(1);
  pointer-events:auto;
}

.question{
  font-family:var(--serif);
  font-size: clamp(1.2rem, 5.2vw, 1.5rem);
  line-height:1.5;
  color:var(--cream);
  margin: 6px auto 30px;
  max-width: 26ch;
  text-wrap:balance;
}

.envelope-wrap{
  position:absolute;
  inset:0;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:24px;
  cursor:pointer;
  transition: opacity .75s cubic-bezier(.22,1,.36,1), transform .75s cubic-bezier(.22,1,.36,1);
}
.envelope-wrap.gone{
  opacity:0;
  transform: scale(.8) translateY(-14px);
  pointer-events:none;
}

.envelope{
  position:relative;
  width: min(262px, 70vw);
  aspect-ratio: 1.6;
  perspective: 1100px;
  animation: floaty 5.5s ease-in-out infinite;
}
@keyframes floaty{
  0%,100%{ transform: translateY(0); }
  50%    { transform: translateY(-9px); }
}

.env-body{
  position:absolute;
  inset:0;
  border-radius: 12px;
  background: linear-gradient(158deg, #7a2a42 0%, #52182b 48%, #33101d 100%);
  box-shadow: 0 24px 60px rgba(0,0,0,.6),
              inset 0 0 0 1px rgba(212,175,106,.28),
              inset 0 -18px 40px rgba(0,0,0,.35);
  z-index:2;
  overflow:hidden;
}
.env-body::after{
  content:'';
  position:absolute;
  inset:0;
  background: linear-gradient(160deg, rgba(255,255,255,.09), transparent 45%);
  pointer-events:none;
}

.env-flap{
  position:absolute;
  top:0; left:0;
  width:100%;
  height:56%;
  background: linear-gradient(158deg, #8b3249 0%, #6a2136 55%, #48182a 100%);
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  transform-origin: top center;
  transform: rotateX(0deg);
  transition: transform .95s cubic-bezier(.6,0,.2,1);
  z-index:3;
  border-radius: 12px 12px 0 0;
  box-shadow: inset 0 -6px 16px rgba(0,0,0,.3);
}
.envelope.opened .env-flap{
  transform: rotateX(-178deg);
}

.env-seal{
  position:absolute;
  top:56%; left:50%;
  width:46px; height:46px;
  transform: translate(-50%,-50%);
  border-radius:50%;
  background: radial-gradient(circle at 34% 28%, #f2d79e, #c9a45c 55%, #8e6c2d);
  color:#3a1a0a;
  font-family:var(--script);
  font-size:1.55rem;
  line-height:1;
  display:flex; align-items:center; justify-content:center;
  box-shadow: 0 6px 18px rgba(0,0,0,.55),
              inset 0 1px 3px rgba(255,255,255,.65),
              inset 0 -2px 6px rgba(0,0,0,.3);
  z-index:4;
  transition: opacity .5s ease, transform .5s ease;
  padding-bottom:3px;
}
.envelope.opened .env-seal{
  opacity:0;
  transform: translate(-50%,-50%) scale(.55);
}

.env-hint{
  font-family:var(--serif);
  font-size:.86rem;
  letter-spacing:.14em;
  text-transform:uppercase;
  color:var(--gold);
  opacity:.85;
  animation: hintPulse 2.6s ease-in-out infinite;
}
@keyframes hintPulse{
  0%,100%{ opacity:.45; transform: translateY(0); }
  50%    { opacity:.95; transform: translateY(-3px); }
}

/* ────────── Появление текста ────────── */
.reveal > *{
  opacity:0;
  transform: translateY(18px);
}
.reveal.play > *{
  animation: fadeUp .95s cubic-bezier(.22,1,.36,1) forwards;
}
.reveal.play > *:nth-child(1){ animation-delay:.12s; }
.reveal.play > *:nth-child(2){ animation-delay:.40s; }
.reveal.play > *:nth-child(3){ animation-delay:.68s; }
.reveal.play > *:nth-child(4){ animation-delay:.96s; }
.reveal.play > *:nth-child(5){ animation-delay:1.24s; }
.reveal.play > *:nth-child(n+6){ animation-delay:1.5s; }

@keyframes fadeUp{
  from{ opacity:0; transform: translateY(18px); }
  to  { opacity:1; transform: translateY(0); }
}

/* ────────── Тост ────────── */
.toast{
  position:fixed;
  left:50%;
  bottom: calc(30px + env(safe-area-inset-bottom));
  transform: translate(-50%, 18px);
  background: rgba(16,13,8,.92);
  color: var(--gold-2);
  padding: 12px 24px;
  border-radius:999px;
  font-size:.9rem;
  font-family:var(--serif);
  letter-spacing:.03em;
  border:1px solid rgba(212,175,106,.35);
  opacity:0;
  pointer-events:none;
  transition: opacity .35s ease, transform .35s ease;
  z-index:50;
  -webkit-backdrop-filter: blur(12px);
  backdrop-filter: blur(12px);
  white-space:nowrap;
}
.toast.show{ opacity:1; transform: translate(-50%, 0); }

/* ────────── Дополнительно ────────── */
.final-note{
  font-family:var(--serif);
  font-style:italic;
  font-size:.95rem;
  color:var(--gold);
  opacity:.85;
  letter-spacing:.06em;
  margin-top:4px;
}

@media (max-height: 620px){
  .screen-inner{ padding-top: calc(76px + env(safe-area-inset-top)); }
  .script-name{ font-size: clamp(2rem, 9vw, 2.6rem); }
  .envelope{ width: min(220px, 62vw); }
}
</style>
</head>
<body>

<div id="app">

  <!-- ФОН -->
  <div class="bg"></div>
  <div class="city-glow"></div>
  <svg class="city" viewBox="0 0 400 280" preserveAspectRatio="xMidYMax meet" aria-hidden="true"></svg>
  <canvas id="snow"></canvas>
  <canvas id="fx"></canvas>

  <!-- ВЕРХНЯЯ ПАНЕЛЬ -->
  <div class="top-bar">
    <button class="icon-btn" id="shareBtn" aria-label="Поделиться">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"
           stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 15.5V4"/>
        <path d="M8.5 7.5 12 4l3.5 3.5"/>
        <path d="M5 13.5V19a1.5 1.5 0 0 0 1.5 1.5h11A1.5 1.5 0 0 0 19 19v-5.5"/>
      </svg>
    </button>

    <button class="icon-btn" id="soundToggle" aria-label="Звук">
      <svg class="ic-on" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"
           stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 9.5h3.4L12 5.6v12.8l-4.6-3.9H4z"/>
        <path d="M15.8 8.9a4.5 4.5 0 0 1 0 6.2"/>
        <path d="M18.5 6.3a8.2 8.2 0 0 1 0 11.4"/>
      </svg>
      <svg class="ic-off" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"
           stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 9.5h3.4L12 5.6v12.8l-4.6-3.9H4z"/>
        <path d="M16.4 9.6l4.8 4.8"/>
        <path d="M21.2 9.6l-4.8 4.8"/>
      </svg>
    </button>
  </div>

  <!-- ЭКРАНЫ -->
  <div class="screens">

    <!-- ЭКРАН 1 -->
    <section class="screen active" id="s1">
      <div class="screen-inner reveal play">
        <div class="kicker">Приглашение</div>
        <h1 class="big-title">Для одной<br>особенной<br>девушки…</h1>
        <div style="height:34px"></div>
        <button class="btn primary" data-next="s2">
          <span class="shine"></span>Открыть приглашение
        </button>
      </div>
    </section>

    <!-- ЭКРАН 2 -->
    <section class="screen" id="s2">
      <div class="screen-inner reveal">
        <h2 class="script-name">Азалия,</h2>
        <p class="lead">у меня есть для тебя кое-что особенное <span class="heart">❤️</span></p>
        <p class="text">
          Этот год подарил мне много разных моментов. Но некоторые из них
          стали по-настоящему особенными благодаря тебе. И мне хочется,
          чтобы следующий год мы тоже встретили вместе.
        </p>
        <button class="btn" data-next="s3">Продолжить</button>
      </div>
    </section>

    <!-- ЭКРАН 3 -->
    <section class="screen" id="s3">
      <div class="screen-inner reveal">
        <h2 class="script-name" style="font-size:clamp(1.9rem,8.5vw,2.7rem);">
          Знаешь, чего мне хочется<br>в эту новогоднюю ночь?
        </h2>
        <p class="text">
          Не просто увидеть бой курантов, загадать желание
          и проводить старый год.
        </p>
        <p class="text">
          Мне хочется быть рядом с тобой, обнять тебя, улыбаться,
          смеяться и создавать новые воспоминания. Чтобы в полночь
          самым главным было не то, что происходит вокруг,
          а то, что мы вместе.
        </p>
        <button class="btn primary" data-next="s4">
          <span class="shine"></span>Продолжить
        </button>
      </div>
    </section>

    <!-- ЭКРАН 4 — КОНВЕРТ -->
    <section class="screen" id="s4">
      <div class="screen-inner">
        <div class="stage">

          <div class="invitation" id="invitation">
            <h2 class="script-name">Азалечка,</h2>
            <p class="question">
              ты согласна встретить<br>Новый год со мной? <span class="heart">❤️</span>
            </p>
            <div class="btn-row">
              <button class="btn primary" id="yesBtn">
                <span class="shine"></span>Конечно, любимый! ❤️
              </button>
              <button class="btn ghost" id="thinkBtn">
                А можно ещё раз подумать? 😏
              </button>
            </div>
          </div>

          <div class="envelope-wrap" id="envelopeWrap">
            <div class="envelope" id="envelope">
              <div class="env-body"></div>
              <div class="env-flap"></div>
              <div class="env-seal">A</div>
            </div>
            <div class="env-hint">нажми, чтобы открыть</div>
          </div>

        </div>
      </div>
    </section>

    <!-- ЭКРАН 5 — ДА -->
    <section class="screen" id="s5">
      <div class="screen-inner reveal">
        <h2 class="script-name" style="font-size:clamp(2.1rem,9.5vw,3rem);">
          Тогда решено!
        </h2>
        <p class="lead" style="margin-bottom:18px;">
          Встречаем Новый год вместе! <span class="heart">❤️</span>
        </p>
        <div class="divider"></div>
        <p class="text" style="margin-bottom:14px;">
          И пусть в новом году у нас будет ещё больше поводов
          быть счастливыми друг с другом.
        </p>
        <p class="final-note">— с любовью, только твой</p>
      </div>
    </section>

    <!-- ЭКРАН 6 — ПОДУМАТЬ -->
    <section class="screen" id="s6">
      <div class="screen-inner reveal">
        <h2 class="script-name" style="font-size:clamp(1.9rem,8.5vw,2.7rem);">
          Я, конечно, подожду…
        </h2>
        <p class="text">
          Но уже мысленно накрыл праздничный стол на двоих 😍
        </p>
        <div class="divider"></div>
        <button class="btn primary" id="backToInvite">
          <span class="shine"></span>Вернуться к приглашению
        </button>
      </div>
    </section>

  </div>

  <div class="toast" id="toast"></div>
</div>

<script>
(function(){
  'use strict';

  /* ═══════════════════════════════════════════
     ЗВУК (Web Audio API — без внешних файлов)
     ═══════════════════════════════════════════ */
  let audioCtx = null;
  let soundOn = true;

  function ensureAudio(){
    if(!audioCtx){
      try{
        const AC = window.AudioContext || window.webkitAudioContext;
        if(AC) audioCtx = new AC();
      }catch(e){ /* нет поддержки — ок */ }
    }
    if(audioCtx && audioCtx.state === 'suspended'){
      audioCtx.resume().catch(function(){});
    }
  }

  function tone(freq, dur, vol, type, delay){
    if(!soundOn || !audioCtx) return;
    dur   = dur   || 0.6;
    vol   = vol   || 0.055;
    type  = type  || 'sine';
    delay = delay || 0;

    const t = audioCtx.currentTime + delay;
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();

    osc.type = type;
    osc.frequency.setValueAtTime(freq, t);

    gain.gain.setValueAtTime(0.0001, t);
    gain.gain.linearRampToValueAtTime(vol, t + 0.02);
    gain.gain.exponentialRampToValueAtTime(0.0001, t + dur);

    osc.connect(gain);
    gain.connect(audioCtx.destination);

    osc.start(t);
    osc.stop(t + dur + 0.06);
  }

  function playChime(){
    ensureAudio();
    tone(880.0,  0.55, 0.045, 'sine', 0);
    tone(1318.5, 0.65, 0.030, 'sine', 0.07);
  }

  function playOpen(){
    ensureAudio();
    tone(523.25, 0.7, 0.040, 'sine', 0);
    tone(783.99, 0.8, 0.032, 'sine', 0.09);
    tone(1046.5, 0.9, 0.028, 'sine', 0.18);
  }

  function playCelebration(){
    ensureAudio();
    const notes = [523.25, 659.25, 783.99, 1046.50, 1318.51, 1567.98, 2093.00];
    notes.forEach(function(f, i){
      tone(f, 1.0, 0.050, 'sine', i * 0.13);
    });
    setTimeout(function(){
      tone(783.99, 1.4, 0.030, 'sine', 0);
      tone(1046.50, 1.4, 0.024, 'sine', 0.1);
      tone(1318.51, 1.6, 0.020, 'sine', 0.2);
    }, 1100);
  }

  /* ═══════════════════════════════════════════
     ГОРОД (SVG генерируется)
     ═══════════════════════════════════════════ */
  function buildCity(){
    const svg = document.querySelector('.city');
    const W = 400, H = 280;
    const parts = [];

    parts.push(
      '<defs>' +
        '<linearGradient id="bldg" x1="0" y1="0" x2="0" y2="1">' +
          '<stop offset="0%"   stop-color="#17213f"/>' +
          '<stop offset="55%"  stop-color="#0e1429"/>' +
          '<stop offset="100%" stop-color="#060913"/>' +
        '</linearGradient>' +
        '<linearGradient id="bldg2" x1="0" y1="0" x2="0" y2="1">' +
          '<stop offset="0%"   stop-color="#1e2947"/>' +
          '<stop offset="100%" stop-color="#0a1020"/>' +
        '</linearGradient>' +
      '</defs>'
    );

    let x = -25;
    while(x < W + 25){
      const w = 26 + Math.random() * 40;
      const h = 55 + Math.random() * 150;
      const y = H - h;
      const grad = Math.random() > 0.72 ? 'url(#bldg2)' : 'url(#bldg)';

      parts.push(
        '<rect x="' + x.toFixed(1) + '" y="' + y.toFixed(1) + '" ' +
        'width="' + w.toFixed(1) + '" height="' + h.toFixed(1) + '" ' +
        'fill="' + grad + '"/>'
      );

      // Окна
      const cols = Math.max(1, Math.floor(w / 11));
      const rows = Math.max(1, Math.floor(h / 13));
      const cw = 3.6, ch = 4.6;
      const gapX = (w - cols * cw) / (cols + 1);
      const gapY = (h - rows * ch) / (rows + 1);

      for(let i = 0; i < cols; i++){
        for(let j = 0; j < rows; j++){
          if(Math.random() > 0.58) continue;
          const wx = x + gapX + i * (cw + gapX);
          const wy = y + gapY + j * (ch + gapY);
          const delay = (Math.random() * 4.5).toFixed(2);
          const dur   = (2.4 + Math.random() * 3.2).toFixed(2);
          parts.push(
            '<rect class="win" x="' + wx.toFixed(1) + '" y="' + wy.toFixed(1) + '" ' +
            'width="' + cw + '" height="' + ch + '" rx="0.9" fill="#ffd98a" ' +
            'style="animation-delay:' + delay + 's;animation-duration:' + dur + 's"/>'
          );
        }
      }

      x += w + 2.5 + Math.random() * 7.5;
    }

    svg.innerHTML = parts.join('');
  }

  /* ═══════════════════════════════════════════
     СНЕГ
     ═══════════════════════════════════════════ */
  const snowCvs = document.getElementById('snow');
  const sctx = snowCvs.getContext('2d');
  let SW = 0, SH = 0, flakes = [];

  function initSnow(){
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    SW = window.innerWidth;
    SH = window.innerHeight;

    snowCvs.width  = Math.floor(SW * dpr);
    snowCvs.height = Math.floor(SH * dpr);
    snowCvs.style.width  = SW + 'px';
    snowCvs.style.height = SH + 'px';
    sctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    const count = Math.min(150, Math.max(60, Math.floor(SW * SH / 5200)));
    flakes = [];
    for(let i = 0; i < count; i++){
      flakes.push({
        x: Math.random() * SW,
        y: Math.random() * SH,
        r: 0.6 + Math.random() * 2.3,
        vy: 0.28 + Math.random() * 1.15,
        vx: -0.28 + Math.random() * 0.56,
        sway: Math.random() * Math.PI * 2,
        swaySpeed: 0.005 + Math.random() * 0.016,
        opacity: 0.28 + Math.random() * 0.62
      });
    }
  }

  function drawSnow(){
    sctx.clearRect(0, 0, SW, SH);
    for(let i = 0; i < flakes.length; i++){
      const f = flakes[i];
      f.y += f.vy;
      f.sway += f.swaySpeed;
      f.x += f.vx + Math.sin(f.sway) * 0.5;

      if(f.y > SH + 6){ f.y = -6; f.x = Math.random() * SW; }
      if(f.x > SW + 6) f.x = -6;
      if(f.x < -6)     f.x = SW + 6;

      sctx.beginPath();
      sctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
      sctx.fillStyle = 'rgba(255,255,255,' + f.opacity.toFixed(3) + ')';
      sctx.fill();
    }
  }

  /* ═══════════════════════════════════════════
     ПРАЗДНИЧНЫЕ ЭФФЕКТЫ (конфетти + фейерверк)
     ═══════════════════════════════════════════ */
  const fxCvs = document.getElementById('fx');
  const fctx = fxCvs.getContext('2d');
  let FXW = 0, FXH = 0;
  let confetti = [];
  let sparks = [];

  function initFx(){
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    FXW = window.innerWidth;
    FXH = window.innerHeight;

    fxCvs.width  = Math.floor(FXW * dpr);
    fxCvs.height = Math.floor(FXH * dpr);
    fxCvs.style.width  = FXW + 'px';
    fxCvs.style.height = FXH + 'px';
    fctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }

  const CONFETTI_COLORS = ['#f0d090','#d4af6a','#e8b04b','#c94f6d','#a8324a','#f6f1e8','#ffd98a'];

  function spawnConfetti(n){
    n = n || 70;
    for(let i = 0; i < n; i++){
      confetti.push({
        x: Math.random() * FXW,
        y: -20 - Math.random() * FXH * 0.6,
        w: 5 + Math.random() * 8,
        h: 7 + Math.random() * 10,
        vy: 1.4 + Math.random() * 2.6,
        vx: -1.1 + Math.random() * 2.2,
        rot: Math.random() * Math.PI * 2,
        vr: -0.12 + Math.random() * 0.24,
        sway: Math.random() * Math.PI * 2,
        color: CONFETTI_COLORS[Math.floor(Math.random() * CONFETTI_COLORS.length)]
      });
    }
  }

  function spawnBurst(){
    const cx = FXW * (0.18 + Math.random() * 0.64);
    const cy = FXH * (0.12 + Math.random() * 0.38);
    const count = 42 + Math.floor(Math.random() * 34);
    const color = CONFETTI_COLORS[Math.floor(Math.random() * CONFETTI_COLORS.length)];

    for(let i = 0; i < count; i++){
      const a = (Math.PI * 2 * i) / count + Math.random() * 0.12;
      const sp = 1.4 + Math.random() * 3.6;
      sparks.push({
        x: cx, y: cy,
        vx: Math.cos(a) * sp,
        vy: Math.sin(a) * sp,
        life: 1,
        decay: 0.011 + Math.random() * 0.013,
        color: color,
        size: 1.4 + Math.random() * 1.7
      });
    }
  }

  function drawFx(){
    fctx.clearRect(0, 0, FXW, FXH);

    // Конфетти
    if(confetti.length){
      for(let i = confetti.length - 1; i >= 0; i--){
        const p = confetti[i];
        p.y += p.vy;
        p.sway += 0.045;
        p.x += p.vx + Math.sin(p.sway) * 0.85;
        p.rot += p.vr;

        if(p.y > FXH + 40){ confetti.splice(i, 1); continue; }

        fctx.save();
        fctx.translate(p.x, p.y);
        fctx.rotate(p.rot);
        fctx.globalAlpha = 0.92;
        fctx.fillStyle = p.color;
        fctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
        fctx.restore();
      }
      fctx.globalAlpha = 1;
    }

    // Фейерверк (аддитивное свечение)
    if(sparks.length){
      fctx.globalCompositeOperation = 'lighter';
      for(let i = sparks.length - 1; i >= 0; i--){
        const b = sparks[i];
        b.x += b.vx;
        b.y += b.vy;
        b.vy += 0.032;
        b.vx *= 0.986;
        b.vy *= 0.986;
        b.life -= b.decay;

        if(b.life <= 0){ sparks.splice(i, 1); continue; }

        fctx.globalAlpha = Math.max(0, b.life);
        fctx.fillStyle = b.color;
        fctx.beginPath();
        fctx.arc(b.x, b.y, b.size * b.life, 0, Math.PI * 2);
        fctx.fill();
      }
      fctx.globalAlpha = 1;
      fctx.globalCompositeOperation = 'source-over';
    }
  }

  function startCelebration(){
    spawnConfetti(95);
    let n = 0;
    const iv = setInterval(function(){
      spawnBurst();
      n++;
      if(n >= 7) clearInterval(iv);
    }, 520);

    setTimeout(function(){ spawnConfetti(65); }, 1400);
    setTimeout(function(){ spawnConfetti(65); }, 3200);
    setTimeout(function(){ spawnConfetti(55); }, 5200);

    playCelebration();
  }

  /* ═══════════════════════════════════════════
     ОБЩИЙ ЦИКЛ АНИМАЦИИ
     ═══════════════════════════════════════════ */
  function tick(){
    drawSnow();
    drawFx();
    requestAnimationFrame(tick);
  }

  /* ═══════════════════════════════════════════
     НАВИГАЦИЯ
     ═══════════════════════════════════════════ */
  function goTo(id){
    const cur = document.querySelector('.screen.active');
    if(cur) cur.classList.remove('active');

    const next = document.getElementById(id);
    if(!next) return;

    next.scrollTop = 0;
    next.classList.add('active');

    // Перезапуск анимаций появления
    next.querySelectorAll('.reveal').forEach(function(el){
      el.classList.remove('play');
      void el.offsetWidth;
      el.classList.add('play');
    });

    if(id === 's5'){
      setTimeout(startCelebration, 320);
    } else {
      playChime();
    }
  }

  /* ═══════════════════════════════════════════
     КОНВЕРТ
     ═══════════════════════════════════════════ */
  const envelopeWrap = document.getElementById('envelopeWrap');
  const envelope     = document.getElementById('envelope');
  const invitation   = document.getElementById('invitation');

  envelopeWrap.addEventListener('click', function(){
    if(envelopeWrap.classList.contains('opened')) return;

    envelopeWrap.classList.add('opened');
    envelope.classList.add('opened');
    playOpen();

    setTimeout(function(){
      envelopeWrap.classList.add('gone');
      invitation.classList.add('show');
    }, 780);
  });

  /* ═══════════════════════════════════════════
     КНОПКИ
     ═══════════════════════════════════════════ */
  document.querySelectorAll('[data-next]').forEach(function(btn){
    btn.addEventListener('click', function(){
      goTo(btn.dataset.next);
    });
  });

  document.getElementById('yesBtn').addEventListener('click', function(){
    goTo('s5');
  });

  document.getElementById('thinkBtn').addEventListener('click', function(){
    goTo('s6');
  });

  document.getElementById('backToInvite').addEventListener('click', function(){
    goTo('s4');
    // Конверт уже открыт — приглашение показываем сразу
    setTimeout(function(){
      envelopeWrap.classList.add('gone');
      invitation.classList.add('show');
    }, 100);
  });

  /* ═══════════════════════════════════════════
     ЗВУК — ПЕРЕКЛЮЧАТЕЛЬ
     ═══════════════════════════════════════════ */
  const soundToggle = document.getElementById('soundToggle');

  soundToggle.addEventListener('click', function(){
    soundOn = !soundOn;
    soundToggle.classList.toggle('muted', !soundOn);
    ensureAudio();
    if(soundOn) playChime();
  });

  /* ═══════════════════════════════════════════
     ПОДЕЛИТЬСЯ
     ═══════════════════════════════════════════ */
  const toastEl = document.getElementById('toast');
  let toastTimer = null;

  function toast(msg){
    toastEl.textContent = msg;
    toastEl.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function(){
      toastEl.classList.remove('show');
    }, 2400);
  }

  document.getElementById('shareBtn').addEventListener('click', async function(){
    const shareData = {
      title: 'Приглашение для Азалии ❤️',
      text: 'У меня есть кое-что особенное для тебя… Открой 💫',
      url: window.location.href
    };

    try{
      if(navigator.share){
        await navigator.share(shareData);
      } else if(navigator.clipboard && navigator.clipboard.writeText){
        await navigator.clipboard.writeText(window.location.href);
        toast('Ссылка скопирована ✨');
      } else {
        // Резервный вариант
        const ta = document.createElement('textarea');
        ta.value = window.location.href;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        toast('Ссылка скопирована ✨');
      }
    }catch(err){
      // Пользователь отменил — тишина
    }
  });

  /* ═══════════════════════════════════════════
     РАЗМЕРЫ / РЕСАЙЗ
     ═══════════════════════════════════════════ */
  let resizeTimer = null;
  function handleResize(){
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(function(){
      initSnow();
      initFx();
    }, 120);
  }

  window.addEventListener('resize', handleResize);
  window.addEventListener('orientationchange', handleResize);

  /* ═══════════════════════════════════════════
     СТАРТ
     ═══════════════════════════════════════════ */
  buildCity();
  initSnow();
  initFx();
  requestAnimationFrame(tick);

  // Небольшая задержка — даём шрифтам подгрузиться
  window.addEventListener('load', function(){
    initSnow();
    initFx();
  });

})();
</script>
</body>
</html>