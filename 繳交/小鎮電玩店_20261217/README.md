---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://iantinganyi-cloud.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://iantinganyi-cloud.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/iantinganyi-cloud/20261217
📝 **HackMD 筆記**：https://hackmd.io/@tinganyi/BJWus0-W-ml
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:32:18

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，另外開一個書店，進入書店後可以有簡單的加減乘除題目
【內容】40×40 草地、十字道路、多棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子，帶了一隻老虎；遊戲在 game/index.html，
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮冒險 - 電玩店與書店</title>
  <link rel="stylesheet" href="./style.css" />
</head>
<body>
  <!-- 3D 小鎮渲染畫布 -->
  <canvas id="game-canvas"></canvas>

  <!-- 靠近門口時的提示文字 -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 畫面最上方中央的闖關完成橫幅 -->
  <div id="clear-banner">闖關完成！</div>

  <!-- 進出店鋪時的黑幕轉場遮罩 -->
  <div id="fade-overlay"></div>

  <!-- 全螢幕載入 game/index.html 的 p5.js 電動玩具遊戲 -->
  <iframe id="game-iframe" title="電玩店 p5.js 遊戲"></iframe>

  <!-- 書店加減乘除測驗視窗 -->
  <div id="bookstore-overlay">
    <div id="bookstore-card">
      <h2>📚 小鎮書店・加減乘除測驗</h2>
      <div id="math-progress">第 1 / 3 題</div>
      <div id="math-question">3 + 5 = ?</div>
      <input id="math-input" type="number" placeholder="輸入答案" />
      <div id="math-feedback"></div>
      <div class="book-btn-row">
        <button id="math-submit-btn" class="book-btn">送出答案</button>
        <button id="math-exit-btn" class="book-btn">離開書店</button>
      </div>
    </div>
  </div>

  <!-- 手機版左下角方向鍵與右下角圓形 E 按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <div></div>
      <button class="dpad-btn" id="btn-up">↑</button>
      <div></div>
      <button class="dpad-btn" id="btn-left">←</button>
      <div></div>
      <button class="dpad-btn" id="btn-right">→</button>
      <div></div>
      <button class="dpad-btn" id="btn-down">↓</button>
      <div></div>
    </div>
    <button id="btn-action">E</button>
  </div>

  <!-- 以 ES Module 載入主程式 -->
  <script type="module" src="./main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
import * as THREE from './lib/three.module.js';

// ==================== 1. 場景、相機與渲染器初始化 ====================
const canvas = document.getElementById('game-canvas');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 天空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 36, 78);   // 遠處淡淡霧氣增加立體感

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  160
);

const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;

// 環境光與平行光（太陽光）
const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xffffff, 0.85);
dirLight.position.set(18, 28, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.set(1024, 1024);
dirLight.shadow.camera.near = 5;
dirLight.shadow.camera.far = 85;
const shadowBound = 25;
dirLight.shadow.camera.left = -shadowBound;
dirLight.shadow.camera.right = shadowBound;
dirLight.shadow.camera.top = shadowBound;
dirLight.shadow.camera.bottom = -shadowBound;
scene.add(dirLight);

// ==================== 2. 40x40 草地與十字道路 ====================
const TOWN_HALF = 19.2; // 主角不可走出小鎮的邊界

// 40x40 草地
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(40, 40),
  new THREE.MeshStandardMaterial({ color: 0x6bbf59 })
);
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

// 十字道路（南北向 + 東西向）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b5563 });
const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.6, 40), roadMat);
roadNS.rotation.x = -Math.PI / 2;
roadNS.position.y = 0.02;
roadNS.receiveShadow = true;
scene.add(roadNS);

const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 4.6), roadMat);
roadEW.rotation.x = -Math.PI / 2;
roadEW.position.y = 0.025;
roadEW.receiveShadow = true;
scene.add(roadEW);

// ==================== 3. 碰撞範圍與招牌輔助函式 ====================
const colliders = []; // 儲存房子與樹木的不可穿透範圍

