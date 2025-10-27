# 📖 Partie 4 : Styles, classes et animations

## ⚡ Chapitre 4 : Animation avec requestAnimationFrame

### 🎯 Objectifs du chapitre
- Maîtriser requestAnimationFrame pour les animations fluides
- Comprendre le cycle de rendu du navigateur
- Implémenter des animations performantes
- Gérer la synchronisation et les boucles d'animation
- Optimiser les animations complexes

---

### 🌟 Introduction

`requestAnimationFrame` est l'API moderne pour créer des animations fluides et performantes. Elle synchronise les animations avec le cycle de rendu du navigateur, offrant des performances optimales et une meilleure expérience utilisateur.

### 🔄 Le cycle de rendu du navigateur

#### **Pipeline de rendu**
```
📥 Input Events (clavier, souris, tactile)
    ↓
🎯 JavaScript (requestAnimationFrame)
    ↓
📐 Layout (calcul des positions/dimensions)
    ↓
🎨 Paint (dessin des pixels)
    ↓
📤 Display (affichage à l'écran)
```

#### **Synchronisation avec le navigateur**
```javascript
// ✅ Synchronisé avec le rafraîchissement
function animate() {
    // Logique d'animation
    updateAnimation();

    // Prochaine frame
    requestAnimationFrame(animate);
}

// ❌ Non synchronisé (problèmes de performance)
setInterval(animate, 16); // 60fps approximatif
```

### 🎬 requestAnimationFrame API

#### **Syntaxe de base**
```javascript
// ✅ Animation de base
function animate(currentTime) {
    // currentTime = timestamp de la frame actuelle
    console.log('Frame time:', currentTime);

    // Logique d'animation
    element.style.transform = `translateX(${progress * 100}px)`;

    // Continuer l'animation
    requestAnimationFrame(animate);
}

// Démarrer l'animation
requestAnimationFrame(animate);
```

#### **Gestion du temps**
```javascript
// ✅ Animation basée sur le temps
let startTime = null;

function animate(currentTime) {
    if (!startTime) startTime = currentTime;

    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / 1000, 1); // 1 seconde

    // Animation basée sur le temps écoulé
    element.style.opacity = progress;
    element.style.transform = `scale(${1 + progress * 0.5})`;

    if (progress < 1) {
        requestAnimationFrame(animate);
    }
}
```

#### **Contrôle des animations**
```javascript
// ✅ Contrôle précis
class AnimationController {
    constructor() {
        this.animations = new Map();
        this.playing = true;
    }

    start(animationFunction) {
        const animate = (currentTime) => {
            if (this.playing) {
                animationFunction(currentTime);
                requestAnimationFrame(animate);
            }
        };
        requestAnimationFrame(animate);
    }

    pause() {
        this.playing = false;
    }

    resume() {
        this.playing = true;
        this.start(() => {}); // Redémarrer la boucle
    }

    stop() {
        this.playing = false;
        this.animations.clear();
    }
}
```

### 💡 Encadré : Avantages de requestAnimationFrame

| Avantage | requestAnimationFrame | setTimeout/setInterval |
|----------|----------------------|------------------------|
| **Synchronisation** | ✅ Cycle du navigateur | ❌ Timer approximatif |
| **Performance** | ✅ Optimisé GPU | ❌ CPU intensif |
| **Batterie** | ✅ Économie d'énergie | ❌ Consommation élevée |
| **Précision** | ✅ Timestamp précis | ❌ Dérive temporelle |
| **Pause** | ✅ Auto-pause (tab non visible) | ❌ Continue en arrière-plan |

### 🎯 Animations complexes

#### **Animation multi-objets**
```javascript
// ✅ Animation de plusieurs éléments
class MultiElementAnimation {
    constructor(elements) {
        this.elements = elements;
        this.animations = new Map();
        this.startTime = null;
    }

    animate(currentTime) {
        if (!this.startTime) this.startTime = currentTime;

        const elapsed = currentTime - this.startTime;

        this.elements.forEach((element, index) => {
            const delay = index * 100; // Décalage de 100ms
            const elementElapsed = elapsed - delay;

            if (elementElapsed >= 0) {
                const progress = Math.min(elementElapsed / 1000, 1);
                const easedProgress = this.easeInOut(progress);

                // Animation spécifique à chaque élément
                element.style.transform = `translateY(${easedProgress * 100}px)`;
                element.style.opacity = easedProgress;
            }
        });

        if (elapsed < 2000) { // Animation de 2 secondes
            requestAnimationFrame(this.animate.bind(this));
        }
    }

    easeInOut(t) {
        return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
    }
}
```

#### **Animation basée sur la physique**
```javascript
// ✅ Animation physique réaliste
class PhysicsAnimation {
    constructor(element) {
        this.element = element;
        this.position = { x: 0, y: 0 };
        this.velocity = { x: 0, y: 0 };
        this.acceleration = { x: 0, y: 0.5 }; // Gravité
        this.friction = 0.98;
        this.bounce = 0.8;
        this.ground = 400;
    }

    update(currentTime) {
        // Appliquer la gravité
        this.velocity.y += this.acceleration.y;

        // Appliquer la friction
        this.velocity.x *= this.friction;
        this.velocity.y *= this.friction;

        // Mettre à jour la position
        this.position.x += this.velocity.x;
        this.position.y += this.velocity.y;

        // Collision avec le sol
        if (this.position.y >= this.ground) {
            this.position.y = this.ground;
            this.velocity.y *= -this.bounce;
            this.velocity.x *= 0.9;
        }

        // Collision avec les bords
        if (this.position.x <= 0 || this.position.x >= window.innerWidth - 100) {
            this.velocity.x *= -this.bounce;
            this.position.x = Math.max(0, Math.min(this.position.x, window.innerWidth - 100));
        }

        // Appliquer au DOM
        this.element.style.transform = `translate(${this.position.x}px, ${this.position.y}px)`;
    }

    applyForce(force) {
        this.velocity.x += force.x;
        this.velocity.y += force.y;
    }
}

// Utilisation
const physics = new PhysicsAnimation(element);
element.addEventListener('click', () => {
    physics.applyForce({ x: (Math.random() - 0.5) * 20, y: -15 });
});
```

