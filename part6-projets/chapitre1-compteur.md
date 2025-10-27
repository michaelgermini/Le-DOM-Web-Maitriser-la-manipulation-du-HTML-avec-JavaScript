# 📖 Partie 6 : Projets pratiques

## 🔢 Chapitre 1 : Créer un compteur dynamique

### 🎯 Objectifs du chapitre
- Implémenter un compteur interactif
- Gérer les états et les transitions
- Ajouter des animations fluides
- Persister les données localement
- Créer une interface utilisateur intuitive

---

### 🌟 Introduction

Le compteur dynamique est un excellent projet pour appliquer les concepts fondamentaux du DOM : sélection d'éléments, gestion des événements, manipulation du contenu, et stockage local. Ce projet démontre comment transformer une simple interface en une application interactive complète.

### 🎨 Structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Compteur Dynamique</title>
    <style>
        :root {
            --primary-color: #007bff;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
            --dark-color: #343a40;
            --light-color: #f8f9fa;
            --spacing: 1rem;
            --border-radius: 12px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .counter-app {
            background: white;
            border-radius: var(--border-radius);
            padding: 40px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 500px;
            width: 100%;
        }

        .counter-display {
            font-size: 6rem;
            font-weight: bold;
            color: var(--primary-color);
            margin: 20px 0;
            font-family: 'Courier New', monospace;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .counter-display.animate {
            transform: scale(1.1);
            color: var(--success-color);
        }

        .counter-display.animate-down {
            transform: scale(1.1);
            color: var(--danger-color);
        }

        .counter-controls {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 30px 0;
        }

        .counter-btn {
            width: 60px;
            height: 60px;
            border: none;
            border-radius: 50%;
            font-size: 24px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .counter-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
        }

        .counter-btn:active {
            transform: translateY(0);
        }

        .btn-increment {
            background: var(--success-color);
            color: white;
        }

        .btn-decrement {
            background: var(--danger-color);
            color: white;
        }

        .btn-reset {
            background: var(--warning-color);
            color: var(--dark-color);
        }

        .counter-settings {
            margin-top: 30px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: var(--border-radius);
        }

        .setting-group {
            margin-bottom: 15px;
            text-align: left;
        }

        .setting-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        .setting-group input {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
        }

        .settings-btn {
            padding: 10px 20px;
            background: var(--primary-color);
            color: white;
            border: none;
            border-radius: var(--border-radius);
            cursor: pointer;
            margin-top: 15px;
        }

        .counter-history {
            margin-top: 20px;
            max-height: 200px;
            overflow-y: auto;
            background: #f8f9fa;
            border-radius: var(--border-radius);
            padding: 15px;
        }

        .history-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid #eee;
            font-family: monospace;
            font-size: 14px;
        }

        .history-item:last-child {
            border-bottom: none;
        }

        .history-value {
            font-weight: bold;
            color: var(--primary-color);
        }

        .history-time {
            color: #666;
            font-size: 12px;
        }

        .counter-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
            margin-top: 20px;
            padding: 15px;
            background: #f8f9fa;
            border-radius: var(--border-radius);
        }

        .stat {
            text-align: center;
        }

        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
        }

        .stat-label {
            font-size: 12px;
            color: #666;
        }

        .counter-presets {
            display: flex;
            gap: 10px;
            margin: 20px 0;
            flex-wrap: wrap;
            justify-content: center;
        }

        .preset-btn {
            padding: 8px 16px;
            border: 1px solid var(--primary-color);
            background: white;
            color: var(--primary-color);
            border-radius: 20px;
            cursor: pointer;
            font-size: 14px;
            transition: var(--transition);
        }

        .preset-btn:hover {
            background: var(--primary-color);
            color: white;
        }

        .counter-sound {
            position: fixed;
            top: -100px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--success-color);
            color: white;
            padding: 10px 20px;
            border-radius: var(--border-radius);
            font-weight: bold;
            opacity: 0;
            transition: all 0.3s ease;
        }

        .counter-sound.show {
            top: 20px;
            opacity: 1;
        }

        @media (max-width: 600px) {
            .counter-app {
                padding: 20px;
            }

            .counter-display {
                font-size: 4rem;
            }

            .counter-controls {
                flex-direction: column;
                align-items: center;
            }

            .counter-btn {
                width: 80px;
                height: 80px;
                font-size: 32px;
            }
        }
    </style>
