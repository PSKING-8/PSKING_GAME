# PSKING_GAME<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8">
  <title>PSKING Race</title>
  <style>
    body {
      margin: 0;
      background: #333;
      overflow: hidden;
    }
    canvas {
      background: #555;
      display: block;
      margin: auto;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas" width="800" height="600"></canvas>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    // autók
    let cars = [
      { x: 200, y: 500, color: "red", speed: 0, isPlayer: true },
      { x: 350, y: 500, color: "blue", speed: 0, isPlayer: false },
      { x: 500, y: 500, color: "green", speed: 0, isPlayer: false }
    ];

    let goalLine = 50;
    let gameOver = false;

    // billentyűk
    let keys = {};

    window.addEventListener("keydown", e => keys[e.code] = true);
    window.addEventListener("keyup", e => keys[e.code] = false);

    function update() {
      if (gameOver) return;

      cars.forEach(car => {
        if (car.isPlayer) {
          if (keys["ArrowUp"]) car.speed += 0.2;
          if (keys["ArrowDown"]) car.speed -= 0.2;
          if (keys["ArrowLeft"]) car.x -= 3;
          if (keys["ArrowRight"]) car.x += 3;
        } else {
          car.speed += Math.random() * 0.3; // NPC random gyorsul
        }

        // sebesség limit
        if (car.speed > 8) car.speed = 8;
        if (car.speed < 0) car.speed = 0;

        // mozgatás
        car.y -= car.speed;

        // győzelem ellenőrzés
        if (car.y < goalLine) {
          gameOver = true;
          setTimeout(() => {
            if (car.isPlayer) {
              alert("🥇 Gratulálok! Te nyertél!");
            } else {
              alert("😢 Vesztettél! A(z) " + car.color + " autó nyert.");
            }
          }, 100);
        }
      });
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // célvonal
      ctx.fillStyle = "white";
      ctx.fillRect(0, goalLine, canvas.width, 10);

      // autók
      cars.forEach(car => {
        ctx.fillStyle = car.color;
        ctx.fillRect(car.x, car.y, 40, 80);
      });
    }

    function gameLoop() {
      update();
      draw();
      requestAnimationFrame(gameLoop);
    }

    gameLoop();
  </script>
</body>
</html>