### 🔄 Boucles d'animation

#### **Animation loop principale**
```javascript
// ✅ Boucle d'animation principale
class AnimationLoop {
    constructor() {
        this.animations = new Set();
        this.lastTime = 0;
        this.fps = 0;
        this.frameCount = 0;
        this.fpsUpdateInterval = 1000;

        this.start();
    }

    start() {
        const animate = (currentTime) => {
            // Calcul du FPS
            this.frameCount++;
            if (currentTime - this.lastTime >= this.fpsUpdateInterval) {
                this.fps = Math.round((this.frameCount * 1000) / (currentTime - this.lastTime));
                this.frameCount = 0;
                this.lastTime = currentTime;
            }

            // Exécuter les animations
            this.animations.forEach(animation => {
                animation.update(currentTime);
            });

            requestAnimationFrame(animate);
        };

        requestAnimationFrame(animate);
    }

    addAnimation(animation) {
        this.animations.add(animation);
        return this;
    }

    removeAnimation(animation) {
        this.animations.delete(animation);
        return this;
    }

    getFPS() {
        return this.fps;
    }
}

// ✅ Animation avec callback
class CallbackAnimation {
    constructor(updateCallback, options = {}) {
        this.updateCallback = updateCallback;
        this.duration = options.duration || 1000;
        this.startTime = null;
        this.completed = false;
        this.onComplete = options.onComplete;
    }

    update(currentTime) {
        if (!this.startTime) this.startTime = currentTime;

        const elapsed = currentTime - this.startTime;
        const progress = Math.min(elapsed / this.duration, 1);

        this.updateCallback(progress, elapsed);

        if (progress >= 1 && !this.completed) {
            this.completed = true;
            if (this.onComplete) this.onComplete();
        }
    }
}
```

#### **Système de particules**
```javascript
// ✅ Animation de particules
class ParticleSystem {
    constructor(container) {
        this.container = container;
        this.particles = [];
        this.emitters = [];
        this.gravity = { x: 0, y: 0.1 };
        this.wind = { x: 0, y: 0 };
    }

    createParticle(x, y, options = {}) {
        const particle = document.createElement('div');
        particle.className = 'particle';
        particle.style.cssText = `
            position: absolute;
            width: ${options.size || 4}px;
            height: ${options.size || 4}px;
            background: ${options.color || '#ff0000'};
            border-radius: 50%;
            pointer-events: none;
            opacity: ${options.opacity || 1};
        `;

        const particleData = {
            element: particle,
            position: { x, y },
            velocity: {
                x: (Math.random() - 0.5) * (options.spreadX || 5),
                y: (Math.random() - 0.5) * (options.spreadY || 5)
            },
            life: options.life || 1000,
            created: Date.now(),
            size: options.size || 4,
            color: options.color || '#ff0000'
        };

        this.particles.push(particleData);
        this.container.appendChild(particle);

        return particleData;
    }

    update(currentTime) {
        // Mettre à jour chaque particule
        this.particles.forEach((particle, index) => {
            const age = currentTime - particle.created;

            // Appliquer les forces
            particle.velocity.x += this.gravity.x + this.wind.x;
            particle.velocity.y += this.gravity.y + this.wind.y;

            // Mettre à jour la position
            particle.position.x += particle.velocity.x;
            particle.position.y += particle.velocity.y;

            // Appliquer au DOM
            particle.element.style.transform = `translate(${particle.position.x}px, ${particle.position.y}px)`;

            // Fade out
            const lifeProgress = age / particle.life;
            particle.element.style.opacity = Math.max(0, 1 - lifeProgress);

            // Supprimer les particules mortes
            if (lifeProgress >= 1) {
                particle.element.remove();
                this.particles.splice(index, 1);
            }
        });

        // Mettre à jour les émetteurs
        this.emitters.forEach(emitter => {
            if (currentTime - emitter.lastEmit >= emitter.interval) {
                this.createParticle(emitter.x, emitter.y, emitter.options);
                emitter.lastEmit = currentTime;
            }
        });
    }

    createEmitter(x, y, options = {}) {
        const emitter = {
            x,
            y,
            interval: options.interval || 100,
            lastEmit: performance.now(),
            options: options
        };

        this.emitters.push(emitter);
        return emitter;
    }
}
```

### 🎯 Exemple pratique : Jeu d'animation

