# 📖 Partie 3 : Les événements

## 🖱️ Chapitre 4 : Événements clavier, souris, et personnalisés

### 🎯 Objectifs du chapitre
- Maîtriser les événements souris et clavier
- Comprendre les événements tactiles et gestures
- Créer des événements personnalisés
- Gérer les raccourcis clavier
- Implémenter des interactions complexes

---

### 🌟 Introduction

Les événements souris et clavier sont les principaux moyens d'interaction utilisateur. Comprendre leurs propriétés et leur comportement permet de créer des interfaces responsives et accessibles. Les événements personnalisés ajoutent une couche d'abstraction puissante pour l'architecture applicative.

### 🖱️ Événements souris

#### **Événements de base**
```javascript
// ✅ Clics
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('contextmenu', handler); // Clic droit

// ✅ Mouvement et pression
element.addEventListener('mousedown', handler);  // Bouton pressé
element.addEventListener('mouseup', handler);    // Bouton relâché
element.addEventListener('mousemove', handler);  // Mouvement

// ✅ Entrée et sortie
element.addEventListener('mouseenter', handler); // Entrée (pas de bubble)
element.addEventListener('mouseleave', handler); // Sortie (pas de bubble)
element.addEventListener('mouseover', handler);  // Entrée (bubble)
element.addEventListener('mouseout', handler);   // Sortie (bubble)
```

#### **Propriétés des événements souris**
```javascript
element.addEventListener('click', function(e) {
    console.log('Position viewport:', e.clientX, e.clientY);
    console.log('Position document:', e.pageX, e.pageY);
    console.log('Position écran:', e.screenX, e.screenY);
    console.log('Bouton:', e.button); // 0=gauche, 1=milieu, 2=droit
    console.log('Boutons:', e.buttons); // État de tous les boutons
    console.log('Modificateurs:', {
        ctrl: e.ctrlKey,
        shift: e.shiftKey,
        alt: e.altKey,
        meta: e.metaKey
    });
    console.log('Cible:', e.target);
    console.log('Related target:', e.relatedTarget); // Pour mouseover/out
});
```

#### **Drag and Drop**
```javascript
// ✅ Drag and drop complet
class DragAndDrop {
    constructor(element) {
        this.element = element;
        this.isDragging = false;
        this.init();
    }

    init() {
        this.element.draggable = true;

        this.element.addEventListener('dragstart', this.handleDragStart.bind(this));
        this.element.addEventListener('dragend', this.handleDragEnd.bind(this));

        // Zones de drop
        document.addEventListener('dragover', this.handleDragOver.bind(this));
        document.addEventListener('drop', this.handleDrop.bind(this));
    }

    handleDragStart(e) {
        this.isDragging = true;
        e.dataTransfer.setData('text/plain', e.target.id);
        e.target.style.opacity = '0.5';
    }

    handleDragEnd(e) {
        this.isDragging = false;
        e.target.style.opacity = '1';
    }

    handleDragOver(e) {
        e.preventDefault(); // Permettre le drop
    }

    handleDrop(e) {
        e.preventDefault();
        const data = e.dataTransfer.getData('text/plain');
        const draggedElement = document.getElementById(data);

        if (draggedElement) {
            e.target.appendChild(draggedElement);
        }
    }
}
```

### ⌨️ Événements clavier

#### **Types d'événements**
```javascript
// ✅ Événements de frappe
element.addEventListener('keydown', handler);   // Touche pressée
element.addEventListener('keyup', handler);     // Touche relâchée
element.addEventListener('keypress', handler);  // Caractère (obsolète)

// ✅ Événements de composition
element.addEventListener('input', handler);     // Valeur modifiée
element.addEventListener('beforeinput', handler); // Avant modification
```

#### **Propriétés des événements clavier**
```javascript
element.addEventListener('keydown', function(e) {
    console.log('Touche:', e.key);              // 'a', 'Enter', 'ArrowUp'
    console.log('Code:', e.code);               // 'KeyA', 'Enter', 'ArrowUp'
    console.log('Char:', e.charCode);           // Code caractère (keypress)
    console.log('KeyCode:', e.keyCode);         // Code touche (obsolète)
    console.log('Location:', e.location);       // 0=standard, 1=gauche, 2=droite
    console.log('Répétition:', e.repeat);       // Touche maintenue
    console.log('Modificateurs:', {
        ctrl: e.ctrlKey,
        shift: e.shiftKey,
        alt: e.altKey,
        meta: e.metaKey
    });
});
```

#### **Raccourcis clavier**
```javascript
// ✅ Système de raccourcis
class KeyboardShortcuts {
    constructor() {
        this.shortcuts = new Map();
        this.init();
    }

    init() {
        document.addEventListener('keydown', this.handleKeydown.bind(this));
    }

    register(keys, handler, description = '') {
        const keyCombo = this.normalizeKeys(keys);
        this.shortcuts.set(keyCombo, { handler, description });
        return this;
    }

    normalizeKeys(keys) {
        if (typeof keys === 'string') {
            return keys.toLowerCase();
        }

        if (Array.isArray(keys)) {
            return keys.map(k => k.toLowerCase()).sort().join('+');
        }

        return keys;
    }

    handleKeydown(e) {
        const pressedKeys = [];

        if (e.ctrlKey || e.metaKey) pressedKeys.push('ctrl');
        if (e.shiftKey) pressedKeys.push('shift');
        if (e.altKey) pressedKeys.push('alt');
        if (e.metaKey) pressedKeys.push('meta');

        pressedKeys.push(e.key.toLowerCase());

        const keyCombo = pressedKeys.sort().join('+');

        const shortcut = this.shortcuts.get(keyCombo);
        if (shortcut) {
            e.preventDefault();
            shortcut.handler(e);
        }
    }

    getHelp() {
        const help = [];
        for (const [keys, { description }] of this.shortcuts) {
            help.push(`${keys}: ${description}`);
        }
        return help.join('\n');
    }
}

// Utilisation
const shortcuts = new KeyboardShortcuts();
shortcuts
    .register(['ctrl', 's'], () => console.log('Sauvegarder'), 'Sauvegarder')
    .register(['ctrl', 'o'], () => console.log('Ouvrir'), 'Ouvrir fichier')
    .register(['ctrl', 'z'], () => console.log('Annuler'), 'Annuler')
    .register(['f1'], () => console.log('Aide'), 'Afficher l\'aide');
```

