<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Горизонтальные Гонки — 60 FPS</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #10151d;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #fff;
      touch-action: none;
    }
    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }
    #rotate-hint {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(12, 16, 23, 0.96);
      z-index: 50;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      font-size: 18px;
      line-height: 1.5;
    }
    @media (orientation: portrait) and (max-width: 900px) {
      #rotate-hint {
        display: flex;
      }
    }
    #hud {
      position: fixed;
      top: 12px;
      left: 14px;
      right: 14px;
      display: none;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 10;
      gap: 10px;
    }
    .hud-group {
      display: flex;
      gap: 8px;
      align-items: center;
      flex-wrap: wrap;
    }
    .pill {
      background: rgba(16, 22, 32, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.14);
      backdrop-filter: blur(4px);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.2px;
    }
    .hud-btn {
      pointer-events: auto;
      background: rgba(24, 34, 49, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: #fff;
      padding: 7px 13px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .hud-btn:active {
      transform: scale(0.96);
      background: rgba(45, 62, 88, 0.95);
    }

    /* Меню выбора режима */
    #menu-overlay, #gameover-overlay {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at top, rgba(30, 46, 72, 0.92), rgba(10, 14, 21, 0.97));
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 20;
      padding: 16px;
    }
    #gameover-overlay {
      display: none;
    }
    .panel {
      width: 100%;
      max-width: 760px;
      background: rgba(20, 28, 41, 0.92);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 20px;
      padding: 20px 24px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }
    .panel h1 {
      margin: 0 0 6px;
      font-size: 24px;
    }
    .panel p {
      margin: 0 0 16px;
      color: #b7c4d6;
      font-size: 14px;
    }
    .modes-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }
    @media (max-width: 680px) {
      .modes-grid {
        grid-template-columns: 1fr;
      }
      .panel {
        padding: 14px 16px;
      }
      .panel h1 {
        font-size: 20px;
      }
    }
    .mode-card {
      background: rgba(31, 43, 63, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 14px;
      padding: 14px;
      text-align: left;
      color: #fff;
      cursor: pointer;
      transition: transform 0.12s ease, border-color 0.12s ease, background 0.12s ease;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
    }
    .mode-card:hover, .mode-card:active {
      transform: translateY(-2px);
      border-color: #4ea8de;
      background: rgba(39, 56, 82, 0.95);
    }
    .mode-num {
      display: inline-block;
      font-size: 12px;
      font-weight: 700;
      color: #64dfdf;
      margin-bottom: 4px;
    }
    .mode-title {
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 4px;
    }
    .mode-desc {
      font-size: 12.5px;
      color: #c5d1e0;
      line-height: 1.35;
    }

    /* Сенсорное управление */
    #controls {
      position: fixed;
      inset: 0;
      pointer-events: none;
      display: none;
      z-index: 15;
    }
    .ctrl-cluster {
      position: absolute;
      bottom: 16px;
      display: flex;
      gap: 12px;
      pointer-events: auto;
    }
    .ctrl-left {
      left: 16px;
      flex-direction: column;
    }
    .ctrl-right {
      right: 16px;
      align-items: flex-end;
    }
    .touch-btn {
      width: 74px;
      height: 62px;
      border-radius: 16px;
      background: rgba(20, 28, 40, 0.52);
      border: 1.5px solid rgba(255, 255, 255, 0.24);
      color: #fff;
      font-size: 13px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      backdrop-filter: blur(2px);
      touch-action: none;
    }
    .touch-btn.active {
      background: rgba(78, 168, 222, 0.65);
      border-color: #90e0ef;
      transform: scale(0.95);
    }
    .btn-gas {
      width: 88px;
      height: 64px;
      background: rgba(34, 139, 87, 0.55);
      border-color: rgba(116, 235, 168, 0.45);
    }
    .btn-brake {
      width: 88px;
      height: 54px;
      background: rgba(185, 56, 56, 0.52);
      border-color: rgba(255, 140, 140, 0.4);
    }
    .btn-handbrake {
      width: 78px;
      height: 62px;
      background: rgba(210, 130, 35, 0.55);
      border-color: rgba(255, 200, 110, 0.45);
    }
    @media (max-height: 460px) {
      .touch-btn {
        width: 64px;
        height: 52px;
        font-size: 12px;
      }
      .btn-gas, .btn-brake {
        width: 78px;
      }
      .btn-gas { height: 54px; }
      .btn-brake { height: 46px; }
      .btn-handbrake { width: 70px; height: 52px; }
      .ctrl-cluster { bottom: 10px; gap: 8px; }
    }
  </style>