```html
<!DOCTYPE html>
<html>
<head>
    <title>Jeu d'Animation - requestAnimationFrame</title>
    <style>
        .game-container {
            width: 800px;
            height: 600px;
            margin: 20px auto;
            border: 2px solid #333;
            position: relative;
            background: linear-gradient(to bottom, #87CEEB, #98FB98);
            overflow: hidden;
        }

        .player {
            position: absolute;
            width: 50px;
            height: 50px;
            background: linear-gradient(45deg, #007bff, #0056b3);
            border-radius: 50%;
            transition: none;
            cursor: pointer;
            z-index: 10;
        }

        .enemy {
            position: absolute;
            width: 30px;
            height: 30px;
            background: linear-gradient(45deg, #dc3545, #c82333);
            border-radius: 50%;
            transition: none;
        }

        .projectile {
            position: absolute;
            width: 8px;
            height: 8px;
            background: #ffc107;
            border-radius: 50%;
            transition: none;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: #ff6b6b;
            border-radius: 50%;
            pointer-events: none;
        }

        .score {
            position: absolute;
            top: 10px;
            left: 10px;
            font-size: 24px;
            font-weight: bold;
            color: #333;
            text-shadow: 1px 1px 2px rgba(255,255,255,0.8);
        }

        .controls {
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 14px;
            color: #666;
        }

        .ui {
            position: absolute;
            bottom: 10px;
            left: 10px;
            right: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .health-bar {
            width: 200px;
            height: 20px;
            background: #e9ecef;
            border-radius: 10px;
            overflow: hidden;
        }

        .health-fill {
            height: 100%;
            background: linear-gradient(90deg, #28a745, #20c997);
            transition: width 0.2s ease;
        }

        .ammo-counter {
            font-size: 18px;
            font-weight: bold;
            color: #333;
        }

        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0,0,0,0.8);
            color: white;
            padding: 30px;
            border-radius: 10px;
            text-align: center;
            display: none;
        }

        .btn {
            padding: 10px 20px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin: 10px;
        }

        .btn:hover {
            background: #0056b3;
        }
    </style>
</head>
<body>
    <div class="game-container" id="gameContainer">
        <div class="score">Score: <span id="score">0</span></div>
        <div class="controls">
            <div>WASD: Déplacer</div>
            <div>Clic/Space: Tirer</div>
            <div>FPS: <span id="fps">0</span></div>
        </div>

        <div class="ui">
            <div class="health-bar">
                <div class="health-fill" id="healthFill"></div>
            </div>
            <div class="ammo-counter">Munitions: <span id="ammo">∞</span></div>
        </div>

        <div class="game-over" id="gameOver">
            <h2>Game Over!</h2>
            <p>Score final: <span id="finalScore">0</span></p>
            <p>Vague atteinte: <span id="finalWave">1</span></p>
            <button class="btn" onclick="restartGame()">Rejouer</button>
        </div>
    </div>

    <script>
        class AnimationGame {
            constructor() {
                this.container = document.getElementById('gameContainer');
                this.scoreElement = document.getElementById('score');
                this.fpsElement = document.getElementById('fps');
                this.healthFill = document.getElementById('healthFill');
                this.ammoElement = document.getElementById('ammo');
                this.gameOver = document.getElementById('gameOver');
                this.finalScore = document.getElementById('finalScore');
                this.finalWave = document.getElementById('finalWave');

                this.player = null;
                this.enemies = [];
                this.projectiles = [];
                this.particles = [];

                this.keys = {};
                this.mouse = { x: 0, y: 0 };

                this.gameState = {
                    score: 0,
                    health: 100,
                    ammo: Infinity,
                    wave: 1,
                    enemiesKilled: 0,
                    gameRunning: true
                };

                this.lastFrameTime = 0;
                this.frameCount = 0;
                this.fps = 0;

                this.init();
            }

            init() {
                this.createPlayer();
                this.setupEventListeners();
                this.startGameLoop();
                this.spawnEnemies();
            }

            createPlayer() {
                this.player = document.createElement('div');
                this.player.className = 'player';
                this.player.style.left = '375px'; // Centre horizontal
                this.player.style.top = '500px';  // Bas de l'écran

                this.container.appendChild(this.player);
            }

            setupEventListeners() {
                // Mouvement clavier
                document.addEventListener('keydown', (e) => {
                    this.keys[e.code] = true;

                    if (e.code === 'Space') {
                        e.preventDefault();
                        this.shoot();
                    }
                });

                document.addEventListener('keyup', (e) => {
                    this.keys[e.code] = false;
                });

                // Mouvement souris
                this.container.addEventListener('mousemove', (e) => {
                    const rect = this.container.getBoundingClientRect();
                    this.mouse.x = e.clientX - rect.left;
                    this.mouse.y = e.clientY - rect.top;
                });

                // Tir souris
                this.container.addEventListener('click', () => {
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
                        this.updateFPS();
                    }

                    // Update du jeu
                    this.update(currentTime);
                    this.render();

                    // Collision detection
                    this.checkCollisions();

                    // Spawn des ennemis
                    this.updateEnemySpawning(currentTime);

                    requestAnimationFrame(gameLoop);
                };

                requestAnimationFrame(gameLoop);
            }

            update(currentTime) {
                this.updatePlayer();
                this.updateEnemies(currentTime);
                this.updateProjectiles(currentTime);
                this.updateParticles(currentTime);
                this.updateUI();
            }

            updatePlayer() {
                const speed = 5;
                let moved = false;

                // Mouvement clavier (WASD)
                if (this.keys['KeyW'] || this.keys['ArrowUp']) {
                    this.movePlayer(0, -speed);
                    moved = true;
                }
                if (this.keys['KeyS'] || this.keys['ArrowDown']) {
                    this.movePlayer(0, speed);
                    moved = true;
                }
                if (this.keys['KeyA'] || this.keys['ArrowLeft']) {
                    this.movePlayer(-speed, 0);
                    moved = true;
                }
                if (this.keys['KeyD'] || this.keys['ArrowRight']) {
                    this.movePlayer(speed, 0);
                    moved = true;
                }

                // Mouvement souris (suivi du curseur)
                if (moved === false) {
                    const playerRect = this.player.getBoundingClientRect();
                    const playerCenterX = playerRect.left + playerRect.width / 2;
                    const playerCenterY = playerRect.top + playerRect.height / 2;

                    const deltaX = this.mouse.x - playerCenterX;
                    const deltaY = this.mouse.y - playerCenterY;

                    if (Math.abs(deltaX) > 10 || Math.abs(deltaY) > 10) {
                        this.movePlayer(deltaX * 0.1, deltaY * 0.1);
                    }
                }
            }

            movePlayer(deltaX, deltaY) {
                const rect = this.container.getBoundingClientRect();
                const currentLeft = parseFloat(this.player.style.left) || 375;
                const currentTop = parseFloat(this.player.style.top) || 500;

                let newLeft = currentLeft + deltaX;
                let newTop = currentTop + deltaY;

                // Limites du conteneur
                newLeft = Math.max(0, Math.min(newLeft, rect.width - 50));
                newTop = Math.max(0, Math.min(newTop, rect.height - 50));

                this.player.style.left = newLeft + 'px';
                this.player.style.top = newTop + 'px';
            }

            updateEnemies(currentTime) {
                this.enemies.forEach((enemy, index) => {
                    // Mouvement vers le joueur
                    const playerRect = this.player.getBoundingClientRect();
                    const enemyRect = enemy.element.getBoundingClientRect();

                    const deltaX = (playerRect.left - enemyRect.left) * 0.02;
                    const deltaY = (playerRect.top - enemyRect.top) * 0.02;

                    enemy.x += deltaX;
                    enemy.y += deltaY;

                    enemy.element.style.left = enemy.x + 'px';
                    enemy.element.style.top = enemy.y + 'px';

                    // Animation de flottement
                    const floatOffset = Math.sin(currentTime * 0.005 + index) * 5;
                    enemy.element.style.transform = `translateY(${floatOffset}px)`;
                });
            }

            updateProjectiles(currentTime) {
                this.projectiles.forEach((projectile, index) => {
                    projectile.x += projectile.velocity.x;
                    projectile.y += projectile.velocity.y;

                    projectile.element.style.left = projectile.x + 'px';
                    projectile.element.style.top = projectile.y + 'px';

                    // Supprimer si hors écran
                    if (projectile.x < 0 || projectile.x > 800 || projectile.y < 0 || projectile.y > 600) {
                        projectile.element.remove();
                        this.projectiles.splice(index, 1);
                    }
                });
            }

            updateParticles(currentTime) {
                this.particles.forEach((particle, index) => {
                    particle.x += particle.velocity.x;
                    particle.y += particle.velocity.y;
                    particle.life -= 16; // 60fps

                    particle.element.style.left = particle.x + 'px';
                    particle.element.style.top = particle.y + 'px';
                    particle.element.style.opacity = particle.life / 100;

                    if (particle.life <= 0) {
                        particle.element.remove();
                        this.particles.splice(index, 1);
                    }
                });
            }

            render() {
                // Le rendu est géré par les updates DOM directs
                // Pas de rendu séparé nécessaire avec requestAnimationFrame
            }

            checkCollisions() {
                // Collision projectiles vs ennemis
                this.projectiles.forEach((projectile, pIndex) => {
                    this.enemies.forEach((enemy, eIndex) => {
                        const distance = Math.sqrt(
                            Math.pow(projectile.x - enemy.x, 2) +
                            Math.pow(projectile.y - enemy.y, 2)
                        );

                        if (distance < 25) {
                            this.destroyEnemy(enemy, eIndex);
                            this.destroyProjectile(projectile, pIndex);
                            this.createExplosion(enemy.x, enemy.y);
                            this.gameState.score += 10;
                        }
                    });
                });

                // Collision joueur vs ennemis
                this.enemies.forEach((enemy) => {
                    const playerRect = this.player.getBoundingClientRect();
                    const enemyRect = enemy.element.getBoundingClientRect();

                    if (this.checkRectCollision(playerRect, enemyRect)) {
                        this.takeDamage(10);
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
                if (this.gameState.ammo <= 0) return;

                const playerRect = this.player.getBoundingClientRect();
                const startX = playerRect.left + 25;
                const startY = playerRect.top + 25;

                const targetX = this.mouse.x;
                const targetY = this.mouse.y;

                const deltaX = targetX - startX;
                const deltaY = targetY - startY;
                const distance = Math.sqrt(deltaX * deltaX + deltaY * deltaY);

                // Normaliser la direction
                const velocity = {
                    x: (deltaX / distance) * 10,
                    y: (deltaY / distance) * 10
                };

                this.createProjectile(startX, startY, velocity);
                this.gameState.ammo--;
            }

            createProjectile(x, y, velocity) {
                const projectile = document.createElement('div');
                projectile.className = 'projectile';
                projectile.style.left = x + 'px';
                projectile.style.top = y + 'px';

                this.container.appendChild(projectile);

                this.projectiles.push({
                    element: projectile,
                    x: x,
                    y: y,
                    velocity: velocity
                });
            }

            createExplosion(x, y) {
                for (let i = 0; i < 8; i++) {
                    const angle = (i / 8) * Math.PI * 2;
                    const speed = Math.random() * 5 + 2;

                    this.particles.push({
                        element: this.createParticle(x, y, '#ff6b6b'),
                        x: x,
                        y: y,
                        velocity: {
                            x: Math.cos(angle) * speed,
                            y: Math.sin(angle) * speed
                        },
                        life: 100
                    });
                }
            }

            createParticle(x, y, color) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = x + 'px';
                particle.style.top = y + 'px';
                particle.style.background = color;

                this.container.appendChild(particle);
                return particle;
            }

            spawnEnemies() {
                const enemyCount = Math.min(this.gameState.wave * 2, 10);

                for (let i = 0; i < enemyCount; i++) {
                    setTimeout(() => {
                        this.createEnemy();
                    }, i * 1000);
                }
            }

            createEnemy() {
                const enemy = document.createElement('div');
                enemy.className = 'enemy';

                const x = Math.random() * 700 + 50;
                const y = Math.random() * 200 + 50;

                enemy.style.left = x + 'px';
                enemy.style.top = y + 'px';

                this.container.appendChild(enemy);

                this.enemies.push({
                    element: enemy,
                    x: x,
                    y: y,
                    health: 1
                });
            }

            destroyEnemy(enemy, index) {
                enemy.element.remove();
                this.enemies.splice(index, 1);
                this.gameState.enemiesKilled++;
            }

            destroyProjectile(projectile, index) {
                projectile.element.remove();
                this.projectiles.splice(index, 1);
            }

            takeDamage(damage) {
                this.gameState.health -= damage;

                if (this.gameState.health <= 0) {
                    this.gameOver();
                } else {
                    // Flash rouge
                    this.player.style.background = '#dc3545';
                    setTimeout(() => {
                        this.player.style.background = 'linear-gradient(45deg, #007bff, #0056b3)';
                    }, 200);
                }

                this.updateUI();
            }

            gameOver() {
                this.gameState.gameRunning = false;
                this.finalScore.textContent = this.gameState.score;
                this.finalWave.textContent = this.gameState.wave;
                this.gameOver.style.display = 'block';
            }

            updateUI() {
                this.scoreElement.textContent = this.gameState.score;
                this.fpsElement.textContent = this.fps;
                this.ammoElement.textContent = this.gameState.ammo;
                this.healthFill.style.width = this.gameState.health + '%';
            }

            updateFPS() {
                this.fpsElement.textContent = this.fps;
            }

            updateEnemySpawning(currentTime) {
                // Augmenter la difficulté
                if (this.enemies.length === 0 && this.gameState.enemiesKilled > 0) {
                    this.gameState.wave++;
                    this.spawnEnemies();
                }
            }

            restartGame() {
                // Reset du jeu
                this.gameState = {
                    score: 0,
                    health: 100,
                    ammo: Infinity,
                    wave: 1,
                    enemiesKilled: 0,
                    gameRunning: true
                };

                // Nettoyer les éléments
                this.enemies.forEach(enemy => enemy.element.remove());
                this.projectiles.forEach(projectile => projectile.element.remove());
                this.particles.forEach(particle => particle.element.remove());

                this.enemies = [];
                this.projectiles = [];
                this.particles = [];

                // Reset UI
                this.gameOver.style.display = 'none';
                this.updateUI();

                // Recréer le joueur
                this.player.remove();
                this.createPlayer();

                // Redémarrer le spawn
                this.spawnEnemies();
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.game = new AnimationGame();
        });

        function restartGame() {
            window.game.restartGame();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 4.4.1

**Objectif :** Système d'animation par timeline

```javascript
// Créer un système de timeline d'animation
class TimelineAnimation {
    constructor() {
        this.tracks = new Map();
        this.currentTime = 0;
        this.duration = 0;
        this.playing = false;
        this.loop = false;
        this.onComplete = null;
        this.onUpdate = null;
    }

