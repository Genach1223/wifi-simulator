# <!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>優先度特化型 3D Wi-Fi最適配置シミュレーター</title>
<style>
  body { font-family: sans-serif; background: #0f172a; color: #f8fafc; margin: 0; padding: 16px; }
  h1 { font-size: 1.2rem; margin-bottom: 4px; color: #38bdf8; }
  p.sub { font-size: 0.85rem; color: #94a3b8; margin-top: 0; margin-bottom: 16px; }
  .controls { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; background: #1e293b; padding: 12px; border-radius: 8px; margin-bottom: 16px; }
  label { font-size: 0.75rem; color: #cbd5e1; display: block; margin-bottom: 4px; }
  input { width: 100%; box-sizing: border-box; padding: 6px; border-radius: 4px; border: 1px solid #475569; background: #0f172a; color: #fff; font-size: 0.9rem; }
  .btns { display: flex; gap: 10px; margin-bottom: 16px; flex-wrap: wrap; }
  button { padding: 10px 16px; border: none; border-radius: 6px; font-weight: bold; cursor: pointer; font-size: 0.9rem; }
  .btn-primary { background: #0284c7; color: #fff; }
  .btn-primary:hover { background: #0369a1; }
  .btn-sub { background: #334155; color: #e2e8f0; }
  .building { display: flex; flex-direction: column-reverse; gap: 6px; max-width: 720px; margin: 0 auto; }
  .floor { display: grid; grid-template-columns: 50px repeat(4, 1fr); gap: 6px; align-items: center; }
  .floor-label { font-size: 0.85rem; font-weight: bold; text-align: center; color: #94a3b8; }
  .room { border-radius: 6px; padding: 8px; text-align: center; position: relative; border: 2px solid transparent; transition: 0.2s; min-height: 64px; display: flex; flex-direction: column; justify-content: space-between; }
  .room-header { display: flex; justify-content: space-between; align-items: center; font-size: 0.75rem; }
  .prio-btn { background: rgba(0,0,0,0.4); color: #fff; border: 1px solid rgba(255,255,255,0.3); border-radius: 4px; padding: 2px 6px; font-size: 0.75rem; cursor: pointer; }
  .router-badge { background: #facc15; color: #000; font-weight: bold; font-size: 0.7rem; padding: 2px 6px; border-radius: 99px; display: inline-block; margin: 2px auto; }
  .dist-info { font-size: 0.75rem; font-weight: bold; }
  .legend { display: flex; gap: 12px; justify-content: center; font-size: 0.75rem; margin-top: 14px; flex-wrap: wrap; }
  .dot { width: 12px; height: 12px; display: inline-block; border-radius: 3px; vertical-align: middle; margin-right: 4px; }
</style>
</head>
<body>

<h1>優先度特化型 3D Wi-Fi最適配置シミュレーター</h1>
<p class="sub">過剰な物理計算を省き「建物の寸法・減衰・経営上の優先度」から最適配置を即算出します。</p>

<div class="controls">
  <div><label>ルーター台数</label><input type="number" id="routers" value="4" min="1" max="12"></div>
  <div><label>良好半径 (m)</label><input type="number" id="goodR" value="10" step="0.5"></div>
  <div><label>限界半径 (m)</label><input type="number" id="maxR" value="15" step="0.5"></div>
  <div><label>横壁の減衰 (m換算)</label><input type="number" id="wallLoss" value="1.5" step="0.5"></div>
  <div><label>床・天井の減衰 (m換算)</label><input type="number" id="floorLoss" value="1.5" step="0.5"></div>
  <div><label>建物 横×奥行×高さ(m)</label><input type="text" id="dims" value="18,12,21"></div>
</div>

<div class="btns">
  <button class="btn-primary" onclick="optimize()">★ 優先度に基づき最適配置を計算</button>
  <button class="btn-sub" onclick="set3FMax()">プリセット：3階を最優先にする</button>
  <button class="btn-sub" onclick="resetPrio()">優先度をすべて均一(★1)に戻す</button>
</div>

<div id="building" class="building"></div>

<div class="legend">
  <span><i class="dot" style="background:#059669;"></i>完璧圏内 (良好半径以内)</span>
  <span><i class="dot" style="background:#d97706;"></i>実用圏内 (限界半径以内)</span>
  <span><i class="dot" style="background:#dc2626;"></i>圏外・不安定 (限界超え)</span>
  <span><i class="dot" style="background:#facc15;"></i>ルーター設置部屋</span>
</div>

<script>
const FLOORS = 6;
const ROOMS = 4;
let priorities = Array.from({length: FLOORS}, (_, f) => Array(ROOMS).fill(f === 2 ? 5 : 1));
let routerPositions = [];

function getDims() {
  const parts = document.getElementById('dims').value.split(',').map(Number);
  return { w: parts[0] || 18, d: parts[1] || 12, h: parts[2] || 21 };
}

function calcEffectiveDist(f1, r1, f2, r2) {
  const { w, h } = getDims();
  const roomW = w / ROOMS;
  const floorH = h / FLOORS;
  const wallLoss = parseFloat(document.getElementById('wallLoss').value) || 0;
  const floorLoss = parseFloat(document.getElementById('floorLoss').value) || 0;

  const dx = Math.abs(r1 - r2) * roomW;
  const dy = Math.abs(f1 - f2) * floorH;
  const rawDist = Math.sqrt(dx * dx + dy * dy);
  const penalty = Math.abs(r1 - r2) * wallLoss + Math.abs(f1 - f2) * floorLoss;
  return rawDist + penalty;
}

function evaluate(positions) {
  const goodR = parseFloat(document.getElementById('goodR').value);
  const maxR = parseFloat(document.getElementById('maxR').value);
  let totalScore = 0;

  for (let f = 0; f < FLOORS; f++) {
    for (let r = 0; r < ROOMS; r++) {
      let bestDist = Infinity;
      for (const [rf, rr] of positions) {
        const d = calcEffectiveDist(f, r, rf, rr);
        if (d < bestDist) bestDist = d;
      }
      const p = priorities[f][r];
      let roomScore = 0;
      if (bestDist <= goodR) {
        roomScore = 100 - (bestDist / goodR) * 15;
      } else if (bestDist <= maxR) {
        roomScore = 60 - ((bestDist - goodR) / (maxR - goodR)) * 40;
      } else {
        roomScore = -50 - (bestDist - maxR) * 5;
      }
      totalScore += roomScore * p;
    }
  }
  return totalScore;
}

function optimize() {
  const count = Math.min(parseInt(document.getElementById('routers').value) || 4, FLOORS * ROOMS);
  const allCells = [];
  for (let f = 0; f < FLOORS; f++) {
    for (let r = 0; r < ROOMS; r++) allCells.push([f, r]);
  }

  let bestPos = [];
  let bestScore = -Infinity;

  for (let trial = 0; trial < 400; trial++) {
    const shuffled = [...allCells].sort(() => Math.random() - 0.5);
    let current = shuffled.slice(0, count);
    let currentScore = evaluate(current);

    let improved = true;
    while (improved) {
      improved = false;
      for (let i = 0; i < count; i++) {
        for (const cell of allCells) {
          if (current.some(([cf, cr]) => cf === cell[0] && cr === cell[1])) continue;
          const next = [...current];
          next[i] = cell;
          const s = evaluate(next);
          if (s > currentScore) {
            current = next;
            currentScore = s;
            improved = true;
          }
        }
      }
    }
    if (currentScore > bestScore) {
      bestScore = currentScore;
      bestPos = current;
    }
  }
  routerPositions = bestPos;
  render();
}

function togglePrio(f, r) {
  priorities[f][r] = priorities[f][r] >= 5 ? 1 : priorities[f][r] + 1;
  render();
}

function toggleRouter(f, r) {
  const idx = routerPositions.findIndex(([rf, rr]) => rf === f && rr === r);
  if (idx >= 0) routerPositions.splice(idx, 1);
  else routerPositions.push([f, r]);
  document.getElementById('routers').value = routerPositions.length || 1;
  render();
}

function set3FMax() {
  priorities = Array.from({length: FLOORS}, (_, f) => Array(ROOMS).fill(f === 2 ? 5 : 1));
  optimize();
}

function resetPrio() {
  priorities = Array.from({length: FLOORS}, () => Array(ROOMS).fill(1));
  optimize();
}

function render() {
  const goodR = parseFloat(document.getElementById('goodR').value);
  const maxR = parseFloat(document.getElementById('maxR').value);
  const container = document.getElementById('building');
  container.innerHTML = '';

  for (let f = 0; f < FLOORS; f++) {
    const floorDiv = document.createElement('div');
    floorDiv.className = 'floor';
    floorDiv.innerHTML = `<div class="floor-label">${f + 1}F</div>`;

    for (let r = 0; r < ROOMS; r++) {
      let bestDist = Infinity;
      for (const [rf, rr] of routerPositions) {
        const d = calcEffectiveDist(f, r, rf, rr);
        if (d < bestDist) bestDist = d;
      }
      const hasRouter = routerPositions.some(([rf, rr]) => rf === f && rr === r);
      let bg = '#334155';
      if (routerPositions.length > 0) {
        if (bestDist <= goodR) bg = '#059669';
        else if (bestDist <= maxR) bg = '#d97706';
        else bg = '#dc2626';
      }

      const roomDiv = document.createElement('div');
      roomDiv.className = 'room';
      roomDiv.style.background = bg;
      if (hasRouter) roomDiv.style.borderColor = '#facc15';

      roomDiv.innerHTML = `
        <div class="room-header">
          <span>${f + 1}0${r + 1}</span>
          <button class="prio-btn" onclick="event.stopPropagation(); togglePrio(${f},${r})">優先 ★${priorities[f][r]}</button>
        </div>
        ${hasRouter ? '<div class="router-badge">📶 Wi-Fi設置</div>' : ''}
        <div class="dist-info">${routerPositions.length ? `実効 ${bestDist.toFixed(1)}m` : '未配置'}</div>
      `;
      roomDiv.onclick = () => toggleRouter(f, r);
      floorDiv.appendChild(roomDiv);
    }
    container.appendChild(floorDiv);
  }
}

optimize();
</script>
</body>
</html>
wifi-simulator