</head>
<body>
  <div id="rotate-hint">
    Поверни телефон горизонтально — игра рассчитана на ландшафтный режим.
  </div>

  <canvas id="game"></canvas>

  <div id="hud">
    <div class="hud-group">
      <div class="pill" id="hud-mode">Режим</div>
      <div class="pill" id="hud-speed">0 км/ч</div>
      <div class="pill" id="hud-extra">FPS: 60</div>
    </div>
    <div class="hud-group">
      <button class="hud-btn" id="btn-cam">Камера: Динамичная</button>
      <button class="hud-btn" id="btn-menu">Меню</button>
    </div>
  </div>

  <div id="controls">
    <!-- Левая сторона: Газ и Тормоз -->
    <div class="ctrl-cluster ctrl-left">
      <button class="touch-btn btn-gas" data-ctrl="gas">ГАЗ</button>
      <button class="touch-btn btn-brake" data-ctrl="brake">ТОРМОЗ</button>
    </div>
    <!-- Правая сторона: Влево, Вправо и Ручник -->
    <div class="ctrl-cluster ctrl-right">
      <button class="touch-btn" data-ctrl="left">◀</button>
      <button class="touch-btn" data-ctrl="right">▶</button>
      <button class="touch-btn btn-handbrake" data-ctrl="handbrake">РУЧНИК</button>
    </div>
  </div>

  <div id="menu-overlay">
    <div class="panel">
      <h1>Выбор режима игры</h1>
      <p>Горизонтальный вид сверху • Камера над машиной с переключением вида • Оптимизация под ~60 FPS</p>
      <div class="modes-grid">
        <button class="mode-card" data-mode="free">
          <div>
            <div class="mode-num">РЕЖИМ 1</div>
            <div class="mode-title">Свободная езда по городу</div>
            <div class="mode-desc">Катайтесь по городским кварталам, отрабатывайте заносы ручником и меняйте камеру.</div>
          </div>
          <div class="mode-num">Нажмите для старта →</div>
        </button>

        <button class="mode-card" data-mode="cops">
          <div>
            <div class="mode-num">РЕЖИМ 2</div>
            <div class="mode-title">Побег от копов</div>
            <div class="mode-desc">Уходите от патрульных машин с мигалками. Столкновение или блокировка завершат заезд.</div>
          </div>
          <div class="mode-num">Нажмите для старта →</div>
        </button>

        <button class="mode-card" data-mode="highway">
          <div>
            <div class="mode-num">РЕЖИМ 3</div>
            <div class="mode-title">По прямой до первой аварии</div>
            <div class="mode-desc">Скоростная трасса с потоком машин. Рекорд — дистанция до первого столкновения.</div>
          </div>
          <div class="mode-num">Нажмите для старта →</div>
        </button>
      </div>
    </div>
  </div>

  <div id="gameover-overlay">
    <div class="panel">
      <h1 id="go-title">Заезд окончен</h1>
      <p id="go-stats">Результат</p>
      <div class="hud-group">
        <button class="hud-btn" id="btn-retry">Играть снова</button>
        <button class="hud-btn" id="btn-to-menu">В меню выбора</button>
      </div>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d', { alpha: false });

    const hud = document.getElementById('hud');
    const controlsEl = document.getElementById('controls');
    const menuOverlay = document.getElementById('menu-overlay');
    const gameOverOverlay = document.getElementById('gameover-overlay');
    const hudMode = document.getElementById('hud-mode');
    const hudSpeed = document.getElementById('hud-speed');
    const hudExtra = document.getElementById('hud-extra');
    const btnCam = document.getElementById('btn-cam');

    const CAMERA_MODES = [
      { id: 'dynamic', name: 'Динамичная', zoom: 1.0, lead: 0.24 },
      { id: 'locked', name: 'Над машиной', zoom: 1.05, lead: 0.0 },
      { id: 'far', name: 'Дальняя', zoom: 0.74, lead: 0.16 }
    ];
    let camIndex = 0;

    const input = {
      gas: false,
      brake: false,
      left: false,
      right: false,
      handbrake: false
    };

    const state = {
      running: false,
      mode: 'free', // 'free' | 'cops' | 'highway'
      time: 0,
      distance: 0,
      bestHighway: Number(localStorage.getItem('bestHighwayMeters') || 0),
      bestCopsSec: Number(localStorage.getItem('bestCopsSec') || 0),
      fps: 60,
      fpsAccum: 0,
      fpsFrames: 0
    };

    const player = {
      x: 0,
      y: 0,
      vx: 0,
      vy: 0,
      angle: 0,
      speed: 0,
      w: 44,
      h: 22,
      color: '#ff4d5a',
      accent: '#ffd166'
    };

    const cam = {
      x: 0,
      y: 0,
      zoom: 1
    };

    let cops = [];
    let traffic = [];
    let particles = [];
    let skidMarks = [];
    const MAX_PARTICLES = 90;
    const MAX_SKIDS = 220;

    // Параметры города для режимов 1 и 2
    const BLOCK_SIZE = 440;
    const ROAD_WIDTH = 170;

    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, 1.75); // Ограничиваем DPR для стабильных 60 FPS на слабых экранах
      canvas.width = Math.floor(window.innerWidth * dpr);
      canvas.height = Math.floor(window.innerHeight * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    window.addEventListener('resize', resize);
    resize();

    // Клавиатура
    const keyMap = {
      KeyW: 'gas', ArrowUp: 'gas',
      KeyS: 'brake', ArrowDown: 'brake',
      KeyA: 'left', ArrowLeft: 'left',
      KeyD: 'right', ArrowRight: 'right',
      Space: 'handbrake'
    };
    window.addEventListener('keydown', (e) => {
      if (keyMap[e.code]) {
        e.preventDefault();
        input[keyMap[e.code]] = true;
      }
      if (e.code === 'KeyC' && state.running) {
        cycleCamera();
      }
    });
    window.addEventListener('keyup', (e) => {
      if (keyMap[e.code]) {
        input[keyMap[e.code]] = false;
      }
    });

    // Сенсорные кнопки (поддержка мультитача)
    const activeTouches = new Map();
    function syncTouchInputs() {
      input.gas = false;
      input.brake = false;
      input.left = false;
      input.right = false;
      input.handbrake = false;
      for (const ctrl of activeTouches.values()) {
        if (ctrl in input) input[ctrl] = true;
      }
      document.querySelectorAll('.touch-btn').forEach((btn) => {
        const c = btn.dataset.ctrl;
        btn.classList.toggle('active', Boolean(input[c]));
      });
    }

    document.querySelectorAll('.touch-btn').forEach((btn) => {
      const ctrl = btn.dataset.ctrl;
      btn.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        btn.setPointerCapture(e.pointerId);
        activeTouches.set(e.pointerId, ctrl);
        syncTouchInputs();
      });
      const release = (e) => {
        if (activeTouches.has(e.pointerId)) {
          activeTouches.delete(e.pointerId);
          syncTouchInputs();
        }
      };
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointercancel', release);
    });

    function cycleCamera() {
      camIndex = (camIndex + 1) % CAMERA_MODES.length;
      btnCam.textContent = `Камера: ${CAMERA_MODES[camIndex].name}`;
    }
    btnCam.addEventListener('click', cycleCamera);

    document.getElementById('btn-menu').addEventListener('click', showMenu);
    document.getElementById('btn-to-menu').addEventListener('click', showMenu);
    document.getElementById('btn-retry').addEventListener('click', () => startMode(state.mode));

    document.querySelectorAll('.mode-card').forEach((card) => {
      card.addEventListener('click', () => startMode(card.dataset.mode));
    });

    function showMenu() {
      state.running = false;
      menuOverlay.style.display = 'flex';
      gameOverOverlay.style.display = 'none';
      hud.style.display = 'none';
      controlsEl.style.display = 'none';
    }

    function startMode(mode) {
      state.mode = mode;
      state.running = true;
      state.time = 0;
      state.distance = 0;
      cops = [];
      traffic = [];
      particles = [];
      skidMarks = [];

      player.vx = 0;
      player.vy = 0;
      player.speed = 0;

      if (mode === 'highway') {
        // Прямая 4-полосная трасса вдоль оси X (y от -130 до +130)
        player.x = 0;
        player.y = -45;
        player.angle = 0;
        for (let i = 1; i <= 7; i++) {
          spawnHighwayCar(i * 340);
        }
        hudMode.textContent = '3. По прямой до аварии';
      } else {
        // Городская дорога
        player.x = 0;
        player.y = 0;
        player.angle = 0;
        if (mode === 'free') {
          hudMode.textContent = '1. Свободная езда';
        } else {
          hudMode.textContent = '2. Побег от копов';
          cops.push(createCop(-320, -40, 0));
          cops.push(createCop(340, 60, Math.PI));
        }
      }

      cam.x = player.x;
      cam.y = player.y;
      cam.zoom = CAMERA_MODES[camIndex].zoom;

      menuOverlay.style.display = 'none';
      gameOverOverlay.style.display = 'none';
      hud.style.display = 'flex';
      controlsEl.style.display = 'block';
    }

    function createCop(x, y, angle) {
      return {
        x, y, vx: 0, vy: 0, angle,
        w: 44, h: 22,
        maxSpeed: 365,
        phase: Math.random() * 10
      };
    }

    function spawnHighwayCar(x) {
      const lanes = [-96, -32, 32, 96];
      const laneY = lanes[Math.floor(Math.random() * lanes.length)];
      const palette = ['#4cc9f0', '#a8dadc', '#f4a261', '#e9c46a', '#90be6d', '#b5838d'];
      traffic.push({
        x,
        y: laneY,
        vx: 110 + Math.random() * 90, // Едут вправо медленнее игрока, чтобы обгонять и маневрировать
        w: 44,
        h: 22,
        color: palette[Math.floor(Math.random() * palette.length)]
      });
    }

    function addSkid(x, y, angle) {
      skidMarks.push({ x, y, angle, alpha: 0.35 });
      if (skidMarks.length > MAX_SKIDS) skidMarks.shift();
    }

    function addSmoke(x, y) {
      if (particles.length >= MAX_PARTICLES) particles.shift();
      particles.push({
        x: x + (Math.random() - 0.5) * 8,
        y: y + (Math.random() - 0.5) * 8,
        r: 4 + Math.random() * 5,
        life: 0.45,
        maxLife: 0.45
      });
    }

    function triggerGameOver(title, reason) {
      if (!state.running) return;
      state.running = false;
      controlsEl.style.display = 'none';
      document.getElementById('go-title').textContent = title;

      if (state.mode === 'highway') {
        const meters = Math.floor(state.distance);
        if (meters > state.bestHighway) {
          state.bestHighway = meters;
          localStorage.setItem('bestHighwayMeters', String(meters));
        }
        document.getElementById('go-stats').textContent =
          `${reason} • Пройдено: ${meters} м • Рекорд: ${state.bestHighway} м`;
      } else if (state.mode === 'cops') {
        const sec = state.time.toFixed(1);
        if (Number(sec) > state.bestCopsSec) {
          state.bestCopsSec = Number(sec);
          localStorage.setItem('bestCopsSec', sec);
        }
        document.getElementById('go-stats').textContent =
          `${reason} • Время ухода: ${sec} сек • Рекорд: ${state.bestCopsSec} сек`;
      } else {
        document.getElementById('go-stats').textContent = reason;
      }

      gameOverOverlay.style.display = 'flex';
    }

    function updatePhysicsCar(car, dt, params) {
      const forwardX = Math.cos(car.angle);
      const forwardY = Math.sin(car.angle);
      const rightX = -forwardY;
      const rightY = forwardX;

      let forwardSpeed = car.vx * forwardX + car.vy * forwardY;
      let lateralSpeed = car.vx * rightX + car.vy * rightY;

      if (params.throttle > 0) {
        forwardSpeed += params.throttle * params.accel * dt;
      }
      if (params.brake > 0) {
        if (forwardSpeed > 25) {
          forwardSpeed -= params.brake * params.brakeForce * dt;
        } else {
          forwardSpeed -= params.brake * params.reverseForce * dt;
        }
      }

      // Сопротивление качению и воздуху
      const drag = params.handbrake ? 0.985 : 0.965;
      forwardSpeed *= Math.pow(drag, dt * 60);
      forwardSpeed = Math.max(-params.maxReverse, Math.min(params.maxSpeed, forwardSpeed));

      // Поворот зависит от скорости и ручника
      const speedFactor = Math.min(1, Math.abs(forwardSpeed) / 90);
      const reverseSign = forwardSpeed < -10 ? -1 : 1;
      const turnRate = params.turnSpeed * (params.handbrake ? 1.38 : 1.0);
      car.angle += params.steer * turnRate * speedFactor * reverseSign * dt;

      // Боковое сцепление: при ручнике скользим боком (дрифт)
      const lateralGrip = params.handbrake ? 0.89 : 0.72;
      lateralSpeed *= Math.pow(lateralGrip, dt * 60);

      const newForwardX = Math.cos(car.angle);
      const newForwardY = Math.sin(car.angle);
      const newRightX = -newForwardY;
      const newRightY = newForwardX;

      car.vx = newForwardX * forwardSpeed + newRightX * lateralSpeed;
      car.vy = newForwardY * forwardSpeed + newRightY * lateralSpeed;
      car.x += car.vx * dt;
      car.y += car.vy * dt;
      car.speed = Math.hypot(car.vx, car.vy);

      // Следы и дым при активном заносе
      if (car === player && car.speed > 110 && (params.handbrake || Math.abs(lateralSpeed) > 75)) {
        const rearX = car.x - newForwardX * 15;
        const rearY = car.y - newForwardY * 15;
        addSkid(rearX - newRightX * 7, rearY - newRightY * 7, car.angle);
        addSkid(rearX + newRightX * 7, rearY + newRightY * 7, car.angle);
        if (Math.random() < 0.65) {
          addSmoke(rearX, rearY);
        }
      }
    }

    function update(dt) {
      state.fpsAccum += dt;
      state.fpsFrames++;
      if (state.fpsAccum >= 0.5) {
        state.fps = Math.round(state.fpsFrames / state.fpsAccum);
        state.fpsAccum = 0;
        state.fpsFrames = 0;
      }

      // Обновляем дым и следы даже в меню
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.life -= dt;
        p.r += 14 * dt;
        if (p.life <= 0) particles.splice(i, 1);
      }

      if (!state.running) return;

      state.time += dt;

      cons
