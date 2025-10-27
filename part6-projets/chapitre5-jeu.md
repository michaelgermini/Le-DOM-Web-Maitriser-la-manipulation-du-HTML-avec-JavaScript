# 📖 Partie 6 : Projets pratiques

## 🎮 Chapitre 5 : Un jeu "DOM Invaders" en JavaScript pur

### 🎯 Objectifs du chapitre
- Créer un jeu complet avec JavaScript
- Gérer les collisions et la physique
- Implémenter un système de particules
- Optimiser les performances de rendu
- Ajouter du son et des effets visuels

---

### 🌟 Introduction

"DOM Invaders" est un jeu de tir spatial créé entièrement avec JavaScript et le DOM. Ce projet démontre l'utilisation avancée de requestAnimationFrame, la gestion des collisions, les systèmes de particules, et l'optimisation des performances pour créer une expérience de jeu fluide.

### 🎨 Structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>DOM Invaders - Jeu JavaScript</title>
    <style>
        :root {
            --primary-color: #00d4ff;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
            --dark-color: #343a40;
            --light-color: #f8f9fa;
            --spacing: 1rem;
            --border-radius: 8px;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #000;
            overflow: hidden;
            height: 100vh;
        }

        .game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            background: linear-gradient(to bottom, #000 0%, #1a1a2e 30%, #16213e 100%);
            overflow: hidden;
        }

        .game-ui {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            z-index: 100;
            color: white;
            padding: 20px;
        }

        .game-stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, 0.7);
            padding: 15px 20px;
            border-radius: var(--border-radius);
            margin-bottom: 20px;
        }

        .stats-left {
            display: flex;
            gap: 30px;
        }

        .stat {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
        }

        .stat-label {
            font-size: 12px;
            color: #ccc;
        }

        .game-controls {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .control-btn {
            padding: 8px 16px;
            border: 1px solid var(--primary-color);
            background: transparent;
            color: var(--primary-color);
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .control-btn:hover {
            background: var(--primary-color);
            color: #000;
        }

        .game-screen {
            position: relative;
            width: 100%;
            height: calc(100vh - 100px);
            overflow: hidden;
        }

        .player {
            position: absolute;
            width: 60px;
            height: 40px;
            background: linear-gradient(45deg, var(--primary-color), #0099cc);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            box-shadow: 0 0 20px var(--primary-color);
            transition: transform 0.1s ease;
            z-index: 10;
        }

        .enemy {
            position: absolute;
            width: 40px;
            height: 30px;
            background: linear-gradient(45deg, var(--danger-color), #cc0000);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            box-shadow: 0 0 15px var(--danger-color);
            animation: enemyFloat 2s ease-in-out infinite;
        }

        .enemy.boss {
            width: 80px;
            height: 60px;
            background: linear-gradient(45deg, #ff6b35, #f7931e);
            box-shadow: 0 0 25px #ff6b35;
        }

        @keyframes enemyFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .projectile {
            position: absolute;
            width: 4px;
            height: 10px;
            background: linear-gradient(to bottom, var(--success-color), #00cc00);
            border-radius: 2px;
            box-shadow: 0 0 8px var(--success-color);
        }

        .enemy-projectile {
            position: absolute;
            width: 6px;
            height: 12px;
            background: linear-gradient(to top, var(--danger-color), #cc0000);
            border-radius: 3px;
            box-shadow: 0 0 10px var(--danger-color);
        }

        .particle {
            position: absolute;
            width: 3px;
            height: 3px;
            background: var(--warning-color);
            border-radius: 50%;
            pointer-events: none;
        }

        .explosion {
            position: absolute;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: radial-gradient(circle, var(--warning-color), transparent);
            animation: explode 0.5s ease-out forwards;
            pointer-events: none;
        }

        @keyframes explode {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            100% {
                transform: scale(3);
                opacity: 0;
            }
        }

        .power-up {
            position: absolute;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: radial-gradient(circle, var(--info-color), #0080ff);
            box-shadow: 0 0 15px var(--info-color);
            animation: powerUpFloat 3s ease-in-out infinite;
        }

        @keyframes powerUpFloat {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }

        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.9);
            color: white;
            padding: 40px;
            border-radius: var(--border-radius);
            text-align: center;
            display: none;
            z-index: 200;
            border: 2px solid var(--danger-color);
        }

        .game-over.show {
            display: block;
        }

        .game-over h2 {
            margin: 0 0 20px 0;
            color: var(--danger-color);
            font-size: 32px;
        }

        .game-over-stats {
            margin: 20px 0;
        }

        .final-score {
            font-size: 48px;
            font-weight: bold;
            color: var(--primary-color);
            margin: 20px 0;
        }

        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .star {
            position: absolute;
            width: 2px;
            height: 2px;
            background: white;
            border-radius: 50%;
            animation: twinkle 2s ease-in-out infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .nebula {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at center, rgba(138, 43, 226, 0.1) 0%, transparent 70%);
            pointer-events: none;
            z-index: 1;
        }

        .ui-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 50;
        }

        .crosshair {
            position: absolute;
            width: 20px;
            height: 20px;
            border: 2px solid var(--primary-color);
            border-radius: 50%;
            pointer-events: none;
        }

        .crosshair::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 0;
            width: 100%;
            height: 2px;
            background: var(--primary-color);
            transform: translateY(-50%);
        }

        .crosshair::after {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            width: 2px;
            height: 100%;
            background: var(--primary-color);
            transform: translateX(-50%);
        }

        .damage-indicator {
            position: absolute;
            color: var(--danger-color);
            font-size: 24px;
            font-weight: bold;
            pointer-events: none;
            animation: damageFlash 0.5s ease-out;
        }

        @keyframes damageFlash {
            0% { opacity: 1; transform: scale(1) translateY(0); }
            100% { opacity: 0; transform: scale(1.5) translateY(-20px); }
        }

        .level-up {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: linear-gradient(45deg, var(--success-color), var(--primary-color));
            color: white;
            padding: 20px 40px;
            border-radius: var(--border-radius);
            font-size: 24px;
            font-weight: bold;
            animation: levelUpPulse 1s ease-in-out;
            z-index: 200;
        }

        @keyframes levelUpPulse {
            0%, 100% { transform: translate(-50%, -50%) scale(1); }
            50% { transform: translate(-50%, -50%) scale(1.1); }
        }

        .mobile-controls {
            position: fixed;
            bottom: 20px;
            left: 20px;
            right: 20px;
            display: none;
            justify-content: space-between;
            z-index: 100;
        }

        .mobile-btn {
            width: 60px;
            height: 60px;
            border: 2px solid var(--primary-color);
            background: rgba(0, 0, 0, 0.7);
            color: var(--primary-color);
            border-radius: 50%;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        @media (max-width: 768px) {
            .mobile-controls {
                display: flex;
            }

            .game-ui {
                padding: 10px;
            }

            .game-stats {
                flex-direction: column;
                gap: 10px;
            }

            .stats-left {
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <!-- Interface utilisateur -->
        <div class="game-ui">
            <div class="game-stats">
                <div class="stats-left">
                    <div class="stat">
                        <div class="stat-value" id="score">0</div>
                        <div class="stat-label">Score</div>
                    </div>
                    <div class="stat">
                        <div class="stat-value" id="lives">3</div>
                        <div class="stat-label">Vies</div>
                    </div>
                    <div class="stat">
                        <div class="stat-value" id="level">1</div>
                        <div class="stat-label">Niveau</div>
                    </div>
                    <div class="stat">
                        <div class="stat-value" id="enemies">0</div>
                        <div class="stat-label">Ennemis</div>
                    </div>
                </div>
                <div class="game-controls">
                    <button class="control-btn" id="pauseBtn">Pause</button>
                    <button class="control-btn" id="restartBtn">Restart</button>
                    <button class="control-btn" id="muteBtn">🔊</button>
                </div>
            </div>
        </div>

        <!-- Zone de jeu -->
        <div class="game-screen" id="gameScreen">
            <!-- Étoiles de fond -->
            <div class="stars" id="stars"></div>
            <div class="nebula"></div>

            <!-- Crosshair -->
            <div class="crosshair" id="crosshair"></div>
        </div>

        <!-- Game Over screen -->
        <div class="game-over" id="gameOver">
            <h2>GAME OVER</h2>
            <div class="game-over-stats">
                <div>Score final: <span id="finalScore">0</span></div>
                <div>Niveau atteint: <span id="finalLevel">1</span></div>
                <div>Ennemis détruits: <span id="finalEnemies">0</span></div>
            </div>
            <div class="final-score" id="finalScoreDisplay">0</div>
            <button class="control-btn" onclick="restartGame()">Rejouer</button>
        </div>

        <!-- Contrôles mobiles -->
        <div class="mobile-controls">
            <div class="mobile-btn" id="mobileLeft">⬅️</div>
            <div class="mobile-btn" id="mobileShoot">🔫</div>
            <div class="mobile-btn" id="mobileRight">➡️</div>
        </div>
    </div>

    <script>
        class DOMInvaders {
            constructor() {
                this.gameScreen = document.getElementById('gameScreen');
                this.scoreElement = document.getElementById('score');
                this.livesElement = document.getElementById('lives');
                this.levelElement = document.getElementById('level');
                this.enemiesElement = document.getElementById('enemies');
                this.gameOver = document.getElementById('gameOver');
                this.crosshair = document.getElementById('crosshair');

                this.gameState = {
                    score: 0,
                    lives: 3,
                    level: 1,
                    enemiesDestroyed: 0,
                    gameRunning: false,
                    paused: false
                };

                this.player = null;
                this.enemies = [];
                this.projectiles = [];
                this.enemyProjectiles = [];
                this.particles = [];
                this.powerUps = [];
                this.stars = [];

                this.keys = {};
                this.mouse = { x: 0, y: 0 };
                this.lastFrameTime = 0;
                this.frameCount = 0;
                this.fps = 0;

                // Configuration du jeu
                this.config = {
                    playerSpeed: 5,
                    projectileSpeed: 8,
                    enemySpeed: 1,
                    enemyShootRate: 0.02,
                    maxEnemies: 8,
                    starCount: 100
                };

                this.init();
            }

            init() {
                this.createStars();
                this.createPlayer();
                this.setupEventListeners();
                this.setupKeyboardControls();
                this.setupMobileControls();
                this.startGameLoop();
                this.updateUI();
            }

            createStars() {
                const starsContainer = document.getElementById('stars');

                for (let i = 0; i < this.config.starCount; i++) {
                    const star = document.createElement('div');
                    star.className = 'star';
                    star.style.left = Math.random() * 100 + '%';
                    star.style.top = Math.random() * 100 + '%';
                    star.style.animationDelay = Math.random() * 2 + 's';

                    starsContainer.appendChild(star);
                    this.stars.push(star);
                }
            }

            createPlayer() {
                this.player = document.createElement('div');
                this.player.className = 'player';
                this.player.style.left = '50%';
                this.player.style.top = '85%';
                this.player.style.transform = 'translateX(-50%)';

                this.gameScreen.appendChild(this.player);
            }

            setupEventListeners() {
                // Mouvement souris
                this.gameScreen.addEventListener('mousemove', (e) => {
                    const rect = this.gameScreen.getBoundingClientRect();
                    this.mouse.x = e.clientX - rect.left;
                    this.mouse.y = e.clientY - rect.top;
                });

                // Clic pour tirer
                this.gameScreen.addEventListener('click', () => {
                    this.shoot();
                });

                // Boutons de contrôle
                document.getElementById('pauseBtn').addEventListener('click', () => {
                    this.togglePause();
                });

                document.getElementById('restartBtn').addEventListener('click', () => {
                    this.restartGame();
                });

                document.getElementById('muteBtn').addEventListener('click', () => {
                    this.toggleMute();
                });
            }

            setupKeyboardControls() {
                document.addEventListener('keydown', (e) => {
                    this.keys[e.code] = true;

                    if (e.code === 'Space') {
                        e.preventDefault();
                        this.shoot();
                    }

                    if (e.code === 'KeyP') {
                        this.togglePause();
                    }

                    if (e.code === 'KeyR') {
                        this.restartGame();
                    }
                });

                document.addEventListener('keyup', (e) => {
                    this.keys[e.code] = false;
                });
            }

            setupMobileControls() {
                document.getElementById('mobileLeft').addEventListener('touchstart', () => {
                    this.keys['ArrowLeft'] = true;
                });

                document.getElementById('mobileLeft').addEventListener('touchend', () => {
                    this.keys['ArrowLeft'] = false;
                });

                document.getElementById('mobileRight').addEventListener('touchstart', () => {
                    this.keys['ArrowRight'] = true;
                });

                document.getElementById('mobileRight').addEventListener('touchend', () => {
                    this.keys['ArrowRight'] = false;
                });

                document.getElementById('mobileShoot').addEventListener('touchstart', () => {
                    this.shoot();
                });
            }

            startGameLoop() {
                const gameLoop = (currentTime) => {
                    if (!this.gameState.gameRunning) return;

                    // Calcul du FPS
                    this.frameCount++;
                    if (currentTime - this.lastFrameTime >= 1000) {
                        this.fps = this.frameCount;
                        this.frameCount = 0;
                        this.lastFrameTime = currentTime;
                    }

                    if (!this.gameState.paused) {
                        this.update(currentTime);
                        this.render();
                        this.checkCollisions();
                        this.updateAI();
                        this.spawnEnemies();
                        this.cleanup();
                    }

                    requestAnimationFrame(gameLoop);
                };

                requestAnimationFrame(gameLoop);
            }

            update(currentTime) {
                this.updatePlayer();
                this.updateProjectiles();
                this.updateEnemies();
                this.updateParticles();
                this.updatePowerUps();
            }

            updatePlayer() {
                const playerRect = this.gameScreen.getBoundingClientRect();
                const currentLeft = parseFloat(this.player.style.left) || 50;
                const currentTop = parseFloat(this.player.style.top) || 85;

                let newLeft = currentLeft;
                let newTop = currentTop;

                // Contrôle clavier
                if (this.keys['ArrowLeft'] || this.keys['KeyA']) {
                    newLeft -= this.config.playerSpeed;
                }
                if (this.keys['ArrowRight'] || this.keys['KeyD']) {
                    newLeft += this.config.playerSpeed;
                }
                if (this.keys['ArrowUp'] || this.keys['KeyW']) {
                    newTop -= this.config.playerSpeed;
                }
                if (this.keys['ArrowDown'] || this.keys['KeyS']) {
                    newTop += this.config.playerSpeed;
                }

                // Contrôle souris (position absolue)
                const centerX = (this.mouse.x / playerRect.width) * 100;
                const centerY = (this.mouse.y / playerRect.height) * 100;

                newLeft = Math.max(0, Math.min(newLeft, 100));
                newTop = Math.max(0, Math.min(newTop, 100));

                // Lerp vers la position souris
                const targetLeft = centerX;
                const targetTop = centerY;

                newLeft = currentLeft + (targetLeft - currentLeft) * 0.1;
                newTop = currentTop + (targetTop - currentTop) * 0.1;

                this.player.style.left = newLeft + '%';
                this.player.style.top = newTop + '%';

                // Mettre à jour le crosshair
                this.crosshair.style.left = this.mouse.x + 'px';
                this.crosshair.style.top = this.mouse.y + 'px';
            }

            updateProjectiles() {
                this.projectiles.forEach((projectile, index) => {
                    projectile.y -= this.config.projectileSpeed;
                    projectile.element.style.top = projectile.y + 'px';
                    projectile.element.style.left = projectile.x + 'px';

                    // Supprimer si hors écran
                    if (projectile.y < -20) {
                        projectile.element.remove();
                        this.projectiles.splice(index, 1);
                    }
                });
            }

            updateEnemies() {
                this.enemies.forEach((enemy, index) => {
                    enemy.y += this.config.enemySpeed;
                    enemy.element.style.top = enemy.y + 'px';
                    enemy.element.style.left = enemy.x + 'px';

                    // Supprimer si hors écran
                    if (enemy.y > this.gameScreen.clientHeight + 50) {
                        enemy.element.remove();
                        this.enemies.splice(index, 1);
                        this.takeDamage();
                    }
                });
            }

            updateParticles() {
                this.particles.forEach((particle, index) => {
                    particle.x += particle.velocity.x;
                    particle.y += particle.velocity.y;
                    particle.life -= 1;

                    particle.element.style.left = particle.x + 'px';
                    particle.element.style.top = particle.y + 'px';
                    particle.element.style.opacity = particle.life / 50;

                    if (particle.life <= 0) {
                        particle.element.remove();
                        this.particles.splice(index, 1);
                    }
                });
            }

            updatePowerUps() {
                this.powerUps.forEach((powerUp, index) => {
                    powerUp.y += 1;
                    powerUp.element.style.top = powerUp.y + 'px';
                    powerUp.element.style.left = powerUp.x + 'px';

                    // Rotation
                    powerUp.rotation += 5;
                    powerUp.element.style.transform = `rotate(${powerUp.rotation}deg)`;

                    // Supprimer si hors écran
                    if (powerUp.y > this.gameScreen.clientHeight + 50) {
                        powerUp.element.remove();
                        this.powerUps.splice(index, 1);
                    }
                });
            }

            render() {
                // Le rendu est géré par les updates DOM directs
            }

            checkCollisions() {
                // Projectiles vs Ennemis
                this.projectiles.forEach((projectile, pIndex) => {
                    this.enemies.forEach((enemy, eIndex) => {
                        const distance = Math.sqrt(
                            Math.pow(projectile.x - enemy.x - 20, 2) +
                            Math.pow(projectile.y - enemy.y - 15, 2)
                        );

                        if (distance < 25) {
                            this.destroyEnemy(enemy, eIndex);
                            this.destroyProjectile(projectile, pIndex);
                            this.createExplosion(enemy.x + 20, enemy.y + 15);
                            this.addScore(10);
                        }
                    });
                });

                // Ennemis vs Joueur
                this.enemies.forEach((enemy, index) => {
                    const playerRect = this.player.getBoundingClientRect();
                    const enemyRect = enemy.element.getBoundingClientRect();

                    if (this.checkRectCollision(playerRect, enemyRect)) {
                        this.destroyEnemy(enemy, index);
                        this.takeDamage();
                    }
                });

                // Power-ups vs Joueur
                this.powerUps.forEach((powerUp, index) => {
                    const playerRect = this.player.getBoundingClientRect();
                    const powerUpRect = powerUp.element.getBoundingClientRect();

                    if (this.checkRectCollision(playerRect, powerUpRect)) {
                        this.collectPowerUp(powerUp, index);
                    }
                });
            }

            checkRectCollision(rect1, rect2) {
                return rect1.left < rect2.right &&
                       rect1.right > rect2.left &&
                       rect1.top < rect2.bottom &&
                       rect1.bottom > rect2.top;
            }

            shoot() {
                const playerRect = this.player.getBoundingClientRect();
                const startX = playerRect.left + playerRect.width / 2 - 2;
                const startY = playerRect.top;

                this.createProjectile(startX, startY, 0, -this.config.projectileSpeed);
            }

            createProjectile(x, y, velocityX = 0, velocityY = 0) {
                const projectile = document.createElement('div');
                projectile.className = 'projectile';
                projectile.style.left = x + 'px';
                projectile.style.top = y + 'px';

                this.gameScreen.appendChild(projectile);

                this.projectiles.push({
                    element: projectile,
                    x: x,
                    y: y,
                    velocity: { x: velocityX, y: velocityY }
                });
            }

            createEnemy(x = null, y = null, type = 'normal') {
                const enemy = document.createElement('div');
                enemy.className = `enemy ${type}`;

                if (x === null) x = Math.random() * (this.gameScreen.clientWidth - 40);
                if (y === null) y = -50;

                enemy.style.left = x + 'px';
                enemy.style.top = y + 'px';

                this.gameScreen.appendChild(enemy);

                this.enemies.push({
                    element: enemy,
                    x: x,
                    y: y,
                    type: type,
                    health: type === 'boss' ? 3 : 1,
                    shootTimer: 0
                });
            }

            destroyEnemy(enemy, index) {
                enemy.element.remove();
                this.enemies.splice(index, 1);
                this.gameState.enemiesDestroyed++;

                // Chance de drop un power-up
                if (Math.random() < 0.1) {
                    this.createPowerUp(enemy.x + 20, enemy.y + 15);
                }
            }

            destroyProjectile(projectile, index) {
                projectile.element.remove();
                this.projectiles.splice(index, 1);
            }

            createExplosion(x, y) {
                const explosion = document.createElement('div');
                explosion.className = 'explosion';
                explosion.style.left = (x - 10) + 'px';
                explosion.style.top = (y - 10) + 'px';

                this.gameScreen.appendChild(explosion);

                // Créer des particules
                for (let i = 0; i < 8; i++) {
                    this.createParticle(
                        x, y,
                        (Math.random() - 0.5) * 10,
                        (Math.random() - 0.5) * 10,
                        '#ffaa00'
                    );
                }

                setTimeout(() => {
                    explosion.remove();
                }, 500);
            }

            createParticle(x, y, velocityX, velocityY, color) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = x + 'px';
                particle.style.top = y + 'px';
                particle.style.background = color;

                this.gameScreen.appendChild(particle);

                this.particles.push({
                    element: particle,
                    x: x,
                    y: y,
                    velocity: { x: velocityX, y: velocityY },
                    life: 50
                });
            }

            createPowerUp(x, y) {
                const powerUp = document.createElement('div');
                powerUp.className = 'power-up';
                powerUp.style.left = x + 'px';
                powerUp.style.top = y + 'px';

                this.gameScreen.appendChild(powerUp);

                this.powerUps.push({
                    element: powerUp,
                    x: x,
                    y: y,
                    rotation: 0,
                    type: 'life'
                });
            }

            collectPowerUp(powerUp, index) {
                powerUp.element.remove();
                this.powerUps.splice(index, 1);

                if (powerUp.type === 'life') {
                    this.gameState.lives++;
                    this.updateUI();
                    this.showPowerUpEffect('❤️ Vie +1');
                }
            }

            updateAI() {
                this.enemies.forEach(enemy => {
                    enemy.shootTimer++;

                    // Tir automatique des ennemis
                    if (Math.random() < this.config.enemyShootRate && enemy.shootTimer > 60) {
                        this.createEnemyProjectile(enemy.x + 20, enemy.y + 30);
                        enemy.shootTimer = 0;
                    }
                });
            }

            createEnemyProjectile(x, y) {
                const projectile = document.createElement('div');
                projectile.className = 'enemy-projectile';
                projectile.style.left = x + 'px';
                projectile.style.top = y + 'px';

                this.gameScreen.appendChild(projectile);

                this.enemyProjectiles.push({
                    element: projectile,
                    x: x,
                    y: y,
                    velocity: { x: 0, y: 4 }
                });
            }

            spawnEnemies() {
                const maxEnemies = this.config.maxEnemies + Math.floor(this.gameState.level / 3);

                while (this.enemies.length < maxEnemies) {
                    let type = 'normal';
                    if (Math.random() < 0.05 && this.gameState.level > 2) {
                        type = 'boss';
                    }

                    this.createEnemy(null, null, type);
                }
            }

            takeDamage() {
                this.gameState.lives--;
                this.updateUI();

                // Indicateur de dommage
                this.showDamageIndicator();

                if (this.gameState.lives <= 0) {
                    this.gameOver();
                }
            }

            showDamageIndicator() {
                const indicator = document.createElement('div');
                indicator.className = 'damage-indicator';
                indicator.textContent = '-1 ❤️';
                indicator.style.left = this.mouse.x + 'px';
                indicator.style.top = this.mouse.y + 'px';

                this.gameScreen.appendChild(indicator);

                setTimeout(() => {
                    indicator.remove();
                }, 500);
            }

            showPowerUpEffect(text) {
                const effect = document.createElement('div');
                effect.textContent = text;
                effect.style.cssText = `
                    position: fixed;
                    top: 50%;
                    left: 50%;
                    transform: translate(-50%, -50%);
                    background: var(--success-color);
                    color: white;
                    padding: 15px 30px;
                    border-radius: 8px;
                    font-size: 18px;
                    font-weight: bold;
                    z-index: 200;
                    animation: powerUpEffect 1s ease-out;
                `;

                document.body.appendChild(effect);

                setTimeout(() => {
                    effect.remove();
                }, 1000);
            }

            addScore(points) {
                this.gameState.score += points;
                this.gameState.enemiesDestroyed++;

                // Niveau suivant
                if (this.gameState.enemiesDestroyed % 10 === 0) {
                    this.nextLevel();
                }

                this.updateUI();
            }

            nextLevel() {
                this.gameState.level++;
                this.config.enemySpeed += 0.2;
                this.config.enemyShootRate += 0.005;

                // Effet de niveau
                const levelUp = document.createElement('div');
                levelUp.className = 'level-up';
                levelUp.textContent = `Niveau ${this.gameState.level}!`;
                document.body.appendChild(levelUp);

                setTimeout(() => {
                    levelUp.remove();
                }, 2000);
            }

            updateUI() {
                this.scoreElement.textContent = this.gameState.score;
                this.livesElement.textContent = this.gameState.lives;
                this.levelElement.textContent = this.gameState.level;
                this.enemiesElement.textContent = this.enemies.length;
            }

            cleanup() {
                // Nettoyer les particules
                this.particles = this.particles.filter(particle => {
                    if (particle.life <= 0) {
                        particle.element.remove();
                        return false;
                    }
                    return true;
                });

                // Nettoyer les projectiles
                this.projectiles = this.projectiles.filter(projectile => {
                    const rect = projectile.element.getBoundingClientRect();
                    if (rect.top < -20) {
                        projectile.element.remove();
                        return false;
                    }
                    return true;
                });

                this.enemyProjectiles = this.enemyProjectiles.filter(projectile => {
                    const rect = projectile.element.getBoundingClientRect();
                    if (rect.top > this.gameScreen.clientHeight + 20) {
                        projectile.element.remove();
                        return false;
                    }
                    return true;
                });
            }

            togglePause() {
                this.gameState.paused = !this.gameState.paused;

                const pauseBtn = document.getElementById('pauseBtn');
                pauseBtn.textContent = this.gameState.paused ? 'Reprendre' : 'Pause';
            }

            restartGame() {
                // Reset du jeu
                this.gameState = {
                    score: 0,
                    lives: 3,
                    level: 1,
                    enemiesDestroyed: 0,
                    gameRunning: true,
                    paused: false
                };

                // Nettoyer tous les éléments
                this.enemies.forEach(enemy => enemy.element.remove());
                this.projectiles.forEach(projectile => projectile.element.remove());
                this.enemyProjectiles.forEach(projectile => projectile.element.remove());
                this.particles.forEach(particle => particle.element.remove());
                this.powerUps.forEach(powerUp => powerUp.element.remove());

                this.enemies = [];
                this.projectiles = [];
                this.enemyProjectiles = [];
                this.particles = [];
                this.powerUps = [];

                // Reset du joueur
                this.player.style.left = '50%';
                this.player.style.top = '85%';

                // Reset UI
                this.gameOver.classList.remove('show');
                document.getElementById('pauseBtn').textContent = 'Pause';

                this.updateUI();
            }

            gameOver() {
                this.gameState.gameRunning = false;

                // Afficher le game over
                document.getElementById('finalScore').textContent = this.gameState.score;
                document.getElementById('finalLevel').textContent = this.gameState.level;
                document.getElementById('finalEnemies').textContent = this.gameState.enemiesDestroyed;
                document.getElementById('finalScoreDisplay').textContent = this.gameState.score;

                this.gameOver.classList.add('show');
            }

            toggleMute() {
                // Fonctionnalité de mute (simplifiée)
                const muteBtn = document.getElementById('muteBtn');
                const isMuted = muteBtn.textContent === '🔇';

                muteBtn.textContent = isMuted ? '🔊' : '🔇';
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.game = new DOMInvaders();
        });

        // Fonctions globales
        function restartGame() {
            window.game.restartGame();
        }
    </script>
</body>
</html>