function addCollider(cx, cz, w, d) {
  colliders.push({
    minX: cx - w / 2 - 0.55,
    maxX: cx + w / 2 + 0.55,
    minZ: cz - d / 2 - 0.55,
    maxZ: cz + d / 2 + 0.55
  });
}

// 用 CanvasTexture 繪製店面招牌
function createSignTexture(text, bgColor, textColor, glowColor) {
  const c = document.createElement('canvas');
  c.width = 512;
  c.height = 160;
  const ctx = c.getContext('2d');

  ctx.fillStyle = bgColor;
  ctx.fillRect(0, 0, c.width, c.height);

  ctx.strokeStyle = glowColor;
  ctx.lineWidth = 10;
  ctx.strokeRect(8, 8, c.width - 16, c.height - 16);

  ctx.font = 'bold 56px "Microsoft JhengHei", sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.shadowColor = glowColor;
  ctx.shadowBlur = 18;
  ctx.fillStyle = textColor;
  ctx.fillText(text, c.width / 2, c.height / 2);

  return new THREE.CanvasTexture(c);
}

// ==================== 4. 房子與樹木（含電玩店與書店） ====================
// 一般彩色房子（方塊本體 + 四角錐屋頂）
function createNormalHouse(x, z, w, h, d, bodyColor, roofColor) {
  const house = new THREE.Group();
  house.position.set(x, 0, z);

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(w, h, d),
    new THREE.MeshStandardMaterial({ color: bodyColor })
  );
  body.position.y = h / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  house.add(body);

  // 四角錐屋頂（ConeGeometry 設 4 個側面並轉 45 度對齊方塊）
  const roofH = h * 0.65;
  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(Math.max(w, d) * 0.78, roofH, 4),
    new THREE.MeshStandardMaterial({ color: roofColor })
  );
  roof.position.y = h + roofH / 2;
  roof.rotation.y = Math.PI / 4;
  roof.castShadow = true;
  house.add(roof);

  scene.add(house);
  addCollider(x, z, w, d);
}

// 多棟顏色不同的房子
createNormalHouse(-9.5, 9.5, 4.4, 3.6, 4.4, 0xfde68a, 0xd97706); // 鵝黃屋 + 橘褐頂
createNormalHouse(9.5, 9.5, 4.6, 3.8, 4.4, 0x93c5fd, 0x1d4ed8);  // 天藍屋 + 深藍頂
createNormalHouse(0, -13.5, 4.2, 3.4, 4.0, 0xfca5a5, 0xb91c1c);  // 粉紅屋 + 紅頂

