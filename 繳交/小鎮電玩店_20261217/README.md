---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://bear47727-art.github.io/arcade-town/
📦 **程式碼壓縮檔下載**：https://bear47727-art.github.io/arcade-town/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/bear47727-art/arcade-town
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:22:16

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
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，主角從飲料店點餐後獲得飲料就可以通關出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、旁邊要很多甜點小蛋糕、彩虹蓬鬆雲朵、十字道路有許多別的顏色熊在隨機走動、4 棟顏色不同的房子（方塊加三角錐屋頂）、8 棵樹；電玩店是淡粉色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字），飲料店是橘色大房子，屋頂招牌用 CanvasTexture 寫「飲料店」（霓虹黃橘字）；主角用方塊身體、球形頭、圓柱手腳組成，角色是一隻白熊，主角臉要朝我、主角的是粉紅色鼻子、旁邊的是黑色鼻子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住，走到飲料店門口 2 公尺內顯示「按 E 開門」；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮與電玩店</title>

  <!-- 使用 importmap 指定 "three" 指向本地端的 three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 版面基礎設定：全螢幕無捲軸，禁止手機雙擊放大或選取文字 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #a8e6ff;
      font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
    }

    /* 3D 畫布容器 */
    #canvas-container {
      width: 100%;
      height: 100%;
      position: fixed;
      inset: 0;
    }

    /* 提示文字（預設放在畫面下方中央） */
    #prompt-box {
      position: fixed;
      bottom: 36px;
      left: 50%;
      transform: translateX(-50%);
      padding: 12px 24px;
      background: rgba(20, 20, 30, 0.78);
      color: #ffffff;
      border: 2px solid #ff66c4;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 0 14px rgba(255, 102, 196, 0.6);
      display: none;
      z-index: 10;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 過關橫幅（畫面上方中央） */
    #clear-banner {
      position: fixed;
      top: 28px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      padding: 14px 28px;
      background: linear-gradient(135deg, #ff5fb7, #7b2cbf);
      color: #ffffff;
      border: 3px solid #ffe066;
      border-radius: 16px;
      font-size: 22px;
      font-weight: bold;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 15;
      pointer-events: none;
      white-space: nowrap;
    }
    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
    }

    /* 轉場黑幕 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 20;
    }
    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕 p5.js 遊戲 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      display: none;
      z-index: 30;
      background: #000;
    }

    /* 飲料店點餐互動視窗 */
    #drink-shop-modal {
      position: fixed;
      inset: 0;
      background: rgba(15, 10, 25, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 32;
      touch-action: auto;
    }
    #drink-shop-modal.show {
      display: flex;
    }
    .drink-card {
      width: min(90vw, 420px);
      background: #fff7ed;
      border: 4px solid #ff8c1a;
      border-radius: 24px;
      padding: 24px;
      text-align: center;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.4);
      color: #3b2314;
      touch-action: auto;
    }
    .drink-card h2 {
      margin: 0 0 8px;
      color: #e65c00;
      font-size: 24px;
    }
    .drink-card p {
      margin: 0 0 18px;
      font-size: 15px;
      color: #6b4423;
    }
    .drink-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 16px;
    }
    .drink-btn {
      padding: 14px 10px;
      border: 2px solid #ff9e44;
      border-radius: 16px;
      background: #ffffff;
      color: #3b2314;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.15s ease;
      touch-action: manipulation;
    }
    .drink-btn:hover,
    .drink-btn:active {
      background: #ffedd5;
      transform: scale(0.97);
    }

    /* 手機觸控控制區（預設隱藏，偵測到觸控或窄螢幕時顯示） */
    #touch-controls {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 12;
      display: none;
    }

    /* 左下角方向鍵十字盤 */
    #dpad {
      position: absolute;
      left: 20px;
      bottom: 24px;
      width: 156px;
      height: 156px;
      pointer-events: auto;
    }
    .dpad-btn {
      position: absolute;
      width: 52px;
      height: 52px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.75);
      background: rgba(30, 30, 45, 0.58);
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }
    .dpad-btn:active,
    .dpad-btn.pressed {
      background: rgba(255, 102, 196, 0.85);
      transform: scale(0.94);
    }
    #btn-up    { top: 0;    left: 52px; }
    #btn-down  { bottom: 0; left: 52px; }
    #btn-left  { top: 52px; left: 0; }
    #btn-right { top: 52px; right: 0; }

    /* 右下角圓形「E」按鈕 */
    #btn-action {
      position: absolute;
      right: 28px;
      bottom: 42px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      border: 3px solid rgba(255, 255, 255, 0.9);
      background: rgba(255, 95, 183, 0.8);
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 16px rgba(255, 95, 183, 0.55);
      pointer-events: auto;
    }
    #btn-action:active,
    #btn-action.pressed {
      background: rgba(255, 50, 150, 1);
      transform: scale(0.92);
    }

    /* 手機版（窄螢幕或觸控裝置）：顯示虛擬按鍵，提示文字移到畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #touch-controls {
        display: block;
      }
      #prompt-box {
        bottom: auto;
        top: 20px;
        font-size: 16px;
        padding: 10px 18px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景渲染容器 -->
  <div id="canvas-container"></div>

  <!-- 門口互動提示文字 -->
  <div id="prompt-box">按 E 開門</div>

  <!-- 闖關完成 / 領取飲料橫幅 -->
  <div id="clear-banner">闖關完成！得分 0 / 3</div>

  <!-- 飲料店點餐視窗 -->
  <div id="drink-shop-modal" role="dialog" aria-modal="true" aria-labelledby="drink-title">
    <div class="drink-card">
      <h2 id="drink-title">🧋 橘子飲料店點餐</h2>
      <p>想喝哪一杯飲料呢？點完拿到飲料就可以通關出去囉！</p>
      <div class="drink-options">
        <button class="drink-btn" data-drink="珍珠奶茶">🧋 珍珠奶茶</button>
        <button class="drink-btn" data-drink="芒果冰沙">🥭 芒果冰沙</button>
        <button class="drink-btn" data-drink="草莓氣泡飲">🍓 草莓氣泡飲</button>
        <button class="drink-btn" data-drink="蜂蜜檸檬茶">🍋 蜂蜜檸檬茶</button>
      </div>
    </div>
  </div>

  <!-- 手機虛擬按鍵 -->
  <div id="touch-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up" aria-label="往前">↑</button>
      <button class="dpad-btn" id="btn-down" aria-label="往後">↓</button>
      <button class="dpad-btn" id="btn-left" aria-label="左轉">←</button>
      <button class="dpad-btn" id="btn-right" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 黑幕轉場層 -->
  <div id="fade-overlay"></div>

  <!-- p5.js 2D 闖關遊戲視窗 -->
  <iframe id="game-frame" title="電玩店闖關遊戲"></iframe>

  <script type="module">
    import * as THREE from "three";

    // =========================================================
    // 1. 基本場景、相機、渲染器設定
    // =========================================================
    const container = document.getElementById("canvas-container");
    const promptBox = document.getElementById("prompt-box");
    const clearBanner = document.getElementById("clear-banner");
    const fadeOverlay = document.getElementById("fade-overlay");
    const gameFrame = document.getElementById("game-frame");
    const drinkShopModal = document.getElementById("drink-shop-modal");

    // 建立 3D 場景與粉藍天空背景色、輕微霧氣
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xa8e6ff);
    scene.fog = new THREE.Fog(0xa8e6ff, 35, 95);

    // 透視相機：視角 60 度
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      140
    );

    // WebGL 渲染器（開啟抗鋸齒與陰影）
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 環境光 + 平行光（模擬太陽光）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.8);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xfff6e5, 0.9);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.set(2048, 2048);
    sunLight.shadow.camera.left = -26;
    sunLight.shadow.camera.right = 26;
    sunLight.shadow.camera.top = 26;
    sunLight.shadow.camera.bottom = -26;
    scene.add(sunLight);

    // 存放所有房子與樹的碰撞框（讓主角不能穿牆）
    const colliders = [];

    /**
     * 新增一個水平矩形碰撞框（以中心點和寬深計算）
     */
    function addCollider(cx, cz, w, d) {
      colliders.push({
        minX: cx - w / 2,
        maxX: cx + w / 2,
        minZ: cz - d / 2,
        maxZ: cz + d / 2,
      });
    }

    // =========================================================
    // 2. 地面（40×40 草地與十字道路）
    // =========================================================
    const TOWN_SIZE = 40;
    const HALF_TOWN = TOWN_SIZE / 2;

    // 40×40 草地
    const grass = new THREE.Mesh(
      new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE),
      new THREE.MeshStandardMaterial({ color: 0x8be067, roughness: 0.9 })
    );
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路材質
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x555b66, roughness: 0.95 });

    // 南北向道路
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, TOWN_SIZE), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 東西向道路
    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線裝飾
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue; // 十字路口中央不畫線
      const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.22, 1.8), lineMat);
      dashNS.rotation.x = -Math.PI / 2;
      dashNS.position.set(0, 0.03, i);
      scene.add(dashNS);

      const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(1.8, 0.22), lineMat);
      dashEW.rotation.x = -Math.PI / 2;
      dashEW.position.set(i, 0.03, 0);
      scene.add(dashEW);
    }

    // =========================================================
    // 3. 草地裝飾：彩虹拱門與蓬鬆雲朵（直接長在草地上）
    // =========================================================
    function createGrassRainbowArch(x, z, radius = 3.2, rotY = 0) {
      const archGroup = new THREE.Group();
      const colors = [
        0xff595e, // 紅
        0xff924c, // 橙
        0xffca3a, // 黃
        0x8ac926, // 綠
        0x1982c4, // 藍
        0x6a4c93, // 紫
      ];

      colors.forEach((hex, idx) => {
        const r = radius - idx * 0.16;
        const tube = 0.11;
        const geo = new THREE.TorusGeometry(r, tube, 12, 40, Math.PI);
        const mat = new THREE.MeshStandardMaterial({
          color: hex,
          roughness: 0.5,
          emissive: hex,
          emissiveIntensity: 0.15,
        });
        const band = new THREE.Mesh(geo, mat);
        band.castShadow = true;
        archGroup.add(band);
      });

      archGroup.position.set(x, 0.05, z);
      archGroup.rotation.y = rotY;
      scene.add(archGroup);
    }

    createGrassRainbowArch(-15.5, -5.5, 3.0, Math.PI / 4);
    createGrassRainbowArch(15.8, 12.5, 2.9, -Math.PI / 4);
    createGrassRainbowArch(-6.5, 15.5, 2.8, 0);

    const groundClouds = [];
    const cloudMat = new THREE.MeshStandardMaterial({
      color: 0xffffff,
      roughness: 0.95,
      emissive: 0xf5faff,
      emissiveIntensity: 0.12,
    });

    function createGrassFluffyCloud(x, z, scale = 1, phase = 0) {
      const cloud = new THREE.Group();
      const puffs = [
        [-1.15, 0.35, 0.0,   0.65],
        [-0.60, 0.65, 0.15,  0.85],
        [0.0,   0.82, 0.0,   0.95],
        [0.60,  0.65, 0.15,  0.85],
        [1.15,  0.35, -0.05, 0.65],
        [-0.35, 0.35, 0.42,  0.62],
        [0.35,  0.35, 0.40,  0.62],
      ];

      puffs.forEach(([px, py, pz, r]) => {
        const puff = new THREE.Mesh(new THREE.SphereGeometry(r, 14, 14), cloudMat);
        puff.position.set(px, py, pz);
        puff.castShadow = true;
        puff.receiveShadow = true;
        cloud.add(puff);
      });

      cloud.position.set(x, 0, z);
      cloud.scale.setScalar(scale);
      scene.add(cloud);
      groundClouds.push({ mesh: cloud, baseY: 0, phase });
    }

    createGrassFluffyCloud(-14.5, -13.5, 1.0, 0.0);
    createGrassFluffyCloud(-5.5, -14.5,  0.85, 1.2);
    createGrassFluffyCloud(-15.0, 6.5,   0.95, 2.1);
    createGrassFluffyCloud(-6.2, 6.2,    0.8,  3.0);
    createGrassFluffyCloud(4.2,  6.2,    0.85, 0.8);
    createGrassFluffyCloud(14.8, 15.5,   1.0,  1.7);
    createGrassFluffyCloud(5.8,  14.8,   0.85, 2.6);
    createGrassFluffyCloud(16.5, -5.2,   0.9,  3.5);

    // =========================================================
    // 4. 甜點小蛋糕（杯子蛋糕 / 草莓奶油小蛋糕）
    // =========================================================
    function createCupcake(x, z, frostingColor, toppingColor) {
      const cake = new THREE.Group();

      // 紙杯底座（倒圓台）
      const cup = new THREE.Mesh(
        new THREE.CylinderGeometry(0.45, 0.34, 0.48, 12),
        new THREE.MeshStandardMaterial({ color: 0xf4a261, roughness: 0.85 })
      );
      cup.position.y = 0.24;
      cup.castShadow = true;
      cake.add(cup);

      // 蓬鬆糖霜（壓扁的球體 + 小尖頂）
      const frosting = new THREE.Mesh(
        new THREE.SphereGeometry(0.48, 14, 14),
        new THREE.MeshStandardMaterial({ color: frostingColor, roughness: 0.5 })
      );
      frosting.scale.set(1, 0.72, 1);
      frosting.position.y = 0.58;
      frosting.castShadow = true;
      cake.add(frosting);

      const swirl = new THREE.Mesh(
        new THREE.ConeGeometry(0.28, 0.36, 12),
        new THREE.MeshStandardMaterial({ color: frostingColor, roughness: 0.5 })
      );
      swirl.position.y = 0.86;
      swirl.castShadow = true;
      cake.add(swirl);

      // 頂部小草莓 / 櫻桃裝飾
      const cherry = new THREE.Mesh(
        new THREE.SphereGeometry(0.11, 10, 10),
        new THREE.MeshStandardMaterial({ color: toppingColor, roughness: 0.3 })
      );
      cherry.position.set(0.06, 1.04, 0.04);
      cake.add(cherry);

      cake.position.set(x, 0, z);
      scene.add(cake);
    }

    const cakeConfigs = [
      [-6.5, -5.5, 0xffb3c6, 0xff0044],
      [-5.2, -6.4, 0xfff3b0, 0xff6b6b],
      [-7.8, -6.8, 0xc7f9cc, 0xff4d6d],
      [-6.5, 5.5,  0xd0bfff, 0xff0054],
      [-5.4, 6.8,  0xffcad4, 0xffee32],
      [-7.8, 6.0,  0xbde0fe, 0xff477e],
      [4.2,  5.2,  0xffd6a5, 0xff0054],
      [4.6,  6.8,  0xffb3c6, 0x8ac926],
      [7.4,  11.8, 0xe2afff, 0xff595e],
      [4.2,  -5.6, 0xffc6ff, 0xff0044],
      [5.8,  -5.4, 0xfdffb6, 0xff4d6d],
      [15.6, -5.8, 0xa0c4ff, 0xff006e],
      [15.8, -4.4, 0xffadad, 0xffd166],
      [-14.5, -6.5, 0xfdcb6e, 0xd63031],
      [-14.2, 6.8,  0xa29bfe, 0xff7675],
      [15.5,  6.5,  0x81ecec, 0xe84393],
    ];
    cakeConfigs.forEach(([x, z, fColor, tColor]) => createCupcake(x, z, fColor, tColor));

    // =========================================================
    // 5. 一般房子（方塊牆面 + 三角錐屋頂）
    // =========================================================
    function createHouse(x, z, wallColor, roofColor, rotY = 0) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 房子主體
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(5, 3.6, 5),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 })
      );
      body.position.y = 1.8;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(4.3, 2.6, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.65 })
      );
      roof.position.y = 4.9;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 門裝飾
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.2, 2.0, 0.12),
        new THREE.MeshStandardMaterial({ color: 0x6b4423 })
      );
      door.position.set(0, 1.0, 2.52);
      group.add(door);

      // 兩扇小窗戶
      const winMat = new THREE.MeshStandardMaterial({ color: 0xcbeeff, emissive: 0x224455, emissiveIntensity: 0.2 });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.12), winMat);
      winL.position.set(-1.4, 2.1, 2.52);
      const winR = winL.clone();
      winR.position.x = 1.4;
      group.add(winL, winR);

      scene.add(group);
      addCollider(x, z, 5.2, 5.2);
    }

    // 一般房子（加上電玩店與飲料店共 4 棟）
    createHouse(-10, -10, 0xffe4b5, 0xd9534f, 0);          // 暖米黃＋紅屋頂
    createHouse(-10, 10, 0xd4edda, 0x2b7a78, Math.PI / 2); // 薄荷綠＋深青屋頂

    // =========================================================
    // 6. 電玩店（淡粉色大房子 + 霓虹粉紅字招牌 + 可旋轉開合的門）
    // =========================================================
    const arcadeGroup = new THREE.Group();
    const ARCADE_X = 10;
    const ARCADE_Z = -10;
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);
    scene.add(arcadeGroup);

    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(8, 5, 6.5),
      new THREE.MeshStandardMaterial({ color: 0xffd1e3, roughness: 0.6 })
    );
    arcadeBody.position.y = 2.5;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    const arcadeRoof = new THREE.Mesh(
      new THREE.ConeGeometry(6.2, 2.2, 4),
      new THREE.MeshStandardMaterial({ color: 0xff77b7, roughness: 0.5 })
    );
    arcadeRoof.scale.set(1.05, 1, 0.85);
    arcadeRoof.position.y = 6.1;
    arcadeRoof.rotation.y = Math.PI / 4;
    arcadeRoof.castShadow = true;
    arcadeGroup.add(arcadeRoof);

    const doorwayDark = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.9),
      new THREE.MeshBasicMaterial({ color: 0x090910 })
    );
    doorwayDark.position.set(0, 1.45, 3.26);
    arcadeGroup.add(doorwayDark);

    const frameMat = new THREE.MeshStandardMaterial({ color: 0x5c2d91 });
    const frameTop = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.25, 0.35), frameMat);
    frameTop.position.set(0, 3.0, 3.3);
    const frameL = new THREE.Mesh(new THREE.BoxGeometry(0.2, 3.0, 0.35), frameMat);
    frameL.position.set(-1.02, 1.5, 3.3);
    const frameR = frameL.clone();
    frameR.position.x = 1.02;
    arcadeGroup.add(frameTop, frameL, frameR);

    // 電玩店門轉軸（Pivot）
    const arcadeDoorPivot = new THREE.Group();
    arcadeDoorPivot.position.set(-0.92, 0, 3.3);
    arcadeGroup.add(arcadeDoorPivot);

    const arcadeDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.84, 2.88, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xff4da6, roughness: 0.35, metalness: 0.2 })
    );
    arcadeDoorMesh.position.set(0.92, 1.44, 0);
    arcadeDoorMesh.castShadow = true;
    arcadeDoorPivot.add(arcadeDoorMesh);

    const arcadeHandle = new THREE.Mesh(
      new THREE.SphereGeometry(0.1, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffe066, metalness: 0.7, roughness: 0.2 })
    );
    arcadeHandle.position.set(1.58, 1.35, 0.12);
    arcadeDoorPivot.add(arcadeHandle);

    const shopWinMat = new THREE.MeshStandardMaterial({
      color: 0x72efdd,
      emissive: 0x00bcd4,
      emissiveIntensity: 0.35,
    });
    const shopWinL = new THREE.Mesh(new THREE.BoxGeometry(1.8, 1.8, 0.12), shopWinMat);
    shopWinL.position.set(-2.5, 1.9, 3.26);
    const shopWinR = shopWinL.clone();
    shopWinR.position.x = 2.5;
    arcadeGroup.add(shopWinL, shopWinR);

    // CanvasTexture 繪製「GAME 電玩店」霓虹粉紅字招牌
    function createArcadeSignTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 1024;
      canvas.height = 256;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#190a28";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = "#ff4fd8";
      ctx.lineWidth = 14;
      ctx.shadowColor = "#ff2eb8";
      ctx.shadowBlur = 24;
      ctx.strokeRect(20, 20, canvas.width - 40, canvas.height - 40);

      ctx.fillStyle = "#ff85e4";
      ctx.font = "bold 112px 'PingFang TC', 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.shadowColor = "#ff00aa";
      ctx.shadowBlur = 32;
      ctx.fillText("GAME 電玩店", canvas.width / 2, canvas.height / 2 + 4);

      const texture = new THREE.CanvasTexture(canvas);
      texture.colorSpace = THREE.SRGBColorSpace;
      return texture;
    }

    const arcadeSignTexture = createArcadeSignTexture();
    const arcadeSignBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.8, 1.7, 0.35),
      new THREE.MeshStandardMaterial({
        map: arcadeSignTexture,
        emissive: 0xff33b8,
        emissiveMap: arcadeSignTexture,
        emissiveIntensity: 0.75,
        roughness: 0.3,
      })
    );
    arcadeSignBoard.position.set(0, 5.65, 3.45);
    arcadeGroup.add(arcadeSignBoard);

    addCollider(ARCADE_X, ARCADE_Z, 8.1, 6.6);
    const arcadeDoorTriggerPos = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + 3.8);

    // =========================================================
    // 6-2. 飲料店（橘色大房子 + 霓虹黃橘字「飲料店」招牌 + 與電玩店面對面、門口對門口）
    // =========================================================
    const drinkGroup = new THREE.Group();
    const DRINK_X = 10;
    const DRINK_Z = 5.8; // z = 2.55 ~ 9.05，緊鄰東西向道路北側邊緣，與 (10, -10) 電玩店面對面
    const DRINK_ROT_Y = Math.PI; // 旋轉 180 度，讓正面（+Z 轉為 -Z）朝北，與電玩店門口面對面
    drinkGroup.position.set(DRINK_X, 0, DRINK_Z);
    drinkGroup.rotation.y = DRINK_ROT_Y;
    scene.add(drinkGroup);

    // 橘色大房子主體
    const drinkBody = new THREE.Mesh(
      new THREE.BoxGeometry(8, 5, 6.5),
      new THREE.MeshStandardMaterial({ color: 0xffa94d, roughness: 0.6 })
    );
    drinkBody.position.y = 2.5;
    drinkBody.castShadow = true;
    drinkBody.receiveShadow = true;
    drinkGroup.add(drinkBody);

    // 屋頂三角錐裝飾
    const drinkRoof = new THREE.Mesh(
      new THREE.ConeGeometry(6.2, 2.2, 4),
      new THREE.MeshStandardMaterial({ color: 0xff7b00, roughness: 0.5 })
    );
    drinkRoof.scale.set(1.05, 1, 0.85);
    drinkRoof.position.y = 6.1;
    drinkRoof.rotation.y = Math.PI / 4;
    drinkRoof.castShadow = true;
    drinkGroup.add(drinkRoof);

    // 門內深色玄關
    const drinkDoorwayDark = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.9),
      new THREE.MeshBasicMaterial({ color: 0x1a0d04 })
    );
    drinkDoorwayDark.position.set(0, 1.45, 3.26);
    drinkGroup.add(drinkDoorwayDark);

    // 飲料店門框
    const drinkFrameMat = new THREE.MeshStandardMaterial({ color: 0x7c2d12 });
    const dFrameTop = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.25, 0.35), drinkFrameMat);
    dFrameTop.position.set(0, 3.0, 3.3);
    const dFrameL = new THREE.Mesh(new THREE.BoxGeometry(0.2, 3.0, 0.35), drinkFrameMat);
    dFrameL.position.set(-1.02, 1.5, 3.3);
    const dFrameR = dFrameL.clone();
    dFrameR.position.x = 1.02;
    drinkGroup.add(dFrameTop, dFrameL, dFrameR);

    // 飲料店門轉軸（Pivot）
    const drinkDoorPivot = new THREE.Group();
    drinkDoorPivot.position.set(-0.92, 0, 3.3);
    drinkGroup.add(drinkDoorPivot);

    const drinkDoorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.84, 2.88, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xff8800, roughness: 0.35, metalness: 0.2 })
    );
    drinkDoorMesh.position.set(0.92, 1.44, 0);
    drinkDoorMesh.castShadow = true;
    drinkDoorPivot.add(drinkDoorMesh);

    const drinkHandle = new THREE.Mesh(
      new THREE.SphereGeometry(0.1, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xfff3b0, metalness: 0.7, roughness: 0.2 })
    );
    drinkHandle.position.set(1.58, 1.35, 0.12);
    drinkDoorPivot.add(drinkHandle);

    // 兩側明亮櫥窗
    const drinkWinMat = new THREE.MeshStandardMaterial({
      color: 0xffe066,
      emissive: 0xff9900,
      emissiveIntensity: 0.3,
    });
    const dWinL = new THREE.Mesh(new THREE.BoxGeometry(1.8, 1.8, 0.12), drinkWinMat);
    dWinL.position.set(-2.5, 1.9, 3.26);
    const dWinR = dWinL.clone();
    dWinR.position.x = 2.5;
    drinkGroup.add(dWinL, dWinR);

    // CanvasTexture 繪製「飲料店」霓虹黃橘字招牌
    function createDrinkSignTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 1024;
      canvas.height = 256;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#241003";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = "#ffaa00";
      ctx.lineWidth = 14;
      ctx.shadowColor = "#ff7700";
      ctx.shadowBlur = 24;
      ctx.strokeRect(20, 20, canvas.width - 40, canvas.height - 40);

      ctx.fillStyle = "#ffd147";
      ctx.font = "bold 116px 'PingFang TC', 'Microsoft JhengHei', sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.shadowColor = "#ff6600";
      ctx.shadowBlur = 32;
      ctx.fillText("飲料店", canvas.width / 2, canvas.height / 2 + 4);

      const texture = new THREE.CanvasTexture(canvas);
      texture.colorSpace = THREE.SRGBColorSpace;
      return texture;
    }

    const drinkSignTexture = createDrinkSignTexture();
    const drinkSignBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.8, 1.7, 0.35),
      new THREE.MeshStandardMaterial({
        map: drinkSignTexture,
        emissive: 0xff8800,
        emissiveMap: drinkSignTexture,
        emissiveIntensity: 0.75,
        roughness: 0.3,
      })
    );
    drinkSignBoard.position.set(0, 5.65, 3.45);
    drinkGroup.add(drinkSignBoard);

    addCollider(DRINK_X, DRINK_Z, 8.1, 6.6);

    // 飲料店正面朝 -Z（朝向電玩店），門口互動感應點在前方 3.8 公尺處
    const drinkFrontDirZ = -1;
    const drinkDoorTriggerPos = new THREE.Vector3(DRINK_X, 0, DRINK_Z + drinkFrontDirZ * 3.8);

    // =========================================================
    // 7. 種 8 棵樹（圓柱樹幹 + 圓錐樹冠）
    // =========================================================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.38, 1.8, 10),
        new THREE.MeshStandardMaterial({ color: 0x8b5a2b, roughness: 0.9 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      const foliage1 = new THREE.Mesh(
        new THREE.ConeGeometry(1.5, 2.4, 8),
        new THREE.MeshStandardMaterial({ color: 0x2e8b57, roughness: 0.8 })
      );
      foliage1.position.y = 2.6;
      foliage1.castShadow = true;
      tree.add(foliage1);

      const foliage2 = new THREE.Mesh(
        new THREE.ConeGeometry(1.15, 2.0, 8),
        new THREE.MeshStandardMaterial({ color: 0x3cb371, roughness: 0.8 })
      );
      foliage2.position.y = 3.9;
      foliage2.castShadow = true;
      tree.add(foliage2);

      scene.add(tree);
      addCollider(x, z, 1.0, 1.0);
    }

    const treePositions = [
      [-16, -15], [-4, -16],
      [-16, 4],   [-15, 16],
      [4, 16],    [16, 15],
      [16, -4],   [16, -16],
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // =========================================================
    // 8. 熊模型產生函式（方塊身體、球形頭、圓柱手腳、自訂鼻色）
    // =========================================================
    function createBear(furColor, scale = 1, noseColor = 0x222222) {
      const group = new THREE.Group();
      const furMat = new THREE.MeshStandardMaterial({ color: furColor, roughness: 0.85 });
      const darkMat = new THREE.MeshStandardMaterial({ color: 0x222222, roughness: 0.5 });
      const noseMat = new THREE.MeshStandardMaterial({ color: noseColor, roughness: 0.4 });

      const torso = new THREE.Mesh(new THREE.BoxGeometry(0.9, 1.05, 0.65), furMat);
      torso.position.y = 1.1;
      torso.castShadow = true;
      group.add(torso);

      const head = new THREE.Mesh(new THREE.SphereGeometry(0.45, 20, 20), furMat);
      head.position.y = 1.98;
      head.castShadow = true;
      group.add(head);

      const earGeo = new THREE.SphereGeometry(0.14, 12, 12);
      const earL = new THREE.Mesh(earGeo, furMat);
      earL.position.set(-0.32, 2.32, 0.02);
      const earR = earL.clone();
      earR.position.x = 0.32;
      group.add(earL, earR);

      const eyeGeo = new THREE.SphereGeometry(0.055, 10, 10);
      const eyeL = new THREE.Mesh(eyeGeo, darkMat);
      eyeL.position.set(-0.15, 2.05, 0.39);
      const eyeR = eyeL.clone();
      eyeR.position.x = 0.15;
      const nose = new THREE.Mesh(new THREE.SphereGeometry(0.075, 12, 12), noseMat);
      nose.position.set(0, 1.93, 0.44);
      group.add(eyeL, eyeR, nose);

      function createLimb(x, y, radius, length) {
        const pivot = new THREE.Group();
        pivot.position.set(x, y, 0);
        const mesh = new THREE.Mesh(
          new THREE.CylinderGeometry(radius, radius, length, 12),
          furMat
        );
        mesh.position.y = -length / 2;
        mesh.castShadow = true;
        pivot.add(mesh);
        return pivot;
      }

      const leftArm = createLimb(-0.62, 1.52, 0.14, 0.72);
      const rightArm = createLimb(0.62, 1.52, 0.14, 0.72);
      const leftLeg = createLimb(-0.24, 0.62, 0.16, 0.62);
      const rightLeg = createLimb(0.24, 0.62, 0.16, 0.62);
      group.add(leftArm, rightArm, leftLeg, rightLeg);

      group.scale.setScalar(scale);
      return { group, leftArm, rightArm, leftLeg, rightLeg };
    }

    // 主角：白熊，粉紅色鼻子，初始面向 +Z（臉朝向玩家/相機）
    const playerRig = createBear(0xffffff, 1.0, 0xff69b4);
    const bear = playerRig.group;
    bear.position.set(0, 0, 2);
    bear.rotation.y = 0;
    scene.add(bear);

    // =========================================================
    // 9. 在十字道路上隨機走動的其他顏色小熊（NPC，黑色鼻子）
    // =========================================================
    const npcColors = [
      0xc68642, // 焦糖棕熊
      0xffb3c6, // 草莓粉熊
      0xa2d2ff, // 蘇打藍熊
      0xcdeac0, // 抹茶綠熊
      0xd0bfff, // 芋頭紫熊
      0xffe599, // 蜂蜜黃熊
    ];

    const npcBears = npcColors.map((color, idx) => {
      const rig = createBear(color, 0.85, 0x222222);
      const onNS = idx % 2 === 0;
      const laneOffset = idx < 3 ? -1.4 : 1.4;
      const startPos = -14 + idx * 5.2;

      if (onNS) {
        rig.group.position.set(laneOffset, 0, startPos);
        rig.group.rotation.y = Math.random() > 0.5 ? 0 : Math.PI;
      } else {
        rig.group.position.set(startPos, 0, laneOffset);
        rig.group.rotation.y = Math.random() > 0.5 ? Math.PI / 2 : -Math.PI / 2;
      }

      scene.add(rig.group);
      return {
        rig,
        onNS,
        dir: Math.random() > 0.5 ? 1 : -1,
        speed: 1.6 + Math.random() * 1.4,
        walkCycle: Math.random() * Math.PI * 2,
        changeTimer: 2 + Math.random() * 3,
      };
    });

    function updateNpcBears(dt) {
      npcBears.forEach((npc) => {
        npc.changeTimer -= dt;
        if (npc.changeTimer <= 0) {
          npc.changeTimer = 2.5 + Math.random() * 3.5;
          if (Math.random() < 0.4) npc.dir *= -1;
        }

        const g = npc.rig.group;
        if (npc.onNS) {
          g.position.z += npc.dir * npc.speed * dt;
          if (g.position.z > 16) npc.dir = -1;
          if (g.position.z < -16) npc.dir = 1;
          g.rotation.y = npc.dir > 0 ? 0 : Math.PI;
        } else {
          g.position.x += npc.dir * npc.speed * dt;
          if (g.position.x > 16) npc.dir = -1;
          if (g.position.x < -16) npc.dir = 1;
          g.rotation.y = npc.dir > 0 ? Math.PI / 2 : -Math.PI / 2;
        }

        npc.walkCycle += dt * npc.speed * 4.5;
        const swing = Math.sin(npc.walkCycle) * 0.55;
        npc.rig.leftArm.rotation.x = swing;
        npc.rig.rightArm.rotation.x = -swing;
        npc.rig.leftLeg.rotation.x = -swing;
        npc.rig.rightLeg.rotation.x = swing;
      });
    }

    // =========================================================
    // 10. 鍵盤與手機觸控輸入
    // =========================================================
    const keys = {
      up: false,
      down: false,
      left: false,
      right: false,
    };

    window.addEventListener("keydown", (e) => {
      const k = e.key.toLowerCase();
      if (k === "arrowup" || k === "w") keys.up = true;
      if (k === "arrowdown" || k === "s") keys.down = true;
      if (k === "arrowleft" || k === "a") keys.left = true;
      if (k === "arrowright" || k === "d") keys.right = true;
      if (k === "e") tryOpenDoor();
    });

    window.addEventListener("keyup", (e) => {
      const k = e.key.toLowerCase();
      if (k === "arrowup" || k === "w") keys.up = false;
      if (k === "arrowdown" || k === "s") keys.down = false;
      if (k === "arrowleft" || k === "a") keys.left = false;
      if (k === "arrowright" || k === "d") keys.right = false;
    });

    function bindHoldButton(id, dirKey) {
      const btn = document.getElementById(id);
      const start = (e) => {
        e.preventDefault();
        keys[dirKey] = true;
        btn.classList.add("pressed");
      };
      const end = (e) => {
        e.preventDefault();
        keys[dirKey] = false;
        btn.classList.remove("pressed");
      };
      btn.addEventListener("pointerdown", start);
      btn.addEventListener("pointerup", end);
      btn.addEventListener("pointerleave", end);
      btn.addEventListener("pointercancel", end);
    }

    bindHoldButton("btn-up", "up");
    bindHoldButton("btn-down", "down");
    bindHoldButton("btn-left", "left");
    bindHoldButton("btn-right", "right");

    const btnAction = document.getElementById("btn-action");
    btnAction.addEventListener("pointerdown", (e) => {
      e.preventDefault();
      btnAction.classList.add("pressed");
      tryOpenDoor();
    });
    btnAction.addEventListener("pointerup", () => btnAction.classList.remove("pressed"));
    btnAction.addEventListener("pointerleave", () => btnAction.classList.remove("pressed"));

    // =========================================================
    // 11. 遊戲狀態機（探索 / 進店過場 / 遊玩中 / 出店慶祝）
    // =========================================================
    let gameState = "explore";
    let activeShop = null; // "arcade" | "drink"
    let arcadeDoorTargetAngle = 0;
    let drinkDoorTargetAngle = 0;
    let walkCycle = 0;
    let stateTimer = 0;
    let bannerTimeout = null;

    function isBlocked(x, z, radius = 0.55) {
      if (
        x < -HALF_TOWN + radius ||
        x > HALF_TOWN - radius ||
        z < -HALF_TOWN + radius ||
        z > HALF_TOWN - radius
      ) {
        return true;
      }
      for (const c of colliders) {
        if (
          x + radius > c.minX &&
          x - radius < c.maxX &&
          z + radius > c.minZ &&
          z - radius < c.maxZ
        ) {
          return true;
        }
      }
      return false;
    }

    function getNearbyShop() {
      if (bear.position.distanceTo(arcadeDoorTriggerPos) <= 2.2) return "arcade";
      if (bear.position.distanceTo(drinkDoorTriggerPos) <= 2.2) return "drink";
      return null;
    }

    function tryOpenDoor() {
      if (gameState !== "explore") return;
      const nearby = getNearbyShop();
      if (!nearby) return;

      activeShop = nearby;
      gameState = "entering";
      stateTimer = 0;
      promptBox.style.display = "none";

      if (nearby === "arcade") {
        arcadeDoorTargetAngle = -Math.PI * 0.62;
      } else if (nearby === "drink") {
        drinkDoorTargetAngle = -Math.PI * 0.62;
      }
    }

    function openArcadeGame() {
      gameState = "playing";
      gameFrame.style.display = "block";
      gameFrame.src = "./game/index.html";
      gameFrame.onload = () => {
        gameFrame.focus();
        if (gameFrame.contentWindow) {
          gameFrame.contentWindow.focus();
        }
      };
    }

    function openDrinkShop() {
      gameState = "playing";
      drinkShopModal.classList.add("show");
    }

    // 觸發主角從指定店家門裡跑出來、跳一下舉起雙手、顯示橫幅與關門
    function exitShopWithCelebration(shopType, bannerText) {
      fadeOverlay.classList.remove("active");

      if (shopType === "arcade") {
        bear.position.set(ARCADE_X, 0, ARCADE_Z + 2.8);
        bear.rotation.y = 0;
        arcadeDoorTargetAngle = -Math.PI * 0.62;
      } else {
        bear.position.set(DRINK_X, 0, DRINK_Z - 2.8);
        bear.rotation.y = Math.PI;
        drinkDoorTargetAngle = -Math.PI * 0.62;
      }

      gameState = "exiting";
      stateTimer = 0;

      clearBanner.textContent = bannerText;
      clearBanner.classList.add("show");
      if (bannerTimeout) clearTimeout(bannerTimeout);
      bannerTimeout = setTimeout(() => {
        clearBanner.classList.remove("show");
      }, 4500);

      window.focus();
    }

    document.querySelectorAll(".drink-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        const drinkName = btn.getAttribute("data-drink") || "特調飲料";
        drinkShopModal.classList.remove("show");
        exitShopWithCelebration("drink", `獲得${drinkName}！通關完成`);
      });
    });

    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data || data.type !== "game-cleared") return;

      const score = data.score ?? 0;
      gameFrame.style.display = "none";
      gameFrame.src = "about:blank";

      exitShopWithCelebration("arcade", `闖關完成！得分 ${score} / 3`);
    });

    // =========================================================
    // 12. 主動畫迴圈
    // =========================================================
    const clock = new THREE.Clock();

    function updateCamera() {
      const behind = new THREE.Vector3(0, 4.2, -7.2);
      behind.applyAxisAngle(new THREE.Vector3(0, 1, 0), bear.rotation.y);
      const desiredPos = bear.position.clone().add(behind);
      camera.position.lerp(desiredPos, 0.12);

      const lookTarget = bear.position.clone().add(new THREE.Vector3(0, 1.5, 0));
      camera.lookAt(lookTarget);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;

      // 草地上的蓬鬆小雲朵微微起伏
      groundClouds.forEach((c) => {
        c.mesh.position.y = c.baseY + Math.sin(elapsed * 2 + c.phase) * 0.05;
      });

      // 道路上的彩色小熊隨機走動
      updateNpcBears(dt);

      // 電玩店與飲料店的門板平滑旋轉
      arcadeDoorPivot.rotation.y += (arcadeDoorTargetAngle - arcadeDoorPivot.rotation.y) * 0.1;
      drinkDoorPivot.rotation.y += (drinkDoorTargetAngle - drinkDoorPivot.rotation.y) * 0.1;

      if (gameState === "explore") {
        const turnSpeed = 2.6;
        const moveSpeed = 6.0;
        let moving = false;

        if (keys.left) bear.rotation.y += turnSpeed * dt;
        if (keys.right) bear.rotation.y -= turnSpeed * dt;

        let dir = 0;
        if (keys.up) dir += 1;
        if (keys.down) dir -= 1;

        if (dir !== 0) {
          moving = true;
          const nextX = bear.position.x + Math.sin(bear.rotation.y) * dir * moveSpeed * dt;
          const nextZ = bear.position.z + Math.cos(bear.rotation.y) * dir * moveSpeed * dt;
          if (!isBlocked(nextX, bear.position.z)) bear.position.x = nextX;
          if (!isBlocked(bear.position.x, nextZ)) bear.position.z = nextZ;
        }

        if (moving) {
          walkCycle += dt * 10;
          const swing = Math.sin(walkCycle) * 0.65;
          playerRig.leftArm.rotation.x = swing;
          playerRig.rightArm.rotation.x = -swing;
          playerRig.leftLeg.rotation.x = -swing;
          playerRig.rightLeg.rotation.x = swing;
        } else {
          playerRig.leftArm.rotation.x *= 0.85;
          playerRig.rightArm.rotation.x *= 0.85;
          playerRig.leftLeg.rotation.x *= 0.85;
          playerRig.rightLeg.rotation.x *= 0.85;
        }

        const nearbyShop = getNearbyShop();
        promptBox.style.display = nearbyShop ? "block" : "none";
      } else if (gameState === "entering") {
        stateTimer += dt;
        if (activeShop === "drink") {
          // 飲料店門朝 -Z，往 +Z 方向走進門內（面向 +Z）
          bear.rotation.y = 0;
          if (stateTimer > 0.4 && stateTimer < 1.5) {
            bear.position.x += (DRINK_X - bear.position.x) * 0.1;
            bear.position.z += 2.4 * dt;
            walkCycle += dt * 11;
            const swing = Math.sin(walkCycle) * 0.7;
            playerRig.leftArm.rotation.x = swing;
            playerRig.rightArm.rotation.x = -swing;
            playerRig.leftLeg.rotation.x = -swing;
            playerRig.rightLeg.rotation.x = swing;
          }
        } else {
          bear.rotation.y = Math.PI;
          if (stateTimer > 0.4 && stateTimer < 1.5) {
            bear.position.x += (ARCADE_X - bear.position.x) * 0.1;
            bear.position.z -= 2.4 * dt;
            walkCycle += dt * 11;
            const swing = Math.sin(walkCycle) * 0.7;
            playerRig.leftArm.rotation.x = swing;
            playerRig.rightArm.rotation.x = -swing;
            playerRig.leftLeg.rotation.x = -swing;
            playerRig.rightLeg.rotation.x = swing;
          }
        }
        if (stateTimer > 1.1) {
          fadeOverlay.classList.add("active");
        }
        if (stateTimer > 1.75) {
          if (activeShop === "drink") {
            openDrinkShop();
          } else {
            openArcadeGame();
          }
        }
      } else if (gameState === "exiting") {
        stateTimer += dt;
        if (stateTimer < 0.85) {
          if (activeShop === "drink") {
            bear.position.z -= 3.8 * dt;
          } else {
            bear.position.z += 3.8 * dt;
          }
          walkCycle += dt * 13;
          const swing = Math.sin(walkCycle) * 0.75;
          playerRig.leftArm.rotation.x = swing;
          playerRig.rightArm.rotation.x = -swing;
          playerRig.leftLeg.rotation.x = -swing;
          playerRig.rightLeg.rotation.x = swing;
        } else if (stateTimer < 1.55) {
          const jumpT = (stateTimer - 0.85) / 0.7;
          bear.position.y = Math.sin(jumpT * Math.PI) * 1.4;
          playerRig.leftArm.rotation.x = -Math.PI * 0.85;
          playerRig.rightArm.rotation.x = -Math.PI * 0.85;
          playerRig.leftLeg.rotation.x = 0;
          playerRig.rightLeg.rotation.x = 0;
        } else {
          bear.position.y = 0;
          playerRig.leftArm.rotation.x = 0;
          playerRig.rightArm.rotation.x = 0;
          if (activeShop === "drink") {
            drinkDoorTargetAngle = 0;
          } else {
            arcadeDoorTargetAngle = 0;
          }
          activeShop = null;
          gameState = "explore";
        }
      }

      updateCamera();
      renderer.render(scene, camera);
    }

    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:54:25）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
