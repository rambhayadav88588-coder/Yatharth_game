<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>मेट्रो रनर - 3-लेन एंडलेस रनिंग गेम</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      width: 100%;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      background: #020617;
      color: #ffffff;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      touch-action: manipulation;
    }

    .app {
      display: flex;
      flex-direction: column;
      width: 100%;
      height: 100%;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 10px 16px;
      background: rgba(15, 23, 42, 0.96);
      border-bottom: 1px solid #1e293b;
      flex-shrink: 0;
    }

    .hud-stats {
      display: flex;
      align-items: center;
      gap: 18px;
    }

    .stat {
      display: flex;
      flex-direction: column;
    }

    .stat-label {
      font-size: 11px;
      font-weight: 600;
      color: #94a3b8;
      line-height: 1.1;
    }

    .stat-label.gold { color: #fcd34d; }
    .stat-label.sky { color: #7dd3fc; }

    .stat-value {
      font-size: 20px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      line-height: 1.2;
    }

    .stat-value.gold {
      color: #fbbf24;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .stat-value.sky { color: #38bdf8; }

    .coin-dot {
      display: inline-block;
      width: 13px;
      height: 13px;
      border-radius: 50%;
      background: #fbbf24;
      border: 2px solid #fef08a;
    }

    .hud-right {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .speed-text {
      font-size: 12px;
      font-weight: 700;
      color: #34d399;
      font-variant-numeric: tabular-nums;
    }

    .sound-btn {
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid #334155;
      background: #1e293b;
      color: #f8fafc;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    .sound-btn:active { transform: scale(0.95); }

    main {
      position: relative;
      flex: 1;
      min-height: 0;
      width: 100%;
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }

    .overlay {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      background: rgba(2, 6, 23, 0.6);
      backdrop-filter: blur(2px);
    }

    .overlay.hidden { display: none; }

    .card {
      width: 100%;
      max-width: 400px;
      background: rgba(15, 23, 42, 0.96);
      border: 1px solid #334155;
      border-radius: 20px;
      padding: 24px;
      text-align: center;
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.5);
    }

    .card h1 {
      font-size: 32px;
      font-weight: 900;
      margin-bottom: 8px;
    }

    .card h2 {
      font-size: 30px;
      font-weight: 900;
      color: #fb7185;
      margin-bottom: 4px;
    }

    .card p {
      font-size: 14px;
      color: #cbd5e1;
      margin-bottom: 18px;
      line-height: 1.5;
    }

    .controls-box {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid rgba(71, 85, 105, 0.6);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 20px;
      font-size: 12px;
      text-align: left;
      color: #e2e8f0;
    }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      background: rgba(30, 41, 59, 0.9);
      border: 1px solid rgba(71, 85, 105, 0.6);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 20px;
    }

    .summary-num {
      font-size: 20px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
    }

    .primary-btn {
      width: 100%;
      padding: 18px 24px;
      border: none;
      border-radius: 16px;
      font-size: 21px;
      font-weight: 900;
      cursor: pointer;
      color: #020617;
      transition: transform 0.1s ease;
    }

    .primary-btn:active { transform: scale(0.97); }
    .btn-start { background: #fbbf24; }
    .btn-replay { background: #34d399; }

    footer {
      background: rgba(15, 23, 42, 0.98);
      border-top: 2px solid #1e293b;
      padding: 14px 12px 18px;
      flex-shrink: 0;
    }

    .btn-row {
      max-width: 620px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .ctrl-btn {
      min-height: 72px;
      padding: 12px 6px;
      border-radius: 16px;
      border: 2px solid #334155;
      background: #1e293b;
      color: #ffffff;
      font-size: 18px;
      font-weight: 900;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      transition: transform 0.08s ease;
    }

    .ctrl-btn:active { transform: scale(0.94); }
    .ctrl-jump { background: #38bdf8; color: #020617; border-color: #38bdf8; }
    .ctrl-slide { background: #fbbf24; color: #020617; border-color: #fbbf24; }

    @media (max-width: 480px) {
      .speed-text { display: none; }
      .hud-stats { gap: 12px; }
      .stat-value { font-size: 18px; }
      .btn-row { gap: 8px; }
      .ctrl-btn {
        min-height: 68px;
        font-size: 16px;
      }
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="hud-stats">
        <div class="stat">
          <span class="stat-label">स्कोर</span>
          <span class="stat-value" id="scoreEl">0</span>
        </div>
        <div class="stat">
          <span class="stat-label gold">कॉइन्स</span>
          <span class="stat-value gold"><span class="coin-dot"></span><span id="coinsEl">0</span></span>
        </div>
        <div class="stat">
          <span class="stat-label sky">बेस्ट स्कोर</span>
          <span class="stat-value sky" id="bestEl">0</span>
        </div>
      </div>
      <div class="hud-right">
        <span class="speed-text" id="speedEl">स्पीड 1.0x</span>
        <button class="sound-btn" id="soundBtn" type="button">🔊 साउंड</button>
      </div>
    </header>

    <main>
      <canvas id="gameCanvas"></canvas>

      <div class="overlay" id="menuOverlay">
        <div class="card">
          <h1>मेट्रो रनर</h1>
          <p>3 लेनों में दौड़ें, बाधाओं से बचें और सोने के कॉइन्स इकट्ठा करें!</p>
          <div class="controls-box">
            <div>⬅ / ➡ : बाएँ - दाएँ</div>
            <div>⬆ स्वाइप : कूदें</div>
            <div>⬇ स्वाइप : फिसलें</div>
            <div>📱 बाएँ-दाएँ क्लिक या स्वाइप</div>
          </div>
          <button class="primary-btn btn-start" id="startBtn" type="button">गेम शुरू करें</button>
        </div>
      </div>

      <div class="overlay hidden" id="gameOverOverlay">
        <div class="card">
          <h2>गेम ओवर!</h2>
          <p id="recordMsg">बढ़िया कोशिश! फिर से दौड़ लगाएँ</p>
          <div class="summary-grid">
            <div>
              <div class="stat-label">स्कोर</div>
              <div class="summary-num" id="finalScoreEl">0</div>
            </div>
            <div>
              <div class="stat-label gold">कॉइन्स</div>
              <div class="summary-num" style="color:#fbbf24" id="finalCoinsEl">0</div>
            </div>
            <div>
              <div class="stat-label sky">बेस्ट</div>
              <div class="summary-num" style="color:#38bdf8" id="finalBestEl">0</div>
            </div>
          </div>
          <button class="primary-btn btn-replay" id="replayBtn" type="button">फिर से खेलें</button>
        </div>
      </div>
    </main>

    <footer>
      <div class="btn-row">
        <button class="ctrl-btn" id="btnLeft" type="button">⬅ बाएँ</button>
        <button class="ctrl-btn ctrl-jump" id="btnJump" type="button">⬆ कूदें</button>
        <button class="ctrl-btn ctrl-slide" id="btnSlide" type="button">⬇ फिसलें</button>
        <button class="ctrl-btn" id="btnRight" type="button">दाएँ ➡</button>
      </div>
    </footer>
  </div>

  <script>
    (function () {
      const BEST_KEY = 'metro_runner_best_score_v1';
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      const scoreEl = document.getElementById('scoreEl');
      const coinsEl = document.getElementById('coinsEl');
      const bestEl = document.getElementById('bestEl');
      const speedEl = document.getElementById('speedEl');
      const soundBtn = document.getElementById('soundBtn');
      const menuOverlay = document.getElementById('menuOverlay');
      const gameOverOverlay = document.getElementById('gameOverOverlay');
      const finalScoreEl = document.getElementById('finalScoreEl');
      const finalCoinsEl = document.getElementById('finalCoinsEl');
      const finalBestEl = document.getElementById('finalBestEl');
      const recordMsg = document.getElementById('recordMsg');

      // Web Audio API Sound Effects
      const sound = {
        ctx: null,
        enabled: true,
        ensure() {
          if (!this.enabled) return null;
          if (!this.ctx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (AC) this.ctx = new AC();
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume().catch(() => {});
          }
          return this.ctx;
        },
        coin() {
          const c = this.ensure();
          if (!c) return;
          const t = c.currentTime;
          const o = c.createOscillator();
          const g = c.createGain();
          o.type = 'sine';
          o.frequency.setValueAtTime(920, t);
          o.frequency.setValueAtTime(1380, t + 0.055);
          g.gain.setValueAtTime(0.14, t);
          g.gain.exponentialRampToValueAtTime(0.001, t + 0.16);
          o.connect(g); g.connect(c.destination);
          o.start(t); o.stop(t + 0.16);
        },
        jump() {
          const c = this.ensure();
          if (!c) return;
          const t = c.currentTime;
          const o = c.createOscillator();
          const g = c.createGain();
          o.type = 'sine';
          o.frequency.setValueAtTime(240, t);
          o.frequency.exponentialRampToValueAtTime(560, t + 0.13);
          g.gain.setValueAtTime(0.12, t);
          g.gain.exponentialRampToValueAtTime(0.001, t + 0.14);
          o.connect(g); g.connect(c.destination);
          o.start(t); o.stop(t + 0.14);
        },
        slide() {
          const c = this.ensure();
          if (!c) return;
          const t = c.currentTime;
          const o = c.createOscillator();
          const g = c.createGain();
          o.type = 'triangle';
          o.frequency.setValueAtTime(340, t);
          o.frequency.exponentialRampToValueAtTime(130, t + 0.11);
          g.gain.setValueAtTime(0.12, t);
          g.gain.exponentialRampToValueAtTime(0.001, t + 0.12);
          o.connect(g); g.connect(c.destination);
          o.start(t); o.stop(t + 0.12);
        },
        lane() {
          const c = this.ensure();
          if (!c) return;
          const t = c.currentTime;
          const o = c.createOscillator();
          const g = c.createGain();
          o.type = 'triangle';
          o.frequency.setValueAtTime(420, t);
          o.frequency.exponentialRampToValueAtTime(520, t + 0.04);
          g.gain.setValueAtTime(0.06, t);
          g.gain.exponentialRampToValueAtTime(0.001, t + 0.045);
          o.connect(g); g.connect(c.destination);
          o.start(t); o.stop(t + 0.05);
        },
        crash() {
          const c = this.ensure();
          if (!c) return;
          const t = c.currentTime;
          const o = c.createOscillator();
          const g = c.createGain();
          o.type = 'sawtooth';
          o.frequency.setValueAtTime(190, t);
          o.frequency.exponentialRampToValueAtTime(48, t + 0.28);
          g.gain.setValueAtTime(0.2, t);
          g.gain.exponentialRampToValueAtTime(0.001, t + 0.3);
          o.connect(g); g.connect(c.destination);
          o.start(t); o.stop(t + 0.3);
        }
      };

      let bestScore = 0;
      try {
        bestScore = parseInt(localStorage.getItem(BEST_KEY) || '0', 10) || 0;
      } catch (e) {}
      bestEl.textContent = bestScore.toLocaleString('en-IN');

      const st = {
        phase: 'MENU',
        targetLane: 0,
        playerLane: 0,
        jumpHeight: 0,
        jumpVel: 0,
        isGrounded: true,
        slideTimer: 0,
        fastFallQueuedSlide: false,
        runPhase: 0,
        worldOffset: 0,
        speed: 1.45,
        distanceScore: 0,
        coinBonus: 0,
        coins: 0,
        spawnTimer: 0.7,
        obstacles: [],
        coinList: [],
        particles: [],
        floatingTexts: [],
        shakeTimer: 0,
        coinSpin: 0,
        cloudOffset: 0
      };

      function resize() {
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const rect = canvas.parentElement.getBoundingClientRect();
        canvas.width = Math.max(1, Math.floor(rect.width * dpr));
        canvas.height = Math.max(1, Math.floor(rect.height * dpr));
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }
      resize();
      window.addEventListener('resize', resize);

      function startGame() {
        sound.ensure();
        st.phase = 'PLAYING';
        st.targetLane = 0;
        st.playerLane = 0;
        st.jumpHeight = 0;
        st.jumpVel = 0;
        st.isGrounded = true;
        st.slideTimer = 0;
        st.fastFallQueuedSlide = false;
        st.runPhase = 0;
        st.worldOffset = 0;
        st.speed = 1.45;
        st.distanceScore = 0;
        st.coinBonus = 0;
        st.coins = 0;
        st.spawnTimer = 0.65;
        st.obstacles = [];
        st.coinList = [];
        st.particles = [];
        st.floatingTexts = [];
        st.shakeTimer = 0;

        scoreEl.textContent = '0';
        coinsEl.textContent = '0';
        speedEl.textContent = 'स्पीड 1.0x';
        menuOverlay.classList.add('hidden');
        gameOverOverlay.classList.add('hidden');
        sound.lane();
      }

      function moveLeft() {
        if (st.phase !== 'PLAYING') return;
        sound.ensure();
        if (st.targetLane > -1) {
          st.targetLane -= 1;
          sound.lane();
        }
      }

      function moveRight() {
        if (st.phase !== 'PLAYING') return;
        sound.ensure();
        if (st.targetLane < 1) {
          st.targetLane += 1;
          sound.lane();
        }
      }

      function triggerJump() {
        if (st.phase !== 'PLAYING') return;
        sound.ensure();
        if (st.isGrounded) {
          st.jumpVel = 5.5;
          st.isGrounded = false;
          st.slideTimer = 0;
          st.fastFallQueuedSlide = false;
          sound.jump();
          const w = canvas.clientWidth;
          const h = canvas.clientHeight;
          const laneSpacing = Math.min(w * 0.25, 148);
          const px = w * 0.5 + st.playerLane * laneSpacing;
          const py = h * 0.8;
          for (let i = 0; i < 8; i++) {
            st.particles.push({
              x: px + (Math.random() - 0.5) * 26,
              y: py,
              vx: (Math.random() - 0.5) * 90,
              vy: -Math.random() * 60 - 15,
              life: 0.35,
              maxLife: 0.35,
              size: 3 + Math.random() * 3,
              color: '#e2e8f0'
            });
          }
        }
      }

      function triggerSlide() {
        if (st.phase !== 'PLAYING') return;
        sound.ensure();
        if (!st.isGrounded) {
          st.jumpVel = Math.min(st.jumpVel, -8.5);
          st.fastFallQueuedSlide = true;
          sound.slide();
        } else if (st.slideTimer <= 0.12) {
          st.slideTimer = 0.65;
          sound.slide();
        }
      }

      document.getElementById('startBtn').addEventListener('click', startGame);
      document.getElementById('replayBtn').addEventListener('click', startGame);

      soundBtn.addEventListener('click', () => {
        sound.enabled = !sound.enabled;
        soundBtn.textContent = sound.enabled ? '🔊 साउंड' : '🔇 म्यूट';
        if (sound.enabled) sound.ensure();
      });

      function bindBtn(id, fn) {
        const el = document.getElementById(id);
        el.addEventListener('pointerdown', (e) => {
          e.preventDefault();
          fn();
        });
      }
      bindBtn('btnLeft', moveLeft);
      bindBtn('btnJump', triggerJump);
      bindBtn('btnSlide', triggerSlide);
      bindBtn('btnRight', moveRight);

      window.addEventListener('keydown', (e) => {
        if (['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown', ' '].includes(e.key)) {
          e.preventDefault();
        }
        if (st.phase !== 'PLAYING') {
          if (e.key === 'Enter' || e.key === ' ') startGame();
          return;
        }
        if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') moveLeft();
        else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') moveRight();
        else if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W' || e.key === ' ') triggerJump();
        else if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') triggerSlide();
      });

      // Touch Swipe + Left/Right Side Tap + Mouse Click Controls
      const gesture = {
        active: false,
        startX: 0,
        startY: 0,
        swiped: false,
        ignoreMouseUntil: 0
      };

      const SWIPE_THRESHOLD = 22;

      function handleSideTap(clientX) {
        if (st.phase !== 'PLAYING') return;
        const rect = canvas.getBoundingClientRect();
        const relX = clientX - rect.left;
        if (relX < rect.width * 0.5) {
          moveLeft();
        } else {
          moveRight();
        }
      }

      canvas.addEventListener('touchstart', (e) => {
        if (!e.touches.length) return;
        gesture.ignoreMouseUntil = performance.now() + 600;
        gesture.active = true;
        gesture.startX = e.touches[0].clientX;
        gesture.startY = e.touches[0].clientY;
        gesture.swiped = false;
      }, { passive: true });

      canvas.addEventListener('touchmove', (e) => {
        if (!gesture.active || gesture.swiped || !e.touches.length) return;
        const dx = e.touches[0].clientX - gesture.startX;
        const dy = e.touches[0].clientY - gesture.startY;
        if (Math.abs(dx) >= SWIPE_THRESHOLD || Math.abs(dy) >= SWIPE_THRESHOLD) {
          gesture.swiped = true;
          if (Math.abs(dx) > Math.abs(dy)) {
            if (dx < 0) moveLeft();
            else moveRight();
          } else {
            if (dy < 0) triggerJump();
            else triggerSlide();
          }
        }
      }, { passive: true });

      canvas.addEventListener('touchend', (e) => {
        if (!gesture.active) return;
        if (!gesture.swiped && e.changedTouches.length) {
          handleSideTap(e.changedTouches[0].clientX);
        }
        gesture.active = false;
        gesture.swiped = false;
      }, { passive: true });

      canvas.addEventListener('touchcancel', () => {
        gesture.active = false;
        gesture.swiped = false;
      });

      // Mouse click / drag support on desktop/emulator
      let mouseDownPos = null;
      canvas.addEventListener('mousedown', (e) => {
        if (performance.now() < gesture.ignoreMouseUntil) return;
        mouseDownPos = { x: e.clientX, y: e.clientY, dragged: false };
      });

      window.addEventListener('mousemove', (e) => {
        if (!mouseDownPos || mouseDownPos.dragged) return;
        const dx = e.clientX - mouseDownPos.x;
        const dy = e.clientY - mouseDownPos.y;
        if (Math.abs(dx) >= SWIPE_THRESHOLD || Math.abs(dy) >= SWIPE_THRESHOLD) {
          mouseDownPos.dragged = true;
          if (Math.abs(dx) > Math.abs(dy)) {
            if (dx < 0) moveLeft();
            else moveRight();
          } else {
            if (dy < 0) triggerJump();
            else triggerSlide();
          }
        }
      });

      window.addEventListener('mouseup', (e) => {
        if (!mouseDownPos) return;
        if (!mouseDownPos.dragged && e.target === canvas) {
          handleSideTap(e.clientX);
        }
        mouseDownPos = null;
      });

      function spawnWave() {
        const lanes = [-1, 0, 1];
        for (let i = lanes.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [lanes[i], lanes[j]] = [lanes[j], lanes[i]];
        }
        const spawnDist = 3.25;
        const roll = Math.random();
        const kinds = ['low', 'high', 'tall'];

        if (roll < 0.34) {
          const kp = Math.random();
          const kind = kp < 0.38 ? 'low' : kp < 0.72 ? 'high' : 'tall';
          st.obstacles.push({ lane: lanes[0], dist: spawnDist, kind, colorVariant: Math.floor(Math.random() * 3) });
          if (kind === 'low' && Math.random() < 0.65) {
            for (let c = 0; c < 3; c++) {
              st.coinList.push({ lane: lanes[0], dist: spawnDist - 0.18 + c * 0.18, heightOffset: c === 1 ? 0.85 : 0.45, collected: false });
            }
          } else {
            const count = 3 + Math.floor(Math.random() * 3);
            for (let c = 0; c < count; c++) {
              st.coinList.push({ lane: lanes[1], dist: spawnDist - 0.1 + c * 0.2, heightOffset: 0, collected: false });
            }
          }
        } else if (roll < 0.78) {
          const k1 = kinds[Math.floor(Math.random() * 3)];
          const k2 = kinds[Math.floor(Math.random() * 3)];
          st.obstacles.push({ lane: lanes[0], dist: spawnDist, kind: k1, colorVariant: Math.floor(Math.random() * 3) });
          st.obstacles.push({ lane: lanes[1], dist: spawnDist + (Math.random() < 0.3 ? 0.12 : 0), kind: k2, colorVariant: Math.floor(Math.random() * 3) });
          const count = 3 + Math.floor(Math.random() * 2);
          for (let c = 0; c < count; c++) {
            st.coinList.push({ lane: lanes[2], dist: spawnDist - 0.08 + c * 0.2, heightOffset: 0, collected: false });
          }
        } else {
          const k0 = Math.random() < 0.5 ? 'low' : 'high';
          const k1 = Math.random() < 0.5 ? 'tall' : 'low';
          const k2 = Math.random() < 0.5 ? 'high' : 'low';
          const wk = [k0, k1, k2];
          for (let i = 0; i < 3; i++) {
            st.obstacles.push({ lane: lanes[i], dist: spawnDist, kind: wk[i], colorVariant: Math.floor(Math.random() * 3) });
          }
          st.coinList.push({ lane: lanes[0], dist: spawnDist, heightOffset: k0 === 'low' ? 0.85 : 0, collected: false });
        }
      }

      function drawRoundRect(x, y, w, h, r) {
        const rad = Math.min(r, w / 2, h / 2);
        ctx.beginPath();
        ctx.moveTo(x + rad, y);
        ctx.arcTo(x + w, y, x + w, y + h, rad);
        ctx.arcTo(x + w, y + h, x, y + h, rad);
        ctx.arcTo(x, y + h, x, y, rad);
        ctx.arcTo(x, y, x + w, y, rad);
        ctx.closePath();
      }

      let lastTime = performance.now();
      let uiTimer = 0;

      function loop(now) {
        const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) / 1000));
        lastTime = now;

        const W = canvas.clientWidth;
        const H = canvas.clientHeight;
        const horizonY = H * 0.28;
        const playerGroundY = H * 0.8;
        const dPlayer = 0.3;
        const laneSpacing = Math.min(W * 0.25, 148);
        const trackHalfW = laneSpacing * 1.65;

        function project(dist) {
          const d = dPlayer + dist;
          const scale = dPlayer / Math.max(0.08, d);
          const y = horizonY + (playerGroundY - horizonY) * scale;
          return { scale, y };
        }

        st.coinSpin += dt * 6.5;
        st.cloudOffset = (st.cloudOffset + dt * 14) % (W + 400);
        if (st.shakeTimer > 0) st.shakeTimer = Math.max(0, st.shakeTimer - dt);

        if (st.phase === 'MENU') {
          st.worldOffset += 0.65 * dt;
          st.runPhase += dt * 7;
        } else if (st.phase === 'PLAYING') {
          st.speed = Math.min(3.15, st.speed + dt * 0.022);
          st.worldOffset += st.speed * dt;
          st.distanceScore += st.speed * dt * 16;
          st.playerLane += (st.targetLane - st.playerLane) * Math.min(1, dt * 16);

          if (st.isGrounded && st.slideTimer <= 0) {
            st.runPhase += dt * (8 + st.speed * 3.5);
          }

          if (!st.isGrounded) {
            st.jumpHeight += st.jumpVel * dt;
            st.jumpVel -= 16.5 * dt;
            if (st.jumpHeight <= 0) {
              st.jumpHeight = 0;
              st.jumpVel = 0;
              st.isGrounded = true;
              if (st.fastFallQueuedSlide) {
                st.slideTimer = 0.62;
                st.fastFallQueuedSlide = false;
              }
            }
          }

          if (st.slideTimer > 0) {
            st.slideTimer = Math.max(0, st.slideTimer - dt);
            if (Math.random() < 0.45) {
              st.particles.push({
                x: W * 0.5 + st.playerLane * laneSpacing + (Math.random() - 0.5) * 18,
                y: playerGroundY - 4,
                vx: (Math.random() - 0.5) * 50,
                vy: -Math.random() * 35 - 10,
                life: 0.25,
                maxLife: 0.25,
                size: 2.5 + Math.random() * 2.5,
                color: '#fde047'
              });
            }
          }

          st.spawnTimer -= st.speed * dt;
          if (st.spawnTimer <= 0) {
            spawnWave();
            st.spawnTimer = Math.max(0.82, 1.28 - (st.speed - 1.45) * 0.18);
          }

          let crashed = false;
          for (let i = st.obstacles.length - 1; i >= 0; i--) {
            const obs = st.obstacles[i];
            obs.dist -= st.speed * dt;
            if (obs.dist < 0.085 && obs.dist > -0.085 && Math.abs(st.playerLane - obs.lane) < 0.44) {
              const sliding = st.slideTimer > 0 && st.isGrounded;
              if (obs.kind === 'low' && st.jumpHeight < 0.44) crashed = true;
              else if (obs.kind === 'high' && !sliding && st.jumpHeight < 1.1) crashed = true;
              else if (obs.kind === 'tall') crashed = true;
            }
            if (obs.dist < -0.14) st.obstacles.splice(i, 1);
          }

          for (let i = st.coinList.length - 1; i >= 0; i--) {
            const coin = st.coinList[i];
            coin.dist -= st.speed * dt;
            if (!coin.collected && coin.dist < 0.13 && coin.dist > -0.11) {
              if (Math.abs(st.playerLane - coin.lane) < 0.52 && Math.abs(st.jumpHeight - coin.heightOffset) < 0.62) {
                coin.collected = true;
                st.coins += 1;
                st.coinBonus += 10;
                sound.coin();
                const pr = project(Math.max(0, coin.dist));
                const cx = W * 0.5 + coin.lane * laneSpacing * pr.scale;
                const cy = pr.y - (28 + coin.heightOffset * 88) * pr.scale;
                for (let p = 0; p < 10; p++) {
                  const ang = (Math.PI * 2 * p) / 10;
                  const spd = 60 + Math.random() * 80;
                  st.particles.push({
                    x: cx, y: cy, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 20,
                    life: 0.36, maxLife: 0.36, size: 3 + Math.random() * 2.5,
                    color: p % 2 === 0 ? '#facc15' : '#fef08a'
                  });
                }
                st.floatingTexts.push({ x: cx, y: cy - 10, text: '+10', life: 0.55, maxLife: 0.55, color: '#fde047' });
              }
            }
            if (coin.collected || coin.dist < -0.14) st.coinList.splice(i, 1);
          }

          if (crashed) {
            st.phase = 'GAMEOVER';
            st.shakeTimer = 0.32;
            sound.crash();
            const px = W * 0.5 + st.playerLane * laneSpacing;
            const py = playerGroundY - st.jumpHeight * 95 - 30;
            for (let p = 0; p < 22; p++) {
              const ang = Math.random() * Math.PI * 2;
              const spd = 90 + Math.random() * 190;
              st.particles.push({
                x: px, y: py, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 40,
                life: 0.55, maxLife: 0.55, size: 4 + Math.random() * 4,
                color: p % 2 === 0 ? '#ef4444' : '#f97316'
              });
            }
            const total = Math.floor(st.distanceScore + st.coinBonus);
            scoreEl.textContent = total.toLocaleString('en-IN');
            coinsEl.textContent = String(st.coins);
            finalScoreEl.textContent = total.toLocaleString('en-IN');
            finalCoinsEl.textContent = String(st.coins);
            if (total > bestScore) {
              bestScore = total;
              bestEl.textContent = bestScore.toLocaleString('en-IN');
              recordMsg.textContent = 'नया बेस्ट स्कोर रिकॉर्ड!';
              recordMsg.style.color = '#fcd34d';
              try { localStorage.setItem(BEST_KEY, String(bestScore)); } catch (e) {}
            } else {
              recordMsg.textContent = 'बढ़िया कोशिश! फिर से दौड़ लगाएँ';
              recordMsg.style.color = '#94a3b8';
            }
            finalBestEl.textContent = bestScore.toLocaleString('en-IN');
            gameOverOverlay.classList.remove('hidden');
          } else {
            uiTimer += dt;
            if (uiTimer >= 0.06) {
              uiTimer = 0;
              scoreEl.textContent = Math.floor(st.distanceScore + st.coinBonus).toLocaleString('en-IN');
              coinsEl.textContent = String(st.coins);
              speedEl.textContent = 'स्पीड ' + (st.speed / 1.45).toFixed(1) + 'x';
            }
          }
        }

        for (let i = st.particles.length - 1; i >= 0; i--) {
          const pt = st.particles[i];
          pt.x += pt.vx * dt; pt.y += pt.vy * dt; pt.vy += 240 * dt; pt.life -= dt;
          if (pt.life <= 0) st.particles.splice(i, 1);
        }
        for (let i = st.floatingTexts.length - 1; i >= 0; i--) {
          const ft = st.floatingTexts[i];
          ft.y -= 45 * dt; ft.life -= dt;
          if (ft.life <= 0) st.floatingTexts.splice(i, 1);
        }

        // --- DRAW SCENE ---
        ctx.save();
        if (st.shakeTimer > 0) {
          const mag = (st.shakeTimer / 0.32) * 9;
          ctx.translate((Math.random() - 0.5) * mag * 2, (Math.random() - 0.5) * mag * 2);
        }

        const skyGrad = ctx.createLinearGradient(0, 0, 0, horizonY);
        skyGrad.addColorStop(0, '#0284c7');
        skyGrad.addColorStop(0.55, '#38bdf8');
        skyGrad.addColorStop(1, '#bae6fd');
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, W, horizonY + 2);

        const sunX = W * 0.78, sunY = horizonY * 0.36;
        const sunGlow = ctx.createRadialGradient(sunX, sunY, 8, sunX, sunY, 68);
        sunGlow.addColorStop(0, 'rgba(254, 240, 138, 0.95)');
        sunGlow.addColorStop(0.45, 'rgba(253, 224, 71, 0.35)');
        sunGlow.addColorStop(1, 'rgba(253, 224, 71, 0)');
        ctx.fillStyle = sunGlow;
        ctx.beginPath(); ctx.arc(sunX, sunY, 68, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#fef08a';
        ctx.beginPath(); ctx.arc(sunX, sunY, 22, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = 'rgba(255,255,255,0.85)';
        function drawCloud(cx, cy, s) {
          ctx.beginPath();
          ctx.arc(cx, cy, 16 * s, 0, Math.PI * 2);
          ctx.arc(cx + 16 * s, cy - 5 * s, 20 * s, 0, Math.PI * 2);
          ctx.arc(cx + 34 * s, cy, 15 * s, 0, Math.PI * 2);
          ctx.fill();
        }
        drawCloud(((W * 0.2 + st.cloudOffset * 0.4) % (W + 160)) - 80, horizonY * 0.32, 1.0);
        drawCloud(((W * 0.6 + st.cloudOffset * 0.25) % (W + 160)) - 80, horizonY * 0.52, 0.8);

        const buildings = [
          { x: 0.03, w: 0.07, h: 0.38, c: '#3b82f6' },
          { x: 0.11, w: 0.06, h: 0.52, c: '#6366f1' },
          { x: 0.18, w: 0.08, h: 0.34, c: '#0ea5e9' },
          { x: 0.27, w: 0.06, h: 0.44, c: '#2563eb' },
          { x: 0.67, w: 0.07, h: 0.46, c: '#0ea5e9' },
          { x: 0.75, w: 0.08, h: 0.56, c: '#6366f1' },
          { x: 0.84, w: 0.06, h: 0.36, c: '#3b82f6' },
          { x: 0.91, w: 0.08, h: 0.48, c: '#2563eb' }
        ];
        buildings.forEach((b) => {
          const bx = b.x * W, bw = b.w * W, bh = horizonY * b.h;
          ctx.fillStyle = b.c;
          ctx.globalAlpha = 0.45;
          ctx.fillRect(bx, horizonY - bh, bw, bh);
          ctx.globalAlpha = 0.65;
          ctx.fillStyle = '#fef08a';
          for (let wy = horizonY - bh + 8; wy < horizonY - 10; wy += 12) {
            for (let wx = bx + 5; wx < bx + bw - 6; wx += 10) ctx.fillRect(wx, wy, 4, 6);
          }
          ctx.globalAlpha = 1;
        });

        const groundGrad = ctx.createLinearGradient(0, horizonY, 0, H);
        groundGrad.addColorStop(0, '#16a34a');
        groundGrad.addColorStop(0.35, '#15803d');
        groundGrad.addColorStop(1, '#14532d');
        ctx.fillStyle = groundGrad;
        ctx.fillRect(0, horizonY, W, H - horizonY);

        const farScale = dPlayer / (dPlayer + 3.4);
        const nearScale = dPlayer / (dPlayer - 0.15);
        const farY = horizonY + (playerGroundY - horizonY) * farScale;
        const nearY = H;
        const farHalfW = trackHalfW * farScale;
        const nearHalfW = trackHalfW * nearScale;

        ctx.fillStyle = '#475569';
        ctx.beginPath();
        ctx.moveTo(W * 0.5 - farHalfW * 1.15, farY);
        ctx.lineTo(W * 0.5 + farHalfW * 1.15, farY);
        ctx.lineTo(W * 0.5 + nearHalfW * 1.15, nearY);
        ctx.lineTo(W * 0.5 - nearHalfW * 1.15, nearY);
        ctx.closePath();
        ctx.fill();

        const roadGrad = ctx.createLinearGradient(0, horizonY, 0, H);
        roadGrad.addColorStop(0, '#334155');
        roadGrad.addColorStop(1, '#0f172a');
        ctx.fillStyle = roadGrad;
        ctx.beginPath();
        ctx.moveTo(W * 0.5 - farHalfW, farY);
        ctx.lineTo(W * 0.5 + farHalfW, farY);
        ctx.lineTo(W * 0.5 + nearHalfW, nearY);
        ctx.lineTo(W * 0.5 - nearHalfW, nearY);
        ctx.closePath();
        ctx.fill();

        if (st.phase === 'PLAYING') {
          const lh = laneSpacing * 0.48;
          const fc = W * 0.5 + st.targetLane * laneSpacing * farScale;
          const nc = W * 0.5 + st.targetLane * laneSpacing * nearScale;
          ctx.fillStyle = 'rgba(56, 189, 248, 0.11)';
          ctx.beginPath();
          ctx.moveTo(fc - lh * farScale, farY);
          ctx.lineTo(fc + lh * farScale, farY);
          ctx.lineTo(nc + lh * nearScale, nearY);
          ctx.lineTo(nc - lh * nearScale, nearY);
          ctx.closePath();
          ctx.fill();
        }

        const tieStep = 0.16;
        const tieOffset = st.worldOffset % tieStep;
        for (let k = 24; k >= 0; k--) {
          const dist = k * tieStep - tieOffset;
          if (dist < -0.14 || dist > 3.4) continue;
          const p1 = project(dist);
          const p2 = project(dist + 0.045);

          [-1, 0, 1].forEach((l) => {
            const cx1 = W * 0.5 + l * laneSpacing * p1.scale;
            const cx2 = W * 0.5 + l * laneSpacing * p2.scale;
            const tw1 = laneSpacing * 0.34 * p1.scale;
            const tw2 = laneSpacing * 0.34 * p2.scale;
            ctx.fillStyle = '#475569';
            ctx.beginPath();
            ctx.moveTo(cx2 - tw2, p2.y);
            ctx.lineTo(cx2 + tw2, p2.y);
            ctx.lineTo(cx1 + tw1, p1.y);
            ctx.lineTo(cx1 - tw1, p1.y);
            ctx.closePath();
            ctx.fill();
          });

          const idx = Math.floor((st.worldOffset + dist) / tieStep);
          const pNext = project(dist + tieStep);
          ctx.fillStyle = Math.abs(idx) % 2 === 0 ? '#ef4444' : '#f8fafc';
          ctx.beginPath();
          ctx.moveTo(W * 0.5 - trackHalfW * pNext.scale, pNext.y);
          ctx.lineTo(W * 0.5 - trackHalfW * 0.94 * pNext.scale, pNext.y);
          ctx.lineTo(W * 0.5 - trackHalfW * 0.94 * p1.scale, p1.y);
          ctx.lineTo(W * 0.5 - trackHalfW * p1.scale, p1.y);
          ctx.closePath();
          ctx.fill();

          ctx.beginPath();
          ctx.moveTo(W * 0.5 + trackHalfW * 0.94 * pNext.scale, pNext.y);
          ctx.lineTo(W * 0.5 + trackHalfW * pNext.scale, pNext.y);
          ctx.lineTo(W * 0.5 + trackHalfW * p1.scale, p1.y);
          ctx.lineTo(W * 0.5 + trackHalfW * 0.94 * p1.scale, p1.y);
          ctx.closePath();
          ctx.fill();
        }

        [-1, 0, 1].forEach((l) => {
          [-0.22, 0.22].forEach((ro) => {
            ctx.strokeStyle = '#94a3b8';
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.moveTo(W * 0.5 + (l + ro) * laneSpacing * farScale, farY);
            ctx.lineTo(W * 0.5 + (l + ro) * laneSpacing * nearScale, nearY);
            ctx.stroke();
          });
        });

        [-0.5, 0.5].forEach((divX) => {
          const dashStep = 0.28;
          const dashOff = st.worldOffset % dashStep;
          for (let k = 14; k >= 0; k--) {
            const d1 = k * dashStep - dashOff;
            const d2 = d1 + 0.13;
            if (d2 < -0.1 || d1 > 3.3) continue;
            const p1 = project(Math.max(-0.12, d1));
            const p2 = project(Math.min(3.3, d2));
            ctx.strokeStyle = '#facc15';
            ctx.lineWidth = Math.max(1.5, 3.5 * p1.scale);
            ctx.beginPath();
            ctx.moveTo(W * 0.5 + divX * laneSpacing * p2.scale, p2.y);
            ctx.lineTo(W * 0.5 + divX * laneSpacing * p1.scale, p1.y);
            ctx.stroke();
          }
        });

        const propStep = 0.55;
        const propOff = st.worldOffset % propStep;
        for (let k = 6; k >= 0; k--) {
          const dist = k * propStep - propOff;
          if (dist < -0.1 || dist > 3.2) continue;
          const pr = project(dist);
          const sideOffset = trackHalfW * 1.38 * pr.scale;
          [-1, 1].forEach((side) => {
            const px = W * 0.5 + side * sideOffset;
            const poleH = 85 * pr.scale;
            ctx.fillStyle = '#78350f';
            ctx.fillRect(px - 4 * pr.scale, pr.y - poleH * 0.55, 8 * pr.scale, poleH * 0.55);
            ctx.fillStyle = side === -1 ? '#22c55e' : '#10b981';
            ctx.beginPath(); ctx.arc(px, pr.y - poleH * 0.72, 24 * pr.scale, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#4ade80';
            ctx.beginPath(); ctx.arc(px - 6 * pr.scale, pr.y - poleH * 0.78, 12 * pr.scale, 0, Math.PI * 2); ctx.fill();
          });
        }

        const items = [];
        st.obstacles.forEach((o) => { if (o.dist <= 3.35 && o.dist >= -0.12) items.push({ type: 'obs', dist: o.dist, data: o }); });
        st.coinList.forEach((c) => { if (!c.collected && c.dist <= 3.35 && c.dist >= -0.12) items.push({ type: 'coin', dist: c.dist, data: c }); });
        items.sort((a, b) => b.dist - a.dist);

        function drawPlayer() {
          const px = W * 0.5 + st.playerLane * laneSpacing;
          const py = playerGroundY - st.jumpHeight * 92;
          const sliding = st.slideTimer > 0 && st.isGrounded;
          const lean = (st.targetLane - st.playerLane) * 0.28;

          const sScale = Math.max(0.42, 1 - st.jumpHeight * 0.42);
          const sAlpha = Math.max(0.16, 0.42 - st.jumpHeight * 0.2);
          ctx.fillStyle = `rgba(2, 6, 23, ${sAlpha})`;
          ctx.beginPath();
          ctx.ellipse(px, playerGroundY + 4, (sliding ? 34 : 25) * sScale, 9 * sScale, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.save();
          ctx.translate(px, py);
          ctx.rotate(lean);

          if (sliding) {
            ctx.save();
            ctx.translate(0, -14);
            ctx.rotate(-0.35);
            ctx.fillStyle = '#1e293b'; drawRoundRect(-22, -4, 34, 12, 6); ctx.fill();
            ctx.fillStyle = '#f97316'; drawRoundRect(8, -6, 14, 13, 5); ctx.fill();
            ctx.fillStyle = '#0ea5e9'; drawRoundRect(-24, -22, 34, 22, 9); ctx.fill();
            ctx.fillStyle = '#fde047'; drawRoundRect(-20, -14, 24, 5, 2); ctx.fill();
            ctx.fillStyle = '#fed7aa'; ctx.beginPath(); ctx.arc(-8, -32, 13, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.arc(-9, -35, 13.5, Math.PI, 0); ctx.fill();
            ctx.fillStyle = '#facc15'; ctx.fillRect(-26, -37, 12, 4);
            ctx.fillStyle = '#0f172a'; ctx.beginPath(); ctx.arc(-2, -32, 2.2, 0, Math.PI * 2); ctx.fill();
            ctx.restore();
          } else {
            const bounce = st.isGrounded ? Math.abs(Math.sin(st.runPhase)) * 5 : 0;
            const legSwing = st.isGrounded ? Math.sin(st.runPhase) * 14 : 10;
            const armSwing = st.isGrounded ? -Math.sin(st.runPhase) * 14 : -16;
            ctx.translate(0, -bounce);

            ctx.fillStyle = '#1e293b'; drawRoundRect(-13, -24 + legSwing * 0.4, 10, 22, 5); ctx.fill();
            ctx.fillStyle = '#fb923c'; drawRoundRect(-15, -6 + legSwing * 0.4, 13, 8, 4); ctx.fill();
            ctx.fillStyle = '#334155'; drawRoundRect(3, -24 - legSwing * 0.4, 10, 22, 5); ctx.fill();
            ctx.fillStyle = '#f97316'; drawRoundRect(2, -6 - legSwing * 0.4, 13, 8, 4); ctx.fill();
            ctx.fillStyle = '#facc15'; drawRoundRect(-19, -54, 38, 24, 8); ctx.fill();
            ctx.fillStyle = '#38bdf8'; drawRoundRect(-23, -53 + armSwing * 0.45, 9, 22, 4.5); ctx.fill();
            drawRoundRect(14, -53 - armSwing * 0.45, 9, 22, 4.5); ctx.fill();

            const tg = ctx.createLinearGradient(0, -58, 0, -24);
            tg.addColorStop(0, '#0ea5e9'); tg.addColorStop(1, '#0284c7');
            ctx.fillStyle = tg; drawRoundRect(-15, -58, 30, 34, 10); ctx.fill();
            ctx.fillStyle = '#fef08a'; ctx.beginPath(); ctx.arc(0, -42, 5.5, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#fed7aa'; ctx.beginPath(); ctx.arc(0, -72, 15, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#ef4444'; ctx.beginPath(); ctx.arc(0, -75, 15.5, Math.PI, 0); ctx.fill();
            ctx.fillStyle = '#facc15'; drawRoundRect(-12, -77, 24, 5, 2.5); ctx.fill();
            ctx.fillStyle = '#22d3ee'; drawRoundRect(-18, -78, 5, 13, 2.5); ctx.fill();
            drawRoundRect(13, -78, 5, 13, 2.5); ctx.fill();
            ctx.fillStyle = '#0f172a';
            ctx.beginPath(); ctx.arc(-5, -70, 2, 0, Math.PI * 2); ctx.arc(5, -70, 2, 0, Math.PI * 2); ctx.fill();
          }
          ctx.restore();
        }

        function drawObstacle(obs) {
          const pr = project(obs.dist);
          const scale = pr.scale, y = pr.y;
          const cx = W * 0.5 + obs.lane * laneSpacing * scale;
          const laneW = laneSpacing * 0.78 * scale;

          if (obs.kind === 'low') {
            const h = 46 * scale, barY = y - h, barH = 22 * scale;
            ctx.fillStyle = 'rgba(0,0,0,0.3)';
            ctx.fillRect(cx - laneW * 0.45, y - 2 * scale, laneW * 0.9, 6 * scale);
            ctx.fillStyle = '#1e293b';
            ctx.fillRect(cx - laneW * 0.38, y - h * 0.85, 7 * scale, h * 0.85);
            ctx.fillRect(cx + laneW * 0.38 - 7 * scale, y - h * 0.85, 7 * scale, h * 0.85);
            ctx.fillStyle = '#ef4444';
            drawRoundRect(cx - laneW * 0.46, barY, laneW * 0.92, barH, 4 * scale); ctx.fill();
            ctx.save();
            drawRoundRect(cx - laneW * 0.46, barY, laneW * 0.92, barH, 4 * scale); ctx.clip();
            ctx.fillStyle = '#facc15';
            const sw = 14 * scale;
            for (let sx = cx - laneW * 0.6; sx < cx + laneW * 0.6; sx += sw * 2) {
              ctx.beginPath();
              ctx.moveTo(sx, barY + barH); ctx.lineTo(sx + sw, barY + barH);
              ctx.lineTo(sx + sw + 10 * scale, barY); ctx.lineTo(sx + 10 * scale, barY);
              ctx.closePath(); ctx.fill();
            }
            ctx.restore();
          } else if (obs.kind === 'high') {
            const totalH = 112 * scale, boardH = totalH - 44 * scale, boardY = y - totalH;
            ctx.fillStyle = '#475569';
            ctx.fillRect(cx - laneW * 0.46, y - totalH, 7 * scale, totalH);
            ctx.fillRect(cx + laneW * 0.46 - 7 * scale, y - totalH, 7 * scale, totalH);
            ctx.fillStyle = '#f59e0b';
            drawRoundRect(cx - laneW * 0.48, boardY, laneW * 0.96, boardH, 5 * scale); ctx.fill();
            ctx.strokeStyle = '#b91c1c'; ctx.lineWidth = Math.max(1.5, 3 * scale);
            ctx.strokeRect(cx - laneW * 0.44, boardY + 4 * scale, laneW * 0.88, boardH - 8 * scale);
            ctx.fillStyle = '#0f172a';
            ctx.beginPath();
            ctx.moveTo(cx, boardY + boardH * 0.78);
            ctx.lineTo(cx - 11 * scale, boardY + boardH * 0.42);
            ctx.lineTo(cx + 11 * scale, boardY + boardH * 0.42);
            ctx.closePath(); ctx.fill();
          } else {
            const h = 118 * scale, w = laneW * 0.9, topY = y - h;
            const colors = ['#dc2626', '#2563eb', '#d97706'];
            ctx.fillStyle = 'rgba(0,0,0,0.35)';
            ctx.fillRect(cx - w * 0.5, y - 3 * scale, w, 7 * scale);
            ctx.fillStyle = colors[obs.colorVariant % 3];
            drawRoundRect(cx - w * 0.5, topY, w, h, 9 * scale); ctx.fill();
            ctx.fillStyle = 'rgba(255,255,255,0.22)';
            drawRoundRect(cx - w * 0.44, topY + 4 * scale, w * 0.88, 12 * scale, 4 * scale); ctx.fill();
            ctx.fillStyle = '#0f172a';
            drawRoundRect(cx - w * 0.38, topY + 22 * scale, w * 0.76, h * 0.3, 5 * scale); ctx.fill();
            ctx.fillStyle = '#facc15';
            ctx.fillRect(cx - w * 0.5, topY + h * 0.62, w, 10 * scale);
            ctx.fillStyle = '#fef9c3';
            ctx.beginPath();
            ctx.arc(cx - w * 0.28, y - 22 * scale, 6.5 * scale, 0, Math.PI * 2);
            ctx.arc(cx + w * 0.28, y - 22 * scale, 6.5 * scale, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        function drawCoin(coin) {
          const pr = project(coin.dist);
          const cx = W * 0.5 + coin.lane * laneSpacing * pr.scale;
          const cy = pr.y - (28 + coin.heightOffset * 88) * pr.scale;
          const r = Math.max(2, 16 * pr.scale);
          const spinW = Math.max(0.22, Math.abs(Math.cos(st.coinSpin + coin.dist * 3)));

          ctx.fillStyle = 'rgba(0,0,0,0.22)';
          ctx.beginPath(); ctx.ellipse(cx, pr.y, r * 0.7, r * 0.25, 0, 0, Math.PI * 2); ctx.fill();

          ctx.save();
          ctx.translate(cx, cy);
          ctx.scale(spinW, 1);
          ctx.fillStyle = '#f59e0b'; ctx.beginPath(); ctx.arc(0, 0, r, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#facc15'; ctx.beginPath(); ctx.arc(0, 0, r * 0.82, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#fef08a'; ctx.lineWidth = Math.max(1, 2 * pr.scale);
          ctx.beginPath(); ctx.arc(0, 0, r * 0.58, 0, Math.PI * 2); ctx.stroke();
          ctx.restore();
        }

        let playerDrawn = false;
        for (const item of items) {
          if (!playerDrawn && item.dist < 0) { drawPlayer(); playerDrawn = true; }
          if (item.type === 'obs') drawObstacle(item.data);
          else drawCoin(item.data);
        }
        if (!playerDrawn) drawPlayer();

        st.particles.forEach((pt) => {
          ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
          ctx.fillStyle = pt.color;
          ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2); ctx.fill();
        });
        ctx.globalAlpha = 1;

        st.floatingTexts.forEach((ft) => {
          ctx.globalAlpha = Math.max(0, ft.life / ft.maxLife);
          ctx.font = 'bold 18px system-ui, sans-serif';
          ctx.textAlign = 'center';
          ctx.fillStyle = '#0f172a'; ctx.fillText(ft.text, ft.x + 1, ft.y + 1);
          ctx.fillStyle = ft.color; ctx.fillText(ft.text, ft.x, ft.y);
        });
        ctx.globalAlpha = 1;

        if (st.phase === 'PLAYING' && st.speed > 2.0) {
          ctx.strokeStyle = `rgba(255,255,255,${Math.min(0.35, (st.speed - 2.0) * 0.3)})`;
          ctx.lineWidth = 2;
          for (let i = 0; i < 6; i++) {
            const sx = i < 3 ? 12 + i * 14 : W - 12 - (i - 3) * 14;
            const sy = (now * 0.6 + i * 130) % H;
            ctx.beginPath(); ctx.moveTo(sx, sy); ctx.lineTo(sx, sy + 42); ctx.stroke();
          }
        }

        ctx.restore();
        requestAnimationFrame(loop);
      }

      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