// 可開門進出的店鋪（電玩店 / 書店）
function createShop({
  x, z, w, h, d,
  bodyColor, roofColor, doorColor,
  signText, signBg, signColor, signGlow
}) {
  const shop = new THREE.Group();
  shop.position.set(x, 0, z);

  // 房子主體
  const body = new THREE.Mesh(
    new THREE.BoxGeometry(w, h, d),
    new THREE.MeshStandardMaterial({ color: bodyColor })
  );
  body.position.y = h / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  shop.add(body);

  // 四角錐屋頂
  const roofH = 2.8;
  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(Math.max(w, d) * 0.76, roofH, 4),
    new THREE.MeshStandardMaterial({ color: roofColor })
  );
  roof.position.y = h + roofH / 2;
  roof.rotation.y = Math.PI / 4;
  roof.castShadow = true;
  shop.add(roof);

  // 屋頂招牌（CanvasTexture）
  const signTex = createSignTexture(signText, signBg, signColor, signGlow);
  const sign = new THREE.Mesh(
    new THREE.BoxGeometry(4.8, 1.45, 0.25),
    new THREE.MeshBasicMaterial({ map: signTex })
  );
  sign.position.set(0, h + 1.0, d / 2 + 0.35);
  shop.add(sign);

  // 門框後方深色入口
  const doorW = 1.6;
  const doorH = 2.6;
  const doorway = new THREE.Mesh(
    new THREE.PlaneGeometry(doorW, doorH),
    new THREE.MeshBasicMaterial({ color: 0x09090b })
  );
  doorway.position.set(0, doorH / 2, d / 2 + 0.02);
  shop.add(doorway);

  // 門軸設在門的左邊緣，讓門可以像真實門一樣繞著門邊轉開
  const doorPivot = new THREE.Group();
  doorPivot.position.set(-doorW / 2, 0, d / 2 + 0.06);

  const doorPanel = new THREE.Mesh(
    new THREE.BoxGeometry(doorW, doorH, 0.14),
    new THREE.MeshStandardMaterial({ color: doorColor })
  );
  doorPanel.position.set(doorW / 2, doorH / 2, 0);
  doorPanel.castShadow = true;
  doorPivot.add(doorPanel);

  // 門把
  const knob = new THREE.Mesh(
    new THREE.SphereGeometry(0.1, 10, 10),
    new THREE.MeshStandardMaterial({ color: 0xfacc15 })
  );
  knob.position.set(doorW - 0.25, doorH / 2, 0.12);
  doorPivot.add(knob);

  shop.add(doorPivot);
  scene.add(shop);
  addCollider(x, z, w, d);

  return {
    doorPivot,
    doorWorldPos: new THREE.Vector3(x, 0, z + d / 2 + 0.5),
    insidePos: new THREE.Vector3(x, 0, z + d / 2 - 0.5),
    outsidePos: new THREE.Vector3(x, 0, z + d / 2 + 2.2)
  };
}

// 深紫色電玩店：屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）
const arcade = createShop({
  x: -8.5,
  z: -8.5,
  w: 6.2,
  h: 4.8,
  d: 5.2,
  bodyColor: 0x3b0764,
  roofColor: 0x581c87,
  doorColor: 0x9333ea,
  signText: 'GAME 電玩店',
  signBg: '#1e1b4b',
  signColor: '#ff4fd8',
  signGlow: '#ff2ad4'
});

// 書店：可進入做簡單的加減乘除題目
const bookstore = createShop({
  x: 8.5,
  z: -8.5,
  w: 5.8,
  h: 4.4,
  d: 5.0,
  bodyColor: 0x92400e,
  roofColor: 0x78350f,
  doorColor: 0xd97706,
  signText: 'BOOK 書店',
  signBg: '#fffbeb',
  signColor: '#92400e',
  signGlow: '#f59e0b'
});

// 8 棵樹
function createTree(x, z) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);

  const trunk = new THREE.Mesh(
    new THREE.CylinderGeometry(0.28, 0.36, 1.8, 8),
    new THREE.MeshStandardMaterial({ color: 0x78350f })
  );
  trunk.position.y = 0.9;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown = new THREE.Mesh(
    new THREE.ConeGeometry(1.35, 3.0, 8),
    new THREE.MeshStandardMaterial({ color: 0x15803d })
  );
  crown.position.y = 2.9;
  crown.castShadow = true;
  tree.add(crown);

  scene.add(tree);
  addCollider(x, z, 0.8, 0.8);
}

const treeCoords = [
  [-15, -15], [-15, -4], [-15, 5], [-15, 15],
  [15, -15], [15, -4], [15, 5], [15, 15]
];
treeCoords.forEach(([tx, tz]) => createTree(tx, tz));

// ==================== 5. 主角（方塊身體、球形頭、圓柱手腳、紅帽）與老虎 ====================
const hero = new THREE.Group();
hero.position.set(0, 0, 5);

// 方塊身體
const heroBody = new THREE.Mesh(
  new THREE.BoxGeometry(0.75, 0.95, 0.45),
  new THREE.MeshStandardMaterial({ color: 0x2563eb })
);
heroBody.position.y = 1.2;
heroBody.castShadow = true;
hero.add(heroBody);

