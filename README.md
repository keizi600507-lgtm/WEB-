# <!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pixel Dash - 最近流行りの無限ランナー</title>
    <style>
        body { margin:0; background:#0a0a1f; display:flex; justify-content:center; align-items:center; height:100vh; font-family:sans-serif; }
        canvas { border:4px solid #fff; image-rendering:pixelated; box-shadow:0 0 30px #0ff; }
        #ui {
            position:absolute; top:20px; left:20px; color:#0ff; text-shadow:0 0 10px #0ff;
            font-size:18px; pointer-events:none;
        }
        #startScreen, #gameOverScreen {
            position:absolute; top:50%; left:50%; transform:translate(-50%,-50%);
            background:rgba(10,10,31,0.95); padding:30px 50px; border:4px solid #0ff;
            text-align:center; color:#fff; box-shadow:0 0 40px #0ff;
        }
        button {
            background:#0ff; color:#000; border:none; padding:12px 30px;
            font-size:20px; margin-top:20px; cursor:pointer; font-weight:bold;
        }
        button:hover { background:#ff0; }
    </style>
</head>
<body>
    <canvas id="game" width="800" height="400"></canvas>
    
    <div id="ui">
        <div>スコア: <span id="score">0</span></div>
        <div>最高: <span id="highScore">0</span></div>
    </div>

    <div id="startScreen">
        <h1>PIXEL DASH</h1>
        <p>最近流行りの無限ランナー</p>
        <p>スペースキー or クリック でジャンプ</p>
        <button onclick="startGame()">ゲーム開始</button>
    </div>

    <div id="gameOverScreen" style="display:none">
        <h1>GAME OVER</h1>
        <p>スコア: <span id="finalScore">0</span></p>
        <button onclick="restartGame()">もう一度プレイ</button>
    </div>

    <script>
        const canvas = document.getElementById('game');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const highScoreEl = document.getElementById('highScore');
        const startScreen = document.getElementById('startScreen');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const finalScoreEl = document.getElementById('finalScore');

        let score = 0;
        let highScore = localStorage.getItem('pixelDashHigh') || 0;
        highScoreEl.textContent = highScore;

        let player = { x: 100, y: 300, vy: 0, width: 40, height: 40, grounded: true };
        let gravity = 1.2;
        let jumpPower = -22;
        let obstacles = [];
        let speed = 6;
        let gameRunning = false;
        let frame = 0;

        // 背景用雲・地面
        let bgX = 0;

        function drawBackground() {
            ctx.fillStyle = '#0a0a1f';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // 地面
            ctx.fillStyle = '#1a1a3a';
            ctx.fillRect(0, 340, canvas.width, 60);
            
            // 地面のライン
            ctx.strokeStyle = '#0ff';
            ctx.lineWidth = 4;
            for (let x = bgX % 80; x < canvas.width; x += 80) {
                ctx.beginPath();
                ctx.moveTo(x, 340);
                ctx.lineTo(x + 40, 340);
                ctx.stroke();
            }
            
            // シンプルな雲
            ctx.fillStyle = 'rgba(255,255,255,0.3)';
            ctx.fillRect((bgX * 0.3) % (canvas.width + 100) - 100, 80, 120, 30);
            ctx.fillRect((bgX * 0.3 + 200) % (canvas.width + 100) - 100, 120, 90, 25);
        }

        function drawPlayer() {
            ctx.fillStyle = '#0ff';
            ctx.fillRect(player.x, player.y, player.width, player.height);
            // 目
            ctx.fillStyle = '#000';
            ctx.fillRect(player.x + 25, player.y + 10, 8, 8);
            ctx.fillRect(player.x + 10, player.y + 10, 8, 8);
        }

        function spawnObstacle() {
            if (frame % 70 === 0) {
                const height = 40 + Math.random() * 60;
                obstacles.push({
                    x: canvas.width,
                    y: 340 - height,
                    width: 30,
                    height: height
                });
            }
        }

        function update() {
            if (!gameRunning) return;

            frame++;
            score += 1;
            scoreEl.textContent = Math.floor(score / 5);

            // プレイヤー物理
            player.vy += gravity;
            player.y += player.vy;

            if (player.y >= 300) {
                player.y = 300;
                player.vy = 0;
                player.grounded = true;
            }

            // 背景スクロール
            bgX -= speed * 0.8;

            // 障害物
            spawnObstacle();
            for (let i = obstacles.length - 1; i >= 0; i--) {
                let o = obstacles[i];
                o.x -= speed;

                // 衝突判定
                if (
                    player.x + player.width > o.x &&
                    player.x < o.x + o.width &&
                    player.y + player.height > o.y &&
                    player.y < o.y + o.height
                ) {
                    gameOver();
                }

                if (o.x < -50) obstacles.splice(i, 1);
            }

            // 速度アップ（難易度上昇）
            if (score % 800 === 0 && speed < 12) speed += 0.4;
        }

        function draw() {
            drawBackground();
            drawPlayer();

            ctx.fillStyle = '#ff0';
            for (let o of obstacles) {
                ctx.fillRect(o.x, o.y, o.width, o.height);
                // ピクセル感
                ctx.fillStyle = '#f80';
                ctx.fillRect(o.x + 5, o.y + 5, o.width - 10, 10);
                ctx.fillStyle = '#ff0';
            }
        }

        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        function jump() {
            if (player.grounded && gameRunning) {
                player.vy = jumpPower;
                player.grounded = false;
            }
        }

        function startGame() {
            startScreen.style.display = 'none';
            resetGame();
            gameRunning = true;
        }

        function gameOver() {
            gameRunning = false;
            if (score / 5 > highScore) {
                highScore = Math.floor(score / 5);
                localStorage.setItem('pixelDashHigh', highScore);
                highScoreEl.textContent = highScore;
            }
            finalScoreEl.textContent = Math.floor(score / 5);
            gameOverScreen.style.display = 'block';
        }

        function restartGame() {
            gameOverScreen.style.display = 'none';
            resetGame();
            gameRunning = true;
        }

        function resetGame() {
            score = 0;
            speed = 6;
            obstacles = [];
            player.y = 300;
            player.vy = 0;
            frame = 0;
            bgX = 0;
            scoreEl.textContent = 0;
        }

        // 入力
        document.addEventListener('keydown', e => {
            if (e.code === 'Space') {
                e.preventDefault();
                jump();
            }
        });
        canvas.addEventListener('click', jump);
        canvas.addEventListener('touchstart', e => { e.preventDefault(); jump(); });

        // スタート
        gameLoop();
    </script>
</body>
</html>-