### 📱 Événements tactiles et gestures

#### **Événements tactiles**
```javascript
// ✅ Touch events
element.addEventListener('touchstart', handler, { passive: true });
element.addEventListener('touchmove', handler, { passive: true });
element.addEventListener('touchend', handler);
element.addEventListener('touchcancel', handler);

// ✅ Propriétés des touch events
element.addEventListener('touchstart', function(e) {
    const touches = e.touches;        // Touches actives
    const targetTouches = e.targetTouches; // Touches sur l'élément
    const changedTouches = e.changedTouches; // Touches modifiées

    for (const touch of touches) {
        console.log('Touch:', {
            identifier: touch.identifier,
            clientX: touch.clientX,
            clientY: touch.clientY,
            radiusX: touch.radiusX,
            radiusY: touch.radiusY,
            force: touch.force // Pression (si supportée)
        });
    }
});
```

#### **Gestures et Pointer Events**
```javascript
// ✅ Pointer Events (unifiés souris/touch/stylet)
element.addEventListener('pointerdown', handler);
element.addEventListener('pointermove', handler);
element.addEventListener('pointerup', handler);
element.addEventListener('pointercancel', handler);

// ✅ Gesture Events (si supporté)
element.addEventListener('gesturestart', handler);
element.addEventListener('gesturechange', handler);
element.addEventListener('gestureend', handler);
```

### 🎯 Exemple pratique : Interface interactive