// 球形頭
const heroHead = new THREE.Mesh(
  new THREE.SphereGeometry(0.38, 16, 16),
  new THREE.MeshStandardMaterial({ color: 0xfde2c4 })
);
heroHead.position.y = 2.02;
heroHead.castShadow = true;
hero.add(heroHead);

// 紅色帽子
const redHatMat = new THREE.MeshStandardMaterial({ color: 0xdc2626 });
const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.38, 0.25, 16), redHatMat);
hatCrown.position.y = 2.34;
hero.add(hatCrown);

const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.5, 0.5, 0.06, 16), redHatMat);
hatBrim.position.y = 2.24;
hero.add(hatBrim);

// 圓柱手腳關節群組，方便走路擺動與過關舉手
function createLimb(x, y, radius, height, color) {
  const pivot = new THREE.Group();
  pivot.position.set(x, y, 0);
  const mesh = new THREE.Mesh(
    new THREE.CylinderGeometry(radius, radius, height, 10),
    new THREE.MeshStandardMaterial({ color })
  );
  mesh.position.y = -height / 2;
  mesh.castShadow = true;
  pivot.add(mesh);
  hero.add(pivot);
  return pivot;
}

const leftArm = createLimb(-0.52, 1.62, 0.11, 0.72, 0xfde2c4);
const rightArm = createLimb(0.52, 1.62, 0.11, 0.72, 0xfde2c4);
const leftLeg = createLimb(-0.2, 0.72, 0.13, 0.72, 0x1e293b);
const rightLeg = createLimb(0.2, 0.72, 0.13, 0.72, 0x1e293b);

scene.add(hero);

// 同行的小老虎
const tiger = new THREE.Group();
const tigerOrangeMat = new THREE.MeshStandardMaterial({ color: 0xf97316 });
const tigerBlackMat = new THREE.MeshStandardMaterial({ color: 0x18181b });

const tigerBody = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.5, 1.05), tigerOrangeMat);
tigerBody.position.y = 0.52;
tigerBody.castShadow = true;
tiger.add(tigerBody);

for (let i = -1; i <= 1; i++) {
  const stripe = new THREE.Mesh(new THREE.BoxGeometry(0.62, 0.52, 0.12), tigerBlackMat);
  stripe.position.set(0, 0.52, i * 0.28);
  tiger.add(stripe);
}

const tigerHead = new THREE.Mesh(new THREE.BoxGeometry(0.52, 0.46, 0.48), tigerOrangeMat);
tigerHead.position.set(0, 0.82, 0.65);
tigerHead.castShadow = true;
tiger.add(tigerHead);

const earLeft = new THREE.Mesh(new THREE.ConeGeometry(0.1, 0.18, 4), tigerOrangeMat);
earLeft.position.set(-0.18, 1.1, 0.65);
tiger.add(earLeft);

const earRight = earLeft.clone();
earRight.position.x = 0.18;
tiger.add(earRight);

const tigerTail = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.06, 0.65, 8), tigerOrangeMat);
tigerTail.position.set(0, 0.72, -0.68);
tigerTail.rotation.x = -Math.PI / 3;
tiger.add(tigerTail);

tiger.position.set(1.2, 0, 5.8);
scene.add(tiger);

// ==================== 6. 鍵盤與手機觸控輸入 ====================
const inputState = { up: false, down: false, left: false, right: false };

window.addEventListener('keydown', (e) => {
  if (e.code === 'ArrowUp' || e.code === 'KeyW') inputState.up = true;
  if (e.code === 'ArrowDown' || e.code === 'KeyS') inputState.down = true;
  if (e.code === 'ArrowLeft' || e.code === 'KeyA') inputState.left = true;
  if (e.code === 'ArrowRight' || e.code === 'KeyD') inputState.right = true;
  if (e.code === 'KeyE') triggerDoorAction();
});

window.addEventListener('keyup', (e) => {
  if (e.code === 'ArrowUp' || e.code === 'KeyW') inputState.up = false;
  if (e.code === 'ArrowDown' || e.code === 'KeyS') inputState.down = false;
  if (e.code === 'ArrowLeft' || e.code === 'KeyA') inputState.left = false;
  if (e.code === 'ArrowRight' || e.code === 'KeyD') inputState.right = false;
});

