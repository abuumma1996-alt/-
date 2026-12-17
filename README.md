!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Шахматы Премиум</title>
<style>
  :root {
    --bg-grad-1: #0b0f19;
    --bg-grad-2: #161e2e;
    --glass-bg: rgba(255, 255, 255, 0.06);
    --glass-border: rgba(255, 255, 255, 0.12);
    --gold-accent: #d4af37;
    --gold-glow: rgba(212, 175, 55, 0.35);
    --sq-light: #f0e6d2;
    --sq-dark: #2c5e4f;
    --sq-selected: rgba(212, 175, 55, 0.55);
    --sq-last-move: rgba(212, 175, 55, 0.32);
    --text-main: #f3f4f6;
    --text-muted: #9ca3af;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
    -webkit-user-select: none;
    touch-action: manipulation;
  }

  html, body {
    width: 100%;
    height: 100dvh;
    overflow: hidden;
    background: radial-gradient(circle at 50% 20%, var(--bg-grad-2), var(--bg-grad-1));
    color: var(--text-main);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    padding: max(8px, env(safe-area-inset-top)) 10px max(10px, env(safe-area-inset-bottom)) 10px;
  }

  /* Glassmorphism Panels */
  .glass-panel {
    background: var(--glass-bg);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid var(--glass-border);
    border-radius: 14px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
  }

  /* Player Bars */
  .player-bar {
    width: 100%;
    max-width: 500px;
    padding: 8px 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    transition: border-color 0.3s ease, box-shadow 0.3s ease;
    flex-shrink: 0;
  }

  .player-bar.active-turn {
    border-color: var(--gold-accent);
    box-shadow: 0 0 15px var(--gold-glow);
  }

  .player-info {
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 0;
  }

  .avatar {
    width: 34px;
    height: 34px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 15px;
    flex-shrink: 0;
    border: 1.5px solid var(--gold-accent);
  }

  .avatar.white {
    background: linear-gradient(135deg, #ffffff, #d1d5db);
    color: #111827;
  }

  .avatar.black {
    background: linear-gradient(135deg, #374151, #111827);
    color: #f9fafb;
  }

  .name-block {
    display: flex;
    flex-direction: column;
    min-width: 0;
  }

  .player-name {
    font-size: 14px;
    font-weight: 600;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .turn-status {
    font-size: 11px;
    color: var(--text-muted);
    display: flex;
    align-items: center;
    gap: 5px;
  }

  .player-bar.active-turn .turn-status {
    color: var(--gold-accent);
    font-weight: 500;
  }

  .pulse-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--gold-accent);
    display: none;
    animation: pulse 1.4s infinite;
  }

  .player-bar.active-turn .pulse-dot {
    display: inline-block;
  }

  @keyframes pulse {
    0% { transform: scale(0.9); opacity: 1; }
    50% { transform: scale(1.35); opacity: 0.5; }
    100% { transform: scale(0.9); opacity: 1; }
  }

  .captured-area {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 1px;
    max-width: 48%;
    min-height: 22px;
  }

  .captured-piece {
    width: 18px;
    height: 18px;
    margin-left: -4px;
    filter: drop-shadow(0 1px 2px rgba(0,0,0,0.6));
  }

  .material-diff {
    font-size: 11px;
    font-weight: 700;
    color: var(--gold-accent);
    margin-left: 5px;
  }

  /* Chess Board Wrapper */
  .board-container {
    position: relative;
    width: min(calc(100vw - 20px), calc(100dvh - 185px), 500px);
    aspect-ratio: 1 / 1;
    padding: 6px;
    border-radius: 14px;
    background: linear-gradient(145deg, #2a2418, #14110c);
    border: 2px solid var(--gold-accent);
    box-shadow: 0 14px 36px rgba(0, 0, 0, 0.65), 0 0 20px rgba(212, 175, 55, 0.18);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .board {
    position: relative;
    width: 100%;
    height: 100%;
    display: grid;
    grid-template-columns: repeat(8, 1fr);
    grid-template-rows: repeat(8, 1fr);
    border-radius: 8px;
    overflow: hidden;
  }

  .square {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }

  .square.light {
    background-color: var(--sq-light);
  }

  .square.dark {
    background-color: var(--sq-dark);
  }

  .square.last-move::after {
    content: "";
    position: absolute;
    inset: 0;
    background: var(--sq-last-move);
    pointer-events: none;
  }

  .square.selected::after {
    content: "";
    position: absolute;
    inset: 0;
    background: var(--sq-selected);
    pointer-events: none;
  }

  .square.in-check {
    background: radial-gradient(circle, #ff2a2a 15%, #b91c1c 65%, transparent 95%) !important;
    animation: checkPulse 1.2s infinite alternate;
  }

  @keyframes checkPulse {
    from { box-shadow: inset 0 0 8px #ff0000; }
    to { box-shadow: inset 0 0 18px #ff4d4d; }
  }

  /* Coordinates */
  .coord-rank {
    position: absolute;
    top: 2px;
    left: 3px;
    font-size: 9px;
    font-weight: 700;
    line-height: 1;
    pointer-events: none;
    z-index: 2;
  }

  .coord-file {
    position: absolute;
    bottom: 2px;
    right: 3px;
    font-size: 9px;
    font-weight: 700;
    line-height: 1;
    pointer-events: none;
    z-index: 2;
  }

  .square.light .coord-rank,
  .square.light .coord-file {
    color: var(--sq-dark);
    opacity: 0.85;
  }

  .square.dark .coord-rank,
  .square.dark .coord-file {
    color: var(--sq-light);
    opacity: 0.85;
  }

  /* Move Hints */
  .hint-dot {
    width: 28%;
    height: 28%;
    border-radius: 50%;
    background: rgba(17, 24, 39, 0.35);
    box-shadow: 0 0 4px rgba(255, 255, 255, 0.25);
    z-index: 4;
    pointer-events: none;
  }

  .square.dark .hint-dot {
    background: rgba(255, 255, 255, 0.35);
  }

  .hint-capture {
    position: absolute;
    inset: 6%;
    border-radius: 50%;
    border: 3.5px solid rgba(220, 38, 38, 0.8);
    box-shadow: 0 0 8px rgba(220, 38, 38, 0.5);
    z-index: 4;
    pointer-events: none;
  }

  /* Pieces Layer & Smooth Animation */
  .pieces-layer {
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 3;
  }

  .piece-wrapper {
    position: absolute;
    width: 12.5%;
    height: 12.5%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    will-change: transform;
  }

  .piece-svg {
    width: 84%;
    height: 84%;
    filter: drop-shadow(0 3px 4px rgba(0, 0, 0, 0.48));
    transition: transform 0.25s ease;
  }

  .piece-wrapper.flipped-piece .piece-svg {
    transform: rotate(180deg);
  }

  /* Bottom Controls */
  .controls-bar {
    width: 100%;
    max-width: 500px;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
    flex-shrink: 0;
  }

  .ctrl-btn {
    background: var(--glass-bg);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid var(--glass-border);
    border-radius: 12px;
    color: var(--text-main);
    padding: 9px 4px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 3px;
    font-size: 11px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .ctrl-btn:active {
    transform: scale(0.95);
    background: rgba(212, 175, 55, 0.2);
    border-color: var(--gold-accent);
  }

  .ctrl-btn svg {
    width: 19px;
    height: 19px;
    stroke: var(--gold-accent);
  }

  /* Modals */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(7, 10, 18, 0.82);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 100;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
  }

  .modal-overlay.active {
    opacity: 1;
    pointer-events: auto;
  }

  .modal-card {
    width: 100%;
    max-width: 360px;
    background: linear-gradient(160deg, #1a2234, #0f1420);
    border: 1.5px solid var(--gold-accent);
    border-radius: 20px;
    padding: 22px 20px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
    text-align: center;
    transform: scale(0.94);
    transition: transform 0.25s ease;
  }

  .modal-overlay.active .modal-card {
    transform: scale(1);
  }

  .modal-title {
    font-size: 22px;
    font-weight: 700;
    color: var(--gold-accent);
    margin-bottom: 6px;
    letter-spacing: 0.3px;
  }

  .modal-subtitle {
    font-size: 13px;
    color: var(--text-muted);
    margin-bottom: 18px;
  }

  .mode-group {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 16px;
  }

  .section-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: var(--text-muted);
    text-align: left;
    margin-bottom: 4px;
    font-weight: 600;
  }

  .option-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .option-grid.three-cols {
    grid-template-columns: 1fr 1fr 1fr;
  }

  .choice-btn {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.14);
    border-radius: 12px;
    padding: 11px 8px;
    color: var(--text-main);
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .choice-btn.selected {
    background: rgba(212, 175, 55, 0.22);
    border-color: var(--gold-accent);
    color: #fff;
    box-shadow: 0 0 12px rgba(212, 175, 55, 0.25);
  }

  .toggle-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(255, 255, 255, 0.04);
    padding: 10px 12px;
    border-radius: 12px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    font-size: 13px;
    margin-bottom: 16px;
  }

  .switch {
    position: relative;
    width: 44px;
    height: 24px;
  }

  .switch input {
    opacity: 0;
    width: 0;
    height: 0;
  }

  .slider {
    position: absolute;
    cursor: pointer;
    inset: 0;
    background-color: #374151;
    transition: .3s;
    border-radius: 24px;
  }

  .slider:before {
    position: absolute;
    content: "";
    height: 18px;
    width: 18px;
    left: 3px;
    bottom: 3px;
    background-color: white;
    transition: .3s;
    border-radius: 50%;
  }

  input:checked + .slider {
    background-color: var(--gold-accent);
  }

  input:checked + .slider:before {
    transform: translateX(20px);
  }

  .primary-btn {
    width: 100%;
    padding: 14px;
    border-radius: 14px;
    border: none;
    background: linear-gradient(135deg, #e5c158, #b89024);
    color: #111827;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(212, 175, 55, 0.35);
    transition: transform 0.15s ease;
  }

  .primary-btn:active {
    transform: scale(0.97);
  }

  /* Promotion Grid */
  .promo-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin-top: 12px;
  }

  .promo-btn {
    aspect-ratio: 1 / 1;
    background: rgba(255, 255, 255, 0.08);
    border: 1.5px solid var(--gold-accent);
    border-radius: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 8px;
    cursor: pointer;
  }

  .promo-btn:active {
    transform: scale(0.93);
    background: rgba(212, 175, 55, 0.3);
  }

  .promo-btn svg {
    width: 100%;
    height: 100%;
  }
</style>
</head>
<body>

  <!-- Top Opponent Bar -->
  <div id="top-bar" class="player-bar glass-panel">
    <div class="player-info">
      <div id="top-avatar" class="avatar black">Ч</div>
      <div class="name-block">
        <div id="top-name" class="player-name">Бот (Любитель)</div>
        <div class="turn-status">
          <span class="pulse-dot"></span>
          <span id="top-status">Ожидание хода</span>
        </div>
      </div>
    </div>
    <div id="top-captured" class="captured-area"></div>
  </div>

  <!-- Chess Board -->
  <div class="board-container">
    <div id="board" class="board"></div>
    <div id="pieces-layer" class="pieces-layer"></div>
  </div>

  <!-- Bottom Player Bar -->
  <div id="bottom-bar" class="player-bar glass-panel active-turn">
    <div class="player-info">
      <div id="bottom-avatar" class="avatar white">Б</div>
      <div class="name-block">
        <div id="bottom-name" class="player-name">Вы (Белые)</div>
        <div class="turn-status">
          <span class="pulse-dot"></span>
          <span id="bottom-status">Ваш ход</span>
        </div>
      </div>
    </div>
    <div id="bottom-captured" class="captured-area"></div>
  </div>

  <!-- Controls -->
  <div class="controls-bar">
    <button class="ctrl-btn" id="btn-new-game">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M5 12h14"/></svg>
      <span>Новая игра</span>
    </button>
    <button class="ctrl-btn" id="btn-undo">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 14 4 9l5-5"/><path d="M4 9h10.5a5.5 5.5 0 0 1 5.5 5.5v0a5.5 5.5 0 0 1-5.5 5.5H11"/></svg>
      <span>Отменить</span>
    </button>
    <button class="ctrl-btn" id="btn-sound">
      <svg id="icon-sound-on" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></svg>
      <svg id="icon-sound-off" style="display:none;" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></svg>
      <span id="label-sound">Звук: Вкл</span>
    </button>
    <button class="ctrl-btn" id="btn-flip">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/><path d="M8 16H3v5"/></svg>
      <span>Перевернуть</span>
    </button>
  </div>

  <!-- Start / New Game Modal -->
  <div id="start-modal" class="modal-overlay active">
    <div class="modal-card">
      <div class="modal-title">ШАХМАТЫ</div>
      <div class="modal-subtitle">Выберите режим и сложность партии</div>

      <div class="mode-group">
        <div class="section-label">Режим игры</div>
        <div class="option-grid">
          <button class="choice-btn selected" data-mode="ai">Против Бота</button>
          <button class="choice-btn" data-mode="pvp">На двоих</button>
        </div>
      </div>

      <div id="ai-settings" class="mode-group">
        <div class="section-label">Сложность бота</div>
        <div class="option-grid three-cols">
          <button class="choice-btn" data-diff="1">Новичок</button>
          <button class="choice-btn selected" data-diff="2">Любитель</button>
          <button class="choice-btn" data-diff="3">Мастер</button>
        </div>

        <div class="section-label" style="margin-top:6px;">Ваш цвет</div>
        <div class="option-grid">
          <button class="choice-btn selected" data-color="w">Белые</button>
          <button class="choice-btn" data-color="b">Чёрные</button>
        </div>
      </div>

      <div id="pvp-settings" class="toggle-row" style="display:none;">
        <span>Автоповорот фигур при ходе</span>
        <label class="switch">
          <input type="checkbox" id="chk-autoflip" checked>
          <span class="slider"></span>
        </label>
      </div>

      <button id="btn-start-match" class="primary-btn">Начать партию</button>
    </div>
  </div>

  <!-- Pawn Promotion Modal -->
  <div id="promo-modal" class="modal-overlay">
    <div class="modal-card">
      <div class="modal-title">Превращение пешки</div>
      <div class="modal-subtitle">Выберите фигуру</div>
      <div id="promo-options" class="promo-grid"></div>
    </div>
  </div>

  <!-- Game Over Modal -->
  <div id="gameover-modal" class="modal-overlay">
    <div class="modal-card">
      <div id="gameover-title" class="modal-title">Мат!</div>
      <div id="gameover-desc" class="modal-subtitle">Победа белых</div>
      <button id="btn-play-again" class="primary-btn">Играть снова</button>
    </div>
  </div>

<script>
(() => {
  // ==========================================
  // 1. STAUNTON VECTOR SVG PIECES
  // ==========================================
  const PIECE_SVGS = {
    wK: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#18181b" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6M20 8h5" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#fffdf7" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z" fill="#fffdf7"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0"/></g></svg>`,
    wQ: `<svg viewBox="0 0 45 45"><g fill="#fffdf7" fill-rule="evenodd" stroke="#18181b" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M8 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM24.5 7.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM41 12a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM16 8.5a2 2 0 1 1-4 0 2 2 0 1 1 4 0zM33 9a2 2 0 1 1-4 0 2 2 0 1 1 4 0z"/><path d="M9 26c8.5-1.5 21-1.5 27 0l2-12-7 11V11l-5.5 13.5-3-15-3 15-5.5-14V25L7 14l2 12z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11.5 30c3.5-1 18.5-1 22 0M12 33.5c6-1 15-1 21 0" fill="none"/></g></svg>`,
    wR: `<svg viewBox="0 0 45 45"><g fill="#fffdf7" fill-rule="evenodd" stroke="#18181b" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zM12 36v-4h21v4H12zM11 14V9h4v2h5V9h5v2h5V9h4v5" stroke-linecap="butt"/><path d="M34 14l-3 3H14l-3-3"/><path d="M31 17v12.5H14V17" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M31 29.5l1.5 2.5h-20l1.5-2.5"/><path d="M11 14h23" fill="none" stroke-linejoin="miter"/></g></svg>`,
    wB: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#18181b" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><g fill="#fffdf7" stroke-linecap="butt"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.35.49-2.32.47-3-.5 1.35-1.46 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/></g><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke-linejoin="miter"/></g></svg>`,
    wN: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#18181b" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M 22,10 C 32.5,11 38.5,18 38,39 L 15,39 C 15,30 25,32.5 23,18" fill="#fffdf7"/><path d="M 24,18 C 24.38,20.91 18.45,25.37 16,27 C 13,29 13.18,31.34 11,31 C 9.958,30.06 12.41,27.96 11,28 C 10,28 11.19,29.23 10,30 C 9,30 5.997,31 6,26 C 6,24 12,14 12,14 C 12,14 13.89,12.1 14,10.5 C 13.27,9.506 13.5,8.5 13.5,7.5 C 14.5,6.5 16.5,10 16.5,10 L 18.5,10 C 18.5,10 19.28,8.008 21,7 C 22,7 22,10 22,10" fill="#fffdf7"/><path d="M 9.5 25.5 A 0.5 0.5 0 1 1 8.5,25.5 A 0.5 0.5 0 1 1 9.5 25.5 z" fill="#18181b"/><path d="M 15 15.5 A 0.5 1.5 0 1 1 14,15.5 A 0.5 1.5 0 1 1 15 15.5 z" transform="matrix(0.866,0.5,-0.5,0.866,9.693,-5.173)" fill="#18181b"/></g></svg>`,
    wP: `<svg viewBox="0 0 45 45"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#fffdf7" stroke="#18181b" stroke-width="1.6" stroke-linecap="round"/></svg>`,
    bK: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#111115" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M22.5 11.63V6" stroke-linejoin="miter"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" fill="#232730" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z" fill="#232730"/><path d="M20 8h5" stroke-linejoin="miter"/><path d="M32 29.5s8.5-4 6.03-9.65C34.15 14 25 18 22.5 24.5l.01 2.1-.01-2.1C20 18 9.906 14 6.997 19.85c-2.497 5.65 4.853 9 4.853 9" stroke="#e5e7eb" stroke-width="1.3"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0" stroke="#e5e7eb" stroke-width="1.3"/></g></svg>`,
    bQ: `<svg viewBox="0 0 45 45"><g fill="#232730" fill-rule="evenodd" stroke="#111115" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><g stroke="none"><circle cx="6" cy="12" r="2.75"/><circle cx="14" cy="9" r="2.75"/><circle cx="22.5" cy="8" r="2.75"/><circle cx="31" cy="9" r="2.75"/><circle cx="39" cy="12" r="2.75"/></g><path d="M9 26c8.5-1.5 21-1.5 27 0l2.5-12.5L31 25l-.3-14.1-5.2 13.6-3-14.5-3 14.5-5.2-13.6L14 25 6.5 13.5 9 26z" stroke-linecap="butt"/><path d="M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z" stroke-linecap="butt"/><path d="M11 38.5a35 35 1 0 0 23 0" fill="none" stroke-linecap="butt"/><path d="M11 29a35 35 1 0 1 23 0M12.5 31.5h20M11.5 34.5a35 35 1 0 0 22 0M10.5 37.5a35 35 1 0 0 24 0" fill="none" stroke="#e5e7eb" stroke-width="1.3"/></g></svg>`,
    bR: `<svg viewBox="0 0 45 45"><g fill="#232730" fill-rule="evenodd" stroke="#111115" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M9 39h27v-3H9v3zM12.5 32l1.5-2.5h17l1.5 2.5h-20zM12 36v-4h21v4H12z" stroke-linecap="butt"/><path d="M14 29.5v-13h17v13H14z" stroke-linecap="butt" stroke-linejoin="miter"/><path d="M14 16.5L11 14h23l-3 2.5H14zM11 14V9h4v2h5V9h5v2h5V9h4v5H11z" stroke-linecap="butt"/><path d="M12 35.5h21M13 31.5h19M14 29.5h17M14 16.5h17M11 14h23" fill="none" stroke="#e5e7eb" stroke-width="1.2" stroke-linejoin="miter"/></g></svg>`,
    bB: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#111115" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><g fill="#232730" stroke-linecap="butt"><path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.35.49-2.32.47-3-.5 1.35-1.46 3-2 3-2z"/><path d="M15 32c2.5 2.5 12.5 2.5 15 0 .5-1.5 0-2 0-2 0-2.5-2.5-4-2.5-4 5.5-1.5 6-11.5-5-15.5-11 4-10.5 14-5 15.5 0 0-2.5 1.5-2.5 4 0 0-.5.5 0 2z"/><path d="M25 8a2.5 2.5 0 1 1-5 0 2.5 2.5 0 1 1 5 0z"/></g><path d="M17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke="#e5e7eb" stroke-width="1.4" stroke-linejoin="miter"/></g></svg>`,
    bN: `<svg viewBox="0 0 45 45"><g fill="none" fill-rule="evenodd" stroke="#111115" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M 22,10 C 32.5,11 38.5,18 38,39 L 15,39 C 15,30 25,32.5 23,18" fill="#232730"/><path d="M 24,18 C 24.38,20.91 18.45,25.37 16,27 C 13,29 13.18,31.34 11,31 C 9.958,30.06 12.41,27.96 11,28 C 10,28 11.19,29.23 10,30 C 9,30 5.997,31 6,26 C 6,24 12,14 12,14 C 12,14 13.89,12.1 14,10.5 C 13.27,9.506 13.5,8.5 13.5,7.5 C 14.5,6.5 16.5,10 16.5,10 L 18.5,10 C 18.5,10 19.28,8.008 21,7 C 22,7 22,10 22,10" fill="#232730"/><path d="M 9.5 25.5 A 0.5 0.5 0 1 1 8.5,25.5 A 0.5 0.5 0 1 1 9.5 25.5 z" fill="#e5e7eb" stroke="#e5e7eb"/><path d="M 15 15.5 A 0.5 1.5 0 1 1 14,15.5 A 0.5 1.5 0 1 1 15 15.5 z" transform="matrix(0.866,0.5,-0.5,0.866,9.693,-5.173)" fill="#e5e7eb" stroke="#e5e7eb"/><path d="M 24.55,10.4 L 24.1,11.85 L 24.6,12 C 27.75,13 30.25,14.49 32.5,18.75 C 34.75,23.01 35.75,29.06 35.25,39 L 35.2,39.5 L 37.45,39.5 L 37.5,39 C 38,28.94 36.62,22.15 34.25,17.66 C 31.88,13.17 28.46,11.02 25.06,10.5 L 24.55,10.4 z" fill="#e5e7eb" stroke="none"/></g></svg>`,
    bP: `<svg viewBox="0 0 45 45"><path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03-3 1.06-7.41 5.55-7.41 13.47h23c0-7.92-4.41-12.41-7.41-13.47 1.47-1.19 2.41-3 2.41-5.03 0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z" fill="#232730" stroke="#111115" stroke-width="1.6" stroke-linecap="round"/></svg>`
  };

  // ==========================================
  // 2. AUDIO & HAPTICS ENGINE (Web Audio API)
  // ==========================================
  class SoundEngine {
    constructor() {
      this.enabled = true;
      this.ctx = null;
    }
    init() {
      if (!this.ctx) {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) this.ctx = new AudioCtx();
      }
      if (this.ctx && this.ctx.state === 'suspended') {
        this.ctx.resume();
      }
    }
    play(type) {
      if (navigator.vibrate) {
        if (type === 'move') navigator.vibrate(12);
        else if (type === 'capture') navigator.vibrate([25, 30, 25]);
        else if (type === 'check') navigator.vibrate([40, 40, 60]);
        else if (type === 'gameover') navigator.vibrate([60, 50, 100]);
      }
      if (!this.enabled) return;
      this.init();
      if (!this.ctx) return;

      const now = this.ctx.currentTime;
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.connect(gain);
      gain.connect(this.ctx.destination);

      if (type === 'move') {
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(190, now);
        osc.frequency.exponentialRampToValueAtTime(95, now + 0.08);
        gain.gain.setValueAtTime(0.28, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);
        osc.start(now);
        osc.stop(now + 0.09);
      } else if (type === 'capture') {
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(240, now);
        osc.frequency.exponentialRampToValueAtTime(65, now + 0.14);
        gain.gain.setValueAtTime(0.32, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.14);
        osc.start(now);
        osc.stop(now + 0.15);
      } else if (type === 'check') {
        osc.type = 'sine';
        osc.frequency.setValueAtTime(520, now);
        osc.frequency.setValueAtTime(660, now + 0.09);
        gain.gain.setValueAtTime(0.25, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.24);
        osc.start(now);
        osc.stop(now + 0.25);
      } else if (type === 'gameover') {
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(330, now);
        osc.frequency.setValueAtTime(440, now + 0.15);
        osc.frequency.setValueAtTime(554.37, now + 0.3);
        gain.gain.setValueAtTime(0.25, now);
        gain.gain.exponentialRampToValueAtTime(0.01, now + 0.65);
        osc.start(now);
        osc.stop(now + 0.66);
      }
    }
  }
  const sound = new SoundEngine();

  // ==========================================
  // 3. CHESS ENGINE & RULES
  // ==========================================
  const PIECE_VALUES = { P: 100, N: 320, B: 330, R: 500, Q: 900, K: 20000 };

  const PST = {
    P: [
      [0,  0,  0,  0,  0,  0,  0,  0],
      [50, 50, 50, 50, 50, 50, 50, 50],
      [10, 10, 20, 30, 30, 20, 10, 10],
      [5,  5, 10, 25, 25, 10,  5,  5],
      [0,  0,  0, 20, 20,  0,  0,  0],
      [5, -5,-10,  0,  0,-10, -5,  5],
      [5, 10, 10,-20,-20, 10, 10,  5],
      [0,  0,  0,  0,  0,  0,  0,  0]
    ],
    N: [
      [-50,-40,-30,-30,-30,-30,-40,-50],
      [-40,-20,  0,  0,  0,  0,-20,-40],
      [-30,  0, 10, 15, 15, 10,  0,-30],
      [-30,  5, 15, 20, 20, 15,  5,-30],
      [-30,  0, 15, 20, 20, 15,  0,-30],
      [-30,  5, 10, 15, 15, 10,  5,-30],
      [-40,-20,  0,  5,  5,  0,-20,-40],
      [-50,-40,-30,-30,-30,-30,-40,-50]
    ],
    B: [
      [-20,-10,-10,-10,-10,-10,-10,-20],
      [-10,  0,  0,  0,  0,  0,  0,-10],
      [-10,  0,  5, 10, 10,  5,  0,-10],
      [-10,  5,  5, 10, 10,  5,  5,-10],
      [-10,  0, 10, 10, 10, 10,  0,-10],
      [-10, 10, 10, 10, 10, 10, 10,-10],
      [-10,  5,  0,  0,  0,  0,  5,-10],
      [-20,-10,-10,-10,-10,-10,-10,-20]
    ],
    R: [
      [0,  0,  0,  0,  0,  0,  0,  0],
      [5, 10, 10, 10, 10, 10, 10,  5],
      [-5,  0,  0,  0,  0,  0,  0, -5],
      [-5,  0,  0,  0,  0,  0,  0, -5],
      [-5,  0,  0,  0,  0,  0,  0, -5],
      [-5,  0,  0,  0,  0,  0,  0, -5],
      [-5,  0,  0,  0,  0,  0,  0, -5],
      [0,  0,  0,  5,  5,  0,  0,  0]
    ],
    Q: [
      [-20,-10,-10, -5, -5,-10,-10,-20],
      [-10,  0,  0,  0,  0,  0,  0,-10],
      [-10,  0,  5,  5,  5,  5,  0,-10],
      [-5,  0,  5,  5,  5,  5,  0, -5],
      [0,  0,  5,  5,  5,  5,  0, -5],
      [-10,  5,  5,  5,  5,  5,  0,-10],
      [-10,  0,  5,  0,  0,  0,  0,-10],
      [-20,-10,-10, -5, -5,-10,-10,-20]
    ],
    K: [
      [-30,-40,-40,-50,-50,-40,-40,-30],
      [-30,-40,-40,-50,-50,-40,-40,-30],
      [-30,-40,-40,-50,-50,-40,-40,-30],
      [-30,-40,-40,-50,-50,-40,-40,-30],
      [-20,-30,-30,-40,-40,-30,-30,-20],
      [-10,-20,-20,-20,-20,-20,-20,-10],
      [20, 20,  0,  0,  0,  0, 20, 20],
      [20, 30, 10,  0,  0, 10, 30, 20]
    ]
  };

  class ChessGame {
    constructor() {
      this.reset();
    }

    reset() {
      this.board = [
        ['bR','bN','bB','bQ','bK','bB','bN','bR'],
        ['bP','bP','bP','bP','bP','bP','bP','bP'],
        [null,null,null,null,null,null,null,null],
        [null,null,null,null,null,null,null,null],
        [null,null,null,null,null,null,null,null],
        [null,null,null,null,null,null,null,null],
        ['wP','wP','wP','wP','wP','wP','wP','wP'],
        ['wR','wN','wB','wQ','wK','wB','wN','wR']
      ];
      this.turn = 'w';
      this.castling = { wK: true, wQ: true, bK: true, bQ: true };
      this.epTarget = null;
      this.halfMoveClock = 0;
      this.history = [];
      this.positionHistory = [];
      this.captured = { w: [], b: [] };
      this.lastMove = null;
      this.recordPosition();
    }

    cloneState() {
      return {
        board: this.board.map(row => [...row]),
        turn: this.turn,
        castling: { ...this.castling },
        epTarget: this.epTarget ? { ...this.epTarget } : null,
        halfMoveClock: this.halfMoveClock,
        captured: { w: [...this.captured.w], b: [...this.captured.b] },
        lastMove: this.lastMove ? { ...this.lastMove } : null
      };
    }

    restoreState(state) {
      this.board = state.board.map(row => [...row]);
      this.turn = state.turn;
      this.castling = { ...state.castling };
      this.epTarget = state.epTarget ? { ...state.epTarget } : null;
      this.halfMoveClock = state.halfMoveClock;
      this.captured = { w: [...state.captured.w], b: [...state.captured.b] };
      this.lastMove = state.lastMove ? { ...state.lastMove } : null;
    }

    recordPosition() {
      const key = this.board.map(r => r.map(c => c || '..').join('')).join('|') + ':' + this.turn + ':' + JSON.stringify(this.castling);
      this.positionHistory.push(key);
    }

    inBounds(r, c) {
      return r >= 0 && r < 8 && c >= 0 && c < 8;
    }

    isSquareAttacked(r, c, byColor) {
      const pawnDir = byColor === 'w' ? 1 : -1;
      for (const dc of [-1, 1]) {
        const pr = r + pawnDir, pc = c + dc;
        if (this.inBounds(pr, pc) && this.board[pr][pc] === byColor + 'P') return true;
      }

      const knightD = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
      for (const [dr, dc] of knightD) {
        const nr = r + dr, nc = c + dc;
        if (this.inBounds(nr, nc) && this.board[nr][nc] === byColor + 'N') return true;
      }

      for (let dr = -1; dr <= 1; dr++) {
        for (let dc = -1; dc <= 1; dc++) {
          if (dr === 0 && dc === 0) continue;
          const kr = r + dr, kc = c + dc;
          if (this.inBounds(kr, kc) && this.board[kr][kc] === byColor + 'K') return true;
        }
      }

      const ortho = [[-1,0],[1,0],[0,-1],[0,1]];
      for (const [dr, dc] of ortho) {
        let nr = r + dr, nc = c + dc;
        while (this.inBounds(nr, nc)) {
          const p = this.board[nr][nc];
          if (p) {
            if (p === byColor + 'R' || p === byColor + 'Q') return true;
            break;
          }
          nr += dr; nc += dc;
        }
      }

      const diag = [[-1,-1],[-1,1],[1,-1],[1,1]];
      for (const [dr, dc] of diag) {
        let nr = r + dr, nc = c + dc;
        while (this.inBounds(nr, nc)) {
          const p = this.board[nr][nc];
          if (p) {
            if (p === byColor + 'B' || p === byColor + 'Q') return true;
            break;
          }
          nr += dr; nc += dc;
        }
      }

      return false;
    }

    findKing(color) {
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (this.board[r][c] === color + 'K') return { r, c };
        }
      }
      return null;
    }

    isInCheck(color) {
      const k = this.findKing(color);
      if (!k) return false;
      const opp = color === 'w' ? 'b' : 'w';
      return this.isSquareAttacked(k.r, k.c, opp);
    }

    generatePseudoMoves(color) {
      const moves = [];
      const opp = color === 'w' ? 'b' : 'w';

      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = this.board[r][c];
          if (!p || p[0] !== color) continue;
          const type = p[1];

          if (type === 'P') {
            const dir = color === 'w' ? -1 : 1;
            const startRow = color === 'w' ? 6 : 1;
            const promoRow = color === 'w' ? 0 : 7;

            if (this.inBounds(r + dir, c) && !this.board[r + dir][c]) {
              if (r + dir === promoRow) {
                ['Q','R','B','N'].forEach(promo => moves.push({ from:{r,c}, to:{r:r+dir,c}, promo }));
              } else {
                moves.push({ from:{r,c}, to:{r:r+dir,c} });
                if (r === startRow && !this.board[r + 2 * dir][c]) {
                  moves.push({ from:{r,c}, to:{r:r+2*dir,c}, doublePush: true });
                }
              }
            }

            for (const dc of [-1, 1]) {
              const nr = r + dir, nc = c + dc;
              if (!this.inBounds(nr, nc)) continue;
              const target = this.board[nr][nc];
              if (target && target[0] === opp) {
                if (nr === promoRow) {
                  ['Q','R','B','N'].forEach(promo => moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: target, promo }));
                } else {
                  moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: target });
                }
              } else if (this.epTarget && this.epTarget.r === nr && this.epTarget.c === nc) {
                moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: opp + 'P', enPassant: true });
              }
            }
          } else if (type === 'N') {
            const jumps = [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
            for (const [dr, dc] of jumps) {
              const nr = r + dr, nc = c + dc;
              if (!this.inBounds(nr, nc)) continue;
              const target = this.board[nr][nc];
              if (!target || target[0] === opp) {
                moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: target || null });
              }
            }
          } else if (type === 'B' || type === 'R' || type === 'Q') {
            const dirs = [];
            if (type === 'B' || type === 'Q') dirs.push([-1,-1],[-1,1],[1,-1],[1,1]);
            if (type === 'R' || type === 'Q') dirs.push([-1,0],[1,0],[0,-1],[0,1]);
            for (const [dr, dc] of dirs) {
              let nr = r + dr, nc = c + dc;
              while (this.inBounds(nr, nc)) {
                const target = this.board[nr][nc];
                if (!target) {
                  moves.push({ from:{r,c}, to:{r:nr,c:nc} });
                } else {
                  if (target[0] === opp) moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: target });
                  break;
                }
                nr += dr; nc += dc;
              }
            }
          } else if (type === 'K') {
            for (let dr = -1; dr <= 1; dr++) {
              for (let dc = -1; dc <= 1; dc++) {
                if (dr === 0 && dc === 0) continue;
                const nr = r + dr, nc = c + dc;
                if (!this.inBounds(nr, nc)) continue;
                const target = this.board[nr][nc];
                if (!target || target[0] === opp) {
                  moves.push({ from:{r,c}, to:{r:nr,c:nc}, capture: target || null });
                }
              }
            }
            const row = color === 'w' ? 7 : 0;
            if (r === row && c === 4 && !this.isSquareAttacked(row, 4, opp)) {
              if (this.castling[color + 'K'] && !this.board[row][5] && !this.board[row][6] &&
                  this.board[row][7] === color + 'R' &&
                  !this.isSquareAttacked(row, 5, opp) && !this.isSquareAttacked(row, 6, opp)) {
                moves.push({ from:{r,c}, to:{r:row,c:6}, castle: 'K' });
              }
              if (this.castling[color + 'Q'] && !this.board[row][3] && !this.board[row][2] && !this.board[row][1] &&
                  this.board[row][0] === color + 'R' &&
                  !this.isSquareAttacked(row, 3, opp) && !this.isSquareAttacked(row, 2, opp)) {
                moves.push({ from:{r,c}, to:{r:row,c:2}, castle: 'Q' });
              }
            }
          }
        }
      }
      return moves;
    }

    getLegalMoves(color = this.turn) {
      const pseudo = this.generatePseudoMoves(color);
      const legal = [];
      for (const m of pseudo) {
        const snap = this.cloneState();
        this.applyMoveRaw(m);
        if (!this.isInCheck(color)) {
          legal.push(m);
        }
        this.restoreState(snap);
      }
      return legal;
    }

    applyMoveRaw(m) {
      const piece = this.board[m.from.r][m.from.c];
      const color = piece[0];
      const type = piece[1];

      if (m.capture) {
        this.captured[color].push(m.capture);
      }

      this.board[m.to.r][m.to.c] = m.promo ? (color + m.promo) : piece;
      this.board[m.from.r][m.from.c] = null;

      if (m.enPassant) {
        const capRow = color === 'w' ? m.to.r + 1 : m.to.r - 1;
        this.board[capRow][m.to.c] = null;
      }

      if (m.castle) {
        const row = m.from.r;
        if (m.castle === 'K') {
          this.board[row][5] = this.board[row][7];
          this.board[row][7] = null;
        } else {
          this.board[row][3] = this.board[row][0];
          this.board[row][0] = null;
        }
      }

      if (type === 'K') {
        this.castling[color + 'K'] = false;
        this.castling[color + 'Q'] = false;
      }
      if (type === 'R') {
        if (m.from.r === 7 && m.from.c === 0) this.castling.wQ = false;
        if (m.from.r === 7 && m.from.c === 7) this.castling.wK = false;
        if (m.from.r === 0 && m.from.c === 0) this.castling.bQ = false;
        if (m.from.r === 0 && m.from.c === 7) this.castling.bK = false;
      }
      if (m.to.r === 7 && m.to.c === 0) this.castling.wQ = false;
      if (m.to.r === 7 && m.to.c === 7) this.castling.wK = false;
      if (m.to.r === 0 && m.to.c === 0) this.castling.bQ = false;
      if (m.to.r === 0 && m.to.c === 7) this.castling.bK = false;

      if (m.doublePush) {
        this.epTarget = { r: (m.from.r + m.to.r) / 2, c: m.from.c };
      } else {
        this.epTarget = null;
      }

      if (type === 'P' || m.capture) this.halfMoveClock = 0;
      else this.halfMoveClock++;

      this.lastMove = { from: m.from, to: m.to };
      this.turn = color === 'w' ? 'b' : 'w';
    }

    makeMove(m) {
      this.history.push(this.cloneState());
      this.applyMoveRaw(m);
      this.recordPosition();
    }

    undoMove() {
      if (this.history.length === 0) return false;
      const prev = this.history.pop();
      this.positionHistory.pop();
      this.restoreState(prev);
      return true;
    }

    getGameStatus() {
      const legal = this.getLegalMoves(this.turn);
      const inCheck = this.isInCheck(this.turn);

      if (legal.length === 0) {
        if (inCheck) {
          return { over: true, type: 'checkmate', winner: this.turn === 'w' ? 'b' : 'w' };
        }
        return { over: true, type: 'stalemate' };
      }

      if (this.halfMoveClock >= 100) {
        return { over: true, type: 'draw', reason: 'Правило 50 ходов' };
      }

      const currentPos = this.positionHistory[this.positionHistory.length - 1];
      let count = 0;
      for (const pos of this.positionHistory) {
        if (pos === currentPos) count++;
      }
      if (count >= 3) {
        return { over: true, type: 'draw', reason: 'Троекратное повторение позиции' };
      }

      const pieces = [];
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (this.board[r][c]) pieces.push(this.board[r][c]);
        }
      }
      if (pieces.length === 2) {
        return { over: true, type: 'draw', reason: 'Недостаточно фигур для мата' };
      }
      if (pieces.length === 3 && pieces.some(p => p[1] === 'N' || p[1] === 'B')) {
        return { over: true, type: 'draw', reason: 'Недостаточно фигур для мата' };
      }

      return { over: false, inCheck };
    }
  }

  // ==========================================
  // 4. AI BOT ENGINE (Minimax + Alpha-Beta)
  // ==========================================
  class ChessAI {
    evaluate(game) {
      let score = 0;
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = game.board[r][c];
          if (!p) continue;
          const color = p[0];
          const type = p[1];
          const base = PIECE_VALUES[type];
          const pstRow = color === 'w' ? r : 7 - r;
          const posBonus = PST[type][pstRow][c];
          if (color === 'w') score += (base + posBonus);
          else score -= (base + posBonus);
        }
      }
      return score;
    }

    orderMoves(moves) {
      return moves.sort((a, b) => {
        let scoreA = 0, scoreB = 0;
        if (a.capture) scoreA += 10 * PIECE_VALUES[a.capture[1]];
        if (a.promo) scoreA += PIECE_VALUES[a.promo];
        if (b.capture) scoreB += 10 * PIECE_VALUES[b.capture[1]];
        if (b.promo) scoreB += PIECE_VALUES[b.promo];
        return scoreB - scoreA;
      });
    }

    minimax(game, depth, alpha, beta, maximizing) {
      const legal = game.getLegalMoves(game.turn);
      if (legal.length === 0) {
        if (game.isInCheck(game.turn)) {
          return maximizing ? -99999 - depth : 99999 + depth;
        }
        return 0;
      }
      if (depth === 0) {
        return this.evaluate(game);
      }

      const ordered = this.orderMoves(legal);

      if (maximizing) {
        let maxEval = -Infinity;
        for (const m of ordered) {
          const snap = game.cloneState();
          game.applyMoveRaw(m);
          const ev = this.minimax(game, depth - 1, alpha, beta, false);
          game.restoreState(snap);
          if (ev > maxEval) maxEval = ev;
          if (ev > alpha) alpha = ev;
          if (beta <= alpha) break;
        }
        return maxEval;
      } else {
        let minEval = Infinity;
        for (const m of ordered) {
          const snap = game.cloneState();
          game.applyMoveRaw(m);
          const ev = this.minimax(game, depth - 1, alpha, beta, true);
          game.restoreState(snap);
          if (ev < minEval) minEval = ev;
          if (ev < beta) beta = ev;
          if (beta <= alpha) break;
        }
        return minEval;
      }
    }

    getBestMove(game, difficulty) {
      const legal = game.getLegalMoves(game.turn);
      if (legal.length === 0) return null;

      if (difficulty === 1) {
        if (Math.random() < 0.45) {
          return legal[Math.floor(Math.random() * legal.length)];
        }
      }

      const depth = difficulty === 1 ? 1 : (difficulty === 2 ? 2 : 3);
      const maximizing = game.turn === 'w';
      const ordered = this.orderMoves(legal);

      let bestMoves = [];
      let bestVal = maximizing ? -Infinity : Infinity;

      for (const m of ordered) {
        const snap = game.cloneState();
        game.applyMoveRaw(m);
        const val = this.minimax(game, depth - 1, -Infinity, Infinity, !maximizing);
        game.restoreState(snap);

        const jitter = difficulty === 2 ? (Math.random() * 26 - 13) : 0;
        const adjVal = val + jitter;

        if (maximizing) {
          if (adjVal > bestVal) {
            bestVal = adjVal;
            bestMoves = [m];
          } else if (Math.abs(adjVal - bestVal) < 5) {
            bestMoves.push(m);
          }
        } else {
          if (adjVal < bestVal) {
            bestVal = adjVal;
            bestMoves = [m];
          } else if (Math.abs(adjVal - bestVal) < 5) {
            bestMoves.push(m);
          }
        }
      }

      return bestMoves[Math.floor(Math.random() * bestMoves.length)];
    }
  }

  // ==========================================
  // 5. UI & CONTROLLER
  // ==========================================
  const game = new ChessGame();
  const ai = new ChessAI();

  const config = {
    mode: 'ai',
    difficulty: 2,
    playerColor: 'w',
    autoFlipPvP: true,
    flipped: false
  };

  let selectedSq = null;
  let legalMovesForSelected = [];
  let pendingPromoMoves = null;
  let aiThinking = false;
  let gameOver = false;

  let pieceElements = [];
  let pieceUidCounter = 1;

  const boardEl = document.getElementById('board');
  const piecesLayerEl = document.getElementById('pieces-layer');
  const topBar = document.getElementById('top-bar');
  const bottomBar = document.getElementById('bottom-bar');
  const topName = document.getElementById('top-name');
  const bottomName = document.getElementById('bottom-name');
  const topStatus = document.getElementById('top-status');
  const bottomStatus = document.getElementById('bottom-status');
  const topAvatar = document.getElementById('top-avatar');
  const bottomAvatar = document.getElementById('bottom-avatar');
  const topCaptured = document.getElementById('top-captured');
  const bottomCaptured = document.getElementById('bottom-captured');

  const startModal = document.getElementById('start-modal');
  const promoModal = document.getElementById('promo-modal');
  const promoOptions = document.getElementById('promo-options');
  const gameoverModal = document.getElementById('gameover-modal');
  const gameoverTitle = document.getElementById('gameover-title');
  const gameoverDesc = document.getElementById('gameover-desc');

  const squareEls = [];
  function buildBoardGrid() {
    boardEl.innerHTML = '';
    for (let vr = 0; vr < 8; vr++) {
      squareEls[vr] = [];
      for (let vc = 0; vc < 8; vc++) {
        const sq = document.createElement('div');
        sq.className = 'square';
        sq.dataset.vr = vr;
        sq.dataset.vc = vc;
        sq.addEventListener('click', () => handleSquareTap(vr, vc));
        boardEl.appendChild(sq);
        squareEls[vr][vc] = sq;
      }
    }
  }

  function visualToLogical(vr, vc) {
    return config.flipped ? { r: 7 - vr, c: 7 - vc } : { r: vr, c: vc };
  }

  function logicalToVisual(r, c) {
    return config.flipped ? { vr: 7 - r, vc: 7 - c } : { vr: r, vc: c };
  }

  function syncPieceElements(animateMove = null) {
    if (animateMove) {
      const capR = animateMove.enPassant
        ? (game.turn === 'b' ? animateMove.to.r + 1 : animateMove.to.r - 1)
        : animateMove.to.r;
      const capC = animateMove.to.c;

      pieceElements = pieceElements.filter(item => {
        if (item.r === capR && item.c === capC && !(item.r === animateMove.from.r && item.c === animateMove.from.c)) {
          item.el.remove();
          return false;
        }
        return true;
      });

      const mover = pieceElements.find(item => item.r === animateMove.from.r && item.c === animateMove.from.c);
      if (mover) {
        mover.r = animateMove.to.r;
        mover.c = animateMove.to.c;
        const actualPiece = game.board[mover.r][mover.c];
        if (mover.piece !== actualPiece) {
          mover.piece = actualPiece;
          mover.el.innerHTML = PIECE_SVGS[actualPiece];
        }
      }

      if (animateMove.castle) {
        const row = animateMove.from.r;
        const rookFromC = animateMove.castle === 'K' ? 7 : 0;
        const rookToC = animateMove.castle === 'K' ? 5 : 3;
        const rook = pieceElements.find(item => item.r === row && item.c === rookFromC);
        if (rook) {
          rook.c = rookToC;
        }
      }
    } else {
      piecesLayerEl.innerHTML = '';
      pieceElements = [];
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = game.board[r][c];
          if (p) {
            const el = document.createElement('div');
            el.className = 'piece-wrapper';
            el.innerHTML = PIECE_SVGS[p];
            piecesLayerEl.appendChild(el);
            pieceElements.push({ id: pieceUidCounter++, piece: p, r, c, el });
          }
        }
      }
    }

    const flipOppositePieces = (config.mode === 'pvp' && !config.autoFlipPvP);
    for (const item of pieceElements) {
      const { vr, vc } = logicalToVisual(item.r, item.c);
      item.el.style.transform = `translate(${vc * 100}%, ${vr * 100}%)`;
      if (flipOppositePieces && item.piece[0] === 'b') {
        item.el.classList.add('flipped-piece');
      } else {
        item.el.classList.remove('flipped-piece');
      }
    }
  }

  function renderBoardDecorations() {
    const files = ['a','b','c','d','e','f','g','h'];
    const status = game.getGameStatus();
    const kingInCheckPos = status.inCheck ? game.findKing(game.turn) : null;

    for (let vr = 0; vr < 8; vr++) {
      for (let vc = 0; vc < 8; vc++) {
        const sq = squareEls[vr][vc];
        const { r, c } = visualToLogical(vr, vc);
        const isLight = (r + c) % 2 === 0;

        sq.className = `square ${isLight ? 'light' : 'dark'}`;
        sq.innerHTML = '';

        if (vc === 0) {
          const rankSpan = document.createElement('span');
          rankSpan.className = 'coord-rank';
          rankSpan.textContent = 8 - r;
          sq.appendChild(rankSpan);
        }
        if (vr === 7) {
          const fileSpan = document.createElement('span');
          fileSpan.className = 'coord-file';
          fileSpan.textContent = files[c];
          sq.appendChild(fileSpan);
        }

        if (game.lastMove &&
           ((game.lastMove.from.r === r && game.lastMove.from.c === c) ||
            (game.lastMove.to.r === r && game.lastMove.to.c === c))) {
          sq.classList.add('last-move');
        }

        if (selectedSq && selectedSq.r === r && selectedSq.c === c) {
          sq.classList.add('selected');
        }

        if (kingInCheckPos && kingInCheckPos.r === r && kingInCheckPos.c === c) {
          sq.classList.add('in-check');
        }

        const moveHint = legalMovesForSelected.find(m => m.to.r === r && m.to.c === c);
        if (moveHint) {
          if (moveHint.capture) {
            const ring = document.createElement('div');
            ring.className = 'hint-capture';
            sq.appendChild(ring);
          } else {
            const dot = document.createElement('div');
            dot.className = 'hint-dot';
            sq.appendChild(dot);
          }
        }
      }
    }
  }

  function renderCapturedAndBars() {
    const diffNames = { 1: 'Новичок', 2: 'Любитель', 3: 'Мастер' };
    const topColor = config.flipped ? 'w' : 'b';
    const bottomColor = config.flipped ? 'b' : 'w';

    if (config.mode === 'ai') {
      const botName = `Бот (${diffNames[config.difficulty]})`;
      const humanName = config.playerColor === 'w' ? 'Вы (Белые)' : 'Вы (Чёрные)';
      topName.textContent = topColor === config.playerColor ? humanName : botName;
      bottomName.textContent = bottomColor === config.playerColor ? humanName : botName;
    } else {
      topName.textContent = topColor === 'w' ? 'Игрок 1 (Белые)' : 'Игрок 2 (Чёрные)';
      bottomName.textContent = bottomColor === 'w' ? 'Игрок 1 (Белые)' : 'Игрок 2 (Чёрные)';
    }

    topAvatar.className = `avatar ${topColor === 'w' ? 'white' : 'black'}`;
    topAvatar.textContent = topColor === 'w' ? 'Б' : 'Ч';
    bottomAvatar.className = `avatar ${bottomColor === 'w' ? 'white' : 'black'}`;
    bottomAvatar.textContent = bottomColor === 'w' ? 'Б' : 'Ч';

    topBar.classList.toggle('active-turn', !gameOver && game.turn === topColor);
    bottomBar.classList.toggle('active-turn', !gameOver && game.turn === bottomColor);

    topStatus.textContent = game.turn === topColor
      ? (aiThinking && topColor !== config.playerColor ? 'Думает...' : 'Ходит')
      : 'Ожидание';
    bottomStatus.textContent = game.turn === bottomColor
      ? (aiThinking && bottomColor !== config.playerColor ? 'Думает...' : 'Ваш ход')
      : 'Ожидание';

    const sortOrder = { Q: 1, R: 2, B: 3, N: 4, P: 5 };
    const calcMat = (arr) => arr.reduce((sum, p) => sum + (PIECE_VALUES[p[1]] || 0), 0);
    const topMat = calcMat(game.captured[topColor]);
    const botMat = calcMat(game.captured[bottomColor]);

    const renderCapList = (container, list, diff) => {
      container.innerHTML = '';
      const sorted = [...list].sort((a, b) => sortOrder[a[1]] - sortOrder[b[1]]);
      for (const p of sorted) {
        const div = document.createElement('div');
        div.className = 'captured-piece';
        div.innerHTML = PIECE_SVGS[p];
        container.appendChild(div);
      }
      if (diff > 0) {
        const badge = document.createElement('span');
        badge.className = 'material-diff';
        badge.textContent = `+${Math.round(diff / 100)}`;
        container.appendChild(badge);
      }
    };

    renderCapList(topCaptured, game.captured[topColor], topMat - botMat);
    renderCapList(bottomCaptured, game.captured[bottomColor], botMat - topMat);
  }

  function fullRender(animateMove = null) {
    syncPieceElements(animateMove);
    renderBoardDecorations();
    renderCapturedAndBars();
  }

  function handleSquareTap(vr, vc) {
    if (gameOver || aiThinking || pendingPromoMoves) return;
    if (config.mode === 'ai' && game.turn !== config.playerColor) return;

    sound.init();
    const { r, c } = visualToLogical(vr, vc);
    const clickedPiece = game.board[r][c];

    if (selectedSq) {
      const matchingMoves = legalMovesForSelected.filter(m => m.to.r === r && m.to.c === c);
      if (matchingMoves.length > 0) {
        if (matchingMoves.length > 1) {
          showPromotionDialog(matchingMoves);
        } else {
          executePlayerMove(matchingMoves[0]);
        }
        return;
      }
    }

    if (clickedPiece && clickedPiece[0] === game.turn) {
      selectedSq = { r, c };
      const allLegal = game.getLegalMoves(game.turn);
      legalMovesForSelected = allLegal.filter(m => m.from.r === r && m.from.c === c);
      renderBoardDecorations();
    } else {
      selectedSq = null;
      legalMovesForSelected = [];
      renderBoardDecorations();
    }
  }

  function showPromotionDialog(moves) {
    pendingPromoMoves = moves;
    const color = game.turn;
    promoOptions.innerHTML = '';
    ['Q', 'R', 'B', 'N'].forEach(type => {
      const btn = document.createElement('button');
      btn.className = 'promo-btn';
      btn.innerHTML = PIECE_SVGS[color + type];
      btn.onclick = () => {
        const chosen = pendingPromoMoves.find(m => m.promo === type);
        pendingPromoMoves = null;
        promoModal.classList.remove('active');
        if (chosen) executePlayerMove(chosen);
      };
      promoOptions.appendChild(btn);
    });
    promoModal.classList.add('active');
  }

  function executePlayerMove(move) {
    selectedSq = null;
    legalMovesForSelected = [];
    game.makeMove(move);

    const status = game.getGameStatus();
    if (status.over) {
      sound.play('gameover');
    } else if (status.inCheck) {
      sound.play('check');
    } else if (move.capture) {
      sound.play('capture');
    } else {
      sound.play('move');
    }

    if (config.mode === 'pvp' && config.autoFlipPvP && !status.over) {
      config.flipped = (game.turn === 'b');
    }

    fullRender(move);

    if (status.over) {
      handleGameOver(status);
      return;
    }

    if (config.mode === 'ai' && game.turn !== config.playerColor) {
      triggerAIMove();
    }
  }

  function triggerAIMove() {
    aiThinking = true;
    renderCapturedAndBars();

    setTimeout(() => {
      const bestMove = ai.getBestMove(game, config.difficulty);
      aiThinking = false;
      if (!bestMove) return;

      game.makeMove(bestMove);
      const status = game.getGameStatus();

      if (status.over) {
        sound.play('gameover');
      } else if (status.inCheck) {
        sound.play('check');
      } else if (bestMove.capture) {
        sound.play('capture');
      } else {
        sound.play('move');
      }

      fullRender(bestMove);

      if (status.over) {
        handleGameOver(status);
      }
    }, 280);
  }

  function handleGameOver(status) {
    gameOver = true;
    renderCapturedAndBars();

    if (status.type === 'checkmate') {
      gameoverTitle.textContent = 'Шах и мат!';
      gameoverDesc.textContent = status.winner === 'w' ? 'Победа белых' : 'Победа чёрных';
    } else if (status.type === 'stalemate') {
      gameoverTitle.textContent = 'Пат!';
      gameoverDesc.textContent = 'Ничья — нет доступных ходов';
    } else {
      gameoverTitle.textContent = 'Ничья';
      gameoverDesc.textContent = status.reason || 'Партия завершена вничью';
    }

    setTimeout(() => {
      gameoverModal.classList.add('active');
    }, 450);
  }

  function startNewMatch() {
    game.reset();
    selectedSq = null;
    legalMovesForSelected = [];
    pendingPromoMoves = null;
    aiThinking = false;
    gameOver = false;

    if (config.mode === 'ai') {
      config.flipped = (config.playerColor === 'b');
    } else {
      config.flipped = false;
    }

    fullRender(null);

    if (config.mode === 'ai' && config.playerColor === 'b') {
      triggerAIMove();
    }
  }

  // ==========================================
  // 6. EVENT LISTENERS & MENU WIRING
  // ==========================================
  document.querySelectorAll('[data-mode]').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('[data-mode]').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      config.mode = btn.dataset.mode;
      document.getElementById('ai-settings').style.display = config.mode === 'ai' ? 'flex' : 'none';
      document.getElementById('pvp-settings').style.display = config.mode === 'pvp' ? 'flex' : 'none';
    });
  });

  document.querySelectorAll('[data-diff]').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('[data-diff]').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      config.difficulty = parseInt(btn.dataset.diff, 10);
    });
  });

  document.querySelectorAll('[data-color]').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('[data-color]').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      config.playerColor = btn.dataset.color;
    });
  });

  document.getElementById('chk-autoflip').addEventListener('change', (e) => {
    config.autoFlipPvP = e.target.checked;
  });

  document.getElementById('btn-start-match').addEventListener('click', () => {
    sound.init();
    startModal.classList.remove('active');
    startNewMatch();
  });

  document.getElementById('btn-new-game').addEventListener('click', () => {
    startModal.classList.add('active');
  });

  document.getElementById('btn-play-again').addEventListener('click', () => {
    gameoverModal.classList.remove('active');
    startModal.classList.add('active');
  });

  document.getElementById('btn-undo').addEventListener('click', () => {
    if (aiThinking || pendingPromoMoves) return;
    if (config.mode === 'ai') {
      if (game.turn === config.playerColor && game.history.length >= 2) {
        game.undoMove();
        game.undoMove();
      } else if (game.history.length >= 1) {
        game.undoMove();
      }
    } else {
      game.undoMove();
      if (config.autoFlipPvP) {
        config.flipped = (game.turn === 'b');
      }
    }
    selectedSq = null;
    legalMovesForSelected = [];
    gameOver = false;
    fullRender(null);
  });

  document.getElementById('btn-sound').addEventListener('click', () => {
    sound.enabled = !sound.enabled;
    document.getElementById('icon-sound-on').style.display = sound.enabled ? 'block' : 'none';
    document.getElementById('icon-sound-off').style.display = sound.enabled ? 'none' : 'block';
    document.getElementById('label-sound').textContent = sound.enabled ? 'Звук: Вкл' : 'Звук: Выкл';
    if (sound.enabled) sound.play('move');
  });

  document.getElementById('btn-flip').addEventListener('click', () => {
    config.flipped = !config.flipped;
    fullRender(null);
  });

  let lastTouchEnd = 0;
  document.addEventListener('touchend', (e) => {
    const now = Date.now();
    if (now - lastTouchEnd <= 300) {
      e.preventDefault();
    }
    lastTouchEnd = now;
  }, { passive: false });

  buildBoardGrid();
  fullRender(null);
})();
</script>
</body>
</html>
