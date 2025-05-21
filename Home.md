Welcome to the my-journey-to-love wiki!
<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Corrida Cósmica</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: linear-gradient(to bottom, #0f0f3a, #000);
      color: white;
      font-family: 'Orbitron', sans-serif;
      overflow: hidden;
    }
    canvas {
      display: block;
      margin: auto;
      background: black;
      border: 4px solid #00f0ff;
    }
    #winScreen {
      position: absolute;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.85);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      display: none;
    }
    #winScreen h1 {
      color: #00ffcc;
      margin-bottom: 20px;
    }
    #winScreen a {
      padding: 12px 24px;
      background: #00ffcc;
      color: #000;
      font-weight: bold;
      text-decoration: none;
      border-radius: 12px;
      box-shadow: 0 0 12px #00ffcc;
      transition: background 0.3s;
    }
    #winScreen a:hover {
      background: #00ddaa;
    }
  </style>
</head>
<body>
  <canvas id="game" width="600" height="400"></canvas>
  <div id="winScreen">
    <h1>VOCÊ DESBLOQUEOU O PRÊMIO!</h1>
    <a href="https://paraomeugalegoazedo.my.canva.site/" target="_blank">ACESSAR O LINK</a>
  </div>
  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");let player = { x: 50, y: 300, w: 30, h: 30, vy: 0, grounded: false };
let gravity = 0.8;
let jump = -12;
let obstacles = [];
let frame = 0