</head>
<body>
    <div class="counter-app">
        <h1>🔢 Compteur Dynamique</h1>

        <div class="counter-display" id="counterDisplay">0</div>

        <div class="counter-controls">
            <button class="counter-btn btn-decrement" id="decrementBtn">-</button>
            <button class="counter-btn btn-increment" id="incrementBtn">+</button>
            <button class="counter-btn btn-reset" id="resetBtn">↻</button>
        </div>

        <div class="counter-presets">
            <button class="preset-btn" data-value="10">+10</button>
            <button class="preset-btn" data-value="50">+50</button>
            <button class="preset-btn" data-value="100">+100</button>
            <button class="preset-btn" data-value="-10">-10</button>
            <button class="preset-btn" data-value="-50">-50</button>
        </div>

        <div class="counter-settings">
            <h3>⚙️ Paramètres</h3>

            <div class="setting-group">
                <label for="stepInput">Valeur d'incrémentation:</label>
                <input type="number" id="stepInput" value="1" min="1" max="100">
            </div>

            <div class="setting-group">
                <label for="maxInput">Valeur maximale:</label>
                <input type="number" id="maxInput" value="1000" min="1">
            </div>

            <div class="setting-group">
                <label for="minInput">Valeur minimale:</label>
                <input type="number" id="minInput" value="-1000" max="-1">
            </div>

            <div class="setting-group">
                <label>
                    <input type="checkbox" id="soundEnabled"> Activer les sons
                </label>
            </div>

            <button class="settings-btn" id="saveSettings">Sauvegarder</button>
        </div>

        <div class="counter-stats">
            <div class="stat">
                <div class="stat-value" id="totalClicks">0</div>
                <div class="stat-label">Clics total</div>
            </div>
            <div class="stat">
                <div class="stat-value" id="avgIncrement">0</div>
                <div class="stat-label">Moyenne</div>
            </div>
            <div class="stat">
                <div class="stat-value" id="maxValue">0</div>
                <div class="stat-label">Maximum</div>
            </div>
            <div class="stat">
                <div class="stat-value" id="sessionTime">00:00</div>
                <div class="stat-label">Session</div>
            </div>
        </div>

        <div class="counter-history" id="history">
            <h4>📊 Historique</h4>
        </div>
    </div>

    <div class="counter-sound" id="soundNotification"></div>

    <script>
        class CounterApp {
            constructor() {
                this.counter = 0;
                this.step = 1;
                this.min = -1000;
                this.max = 1000;
                this.totalClicks = 0;
                this.sessionStart = Date.now();
                this.history = [];
                this.settings = this.loadSettings();
                this.soundEnabled = this.settings.soundEnabled;

                this.init();
            }

            init() {
                this.bindElements();
                this.setupEventListeners();
                this.setupKeyboardShortcuts();
                this.loadFromStorage();
                this.startSessionTimer();
                this.updateStats();
                this.renderHistory();
            }

            bindElements() {
                this.display = document.getElementById('counterDisplay');
                this.incrementBtn = document.getElementById('incrementBtn');
                this.decrementBtn = document.getElementById('decrementBtn');
                this.resetBtn = document.getElementById('resetBtn');
                this.stepInput = document.getElementById('stepInput');
                this.maxInput = document.getElementById('maxInput');
                this.minInput = document.getElementById('minInput');
                this.soundCheckbox = document.getElementById('soundEnabled');
                this.saveBtn = document.getElementById('saveSettings');
                this.historyContainer = document.getElementById('history');
                this.soundNotification = document.getElementById('soundNotification');

                this.stats = {
                    totalClicks: document.getElementById('totalClicks'),
                    avgIncrement: document.getElementById('avgIncrement'),
                    maxValue: document.getElementById('maxValue'),
                    sessionTime: document.getElementById('sessionTime')
                };
            }

            setupEventListeners() {
                // Boutons principaux
                this.incrementBtn.addEventListener('click', () => this.increment());
                this.decrementBtn.addEventListener('click', () => this.decrement());
                this.resetBtn.addEventListener('click', () => this.reset());

                // Boutons de presets
                document.querySelectorAll('.preset-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        const value = parseInt(e.target.dataset.value);
                        this.addValue(value);
                    });
                });

                // Paramètres
                this.stepInput.addEventListener('input', () => {
                    this.step = parseInt(this.stepInput.value) || 1;
                });

                this.maxInput.addEventListener('input', () => {
                    this.max = parseInt(this.maxInput.value) || 1000;
                });

                this.minInput.addEventListener('input', () => {
                    this.min = parseInt(this.minInput.value) || -1000;
                });

                this.soundCheckbox.addEventListener('change', (e) => {
                    this.soundEnabled = e.target.checked;
                    this.saveSettings();
                });

                this.saveBtn.addEventListener('click', () => this.saveSettings());

                // Animations au clic
                [this.incrementBtn, this.decrementBtn, this.resetBtn].forEach(btn => {
                    btn.addEventListener('mousedown', () => {
                        btn.style.transform = 'scale(0.95)';
                    });

                    btn.addEventListener('mouseup', () => {
                        btn.style.transform = 'scale(1)';
                    });

                    btn.addEventListener('mouseleave', () => {
                        btn.style.transform = 'scale(1)';
                    });
                });
            }

            setupKeyboardShortcuts() {
                document.addEventListener('keydown', (e) => {
                    switch (e.key) {
                        case 'ArrowUp':
                        case '+':
                        case '=':
                            e.preventDefault();
                            this.increment();
                            break;
                        case 'ArrowDown':
                        case '-':
                            e.preventDefault();
                            this.decrement();
                            break;
                        case 'r':
                        case 'R':
                            e.preventDefault();
                            this.reset();
                            break;
                        case 's':
                        case 'S':
                            e.preventDefault();
                            this.saveSettings();
                            break;
                    }
                });
            }

            increment() {
                const newValue = this.counter + this.step;
                if (newValue <= this.max) {
                    this.updateCounter(newValue, 'increment');
                }
            }

            decrement() {
                const newValue = this.counter - this.step;
                if (newValue >= this.min) {
                    this.updateCounter(newValue, 'decrement');
                }
            }

            addValue(value) {
                const newValue = this.counter + value;
                if (newValue >= this.min && newValue <= this.max) {
                    this.updateCounter(newValue, 'preset');
                }
            }

            reset() {
                this.updateCounter(0, 'reset');
            }

            updateCounter(newValue, action) {
                const oldValue = this.counter;
                this.counter = newValue;
                this.totalClicks++;

                // Animation
                this.animateCounter(action);

                // Son
                if (this.soundEnabled) {
                    this.playSound(action);
                }

                // Historique
                this.addToHistory(oldValue, newValue, action);

                // Mise à jour
                this.updateDisplay();
                this.updateStats();
                this.saveToStorage();
            }

            animateCounter(action) {
                this.display.classList.remove('animate', 'animate-down');

                if (action === 'increment') {
                    this.display.classList.add('animate');
                } else if (action === 'decrement') {
                    this.display.classList.add('animate-down');
                }

                setTimeout(() => {
                    this.display.classList.remove('animate', 'animate-down');
                }, 300);
            }

            playSound(action) {
                let message = '';
                switch (action) {
                    case 'increment':
                        message = `+${this.step}`;
                        break;
                    case 'decrement':
                        message = `-${this.step}`;
                        break;
                    case 'reset':
                        message = 'Reset!';
                        break;
                    case 'preset':
                        message = this.counter > 0 ? `+${this.step}` : `-${this.step}`;
                        break;
                }

                if (message) {
                    this.soundNotification.textContent = message;
                    this.soundNotification.classList.add('show');

                    setTimeout(() => {
                        this.soundNotification.classList.remove('show');
                    }, 1000);
                }
            }

            updateDisplay() {
                this.display.textContent = this.counter;

                // Couleur selon la valeur
                this.display.style.color = this.getCounterColor();
            }

            getCounterColor() {
                if (this.counter > 0) return 'var(--success-color)';
                if (this.counter < 0) return 'var(--danger-color)';
                return 'var(--primary-color)';
            }

            updateStats() {
                this.stats.totalClicks.textContent = this.totalClicks;
                this.stats.maxValue.textContent = Math.max(this.counter, parseInt(this.stats.maxValue.textContent) || 0);
                this.stats.avgIncrement.textContent = this.totalClicks > 0 ?
                    (this.counter / this.totalClicks).toFixed(1) : '0';

                // Temps de session
                const elapsed = Math.floor((Date.now() - this.sessionStart) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                this.stats.sessionTime.textContent = `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
            }

            startSessionTimer() {
                setInterval(() => {
                    this.updateStats();
                }, 1000);
            }

            addToHistory(oldValue, newValue, action) {
                this.history.unshift({
                    from: oldValue,
                    to: newValue,
                    action,
                    timestamp: new Date().toISOString()
                });

                // Limiter l'historique
                if (this.history.length > 50) {
                    this.history = this.history.slice(0, 50);
                }

                this.renderHistory();
            }

            renderHistory() {
                this.historyContainer.innerHTML = '<h4>📊 Historique</h4>';

                this.history.forEach((entry, index) => {
                    const item = document.createElement('div');
                    item.className = 'history-item';

                    const value = entry.to > entry.from ? `+${entry.to - entry.from}` : entry.to - entry.from;
                    const time = new Date(entry.timestamp).toLocaleTimeString();

                    item.innerHTML = `
                        <span class="history-value">${value}</span>
                        <span class="history-time">${time}</span>
                    `;

                    this.historyContainer.appendChild(item);
                });
            }

            saveToStorage() {
                const data = {
                    counter: this.counter,
                    settings: this.settings,
                    history: this.history.slice(0, 10), // Seulement les 10 dernières
                    sessionStart: this.sessionStart
                };

                localStorage.setItem('counterApp', JSON.stringify(data));
            }

            loadFromStorage() {
                const saved = localStorage.getItem('counterApp');
                if (saved) {
                    try {
                        const data = JSON.parse(saved);
                        this.counter = data.counter || 0;
                        this.settings = data.settings || this.settings;
                        this.history = data.history || [];
                        this.sessionStart = data.sessionStart || Date.now();

                        this.applySettings();
                        this.updateDisplay();
                        this.renderHistory();
                    } catch (error) {
                        console.error('Erreur lors du chargement:', error);
                    }
                }
            }

            saveSettings() {
                this.settings = {
                    step: this.step,
                    min: this.min,
                    max: this.max,
                    soundEnabled: this.soundEnabled
                };

                this.saveToStorage();

                // Animation de sauvegarde
                this.saveBtn.style.background = 'var(--success-color)';
                this.saveBtn.textContent = '✓ Sauvegardé';

                setTimeout(() => {
                    this.saveBtn.style.background = 'var(--primary-color)';
                    this.saveBtn.textContent = 'Sauvegarder';
                }, 2000);
            }

            applySettings() {
                this.stepInput.value = this.settings.step || 1;
                this.maxInput.value = this.settings.max || 1000;
                this.minInput.value = this.settings.min || -1000;
                this.soundCheckbox.checked = this.settings.soundEnabled || false;

                this.step = this.settings.step || 1;
                this.max = this.settings.max || 1000;
                this.min = this.settings.min || -1000;
                this.soundEnabled = this.settings.soundEnabled || false;
            }

            loadSettings() {
                const saved = localStorage.getItem('counterSettings');
                return saved ? JSON.parse(saved) : {
                    step: 1,
                    min: -1000,
                    max: 1000,
                    soundEnabled: true
                };
            }

            // Export/Import
            exportData() {
                const data = {
                    counter: this.counter,
                    history: this.history,
                    settings: this.settings,
                    stats: {
                        totalClicks: this.totalClicks,
                        sessionStart: this.sessionStart
                    }
                };

                const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);

                const a = document.createElement('a');
                a.href = url;
                a.download = `counter-data-${new Date().toISOString().split('T')[0]}.json`;
                a.click();

                URL.revokeObjectURL(url);
            }

            importData(file) {
                const reader = new FileReader();
                reader.onload = (e) => {
                    try {
                        const data = JSON.parse(e.target.result);
                        this.counter = data.counter || 0;
                        this.history = data.history || [];
                        this.settings = data.settings || this.settings;

                        if (data.stats) {
                            this.totalClicks = data.stats.totalClicks || 0;
                            this.sessionStart = data.stats.sessionStart || Date.now();
                        }

                        this.applySettings();
                        this.updateDisplay();
                        this.updateStats();
                        this.renderHistory();

                        console.log('Données importées avec succès');
                    } catch (error) {
                        console.error('Erreur lors de l\'import:', error);
                    }
                };
                reader.readAsText(file);
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.counterApp = new CounterApp();
        });

        // Fonctions globales
        function increment() { window.counterApp.increment(); }
        function decrement() { window.counterApp.decrement(); }
        function reset() { window.counterApp.reset(); }
        function exportData() { window.counterApp.exportData(); }
        function importData() {
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = '.json';
            input.onchange = (e) => {
                if (e.target.files[0]) {
                    window.counterApp.importData(e.target.files[0]);
                }
            };
            input.click();
        }
    </script>
</body>
</html>
