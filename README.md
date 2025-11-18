 
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>CoinDash — Free Browser Game</title>
  <meta name="description" content="Play CoinDash — collect coins, avoid obstacles. Monetized-ready HTML5 game with ad placeholders and deployment instructions." />
  <style>
    /* Simple clean styles — mobile-first */
    :root{font-family:Inter,system-ui,Segoe UI,Roboto,Arial,sans-serif}
    body{margin:0;display:flex;min-height:100vh;flex-direction:column;align-items:center;justify-content:flex-start;background:linear-gradient(180deg,#0f172a,#071028);color:#e6eef8}
    header{width:100%;max-width:980px;padding:18px 16px;display:flex;align-items:center;justify-content:space-between}
    h1{font-size:20px;margin:0}
    .container{width:100%;max-width:980px;padding:16px}
    .game-wrap{background:linear-gradient(180deg,#08122a,#021022);border-radius:14px;padding:12px;box-shadow:0 6px 30px rgba(2,6,23,0.6)}
    canvas{display:block;margin:0 auto;border-radius:8px;background:#07132a}
    .hud{display:flex;gap:12px;justify-content:center;padding:8px 0}
    .btn{background:#0ea5a0;border:none;padding:10px 14px;border-radius:8px;color:#002;cursor:pointer;font-weight:600}
    .muted{opacity:0.8;font-size:13px}
    footer{width:100%;max-width:980px;padding:16px;text-align:center;font-size:13px;color:#b9c7d9}
    /* Ad placeholder style */
    .ad-slot{width:100%;max-width:728px;height:90px;margin:14px auto;border-radius:8px;background:linear-gradient(90deg,#08334a,#072033);display:flex;align-items:center;justify-content:center;color:#89c2ff;border:2px dashed rgba(137,194,255,0.12)}
    @media(max-width:600px){.ad-slot{height:60px}}
  </style>
</head>
<body>
  <header>
    <h1>CoinDash — Play & Earn (Ad-ready)</h1>
    <div class="muted">Visitors: <span id="visCount">0</span></div>
  </header>  <div class="container">
    <div class="game-wrap">
      <!-- Ad placeholder (replace with AdSense code once approved) -->
      <div class="ad-slot" id="topAd">AD SLOT — Replace this div with AdSense code</div><canvas id="game" width="800" height="480"></canvas>

  <div class="hud">
    <div>Score: <strong id="score">0</strong></div>
    <div>Lives: <strong id="lives">3</strong></div>
    <button class="btn" id="startBtn">Start</button>
    <button class="btn" id="muteBtn">Mute</button>
  </div>

  <!-- Ad placeholder (replace with AdSense code once approved) -->
  <div class="ad-slot" id="bottomAd">AD SLOT — Replace this div with AdSense code</div>

  <p class="muted" style="text-align:center;padding:8px 12px">Tip: Host on GitHub Pages / Netlify. Apply for Google AdSense to serve ads in the AD SLOT divs.</p>
</div>

<section style="margin-top:14px;color:#cfe9ff;background:rgba(255,255,255,0.02);padding:12px;border-radius:8px">
  <h3 style="margin:0 0 8px 0">How monetization works (quick)</h3>
  <ol style="margin:0 0 0 16px;padding:0">
    <li>Host this page on a public domain (GitHub Pages, Netlify, Vercel, or your own hosting).</li>
    <li>Sign up for Google AdSense and add the AdSense &lt;script&gt; in the &lt;head&gt; and the ad slot code where the placeholder divs are.</li>
    <li>Promote the page. You earn when users view/click ads or engage with rewarded ad units (if using an ad network that supports games).</li>
  </ol>
</section>

<section style="margin-top:12px;color:#cfe9ff;padding:12px;border-radius:8px;background:rgba(255,255,255,0.02)">
  <h3 style="margin:0 0 8px 0">Hosting & Deployment (quick list)</h3>
  <ul style="margin:0 0 0 16px;padding:0">
    <li>GitHub Pages — free for static sites. Push this file to a repo and enable Pages.</li>
    <li>Netlify / Vercel — drag & drop or connect to repo (good for continuous deploys).</li>
    <li>Buy a domain (optional) to appear trustworthy for AdSense approval.</li>
  </ul>
</section>

<section style="margin-top:12px;color:#cfe9ff;padding:12px;border-radius:8px;background:rgba(255,255,255,0.02)">
  <h3 style="margin:0 0 8px 0">Notes & Next steps</h3>
  <ul style="margin:0 0 0 16px;padding:0">
    <li>AdSense requires a live site with original content and privacy policy.</li>
    <li>Replace the ad-slot DIVs with AdSense ad units after approval.</li>
    <li>Consider analytics (Google Analytics / Plausible) and a simple privacy policy page.</li>
  </ul>
</section>

  </div>  <footer>Made for you — modify freely. Ready to deploy.</footer>  <script>
    // Simple canvas dodger game — collect coins, dodge obstacles
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const startBtn = document.getElementById('startBtn');
    const muteBtn = document.getElementById('muteBtn');
    const scoreEl = document.getElementById('score');
    const livesEl = document.getElementById('lives');
    const visCountEl = document.getElementById('visCount');

    // Basic state
    let width = canvas.width, height = canvas.height;
    let running = false, muted = false;
    let score = 0, lives = 3;
    let player, obstacles = [], coins = [], frames = 0;

    // Increase visitor count (simple local counter; replace with backend for real unique visitors)
    let visits = Number(localStorage.getItem('visits') || 0) + 1;
    localStorage.setItem('visits', visits);
    visCountEl.textContent = visits;

    function reset(){
      score = 0; lives = 3; frames = 0; obstacles = []; coins = [];
      player = {x: width/2 - 18, y: height - 70, w:36, h:36, speed:6};
      updateHud();
    }

    function updateHud(){
      scoreEl.textContent = score;
      livesEl.textContent = lives;
    }

    function spawnObstacle(){
      const w = 30 + Math.random()*40; const x = Math.random()*(width-w);
      obstacles.push({x, y:-40, w, h:18 + Math.random()*20, speed:2 + Math.random()*2});
    }
    function spawnCoin(){
      const x = 20 + Math.random()*(width-40);
      coins.push({x, y:-20, r:8, speed:1.5 + Math.random()*1.5});
    }

    function loop(){
      if(!running) return;
      frames++;
      ctx.clearRect(0,0,width,height);

      // background grid
      for(let i=0;i<height;i+=40){ctx.fillStyle='rgba(255,255,255,0.01)';ctx.fillRect(0,i,width,1)}

      // player
      ctx.fillStyle='#7ee787';
      ctx.fillRect(player.x, player.y, player.w, player.h);

      // obstacles
      for(let i=obstacles.length-1;i>=0;i--){
        let ob = obstacles[i]; ob.y += ob.speed; ctx.fillStyle='#ff6b6b'; ctx.fillRect(ob.x, ob.y, ob.w, ob.h);
        if(ob.y > height){obstacles.splice(i,1)}
        // collision
        if(rectIntersect(player, ob)){lives--; obstacles.splice(i,1); updateHud(); if(lives<=0){gameOver()}}
      }

      // coins
      for(let i=coins.length-1;i>=0;i--){
        let c = coins[i]; c.y += c.speed; drawCircle(c.x,c.y,c.r);
        if(c.y > height){coins.splice(i,1)}
        if(circleRectIntersect(c, player)){score+=10; coins.splice(i,1); updateHud()}
      }

      // spawn logic
      if(frames % 80 === 0) spawnObstacle();
      if(frames % 120 === 0) spawnCoin();

      requestAnimationFrame(loop);
    }

    // helpers
    function drawCircle(x,y,r){ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fillStyle='#ffd166';ctx.fill();}
    function rectIntersect(a,b){return !(b.x > a.x + a.w || b.x + b.w < a.x || b.y > a.y + a.h || b.y + b.h < a.y)}
    function circleRectIntersect(circle, rect){
      const distX = Math.abs(circle.x - rect.x-rect.w/2);
      const distY = Math.abs(circle.y - rect.y-rect.h/2);
      if(distX > (rect.w/2 + circle.r)) return false;
      if(distY > (rect.h/2 + circle.r)) return false;
      if(distX <= (rect.w/2)) return true;
      if(distY <= (rect.h/2)) return true;
      const dx = distX - rect.w/2; const dy = distY - rect.h/2; return (dx*dx+dy*dy <= (circle.r*circle.r));
    }

    // input
    canvas.addEventListener('mousemove', e => {
      const rect = canvas.getBoundingClientRect();
      const mx = e.clientX - rect.left; player.x = Math.max(0, Math.min(width - player.w, mx - player.w/2));
    });

    // touch
    canvas.addEventListener('touchmove', e => {e.preventDefault(); const t = e.touches[0]; const rect = canvas.getBoundingClientRect(); const mx = t.clientX - rect.left; player.x = Math.max(0, Math.min(width - player.w, mx - player.w/2));}, {passive:false});

    function gameOver(){running=false; alert('Game Over. Score: ' + score);}

    startBtn.addEventListener('click', ()=>{ if(!running){reset(); running=true; loop()} });
    muteBtn.addEventListener('click', ()=>{ muted = !muted; muteBtn.textContent = muted ? 'Unmute' : 'Mute' });

    // resizing
    window.addEventListener('resize', ()=>{
      // scale canvas while keeping aspect ratio (simple approach)
      const wrap = canvas.parentElement.offsetWidth - 40; const scale = Math.min(1, wrap / width);
      canvas.style.width = Math.round(width*scale) + 'px';
    });
    window.dispatchEvent(new Event('resize'));

    // IMPORTANT: Integrate AdSense after approval. Example (add in <head>):
    // <script data-ad-client="ca-pub-XXXXXXXXXXXXX" async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>// And replace <div class="ad-slot" id="topAd"> with the ad unit code supplied by AdSense.

// OPTIONAL: Add visitor analytics and backend endpoints for unique visitor counting and payouts.

  </script>
</body>
</html>