    // Ajouter une piste d'animation
    addTrack(name, keyframes, options = {}) {
        const track = {
            name,
            keyframes: this.sortKeyframes(keyframes),
            options,
            currentKeyframe: 0
        };

        this.tracks.set(name, track);
        this.updateDuration();

        return this;
    }

    sortKeyframes(keyframes) {
        return Object.entries(keyframes)
            .map(([time, properties]) => ({
                time: parseFloat(time),
                properties
            }))
            .sort((a, b) => a.time - b.time);
    }

    updateDuration() {
        let maxDuration = 0;

        for (const track of this.tracks.values()) {
            const lastKeyframe = track.keyframes[track.keyframes.length - 1];
            maxDuration = Math.max(maxDuration, lastKeyframe.time);
        }

        this.duration = maxDuration;
    }

    // Jouer la timeline
    play() {
        this.playing = true;
        this.currentTime = 0;

        const animate = (currentTime) => {
            if (!this.playing) return;

            const deltaTime = 16; // 60fps
            this.currentTime += deltaTime;

            // Mettre à jour toutes les pistes
            this.updateTracks();

            // Callback de mise à jour
            if (this.onUpdate) {
                this.onUpdate(this.currentTime, this.currentTime / this.duration);
            }

            // Vérifier la fin
            if (this.currentTime >= this.duration) {
                if (this.loop) {
                    this.currentTime = 0;
                    this.resetTracks();
                } else {
                    this.playing = false;
                    if (this.onComplete) {
                        this.onComplete();
                    }
                    return;
                }
            }

            requestAnimationFrame(animate);
        };

        requestAnimationFrame(animate);
        return this;
    }