```html
<!DOCTYPE html>
<html>
<head>
    <title>Interface Interactive - Événements</title>
    <style>
        .interactive-app { max-width: 800px; margin: 20px auto; padding: 20px; }
        .controls { margin-bottom: 20px; padding: 15px; background: #f8f9fa; border-radius: 8px; }
        .control-group { margin-bottom: 10px; }
        .control-group label { display: inline-block; width: 150px; }
        .btn { padding: 8px 16px; margin: 5px; border: none; border-radius: 4px; cursor: pointer; }
        .btn-primary { background: #007bff; color: white; }
        .btn-secondary { background: #6c757d; color: white; }
        .btn-danger { background: #dc3545; color: white; }
        .canvas-area { width: 100%; height: 400px; border: 2px dashed #ccc; position: relative; background: #fafafa; }
        .shape { position: absolute; border: 1px solid #333; background: rgba(0,123,255,0.3); cursor: move; }
        .shape.circle { border-radius: 50%; }
        .shape.selected { border-color: #dc3545; background: rgba(220,53,69,0.3); }
        .event-log { max-height: 200px; overflow-y: auto; background: #f8f9fa; padding: 10px; border: 1px solid #dee2e6; font-family: monospace; font-size: 12px; }
        .log-entry { margin: 2px 0; padding: 2px; border-left: 3px solid #007bff; }
        .log-entry.mouse { border-color: #28a745; }
        .log-entry.keyboard { border-color: #ffc107; }
        .log-entry.touch { border-color: #dc3545; }
        .log-entry.custom { border-color: #6f42c1; }
        .stats { margin-top: 20px; padding: 15px; background: #e9ecef; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="interactive-app">
        <h1>Interface Interactive</h1>

        <div class="controls">
            <div class="control-group">
                <label>Formes:</label>
                <button class="btn btn-primary" onclick="addShape('square')">Carré</button>
                <button class="btn btn-primary" onclick="addShape('circle')">Cercle</button>
                <button class="btn btn-danger" onclick="clearShapes()">Effacer</button>
            </div>

            <div class="control-group">
                <label>Événements:</label>
                <button class="btn btn-secondary" onclick="toggleEvent('mouse')">Souris</button>
                <button class="btn btn-secondary" onclick="toggleEvent('keyboard')">Clavier</button>
                <button class="btn btn-secondary" onclick="toggleEvent('touch')">Tactile</button>
                <button class="btn btn-secondary" onclick="toggleEvent('custom')">Custom</button>
            </div>

            <div class="control-group">
                <label>Raccourcis:</label>
                <span>Ctrl+S: Sauvegarder, Ctrl+Z: Annuler, Échap: Désélectionner</span>
            </div>
        </div>

        <div class="canvas-area" id="canvas">
            <div class="shape circle" style="left: 50px; top: 50px; width: 80px; height: 80px;">1</div>
            <div class="shape square" style="left: 200px; top: 100px; width: 60px; height: 60px;">2</div>
        </div>

        <div class="stats" id="stats">
            <div>Formes: <span id="shapeCount">2</span></div>
            <div>Événements: <span id="eventCount">0</span></div>
            <div>Dernier: <span id="lastEvent">Aucun</span></div>
        </div>

        <div class="event-log" id="eventLog"></div>
    </div>

    <script>
        class InteractiveApp {
            constructor() {
                this.canvas = document.getElementById('canvas');
                this.eventLog = document.getElementById('eventLog');
                this.stats = {
                    shapeCount: document.getElementById('shapeCount'),
                    eventCount: document.getElementById('eventCount'),
                    lastEvent: document.getElementById('lastEvent')
                };

                this.shapes = [];
                this.selectedShape = null;
                this.eventCount = 0;
                this.activeEvents = new Set(['mouse', 'keyboard', 'touch', 'custom']);

                this.shortcuts = new KeyboardShortcuts();
                this.eventManager = new EventManager();

                this.init();
            }

            init() {
                // Configuration des raccourcis
                this.shortcuts
                    .register(['ctrl', 's'], this.save.bind(this), 'Sauvegarder')
                    .register(['ctrl', 'z'], this.undo.bind(this), 'Annuler')
                    .register('escape', this.deselect.bind(this), 'Désélectionner')
                    .register('delete', this.deleteSelected.bind(this), 'Supprimer');

                // Configuration des événements
                this.setupMouseEvents();
                this.setupKeyboardEvents();
                this.setupTouchEvents();
                this.setupCustomEvents();

                // Initialisation des formes existantes
                this.initializeShapes();
                this.updateStats();
            }

            setupMouseEvents() {
                this.canvas.addEventListener('click', (e) => {
                    if (this.activeEvents.has('mouse')) {
                        this.logEvent('mouse', 'click', e);
                        this.handleCanvasClick(e);
                    }
                });

                this.canvas.addEventListener('contextmenu', (e) => {
                    if (this.activeEvents.has('mouse')) {
                        e.preventDefault();
                        this.logEvent('mouse', 'contextmenu', e);
                    }
                });
            }

            setupKeyboardEvents() {
                document.addEventListener('keydown', (e) => {
                    if (this.activeEvents.has('keyboard')) {
                        this.logEvent('keyboard', 'keydown', e);
                    }
                });

                document.addEventListener('keyup', (e) => {
                    if (this.activeEvents.has('keyboard')) {
                        this.logEvent('keyboard', 'keyup', e);
                    }
                });
            }

            setupTouchEvents() {
                this.canvas.addEventListener('touchstart', (e) => {
                    if (this.activeEvents.has('touch')) {
                        this.logEvent('touch', 'touchstart', e);
                    }
                }, { passive: true });

                this.canvas.addEventListener('touchmove', (e) => {
                    if (this.activeEvents.has('touch')) {
                        this.logEvent('touch', 'touchmove', e);
                    }
                }, { passive: true });
            }

            setupCustomEvents() {
                // Événements personnalisés
                this.canvas.addEventListener('shape:created', (e) => {
                    if (this.activeEvents.has('custom')) {
                        this.logEvent('custom', 'shape:created', e);
                    }
                });

                this.canvas.addEventListener('shape:selected', (e) => {
                    if (this.activeEvents.has('custom')) {
                        this.logEvent('custom', 'shape:selected', e);
                    }
                });
            }

            addShape(type) {
                const shape = document.createElement('div');
                shape.className = `shape ${type}`;
                shape.style.left = Math.random() * 300 + 'px';
                shape.style.top = Math.random() * 200 + 'px';
                shape.style.width = Math.random() * 80 + 40 + 'px';
                shape.style.height = Math.random() * 80 + 40 + 'px';
                shape.textContent = this.shapes.length + 1;

                shape.addEventListener('mousedown', this.handleShapeMouseDown.bind(this));

                this.canvas.appendChild(shape);
                this.shapes.push(shape);
                this.updateStats();

                // Émettre un événement personnalisé
                this.canvas.dispatchEvent(new CustomEvent('shape:created', {
                    detail: { shape, type, count: this.shapes.length }
                }));
            }

            handleCanvasClick(e) {
                // Désélectionner si clic sur canvas
                if (e.target === this.canvas) {
                    this.deselect();
                }
            }

            handleShapeMouseDown(e) {
                e.stopPropagation();

                const shape = e.currentTarget;

                if (this.selectedShape) {
                    this.selectedShape.classList.remove('selected');
                }

                this.selectedShape = shape;
                shape.classList.add('selected');

                this.updateStats();

                // Émettre un événement personnalisé
                this.canvas.dispatchEvent(new CustomEvent('shape:selected', {
                    detail: { shape, index: this.shapes.indexOf(shape) }
                }));

                // Drag and drop
                const startX = e.clientX;
                const startY = e.clientY;
                const startLeft = parseInt(shape.style.left);
                const startTop = parseInt(shape.style.top);

                const handleMouseMove = (e) => {
                    const deltaX = e.clientX - startX;
                    const deltaY = e.clientY - startY;

                    shape.style.left = startLeft + deltaX + 'px';
                    shape.style.top = startTop + deltaY + 'px';
                };

                const handleMouseUp = () => {
                    document.removeEventListener('mousemove', handleMouseMove);
                    document.removeEventListener('mouseup', handleMouseUp);
                };

                document.addEventListener('mousemove', handleMouseMove);
                document.addEventListener('mouseup', handleMouseUp);
            }

            initializeShapes() {
                this.shapes = Array.from(this.canvas.querySelectorAll('.shape'));
                this.shapes.forEach(shape => {
                    shape.addEventListener('mousedown', this.handleShapeMouseDown.bind(this));
                });
            }

            clearShapes() {
                this.shapes.forEach(shape => shape.remove());
                this.shapes = [];
                this.deselect();
                this.updateStats();
            }

            deselect() {
                if (this.selectedShape) {
                    this.selectedShape.classList.remove('selected');
                    this.selectedShape = null;
                    this.updateStats();
                }
            }

            deleteSelected() {
                if (this.selectedShape) {
                    const index = this.shapes.indexOf(this.selectedShape);
                    this.shapes.splice(index, 1);
                    this.selectedShape.remove();
                    this.selectedShape = null;
                    this.updateStats();
                }
            }

            save() {
                const data = {
                    shapes: this.shapes.map(shape => ({
                        type: shape.classList.contains('circle') ? 'circle' : 'square',
                        left: shape.style.left,
                        top: shape.style.top,
                        width: shape.style.width,
                        height: shape.style.height
                    })),
                    timestamp: Date.now()
                };

                console.log('Sauvegarde:', data);
                alert('État sauvegardé !');
            }

            undo() {
                console.log('Annuler');
                alert('Action annulée !');
            }

            updateStats() {
                this.stats.shapeCount.textContent = this.shapes.length;
                this.stats.eventCount.textContent = this.eventCount;
                this.stats.lastEvent.textContent = this.lastEventType || 'Aucun';
            }

            logEvent(type, eventName, event) {
                this.eventCount++;
                this.lastEventType = `${type}:${eventName}`;

                const entry = document.createElement('div');
                entry.className = `log-entry ${type}`;
                entry.textContent = `${new Date().toLocaleTimeString()} ${type}:${eventName} (${event.type})`;

                this.eventLog.appendChild(entry);

                // Garder seulement les 50 derniers événements
                while (this.eventLog.children.length > 50) {
                    this.eventLog.removeChild(this.eventLog.firstChild);
                }

                this.eventLog.scrollTop = this.eventLog.scrollHeight;
                this.updateStats();
            }

            toggleEvent(type) {
                if (this.activeEvents.has(type)) {
                    this.activeEvents.delete(type);
                } else {
                    this.activeEvents.add(type);
                }
            }
        }

        // Classes utilitaires
        class KeyboardShortcuts {
            constructor() {
                this.shortcuts = new Map();
                document.addEventListener('keydown', this.handleKeydown.bind(this));
            }

            register(keys, handler, description) {
                const keyCombo = this.normalizeKeys(keys);
                this.shortcuts.set(keyCombo, { handler, description });
                return this;
            }

            normalizeKeys(keys) {
                if (typeof keys === 'string') return keys.toLowerCase();
                return keys.map(k => k.toLowerCase()).sort().join('+');
            }

            handleKeydown(e) {
                const pressedKeys = [];
                if (e.ctrlKey || e.metaKey) pressedKeys.push('ctrl');
                if (e.shiftKey) pressedKeys.push('shift');
                if (e.altKey) pressedKeys.push('alt');
                pressedKeys.push(e.key.toLowerCase());

                const keyCombo = pressedKeys.sort().join('+');
                const shortcut = this.shortcuts.get(keyCombo);

                if (shortcut) {
                    e.preventDefault();
                    shortcut.handler(e);
                }
            }
        }

        class EventManager {
            constructor() {
                this.events = new Map();
            }

            on(element, eventType, handler, options = {}) {
                if (!this.events.has(element)) {
                    this.events.set(element, new Map());
                }

                this.events.get(element).set(eventType, { handler, options });
                element.addEventListener(eventType, handler, options);
            }

            off(element, eventType) {
                if (this.events.has(element) && this.events.get(element).has(eventType)) {
                    const { handler, options } = this.events.get(element).get(eventType);
                    element.removeEventListener(eventType, handler, options);
                    this.events.get(element).delete(eventType);
                }
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.app = new InteractiveApp();
        });

        // Fonctions globales pour les boutons
        function addShape(type) { window.app.addShape(type); }
        function clearShapes() { window.app.clearShapes(); }
        function toggleEvent(type) { window.app.toggleEvent(type); }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.4.1

**Objectif :** Jeu de tir à la souris

```html
<!DOCTYPE html>
<html>
<head>
    <title>Jeu de Tir - Événements Souris</title>
    <style>
        .game-container { width: 800px; height: 600px; margin: 20px auto; border: 2px solid #333; position: relative; background: linear-gradient(to bottom, #87CEEB, #98FB98); overflow: hidden; cursor: crosshair; }
        .target { position: absolute; width: 40px; height: 40px; background: radial-gradient(circle, #ff4444, #cc0000); border-radius: 50%; cursor: pointer; transition: all 0.2s; }
        .target:hover { transform: scale(1.1); }
        .target.hit { background: radial-gradient(circle, #44ff44, #00cc00); animation: hit 0.3s ease-out; }
        .projectile { position: absolute; width: 4px; height: 4px; background: #ffff00; border-radius: 50%; pointer-events: none; }
        .score { position: absolute; top: 10px; left: 10px; font-size: 24px; font-weight: bold; color: #333; text-shadow: 1px 1px 2px rgba(255,255,255,0.8); }
        .ammo { position: absolute; top: 10px; right: 10px; font-size: 18px; color: #333; }
        .game-over { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(0,0,0,0.8); color: white; padding: 30px; border-radius: 10px; text-align: center; display: none; }
        .crosshair { position: absolute; width: 20px; height: 20px; pointer-events: none; z-index: 1000; }
        .crosshair::before { content: ''; position: absolute; top: 50%; left: 0; width: 100%; height: 2px; background: #333; transform: translateY(-50%); }
        .crosshair::after { content: ''; position: absolute; top: 0; left: 50%; width: 2px; height: 100%; background: #333; transform: translateX(-50%); }
        @keyframes hit { 0% { transform: scale(1); } 50% { transform: scale(1.5); } 100% { transform: scale(0); } }
        .particles { position: absolute; pointer-events: none; }
        .particle { position: absolute; width: 2px; height: 2px; background: #ffaa00; border-radius: 50%; }
    </style>
</head>
<body>
    <div class="game-container" id="gameContainer">
        <div class="score">Score: <span id="score">0</span></div>
        <div class="ammo">Munitions: <span id="ammo">30</span></div>

        <div class="crosshair" id="crosshair"></div>

        <div class="game-over" id="gameOver">
            <h2>Game Over!</h2>
            <p>Score final: <span id="finalScore">0</span></p>
            <button onclick="restartGame()">Rejouer</button>
        </div>
    </div>

    <script>
        class ShootingGame {
            constructor() {
                this.container = document.getElementById('gameContainer');
                this.scoreElement = document.getElementById('score');
                this.ammoElement = document.getElementById('ammo');
                this.crosshair = document.getElementById('crosshair');
                this.gameOver = document.getElementById('gameOver');
                this.finalScore = document.getElementById('finalScore');

                this.score = 0;
                this.ammo = 30;
                this.targets = [];
                this.projectiles = [];
                this.gameRunning = true;
                this.targetSpawnTimer = null;

                this.init();
            }

            init() {
                // Événements souris
                this.container.addEventListener('mousemove', this.handleMouseMove.bind(this));
                this.container.addEventListener('click', this.handleShoot.bind(this));

                // Événements clavier
                document.addEventListener('keydown', this.handleKeydown.bind(this));

                // Démarrer le jeu
                this.startGame();
            }

            startGame() {
                this.gameRunning = true;
                this.score = 0;
                this.ammo = 30;
                this.targets = [];
                this.projectiles = [];

                this.updateUI();
                this.gameOver.style.display = 'none';

                // Spawn des cibles
                this.targetSpawnTimer = setInterval(() => {
                    this.spawnTarget();
                }, 1000);

                // Game loop
                this.gameLoop();
            }

            handleMouseMove(e) {
                const rect = this.container.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;

                this.crosshair.style.left = x - 10 + 'px';
                this.crosshair.style.top = y - 10 + 'px';
            }

            handleShoot(e) {
                if (!this.gameRunning || this.ammo <= 0) return;

                const rect = this.container.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;

                this.ammo--;
                this.updateUI();

                // Créer un projectile
                this.createProjectile(x, y);

                // Vérifier les hits
                this.checkHits(x, y);

                if (this.ammo <= 0) {
                    this.endGame();
                }
            }

            handleKeydown(e) {
                if (e.code === 'Space' || e.key === ' ') {
                    e.preventDefault();
                    if (this.gameRunning && this.ammo > 0) {
                        this.handleShoot({
                            clientX: parseInt(this.crosshair.style.left) + 10,
                            clientY: parseInt(this.crosshair.style.top) + 10
                        });
                    }
                } else if (e.key === 'r' || e.key === 'R') {
                    if (!this.gameRunning) {
                        this.restartGame();
                    }
                }
            }

            createProjectile(x, y) {
                const projectile = document.createElement('div');
                projectile.className = 'projectile';
                projectile.style.left = x + 'px';
                projectile.style.top = y + 'px';

                this.container.appendChild(projectile);
                this.projectiles.push({ element: projectile, x, y, created: Date.now() });

                // Animation du projectile
                setTimeout(() => {
                    if (projectile.parentNode) {
                        projectile.parentNode.removeChild(projectile);
                    }
                    this.projectiles = this.projectiles.filter(p => p.element !== projectile);
                }, 1000);
            }

            spawnTarget() {
                if (!this.gameRunning) return;

                const target = document.createElement('div');
                target.className = 'target';

                const x = Math.random() * (this.container.clientWidth - 40);
                const y = Math.random() * (this.container.clientHeight - 40);

                target.style.left = x + 'px';
                target.style.top = y + 'px';

                target.addEventListener('click', (e) => {
                    this.hitTarget(target, x + 20, y + 20);
                });

                this.container.appendChild(target);
                this.targets.push({ element: target, x, y, created: Date.now() });

                // Supprimer la cible après 3 secondes
                setTimeout(() => {
                    if (target.parentNode) {
                        target.parentNode.removeChild(target);
                        this.targets = this.targets.filter(t => t.element !== target);
                    }
                }, 3000);
            }

            hitTarget(target, x, y) {
                target.classList.add('hit');

                // Créer des particules
                this.createParticles(x, y);

                // Mettre à jour le score
                this.score += 10;
                this.updateUI();

                // Supprimer la cible
                setTimeout(() => {
                    if (target.parentNode) {
                        target.parentNode.removeChild(target);
                    }
                    this.targets = this.targets.filter(t => t.element !== target);
                }, 300);
            }

            createParticles(x, y) {
                for (let i = 0; i < 8; i++) {
                    const particle = document.createElement('div');
                    particle.className = 'particle';

                    const angle = (i / 8) * Math.PI * 2;
                    const speed = Math.random() * 50 + 20;

                    particle.style.left = x + 'px';
                    particle.style.top = y + 'px';

                    this.container.appendChild(particle);

                    // Animation des particules
                    setTimeout(() => {
                        particle.style.transform = `translate(${Math.cos(angle) * speed}px, ${Math.sin(angle) * speed}px)`;
                        particle.style.opacity = '0';
                    }, 10);

                    setTimeout(() => {
                        if (particle.parentNode) {
                            particle.parentNode.removeChild(particle);
                        }
                    }, 500);
                }
            }

            checkHits(x, y) {
                // Vérifier si un tir touche une cible
                for (const target of this.targets) {
                    const distance = Math.sqrt(
                        Math.pow(x - (target.x + 20), 2) +
                        Math.pow(y - (target.y + 20), 2)
                    );

                    if (distance < 20) {
                        this.hitTarget(target.element, x, y);
                        break;
                    }
                }
            }

            gameLoop() {
                if (!this.gameRunning) return;

                // Nettoyer les projectiles anciens
                const now = Date.now();
                this.projectiles = this.projectiles.filter(projectile => {
                    if (now - projectile.created > 1000) {
                        if (projectile.element.parentNode) {
                            projectile.element.parentNode.removeChild(projectile.element);
                        }
                        return false;
                    }
                    return true;
                });

                requestAnimationFrame(() => this.gameLoop());
            }

            updateUI() {
                this.scoreElement.textContent = this.score;
                this.ammoElement.textContent = this.ammo;
                this.finalScore.textContent = this.score;
            }

            endGame() {
                this.gameRunning = false;
                clearInterval(this.targetSpawnTimer);

                this.gameOver.style.display = 'block';

                // Supprimer tous les éléments
                this.targets.forEach(target => {
                    if (target.element.parentNode) {
                        target.element.parentNode.removeChild(target.element);
                    }
                });
                this.targets = [];
            }

            restartGame() {
                this.startGame();
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            new ShootingGame();
        });

        function restartGame() {
            window.game?.restartGame();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.4.2

**Objectif :** Éditeur de texte avec raccourcis

```javascript
// Créer un éditeur avec raccourcis clavier avancés
class TextEditor {
    constructor(container) {
        this.container = container;
        this.textarea = null;
        this.shortcuts = new KeyboardShortcuts();
        this.history = new HistoryManager();
        this.selection = { start: 0, end: 0 };

        this.init();
    }

    init() {
        this.createUI();
        this.setupShortcuts();
        this.setupEvents();
    }

    createUI() {
        this.container.innerHTML = `
            <div class="editor-container">
                <div class="editor-toolbar">
                    <button class="btn" data-action="bold">Gras</button>
                    <button class="btn" data-action="italic">Italique</button>
                    <button class="btn" data-action="underline">Souligné</button>
                    <button class="btn" data-action="undo">Annuler</button>
                    <button class="btn" data-action="redo">Refaire</button>
                    <button class="btn" data-action="save">Sauvegarder</button>
                </div>
                <textarea class="editor-textarea" placeholder="Tapez votre texte ici..."></textarea>
                <div class="editor-status">
                    <span class="char-count">0 caractères</span>
                    <span class="word-count">0 mots</span>
                    <span class="line-count">1 ligne</span>
                </div>
            </div>
        `;

        this.textarea = this.container.querySelector('.editor-textarea');
        this.statusElements = {
            charCount: this.container.querySelector('.char-count'),
            wordCount: this.container.querySelector('.word-count'),
            lineCount: this.container.querySelector('.line-count')
        };

        // Focus initial
        this.textarea.focus();
    }

    setupShortcuts() {
        this.shortcuts
            .register(['ctrl', 'b'], () => this.formatText('bold'), 'Gras')
            .register(['ctrl', 'i'], () => this.formatText('italic'), 'Italique')
            .register(['ctrl', 'u'], () => this.formatText('underline'), 'Souligné')
            .register(['ctrl', 'z'], () => this.undo(), 'Annuler')
            .register(['ctrl', 'y'], () => this.redo(), 'Refaire')
            .register(['ctrl', 's'], (e) => {
                e.preventDefault();
                this.save();
            }, 'Sauvegarder')
            .register(['ctrl', 'a'], (e) => {
                e.preventDefault();
                this.selectAll();
            }, 'Sélectionner tout')
            .register(['ctrl', 'l'], (e) => {
                e.preventDefault();
                this.insertLine();
            }, 'Insérer une ligne')
            .register('f1', () => this.showHelp(), 'Aide');
    }

    setupEvents() {
        // Événements du textarea
        this.textarea.addEventListener('input', this.handleInput.bind(this));
        this.textarea.addEventListener('keydown', this.handleKeydown.bind(this));
        this.textarea.addEventListener('keyup', this.handleKeyup.bind(this));
        this.textarea.addEventListener('select', this.handleSelect.bind(this));

        // Événements de la toolbar
        this.container.querySelector('.editor-toolbar').addEventListener('click', this.handleToolbarClick.bind(this));
    }

    formatText(command) {
        const start = this.textarea.selectionStart;
        const end = this.textarea.selectionEnd;
        const selectedText = this.textarea.value.substring(start, end);

        if (selectedText) {
            // Formater la sélection
            let formattedText = selectedText;
            switch (command) {
                case 'bold':
                    formattedText = `**${selectedText}**`;
                    break;
                case 'italic':
                    formattedText = `*${selectedText}*`;
                    break;
                case 'underline':
                    formattedText = `__${selectedText}__`;
                    break;
            }

            this.insertText(formattedText, start, end);
        }
    }

    insertText(text, start, end) {
        const before = this.textarea.value.substring(0, start);
        const after = this.textarea.value.substring(end);

        this.history.save(this.textarea.value);
        this.textarea.value = before + text + after;
        this.textarea.setSelectionRange(start + text.length, start + text.length);
        this.textarea.focus();
        this.updateStats();
    }

    handleInput(e) {
        this.updateStats();
    }

    handleKeydown(e) {
        // Gestion des tabulations
        if (e.key === 'Tab') {
            e.preventDefault();
            this.insertText('    ', this.textarea.selectionStart, this.textarea.selectionEnd);
        }
    }

    handleKeyup(e) {
        this.updateSelection();
    }

    handleSelect(e) {
        this.updateSelection();
    }

    handleToolbarClick(e) {
        if (e.target.matches('.btn[data-action]')) {
            const action = e.target.dataset.action;
            this.executeAction(action);
        }
    }

    executeAction(action) {
        switch (action) {
            case 'bold':
            case 'italic':
            case 'underline':
                this.formatText(action);
                break;
            case 'undo':
                this.undo();
                break;
            case 'redo':
                this.redo();
                break;
            case 'save':
                this.save();
                break;
        }
    }

    updateStats() {
        const text = this.textarea.value;
        const charCount = text.length;
        const wordCount = text.trim() ? text.trim().split(/\s+/).length : 0;
        const lineCount = text.split('\n').length;

        this.statusElements.charCount.textContent = `${charCount} caractères`;
        this.statusElements.wordCount.textContent = `${wordCount} mots`;
        this.statusElements.lineCount.textContent = `${lineCount} lignes`;
    }

    updateSelection() {
        this.selection.start = this.textarea.selectionStart;
        this.selection.end = this.textarea.selectionEnd;
    }

    selectAll() {
        this.textarea.setSelectionRange(0, this.textarea.value.length);
        this.textarea.focus();
    }

    insertLine() {
        const start = this.textarea.selectionStart;
        const before = this.textarea.value.substring(0, start);
        const after = this.textarea.value.substring(start);

        this.insertText('\n', start, start);
    }

    undo() {
        const previous = this.history.undo();
        if (previous !== null) {
            this.textarea.value = previous;
            this.updateStats();
        }
    }

    redo() {
        const next = this.history.redo();
        if (next !== null) {
            this.textarea.value = next;
            this.updateStats();
        }
    }

    save() {
        const content = this.textarea.value;
        localStorage.setItem('editorContent', content);
        console.log('Contenu sauvegardé');
    }

    showHelp() {
        const help = this.shortcuts.getHelp();
        alert(`Raccourcis clavier:\n\n${help}`);
    }
}

class KeyboardShortcuts {
    constructor() {
        this.shortcuts = new Map();
        document.addEventListener('keydown', this.handleKeydown.bind(this));
    }

    register(keys, handler, description) {
        const keyCombo = this.normalizeKeys(keys);
        this.shortcuts.set(keyCombo, { handler, description });
        return this;
    }

    normalizeKeys(keys) {
        if (typeof keys === 'string') return keys.toLowerCase();
        return keys.map(k => k.toLowerCase()).sort().join('+');
    }

    handleKeydown(e) {
        const pressedKeys = [];
        if (e.ctrlKey || e.metaKey) pressedKeys.push('ctrl');
        if (e.shiftKey) pressedKeys.push('shift');
        if (e.altKey) pressedKeys.push('alt');
        pressedKeys.push(e.key.toLowerCase());

        const keyCombo = pressedKeys.sort().join('+');
        const shortcut = this.shortcuts.get(keyCombo);

        if (shortcut) {
            e.preventDefault();
            shortcut.handler(e);
        }
    }

    getHelp() {
        const help = [];
        for (const [keys, { description }] of this.shortcuts) {
            help.push(`${keys.replace('ctrl', 'Ctrl').replace('shift', 'Shift')}: ${description}`);
        }
        return help.join('\n');
    }
}

class HistoryManager {
    constructor(maxSize = 50) {
        this.history = [];
        this.currentIndex = -1;
        this.maxSize = maxSize;
    }

    save(state) {
        // Supprimer les états après l'index actuel (pour les nouveaux changements après undo)
        this.history = this.history.slice(0, this.currentIndex + 1);

        // Ajouter le nouvel état
        this.history.push(state);
        this.currentIndex++;

        // Limiter la taille
        if (this.history.length > this.maxSize) {
            this.history.shift();
            this.currentIndex--;
        }
    }

    undo() {
        if (this.currentIndex > 0) {
            this.currentIndex--;
            return this.history[this.currentIndex];
        }
        return null;
    }

    redo() {
        if (this.currentIndex < this.history.length - 1) {
            this.currentIndex++;
            return this.history[this.currentIndex];
        }
        return null;
    }

    canUndo() {
        return this.currentIndex > 0;
    }

    canRedo() {
        return this.currentIndex < this.history.length - 1;
    }
}

// Utilisation
const editor = new TextEditor(document.getElementById('editor'));
```

### ✅ Bonnes pratiques d'événements interactifs

#### ✓ **Gestion des événements souris**
```javascript
// ✅ Événements principaux
element.addEventListener('click', handler);
element.addEventListener('contextmenu', handler); // Clic droit
element.addEventListener('dblclick', handler);

// ✅ Mouvement et hover
element.addEventListener('mouseenter', handler); // Pas de bubble
element.addEventListener('mouseleave', handler); // Pas de bubble
```

#### ✓ **Gestion des événements clavier**
```javascript
// ✅ Événements de frappe
element.addEventListener('keydown', handler);   // Touche pressée
element.addEventListener('keyup', handler);     // Touche relâchée
element.addEventListener('input', handler);     // Valeur modifiée

// ✅ Raccourcis avec modificateurs
document.addEventListener('keydown', function(e) {
    if (e.ctrlKey && e.key === 's') {
        e.preventDefault();
        saveDocument();
    }
});
```

#### ✓ **Événements tactiles**
```javascript
// ✅ Touch events avec options passives
element.addEventListener('touchstart', handler, { passive: true });
element.addEventListener('touchmove', handler, { passive: true });
element.addEventListener('touchend', handler);

// ✅ Pointer Events (unifiés)
element.addEventListener('pointerdown', handler);
element.addEventListener('pointermove', handler);
element.addEventListener('pointerup', handler);
```

#### ✓ **Performance des événements**
```javascript
// ✅ Debouncing pour les événements fréquents
function debounce(func, wait) {
    let timeout;
    return function(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => func.apply(this, args), wait);
    };
}

element.addEventListener('input', debounce(handleInput, 300));

// ✅ Throttling pour les animations
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

window.addEventListener('scroll', throttle(handleScroll, 16));
```

### 📊 Comparaison des types d'événements

| Type | Performance | Usage | Support |
|------|-------------|-------|---------|
| **Mouse Events** | ⭐⭐⭐⭐⭐ | Interfaces desktop | Universel |
| **Keyboard Events** | ⭐⭐⭐⭐⭐ | Navigation, raccourcis | Universel |
| **Touch Events** | ⭐⭐⭐⭐ | Interfaces mobiles | Mobile moderne |
| **Pointer Events** | ⭐⭐⭐⭐⭐ | Unifié souris/touch | Navigateurs modernes |
| **Custom Events** | ⭐⭐⭐⭐ | Architecture applicative | Universel |

### 🔧 Événements personnalisés avancés

#### **Système d'événements pub/sub**
```javascript
// ✅ Event bus personnalisé
class EventBus {
    constructor() {
        this.events = new Map();
        this.history = [];
        this.maxHistory = 100;
    }

    subscribe(eventType, handler, options = {}) {
        if (!this.events.has(eventType)) {
            this.events.set(eventType, new Set());
        }

        const subscription = {
            handler,
            options,
            id: Math.random().toString(36).substr(2, 9)
        };

        this.events.get(eventType).add(subscription);

        // Retourner la fonction de désabonnement
        return () => {
            this.events.get(eventType).delete(subscription);
            if (this.events.get(eventType).size === 0) {
                this.events.delete(eventType);
            }
        };
    }

    publish(eventType, data = {}, options = {}) {
        const event = {
            type: eventType,
            data,
            timestamp: Date.now(),
            source: options.source
        };

        // Ajouter à l'historique
        this.history.push(event);
        if (this.history.length > this.maxHistory) {
            this.history.shift();
        }

        // Notifier les abonnés
        if (this.events.has(eventType)) {
            this.events.get(eventType).forEach(subscription => {
                try {
                    subscription.handler(event);
                } catch (error) {
                    console.error('Erreur dans le handler:', error);
                }
            });
        }

        return event;
    }

    getHistory(eventType = null) {
        if (eventType) {
            return this.history.filter(event => event.type === eventType);
        }
        return this.history;
    }
}

// Utilisation
const bus = new EventBus();
const unsubscribe = bus.subscribe('user:login', (event) => {
    console.log('Utilisateur connecté:', event.data);
});

bus.publish('user:login', { userId: 123, username: 'john' });
```

### 🎓 Exercice avancé : Input System

```javascript
// Créer un système d'input unifié
class InputSystem {
    constructor() {
        this.bindings = new Map();
        this.state = new Map();
        this.handlers = new Map();

        this.init();
    }

    init() {
        // Souris
        document.addEventListener('mousedown', this.handleMouse.bind(this));
        document.addEventListener('mouseup', this.handleMouse.bind(this));
        document.addEventListener('mousemove', this.handleMouse.bind(this));
        document.addEventListener('wheel', this.handleWheel.bind(this), { passive: false });

        // Clavier
        document.addEventListener('keydown', this.handleKeyboard.bind(this));
        document.addEventListener('keyup', this.handleKeyboard.bind(this));

        // Touch
        document.addEventListener('touchstart', this.handleTouch.bind(this), { passive: true });
        document.addEventListener('touchmove', this.handleTouch.bind(this), { passive: true });
        document.addEventListener('touchend', this.handleTouch.bind(this));

        // Pointer Events
        document.addEventListener('pointerdown', this.handlePointer.bind(this));
        document.addEventListener('pointermove', this.handlePointer.bind(this));
        document.addEventListener('pointerup', this.handlePointer.bind(this));
    }

    bind(action, handler, options = {}) {
        if (!this.bindings.has(action)) {
            this.bindings.set(action, []);
        }

        this.bindings.get(action).push({
            handler,
            options,
            id: Math.random().toString(36).substr(2, 9)
        });

        return this;
    }

    unbind(action, handlerId = null) {
        if (this.bindings.has(action)) {
            if (handlerId) {
                this.bindings.set(action, this.bindings.get(action).filter(
                    binding => binding.id !== handlerId
                ));
            } else {
                this.bindings.delete(action);
            }
        }

        return this;
    }

    trigger(action, data = {}) {
        if (this.bindings.has(action)) {
            this.bindings.get(action).forEach(binding => {
                binding.handler(data);
            });
        }
    }

    handleMouse(e) {
        this.updateState('mouse', {
            x: e.clientX,
            y: e.clientY,
            button: e.button,
            buttons: e.buttons,
            type: e.type
        });

        this.trigger('mouse', this.state.get('mouse'));
    }

    handleKeyboard(e) {
        this.updateState('keyboard', {
            key: e.key,
            code: e.code,
            modifiers: {
                ctrl: e.ctrlKey,
                shift: e.shiftKey,
                alt: e.altKey,
                meta: e.metaKey
            },
            type: e.type,
            repeat: e.repeat
        });

        this.trigger('keyboard', this.state.get('keyboard'));
    }

    handleWheel(e) {
        e.preventDefault();
        this.updateState('wheel', {
            deltaX: e.deltaX,
            deltaY: e.deltaY,
            deltaZ: e.deltaZ
        });

        this.trigger('wheel', this.state.get('wheel'));
    }

    handleTouch(e) {
        const touches = Array.from(e.touches).map(touch => ({
            id: touch.identifier,
            x: touch.clientX,
            y: touch.clientY,
            force: touch.force
        }));

        this.updateState('touch', {
            touches,
            changedTouches: Array.from(e.changedTouches).map(touch => touch.identifier),
            type: e.type
        });

        this.trigger('touch', this.state.get('touch'));
    }

    handlePointer(e) {
        this.updateState('pointer', {
            x: e.clientX,
            y: e.clientY,
            pointerId: e.pointerId,
            pointerType: e.pointerType,
            pressure: e.pressure,
            type: e.type
        });

        this.trigger('pointer', this.state.get('pointer'));
    }

    updateState(type, data) {
        this.state.set(type, { ...this.state.get(type), ...data });
    }

    getState(type) {
        return this.state.get(type) || {};
    }

    isPressed(key) {
        const keyboardState = this.getState('keyboard');
        return keyboardState.key === key && keyboardState.type === 'keydown';
    }

    getMousePosition() {
        return this.getState('mouse');
    }

    destroy() {
        // Nettoyer tous les événements
        document.removeEventListener('mousedown', this.handleMouse);
        document.removeEventListener('mouseup', this.handleMouse);
        document.removeEventListener('mousemove', this.handleMouse);
        document.removeEventListener('wheel', this.handleWheel);
        document.removeEventListener('keydown', this.handleKeyboard);
        document.removeEventListener('keyup', this.handleKeyboard);
        document.removeEventListener('touchstart', this.handleTouch);
        document.removeEventListener('touchmove', this.handleTouch);
        document.removeEventListener('touchend', this.handleTouch);
        document.removeEventListener('pointerdown', this.handlePointer);
        document.removeEventListener('pointermove', this.handlePointer);
        document.removeEventListener('pointerup', this.handlePointer);
    }
}

// Utilisation
const inputSystem = new InputSystem();

// Liaison d'actions
inputSystem.bind('move', (data) => {
    console.log('Mouvement:', data);
});

inputSystem.bind('shoot', (data) => {
    console.log('Tir à:', data.x, data.y);
});

// Gestion des raccourcis
inputSystem.bind('save', (data) => {
    console.log('Sauvegarde');
});

// Vérification d'état
setInterval(() => {
    if (inputSystem.isPressed('w')) {
        console.log('W pressé');
    }
}, 16);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les différences entre mouseover et mouseenter ?
2. Comment gérer les raccourcis clavier complexes ?
3. Quand utiliser les Pointer Events au lieu des Mouse/Touch Events ?
4. Comment optimiser les performances des événements tactiles ?
5. Quelles sont les bonnes pratiques pour les événements personnalisés ?

**Exercice :** Créez un système qui détecte automatiquement le type d'input (souris, clavier, tactile) et adapte l'interface.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Souris** : click, mousemove, drag & drop, wheel
- ✅ **Clavier** : keydown, keyup, input, raccourcis
- ✅ **Tactile** : touchstart, touchmove, touchend, gestures
- ✅ **Pointer** : Interface unifiée souris/touch/stylet
- ✅ **Custom** : Événements personnalisés, EventBus, architecture
- ✅ **Performance** : Passive events, debouncing, throttling

**Vocabulaire :**
- **Propagation** : Bubbling et capturing
- **Pointer Events** : API unifiée pour les inputs
- **Gesture** : Mouvement multi-touch
- **Debouncing** : Limitation des exécutions répétées
- **EventBus** : Système de messagerie par événements

### 🚀 Prochain chapitre

Le [Chapitre 5](chapitre5-delegation.md) explore la délégation d'événements et les optimisations de performance.

---

**📚 Référence :** [MDN Input Events](https://developer.mozilla.org/fr/docs/Web/API/InputEvent)