function bindTouchOrMouse(btnId, keyName) {
  const btn = document.getElementById(btnId);
  const press = (e) => { e.preventDefault(); inputState[keyName] = true; };
  const release = (e) => { e.preventDefault(); inputState[keyName] = false; };
  btn.addEventListener('touchstart', press, { passive: false });
  btn.addEventListener('touchend', release, { passive: false });
  btn.addEventListener('mousedown', press);
  btn.addEventListener('mouseup', release);
  btn.addEventListener('mouseleave', release);
}

bindTouchOrMouse('btn-up', 'up');
bindTouchOrMouse('btn-down', 'down');
bindTouchOrMouse('btn-left', 'left');
bindTouchOrMouse('btn-right', 'right');
document.getElementById('btn-action').addEventListener('click', triggerDoorAction);

// ==================== 7. 開門、進店、p5.js 遊戲通訊與出門歡呼 ====================
const promptEl = document.getElementById('prompt-text');
const clearBanner = document.getElementById('clear-banner');
const fadeOverlay = document.getElementById('fade-overlay');
const gameIframe = document.getElementById('game-iframe');

let gameMode = 'walk'; // 'walk' | 'entering' | 'in-game' | 'exiting' | 'in-bookstore'
let currentShop = null; // 'arcade' | 'bookstore'
let stateTimer = 0;
let walkCycle = 0;

function isPositionBlocked(x, z) {
  if (Math.abs(x) > TOWN_HALF || Math.abs(z) > TOWN_HALF) return true;
  for (const box of colliders) {
    if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) return true;
  }
  return false;
}

function findNearbyShop() {
  // 走到電玩店或書店門口 2 公尺內
  if (hero.position.distanceTo(arcade.doorWorldPos) <= 2.0) return 'arcade';
  if (hero.position.distanceTo(bookstore.doorWorldPos) <= 2.0) return 'bookstore';
  return null;
}

function triggerDoorAction() {
  if (gameMode !== 'walk') return;
  const shop = findNearbyShop();
  if (!shop) return;

  currentShop = shop;
  gameMode = 'entering';
  stateTimer = 0;
  promptEl.style.display = 'none';
  hero.rotation.y = Math.PI; // 主角轉向店內
}

function showTopBanner(msg) {
  clearBanner.textContent = msg;
  clearBanner.style.display = 'block';
  setTimeout(() => {
    clearBanner.style.display = 'none';
  }, 4000);
}

// 接收 p5.js 遊戲送出的過關訊息
window.addEventListener('message', (event) => {
  const payload = event.data;
  if (payload && payload.type === 'game-cleared') {
    gameIframe.style.display = 'none';
    gameIframe.src = 'about:blank';
    fadeOverlay.style.opacity = '0';

    currentShop = 'arcade';
    gameMode = 'exiting';
    stateTimer = 0;
    hero.position.copy(arcade.insidePos);
    hero.rotation.y = 0;

    const score = payload.score ?? 0;
    showTopBanner(`闖關完成！得分 ${score} / 3`);
  }
});

// ==================== 8. 書店加減乘除題目邏輯 ====================
const bookstoreOverlay = document.getElementById('bookstore-overlay');
const mathProgressEl = document.getElementById('math-progress');
const mathQuestionEl = document.getElementById('math-question');
const mathInputEl = document.getElementById('math-input');
const mathFeedbackEl = document.getElementById('math-feedback');

let mathQuestions = [];
let mathCurrentIdx = 0;
let mathCorrectCount = 0;