    updateTracks() {
        for (const [trackName, track] of this.tracks) {
            this.updateTrack(track);
        }
    }

    updateTrack(track) {
        const element = track.options.element;
        if (!element) return;

        // Trouver les keyframes actuelles
        const currentKeyframes = this.getCurrentKeyframes(track);

        if (currentKeyframes.length === 1) {
            // Single keyframe
            Object.assign(element.style, currentKeyframes[0].properties);
        } else if (currentKeyframes.length === 2) {
            // Interpolation entre deux keyframes
            const [start, end] = currentKeyframes;
            const progress = (this.currentTime - start.time) / (end.time - start.time);

            const interpolatedStyles = this.interpolateStyles(
                start.properties,
                end.properties,
                progress
            );

            Object.assign(element.style, interpolatedStyles);
        }
    }

    getCurrentKeyframes(track) {
        const currentKeyframes = [];

        for (const keyframe of track.keyframes) {
            if (keyframe.time <= this.currentTime) {
                currentKeyframes.push(keyframe);
            } else {
                break;
            }
        }

        // Garder seulement les deux dernières keyframes pour l'interpolation
        return currentKeyframes.slice(-2);
    }

    interpolateStyles(from, to, progress) {
        const result = {};

        Object.keys(from).forEach(property => {
            if (to.hasOwnProperty(property)) {
                const fromValue = this.parseValue(from[property]);
                const toValue = this.parseValue(to[property]);

                if (fromValue.unit === toValue.unit) {
                    const interpolated = fromValue.value + (toValue.value - fromValue.value) * progress;
                    result[property] = interpolated + fromValue.unit;
                } else {
                    result[property] = progress < 0.5 ? from[property] : to[property];
                }
            }
        });

        return result;
    }

    parseValue(value) {
        const match = String(value).match(/^([\d.-]+)(.*)$/);
        return match ? { value: parseFloat(match[1]), unit: match[2] || '' } : { value: 0, unit: '' };
    }

    resetTracks() {
        for (const track of this.tracks.values()) {
            track.currentKeyframe = 0;
        }
    }

    pause() {
        this.playing = false;
        return this;
    }

    stop() {
        this.playing = false;
        this.currentTime = 0;
        this.resetTracks();
        return this;
    }

    seek(time) {
        this.currentTime = Math.max(0, Math.min(time, this.duration));
        this.updateTracks();
        return this;
    }

    // Configuration
    setLoop(loop) {
        this.loop = loop;
        return this;
    }

    setOnComplete(callback) {
        this.onComplete = callback;
        return this;
    }

    setOnUpdate(callback) {
        this.onUpdate = callback;
        return this;
    }

    // Utilitaires
    getProgress() {
        return this.duration > 0 ? this.currentTime / this.duration : 0;
    }

