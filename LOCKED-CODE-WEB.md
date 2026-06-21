<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vault</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&family=Inter:wght@400;500&display=swap');

  :root{
    --bg: #0D1117;
    --surface: #161B22;
    --surface-2: #1C2330;
    --text: #E6E8EB;
    --muted: #8B949E;
    --accent: #5EEAD4;
    --accent-dim: #2C9F8F;
    --danger: #F2735C;
  }

  *{ box-sizing: border-box; }

  html, body{
    margin:0; padding:0; height:100%;
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    overflow: hidden;
  }

  #app{ position:relative; width:100%; height:100vh; }

  /* ---------- LOCK SCREEN ---------- */
  #lock{
    position:absolute; inset:0;
    display:flex; align-items:center; justify-content:center;
    background:
      radial-gradient(circle at 50% 20%, rgba(94,234,212,0.06), transparent 60%),
      var(--bg);
    transition: opacity 0.5s ease, transform 0.5s ease;
    z-index: 10;
  }

  #lock.hidden{
    opacity: 0;
    transform: scale(1.04);
    pointer-events: none;
  }

  .lock-card{
    width: min(360px, 88vw);
    text-align: center;
  }

  .lock-icon{
    width: 44px; height: 44px;
    margin: 0 auto 22px;
    border-radius: 12px;
    background: var(--surface);
    border: 1px solid #2A3140;
    display:flex; align-items:center; justify-content:center;
  }

  .lock-icon svg{ width: 20px; height: 20px; stroke: var(--accent); }

  .lock-title{
    font-family: 'Outfit', sans-serif;
    font-weight: 600;
    font-size: 1.3rem;
    letter-spacing: 0.01em;
    margin: 0 0 6px;
  }

  .lock-sub{
    color: var(--muted);
    font-size: 0.88rem;
    margin: 0 0 30px;
  }

  .dots{
    display:flex;
    justify-content:center;
    gap: 16px;
    margin-bottom: 34px;
  }

  .dot{
    width: 14px; height: 14px;
    border-radius: 50%;
    background: var(--surface);
    border: 1.5px solid #2A3140;
    transition: background 0.15s ease, border-color 0.15s ease, transform 0.15s ease;
  }

  .dot.filled{
    background: var(--accent);
    border-color: var(--accent);
    transform: scale(1.1);
  }

  .dots.error .dot{
    border-color: var(--danger);
    background: var(--danger);
  }

  .dots.shake{
    animation: shake 0.4s ease;
  }

  @keyframes shake{
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-8px); }
    40% { transform: translateX(8px); }
    60% { transform: translateX(-6px); }
    80% { transform: translateX(6px); }
  }

  .keypad{
    display:grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    max-width: 280px;
    margin: 0 auto;
  }

  .key{
    aspect-ratio: 1;
    border-radius: 50%;
    border: 1px solid #2A3140;
    background: var(--surface);
    color: var(--text);
    font-family: 'JetBrains Mono', monospace;
    font-size: 1.15rem;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.12s ease, border-color 0.12s ease, transform 0.08s ease;
    user-select: none;
  }

  .key:hover{ background: var(--surface-2); border-color: var(--accent-dim); }
  .key:active{ transform: scale(0.94); }

  .key.action{
    background: transparent;
    border: none;
    color: var(--muted);
    font-family: 'Inter', sans-serif;
    font-size: 0.8rem;
  }

  .key.action:hover{ color: var(--text); background: transparent; }

  .lock-hint{
    margin-top: 22px;
    font-size: 0.76rem;
    color: var(--muted);
    min-height: 1em;
  }

  /* ---------- CONTENT (inside, post-unlock) ---------- */
  #content{
    position:absolute; inset:0;
    overflow-y: auto;
    background: var(--bg);
    opacity: 0;
    transform: scale(0.98);
    pointer-events: none;
    transition: opacity 0.5s ease 0.15s, transform 0.5s ease 0.15s;
  }

  #content.visible{
    opacity: 1;
    transform: scale(1);
    pointer-events: auto;
  }

  .content-inner{
    max-width: 760px;
    margin: 0 auto;
    padding: 90px 28px 60px;
  }

  .eyebrow{
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem;
    color: var(--accent);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-bottom: 14px;
  }

  .content-inner h1{
    font-family: 'Outfit', sans-serif;
    font-weight: 700;
    font-size: clamp(2rem, 5vw, 2.8rem);
    margin: 0 0 16px;
    line-height: 1.15;
  }

  .content-inner p.lead{
    color: var(--muted);
    font-size: 1.05rem;
    line-height: 1.6;
    max-width: 540px;
    margin: 0 0 36px;
  }

  .block{
    background: var(--surface);
    border: 1px solid #21283A;
    border-radius: 14px;
    padding: 22px 24px;
    margin-bottom: 14px;
  }

  .block h3{
    font-family: 'Outfit', sans-serif;
    font-size: 1.02rem;
    margin: 0 0 6px;
  }

  .block p{
    color: var(--muted);
    font-size: 0.92rem;
    line-height: 1.55;
    margin: 0;
  }

  .lock-again{
    margin-top: 30px;
    background: none;
    border: 1px solid #2A3140;
    color: var(--muted);
    font-size: 0.82rem;
    padding: 9px 16px;
    border-radius: 8px;
    cursor: pointer;
    font-family: 'Inter', sans-serif;
  }

  .lock-again:hover{ color: var(--text); border-color: var(--accent-dim); }