function buildMathQuestions() {
  const operators = ['+', '-', '×', '÷'];
  mathQuestions = [];
  for (let i = 0; i < 3; i++) {
    const op = operators[Math.floor(Math.random() * operators.length)];
    let a = Math.floor(Math.random() * 9) + 2;
    let b = Math.floor(Math.random() * 9) + 2;
    let answer = 0;

    if (op === '+') answer = a + b;
    if (op === '-') {
      if (a < b) [a, b] = [b, a];
      answer = a - b;
    }
    if (op === '×') answer = a * b;
    if (op === '÷') {
      answer = a;
      a = a * b;
    }
    mathQuestions.push({ text: `${a} ${op} ${b} = ?`, answer });
  }
  mathCurrentIdx = 0;
  mathCorrectCount = 0;
  showMathQuestion();
}

function showMathQuestion() {
  const q = mathQuestions[mathCurrentIdx];
  mathProgressEl.textContent = `第 ${mathCurrentIdx + 1} / ${mathQuestions.length} 題`;
  mathQuestionEl.textContent = q.text;
  mathInputEl.value = '';
  mathFeedbackEl.textContent = '';
  mathInputEl.focus();
}

function finishBookstore(completedAll) {
  bookstoreOverlay.style.display = 'none';
  fadeOverlay.style.opacity = '0';
  currentShop = 'bookstore';
  gameMode = 'exiting';
  stateTimer = 0;
  hero.position.copy(bookstore.insidePos);
  hero.rotation.y = 0;

  if (completedAll) {
    showTopBanner(`書店挑戰完成！得分 ${mathCorrectCount} / 3`);
  }
}

document.getElementById('math-submit-btn').addEventListener('click', () => {
  if (mathInputEl.value.trim() === '') return;
  const userAns = Number(mathInputEl.value);
  const currentQ = mathQuestions[mathCurrentIdx];

  if (userAns === currentQ.answer) {
    mathCorrectCount++;
    mathFeedbackEl.style.color = '#15803d';
    mathFeedbackEl.textContent = '答對了！';
  } else {
    mathFeedbackEl.style.color = '#dc2626';
    mathFeedbackEl.textContent = `答錯了，答案是 ${currentQ.answer}`;
  }

  setTimeout(() => {
    mathCurrentIdx++;
    if (mathCurrentIdx >= mathQuestions.length) {
      finishBookstore(true);
    } else {
      showMathQuestion();
    }
  }, 600);
});

document.getElementById('math-exit-btn').addEventListener('click', () => finishBookstore(false));