    getDuration() {
        return this.duration;
    }

    isPlaying() {
        return this.playing;
    }
}

// Utilisation
const timeline = new TimelineAnimation();

// Ajouter des pistes
timeline
    .addTrack('position', {
        '0': { left: '0px', top: '0px' },
        '1000': { left: '200px', top: '100px' },
        '2000': { left: '100px', top: '200px' }
    }, { element: element1 })
    .addTrack('opacity', {
        '0': { opacity: '0' },
        '500': { opacity: '1' },
        '1500': { opacity: '0.5' },
        '2000': { opacity: '0' }
    }, { element: element2 })
    .addTrack('scale', {
        '0': { transform: 'scale(1)' },
        '1000': { transform: 'scale(1.5)' },
        '2000': { transform: 'scale(1)' }
    }, { element: element3 });

// Configuration
timeline
    .setLoop(true)
    .setOnUpdate((currentTime, progress) => {
        console.log(`Progress: ${(progress * 100).toFixed(1)}%`);
    })
    .setOnComplete(() => {
        console.log('Animation terminée');
    });

// Contrôle
timeline.play();
setTimeout(() => timeline.pause(), 1000);
setTimeout(() => timeline.play(), 2000);
```

### ✅ Bonnes pratiques avec requestAnimationFrame

#### ✓ **Animation fluide**
```javascript
// ✅ Animation 60fps
let lastTime = 0;

function animate(currentTime) {
    const deltaTime = currentTime - lastTime;
    lastTime = currentTime;

    // Animation basée sur le temps réel
    updateAnimation(deltaTime);

    requestAnimationFrame(animate);
}

// ✅ Gestion des performances
function updateAnimation(deltaTime) {
    // Adapter la vitesse selon les performances
    const speed = Math.min(deltaTime / 16.67, 2); // Max 2x speed

    element.style.transform = `translateX(${position * speed}px)`;
}
```

#### ✓ **Pause automatique**
```javascript
// ✅ Pause quand l'onglet n'est pas visible
document.addEventListener('visibilitychange', function() {
    if (document.hidden) {
        // Pause des animations
        cancelAnimationFrame(animationId);
    } else {
        // Reprise des animations
        animationId = requestAnimationFrame(animate);
    }
});
```

#### ✓ **Optimisation mémoire**
```javascript
// ✅ Nettoyage des animations
class AnimationManager {
    constructor() {
        this.animations = new Map();
        this.cleanupInterval = setInterval(() => {
            this.cleanupFinishedAnimations();
        }, 1000);
    }

    addAnimation(id, animationFunction) {
        this.animations.set(id, {
            function: animationFunction,
            startTime: performance.now(),
            active: true
        });

        const animate = () => {
            const animation = this.animations.get(id);
            if (animation && animation.active) {
                if (animationFunction()) {
                    requestAnimationFrame(animate);
                } else {
                    animation.active = false;
                }
            }
        };

        requestAnimationFrame(animate);
    }

    cleanupFinishedAnimations() {
        for (const [id, animation] of this.animations) {
            if (!animation.active) {
                this.animations.delete(id);
            }
        }
    }

    destroy() {
        clearInterval(this.cleanupInterval);
        this.animations.clear();
    }
}
```

#### ✓ **Synchronisation multi-animations**
```javascript
// ✅ Synchronisation précise
class SynchronizedAnimation {
    constructor() {
        this.startTime = null;
        this.animations = [];
    }

    addAnimation(element, keyframes, options = {}) {
        this.animations.push({
            element,
            keyframes,
            options
        });
        return this;
    }

    play() {
        this.startTime = performance.now();

        const animate = (currentTime) => {
            const elapsed = currentTime - this.startTime;

            this.animations.forEach(({ element, keyframes, options }) => {
                const progress = Math.min(elapsed / options.duration, 1);
                const styles = this.interpolateKeyframes(keyframes, progress);
                Object.assign(element.style, styles);
            });

            if (elapsed < this.animations[0].options.duration) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
    }
}
```

### 📊 Performance : requestAnimationFrame vs Alternatives

| Méthode | Performance | Usage | Recommandation |
|---------|-------------|-------|----------------|
| **requestAnimationFrame** | ⭐⭐⭐⭐⭐ | Animations fluides | Standard |
| **CSS Animations** | ⭐⭐⭐⭐⭐ | Animations simples | Préférable |
| **setTimeout (16ms)** | ⭐⭐⭐ | Animations basiques | Éviter |
| **setInterval (16ms)** | ⭐⭐ | Animations répétitives | Éviter |

### 🔧 Animation avancée

#### **Animation basée sur la courbe**
```javascript
// ✅ Animation avec courbe personnalisée
class CurveAnimation {
    constructor(element, curveFunction) {
        this.element = element;
        this.curveFunction = curveFunction;
        this.duration = 1000;
        this.startValue = 0;
        this.endValue = 100;
    }

    animate() {
        const startTime = performance.now();

        const animate = (currentTime) => {
            const elapsed = currentTime - startTime;
            const progress = Math.min(elapsed / this.duration, 1);

            // Appliquer la courbe personnalisée
            const curvedProgress = this.curveFunction(progress);
            const value = this.startValue + (this.endValue - this.startValue) * curvedProgress;

            this.element.style.transform = `translateX(${value}px)`;

            if (progress < 1) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
    }
}

// Courbes personnalisées
const curves = {
    bounce: t => {
        const n1 = 7.5625;
        const d1 = 2.75;
        if (t < 1 / d1) return n1 * t * t;
        if (t < 2 / d1) return n1 * (t -= 1.5 / d1) * t + 0.75;
        if (t < 2.5 / d1) return n1 * (t -= 2.25 / d1) * t + 0.9375;
        return n1 * (t -= 2.625 / d1) * t + 0.984375;
    },

    elastic: t => {
        const c4 = (2 * Math.PI) / 3;
        return t === 0 ? 0 : t === 1 ? 1 : -Math.pow(2, -10 * t) * Math.sin((t * 10 - 0.75) * c4) + 1;
    }
};

// Utilisation
const animation = new CurveAnimation(element, curves.bounce);
animation.animate();
```

#### **Animation morphing SVG**
```javascript
// ✅ Animation SVG avec requestAnimationFrame
class SVGAnimation {
    constructor(svgElement) {
        this.svg = svgElement;
        this.paths = new Map();
    }