</style>
</head>
<body>

<div id="app">

  <!-- LOCK SCREEN -->
  <div id="lock">
    <div class="lock-card">
      <div class="lock-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="5" y="11" width="14" height="10" rx="2"></rect>
          <path d="M8 11V7a4 4 0 1 1 8 0v4"></path>
        </svg>
      </div>
      <h1 class="lock-title">Enter passcode</h1>
      <p class="lock-sub">This page is locked. Enter the 4-digit code to continue.</p>

      <div class="dots" id="dots">
        <div class="dot"></div>
        <div class="dot"></div>
        <div class="dot"></div>
        <div class="dot"></div>
      </div>

      <div class="keypad" id="keypad">
        <button class="key" data-num="1">1</button>
        <button class="key" data-num="2">2</button>
        <button class="key" data-num="3">3</button>
        <button class="key" data-num="4">4</button>
        <button class="key" data-num="5">5</button>
        <button class="key" data-num="6">6</button>
        <button class="key" data-num="7">7</button>
        <button class="key" data-num="8">8</button>
        <button class="key" data-num="9">9</button>
        <button class="key action" id="clearBtn">Clear</button>
        <button class="key" data-num="0">0</button>
        <button class="key action" id="delBtn">⌫</button>
      </div>

      <div class="lock-hint" id="hint">&nbsp;</div>
    </div>
  </div>

  <!-- CONTENT BEHIND THE LOCK -->
  <div id="content">
    <div class="content-inner">
      <div class="eyebrow">Unlocked</div>
      <h1>You're in.</h1>
      <p class="lead">This is the placeholder content area. Replace this section with whatever the site is actually for — text, images, links, a dashboard, anything.</p>

      <div class="block">
        <h3>Replace this block</h3>
        <p>Swap this text and the blocks below with your real content. The lock screen sits in front of this and only goes away once the correct code is entered.</p>
      </div>

      <div class="block">
        <h3>Another section</h3>
        <p>Add as many of these as you need, or delete this entirely and build your own layout inside #content.</p>
      </div>

      <button class="lock-again" id="lockAgain">Lock again</button>
    </div>
  </div>

</div>

<script>
  // ---- CHANGE THE PASSCODE HERE ----
  const PASSCODE = "1234";
  // -----------------------------------

  let entered = "";
  const dotsEl = document.getElementById('dots');
  const dots = dotsEl.querySelectorAll('.dot');
  const hint = document.getElementById('hint');
  const lockEl = document.getElementById('lock');
  const contentEl = document.getElementById('content');

  function renderDots(){
    dots.forEach((d, i) => d.classList.toggle('filled', i < entered.length));
  }

  function reset(){
    entered = "";
    renderDots();
  }

  function checkCode(){
    if(entered === PASSCODE){
      hint.textContent = "";
      setTimeout(() => {
        lockEl.classList.add('hidden');
        contentEl.classList.add('visible');
      }, 150);
    } else {
      hint.textContent = "Incorrect passcode, try again";
      dotsEl.classList.add('error', 'shake');
      setTimeout(() => {
        dotsEl.classList.remove('error', 'shake');
        reset();
      }, 420);
    }
  }

  document.getElementById('keypad').addEventListener('click', (e) => {
    const btn = e.target.closest('.key');
    if(!btn) return;

    if(btn.id === 'clearBtn'){
      reset();
      hint.textContent = "";
      return;
    }
    if(btn.id === 'delBtn'){
      entered = entered.slice(0, -1);
      renderDots();
      return;
    }

    if(btn.dataset.num !== undefined && entered.length < 4){
      entered += btn.dataset.num;
      renderDots();
      if(entered.length === 4){
        setTimeout(checkCode, 120);
      }
    }
  });

  document.addEventListener('keydown', (e) => {
    if(lockEl.classList.contains('hidden')) return;
    if(/^[0-9]$/.test(e.key) && entered.length < 4){
      entered += e.key;
      renderDots();
      if(entered.length === 4) setTimeout(checkCode, 120);
    } else if(e.key === 'Backspace'){
      entered = entered.slice(0, -1);
      renderDots();
    }
  });

  document.getElementById('lockAgain').addEventListener('click', () => {
    contentEl.classList.remove('visible');
    lockEl.classList.remove('hidden');
    reset();
    hint.textContent = "";
  });
</script>

</body>
</html>