// ==================== 9. 主動畫迴圈 ====================
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);

  if (gameMode === 'walk') {
    const turnSpeed = 2.6;
    const moveSpeed = 5.6;
    let isMoving = false;

    if (inputState.left) hero.rotation.y += turnSpeed * dt;
    if (inputState.right) hero.rotation.y -= turnSpeed * dt;

    const moveDir = (inputState.up ? 1 : 0) - (inputState.down ? 1 : 0);
    if (moveDir !== 0) {
      const nextX = hero.position.x + Math.sin(hero.rotation.y) * moveDir * moveSpeed * dt;
      const nextZ = hero.position.z + Math.cos(hero.rotation.y) * moveDir * moveSpeed * dt;
      if (!isPositionBlocked(nextX, hero.position.z)) hero.position.x = nextX;
      if (!isPositionBlocked(hero.position.x, nextZ)) hero.position.z = nextZ;
      isMoving = true;
    }

    // 走路時手腳擺動
    if (isMoving) {
      walkCycle += dt * 11;
      const swing = Math.sin(walkCycle) * 0.65;
      leftArm.rotation.x = swing;
      rightArm.rotation.x = -swing;
      leftLeg.rotation.x = -swing;
      rightLeg.rotation.x = swing;
    } else {
      leftArm.rotation.x *= 0.85;
      rightArm.rotation.x *= 0.85;
      leftLeg.rotation.x *= 0.85;
      rightLeg.rotation.x *= 0.85;
    }

    // 門口 2 公尺內顯示「按 E 開門」
    const nearby = findNearbyShop();
    if (nearby === 'arcade') {
      promptEl.textContent = '按 E 開門';
      promptEl.style.display = 'block';
    } else if (nearby === 'bookstore') {
      promptEl.textContent = '按 E 開門';
      promptEl.style.display = 'block';
    } else {
      promptEl.style.display = 'none';
    }
  } else if (gameMode === 'entering') {
    const shopObj = currentShop === 'arcade' ? arcade : bookstore;
    stateTimer += dt;

    // 門繞著門邊轉開
    shopObj.doorPivot.rotation.y = -Math.min(stateTimer / 0.5, 1) * (Math.PI * 0.58);

    // 主角走進門裡
    if (stateTimer > 0.35) {
      hero.position.lerp(shopObj.insidePos, dt * 4);
    }

    // 畫面變黑
    if (stateTimer > 0.85) {
      fadeOverlay.style.opacity = '1';
    }

    // 切換至電玩店 iframe 或書店測驗
    if (stateTimer > 1.3) {
      if (currentShop === 'arcade') {
        gameMode = 'in-game';
        gameIframe.src = 'game/index.html';
        gameIframe.style.display = 'block';
        gameIframe.onload = () => {
          gameIframe.contentWindow.focus(); // 讓 p5.js 遊戲取得鍵盤焦點
        };
      } else {
        gameMode = 'in-bookstore';
        bookstoreOverlay.style.display = 'flex';
        buildMathQuestions();
      }
    }
  } else if (gameMode === 'exiting') {
    const shopObj = currentShop === 'arcade' ? arcade : bookstore;
    stateTimer += dt;

    // 主角從門裡往外跑
    hero.position.lerp(shopObj.outsidePos, dt * 3.5);

    // 跳一下並舉起雙手
    hero.position.y = Math.abs(Math.sin(Math.min(stateTimer * 4, Math.PI))) * 1.1;
    leftArm.rotation.x = -Math.PI * 0.85;
    rightArm.rotation.x = -Math.PI * 0.85;

    // 門慢慢關上
    if (stateTimer > 1.1) {
      const closeProgress = Math.min((stateTimer - 1.1) / 0.5, 1);
      shopObj.doorPivot.rotation.y = -(1 - closeProgress) * (Math.PI * 0.58);
    }

    // 動作完成後恢復正常走路狀態
    if (stateTimer > 1.7) {
      hero.position.y = 0;
      leftArm.rotation.x = 0;
      rightArm.rotation.x = 0;
      shopObj.doorPivot.rotation.y = 0;
      gameMode = 'walk';
    }
  }

  // 小老虎跟隨主角移動
  const tigerTarget = new THREE.Vector3(
    hero.position.x - Math.sin(hero.rotation.y) * 1.8 + 0.9,
    0,
    hero.position.z - Math.cos(hero.rotation.y) * 1.8
  );
  tiger.position.lerp(tigerTarget, dt * 3.2);
  tiger.lookAt(hero.position.x, 0, hero.position.z);

  // 相機在主角後上方跟隨
  const desiredCamPos = new THREE.Vector3(
    hero.position.x - Math.sin(hero.rotation.y) * 6.5,
    hero.position.y + 4.4,
    hero.position.z - Math.cos(hero.rotation.y) * 6.5
  );
  camera.position.lerp(desiredCamPos, dt * 5);
  camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);

  renderer.render(scene, camera);
}

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

animate();
```
:::
:::info
**style.css**
```css=
/* 全螢幕設定，防止出現捲軸與意外選取 */
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #87ceeb;
  font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
  user-select: none;
  -webkit-user-select: none;
}

/* Three.js 畫布佔滿全螢幕 */
#game-canvas {
  display: block;
  width: 100%;
  height: 100%;
}

/* 互動提示文字（桌機預設在畫面下方中央） */
#prompt-text {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(15, 23, 42, 0.85);
  color: #fef08a;
  padding: 10px 22px;
  border-radius: 999px;
  font-size: 18px;
  font-weight: bold;
  letter-spacing: 1px;
  pointer-events: none;
  display: none;
  z-index: 20;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
  white-space: nowrap;
}