    morphPath(pathElement, fromPath, toPath, duration = 1000) {
        const animation = {
            element: pathElement,
            from: this.parsePath(fromPath),
            to: this.parsePath(toPath),
            duration,
            startTime: null,
            completed: false
        };

        const animate = (currentTime) => {
            if (!animation.startTime) animation.startTime = currentTime;

            const elapsed = currentTime - animation.startTime;
            const progress = Math.min(elapsed / duration, 1);

            const currentPath = this.interpolatePath(animation.from, animation.to, progress);
            animation.element.setAttribute('d', currentPath);

            if (progress < 1) {
                requestAnimationFrame(animate);
            } else {
                animation.completed = true;
            }
        };

        requestAnimationFrame(animate);
    }

    parsePath(pathData) {
        // Parser SVG path (simplifié)
        return pathData;
    }

    interpolatePath(from, to, progress) {
        // Interpolation de path SVG (simplifiée)
        return from; // Implémentation complète nécessaire
    }
}
```

### 🎓 Exercice avancé : Animation Engine

```javascript
// Créer un moteur d'animation complet
class AnimationEngine {
    constructor() {
        this.tweens = new Map();
        this.timelines = new Map();
        this.particles = new Map();
        this.interpolators = new Map();
        this.currentTime = 0;
        this.playing = false;
        this.fps = 0;
        this.frameCount = 0;
        this.lastFrameTime = 0;
    }

    // Tweening
    tween(element, from, to, options = {}) {
        const tweenId = Math.random().toString(36).substr(2, 9);

        const tween = {
            id: tweenId,
            element,
            from: { ...from },
            to: { ...to },
            duration: options.duration || 1000,
            easing: options.easing || 'easeOut',
            delay: options.delay || 0,
            startTime: performance.now() + (options.delay || 0),
            onComplete: options.onComplete,
            onUpdate: options.onUpdate,
            completed: false
        };

        this.tweens.set(tweenId, tween);
        this.startEngine();

        return tweenId;
    }

    // Timeline
    createTimeline() {
        const timelineId = Math.random().toString(36).substr(2, 9);

        const timeline = {
            id: timelineId,
            tracks: new Map(),
            duration: 0,
            currentTime: 0,
            playing: false,
            loop: false
        };

        this.timelines.set(timelineId, timeline);
        return new Timeline(this, timeline);
    }

    // Particules
    createParticleSystem(container, options = {}) {
        const systemId = Math.random().toString(36).substr(2, 9);

        const system = new ParticleSystem(container, options);
        this.particles.set(systemId, system);

        return systemId;
    }

    // Moteur principal
    startEngine() {
        if (this.playing) return;

        this.playing = true;

        const animate = (currentTime) => {
            this.currentTime = currentTime;

            // Calcul du FPS
            this.frameCount++;
            if (currentTime - this.lastFrameTime >= 1000) {
                this.fps = this.frameCount;
                this.frameCount = 0;
                this.lastFrameTime = currentTime;
            }

            // Update des tweens
            this.updateTweens(currentTime);

            // Update des timelines
            this.updateTimelines(currentTime);

            // Update des systèmes de particules
            this.updateParticleSystems(currentTime);

            // Continuer si nécessaire
            if (this.tweens.size > 0 || this.timelines.size > 0 || this.particles.size > 0) {
                requestAnimationFrame(animate);
            } else {
                this.playing = false;
            }
        };

        requestAnimationFrame(animate);
    }

    updateTweens(currentTime) {
        for (const [id, tween] of this.tweens) {
            if (tween.completed) continue;

            if (currentTime >= tween.startTime) {
                const elapsed = currentTime - tween.startTime;
                const progress = Math.min(elapsed / tween.duration, 1);

                const easedProgress = this.applyEasing(progress, tween.easing);
                const currentValues = this.interpolateValues(tween.from, tween.to, easedProgress);

                Object.assign(tween.element.style, currentValues);

                if (tween.onUpdate) {
                    tween.onUpdate(progress, currentValues);
                }

                if (progress >= 1) {
                    tween.completed = true;

                    if (tween.onComplete) {
                        tween.onComplete();
                    }
                }
            }
        }

        // Nettoyer les tweens terminés
        for (const [id, tween] of this.tweens) {
            if (tween.completed) {
                this.tweens.delete(id);
            }
        }
    }

    updateTimelines(currentTime) {
        for (const timeline of this.timelines.values()) {
            if (timeline.playing) {
                timeline.currentTime = currentTime - timeline.startTime;

                // Update des tracks
                for (const track of timeline.tracks.values()) {
                    this.updateTimelineTrack(track, timeline.currentTime);
                }

                // Vérifier la fin
                if (timeline.currentTime >= timeline.duration) {
                    if (timeline.loop) {
                        timeline.currentTime = 0;
                        timeline.startTime = currentTime;
                    } else {
                        timeline.playing = false;
                    }
                }
            }
        }
    }

    updateTimelineTrack(track, currentTime) {
        const keyframes = track.keyframes;
        const element = track.element;

        // Trouver les keyframes actuelles
        let currentKeyframes = [];

        for (const keyframe of keyframes) {
            if (keyframe.time <= currentTime) {
                currentKeyframes.push(keyframe);
            }
        }

        currentKeyframes = currentKeyframes.slice(-2); // Dernières 2 keyframes

        if (currentKeyframes.length === 1) {
            Object.assign(element.style, currentKeyframes[0].styles);
        } else if (currentKeyframes.length === 2) {
            const progress = (currentTime - currentKeyframes[0].time) /
                           (currentKeyframes[1].time - currentKeyframes[0].time);

            const interpolated = this.interpolateValues(
                currentKeyframes[0].styles,
                currentKeyframes[1].styles,
                progress
            );

            Object.assign(element.style, interpolated);
        }
    }

    updateParticleSystems(currentTime) {
        for (const system of this.particles.values()) {
            system.update(currentTime);
        }
    }

    // Utilitaires
    applyEasing(progress, easingName) {
        const easings = {
            linear: t => t,
            easeIn: t => t * t,
            easeOut: t => t * (2 - t),
            easeInOut: t => t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t,
            bounce: this.bounceEasing,
            elastic: this.elasticEasing
        };

        return easings[easingName] ? easings[easingName](progress) : progress;
    }

    bounceEasing(t) {
        const n1 = 7.5625;
        const d1 = 2.75;
        if (t < 1 / d1) return n1 * t * t;
        if (t < 2 / d1) return n1 * (t -= 1.5 / d1) * t + 0.75;
        if (t < 2.5 / d1) return n1 * (t -= 2.25 / d1) * t + 0.9375;
        return n1 * (t -= 2.625 / d1) * t + 0.984375;
    }

    elasticEasing(t) {
        const c4 = (2 * Math.PI) / 3;
        return t === 0 ? 0 : t === 1 ? 1 : -Math.pow(2, -10 * t) * Math.sin((t * 10 - 0.75) * c4) + 1;
    }

    interpolateValues(from, to, progress) {
        const result = {};

        Object.keys(from).forEach(property => {
            if (to.hasOwnProperty(property)) {
                const fromValue = this.parseValue(from[property]);
                const toValue = this.parseValue(to[property]);

                if (fromValue.unit === toValue.unit) {
                    const interpolated = fromValue.value + (toValue.value - fromValue.value) * progress;
                    result[property] = interpolated + fromValue.unit;
                } else {
                    result[property] = progress < 0.5 ? from[property] : to[property];
                }
            }
        });

        return result;
    }

    parseValue(value) {
        const match = String(value).match(/^([\d.-]+)(.*)$/);
        return match ? { value: parseFloat(match[1]), unit: match[2] || '' } : { value: 0, unit: '' };
    }

    // Contrôle
    pause() {
        this.playing = false;
        return this;
    }

    resume() {
        this.playing = true;
        this.startEngine();
        return this;
    }

    stop() {
        this.playing = false;
        this.tweens.clear();
        this.timelines.clear();
        this.particles.clear();
        return this;
    }

    // Métriques
    getMetrics() {
        return {
            fps: this.fps,
            activeTweens: this.tweens.size,
            activeTimelines: this.timelines.size,
            activeParticles: this.particles.size,
            totalAnimations: this.tweens.size + this.timelines.size + this.particles.size
        };
    }
}

class Timeline {
    constructor(engine, timeline) {
        this.engine = engine;
        this.timeline = timeline;
    }

    addTrack(element, keyframes, options = {}) {
        const track = {
            element,
            keyframes: Object.entries(keyframes).map(([time, styles]) => ({
                time: parseFloat(time),
                styles
            })).sort((a, b) => a.time - b.time),
            options
        };

        this.timeline.tracks.set(element, track);
        this.updateDuration();

        return this;
    }

    updateDuration() {
        let maxTime = 0;

        for (const track of this.timeline.tracks.values()) {
            const lastKeyframe = track.keyframes[track.keyframes.length - 1];
            maxTime = Math.max(maxTime, lastKeyframe.time);
        }

        this.timeline.duration = maxTime;
    }

    play() {
        this.timeline.playing = true;
        this.timeline.startTime = performance.now();
        this.timeline.currentTime = 0;

        this.engine.startEngine();
        return this;
    }

    pause() {
        this.timeline.playing = false;
        return this;
    }

    stop() {
        this.timeline.playing = false;
        this.timeline.currentTime = 0;
        return this;
    }

    setLoop(loop) {
        this.timeline.loop = loop;
        return this;
    }
}

// Utilisation
const engine = new AnimationEngine();

// Tween simple
engine.tween(element, {
    opacity: 0,
    transform: 'scale(0.8)'
}, {
    opacity: 1,
    transform: 'scale(1)'
}, {
    duration: 500,
    easing: 'easeOut'
});

// Timeline complexe
const timeline = engine.createTimeline();
timeline
    .addTrack(element1, {
        0: { opacity: 0, transform: 'translateX(-100px)' },
        500: { opacity: 1, transform: 'translateX(0)' },
        1000: { opacity: 1, transform: 'translateX(100px)' }
    })
    .addTrack(element2, {
        0: { opacity: 0 },
        300: { opacity: 1 },
        800: { opacity: 0 }
    });

timeline.play();
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages de requestAnimationFrame ?
2. Comment synchroniser plusieurs animations ?
3. Quand utiliser les animations CSS vs JavaScript ?
4. Comment optimiser les performances d'animation ?
5. Quelles sont les bonnes pratiques pour les boucles d'animation ?

**Exercice :** Créez un système d'animation qui s'adapte automatiquement au taux de rafraîchissement du navigateur.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **requestAnimationFrame** : Synchronisation avec le navigateur
- ✅ **Performance** : 60fps, hardware acceleration, optimisations
- ✅ **Contrôle** : Pause, reprise, synchronisation multi-animations
- ✅ **Types** : Tweens, timelines, particules, physique
- ✅ **Easing** : Fonctions personnalisées, courbes de Bézier
- ✅ **Métriques** : FPS, performance monitoring

**Vocabulaire :**
- **requestAnimationFrame** : API d'animation synchronisée
- **Tweening** : Interpolation entre deux valeurs
- **Timeline** : Séquence d'animations
- **Easing** : Fonction de courbe d'animation
- **Hardware Acceleration** : Accélération GPU

### 🚀 Prochain chapitre

Le [Chapitre 5](chapitre5-effets.md) explore la création d'effets visuels avancés avec le DOM.

---

**📚 Référence :** [MDN requestAnimationFrame](https://developer.mozilla.org/fr/docs/Web/API/window/requestAnimationFrame)