/* 畫面最上方中央的過關橫幅 */
#clear-banner {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: linear-gradient(135deg, #f59e0b, #ec4899);
  color: #ffffff;
  padding: 12px 28px;
  border-radius: 14px;
  font-size: 22px;
  font-weight: bold;
  letter-spacing: 1px;
  display: none;
  z-index: 30;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
  white-space: nowrap;
}

/* 進出店鋪時的淡入淡出黑幕 */
#fade-overlay {
  position: fixed;
  inset: 0;
  background: #000000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.45s ease;
  z-index: 40;
}

/* 電玩店 p5.js 遊戲的全螢幕 iframe */
#game-iframe {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  border: none;
  display: none;
  z-index: 50;
  background: #000000;
}

/* 書店加減乘除測驗遮罩與卡片 */
#bookstore-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.88);
  display: none;
  align-items: center;
  justify-content: center;
  z-index: 55;
  padding: 20px;
  box-sizing: border-box;
}

#bookstore-card {
  background: #fffbeb;
  color: #1e293b;
  border-radius: 20px;
  padding: 28px 32px;
  max-width: 420px;
  width: 100%;
  text-align: center;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
  border: 4px solid #b45309;
}

#bookstore-card h2 {
  margin: 0 0 8px;
  color: #92400e;
  font-size: 24px;
}

#math-progress {
  font-size: 14px;
  color: #64748b;
  margin-bottom: 12px;
}

#math-question {
  font-size: 32px;
  font-weight: bold;
  margin: 14px 0 18px;
  color: #0f172a;
}

#math-input {
  width: 140px;
  font-size: 24px;
  text-align: center;
  padding: 8px 12px;
  border: 2px solid #cbd5e1;
  border-radius: 10px;
  outline: none;
}

#math-input:focus {
  border-color: #d97706;
}

#math-feedback {
  min-height: 24px;
  margin-top: 10px;
  font-size: 16px;
  font-weight: bold;
}

.book-btn-row {
  margin-top: 16px;
  display: flex;
  gap: 10px;
  justify-content: center;
}

.book-btn {
  padding: 10px 20px;
  font-size: 16px;
  font-weight: bold;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}

#math-submit-btn {
  background: #d97706;
  color: #ffffff;
}

#math-exit-btn {
  background: #64748b;
  color: #ffffff;
}

/* 手機版虛擬控制器（預設隱藏，手機或觸控裝置顯示） */
#mobile-controls {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 25;
  display: none;
}

/* 左下角方向按鈕 */
#dpad {
  position: fixed;
  left: 20px;
  bottom: 24px;
  display: grid;
  grid-template-columns: repeat(3, 54px);
  grid-template-rows: repeat(3, 54px);
  gap: 6px;
  pointer-events: auto;
}

.dpad-btn {
  background: rgba(15, 23, 42, 0.68);
  color: #ffffff;
  border: 2px solid rgba(255, 255, 255, 0.55);
  border-radius: 12px;
  font-size: 22px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: none;
}

.dpad-btn:active {
  background: rgba(56, 189, 248, 0.85);
}

/* 右下角圓形 E 按鈕 */
#btn-action {
  position: fixed;
  right: 24px;
  bottom: 36px;
  width: 72px;
  height: 72px;
  border-radius: 50%;
  background: rgba(236, 72, 153, 0.88);
  color: #ffffff;
  border: 3px solid #ffffff;
  font-size: 28px;
  font-weight: bold;
  pointer-events: auto;
  touch-action: none;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
}

#btn-action:active {
  transform: scale(0.94);
}

/* 手機版響應式設定：顯示方向/開門按鈕，提示文字改放畫面上方 */
@media (max-width: 768px), (pointer: coarse) {
  #mobile-controls {
    display: block;
  }
  #prompt-text {
    bottom: auto;
    top: 18px;
    font-size: 16px;
    padding: 8px 18px;
  }
  #clear-banner {
    top: 64px;
    font-size: 18px;
    padding: 10px 20px;
  }
}
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:26:24）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
