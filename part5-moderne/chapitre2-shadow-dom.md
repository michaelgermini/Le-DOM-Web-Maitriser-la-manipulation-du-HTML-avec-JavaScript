# 📖 Partie 5 : Le DOM et le Web moderne

## 🌟 Chapitre 2 : Le Shadow DOM et les Web Components

### 🎯 Objectifs du chapitre
- Comprendre le Shadow DOM et son encapsulation
- Maîtriser la création de Web Components
- Utiliser les templates et slots
- Implémenter des composants réutilisables
- Optimiser les performances des composants

---

### 🌟 Introduction

Le Shadow DOM et les Web Components sont des standards web modernes qui permettent de créer des composants encapsulés et réutilisables. Ils offrent un niveau d'abstraction supérieur au DOM traditionnel, avec un meilleur contrôle sur le style et le comportement.

### 🌚 Qu'est-ce que le Shadow DOM ?

#### **Encapsulation du DOM**
```javascript
// ✅ Shadow DOM - encapsulation
class CustomElement extends HTMLElement {
    constructor() {
        super();

        // Créer le Shadow DOM
        this.shadow = this.attachShadow({ mode: 'open' });

        // Contenu encapsulé
        this.shadow.innerHTML = `
            <style>
                :host {
                    display: block;
                    background: #f8f9fa;
                    border: 1px solid #dee2e6;
                    border-radius: 8px;
                    padding: 16px;
                }

                :host([disabled]) {
                    opacity: 0.5;
                    pointer-events: none;
                }

                .title {
                    color: var(--custom-title-color, #212529);
                    font-size: 18px;
                    margin-bottom: 8px;
                }
            </style>

            <div class="title">Mon Composant</div>
            <div class="content">
                <slot name="content">Contenu par défaut</slot>
            </div>
        `;
    }
}

// Enregistrement du composant
customElements.define('custom-element', CustomElement);
```

#### **Modes du Shadow DOM**
```javascript
// ✅ Mode ouvert (accessible depuis l'extérieur)
this.shadow = this.attachShadow({ mode: 'open' });

// ✅ Mode fermé (encapsulation stricte)
this.shadow = this.attachShadow({ mode: 'closed' });

// ✅ Différences
console.log(openElement.shadow); // Accessible
console.log(closedElement.shadow); // undefined
```

### 💡 Encadré : Avantages du Shadow DOM

| Avantage | Description | Exemple |
|----------|-------------|---------|
| **Encapsulation** | Styles et DOM isolés | Pas de conflits CSS |
| **Réutilisabilité** | Composants indépendants | Plugins, widgets |
| **Maintenance** | Code modulaire | Équipes distribuées |
| **Performance** | DOM optimisé | Rendu efficace |
| **Sécurité** | Isolation des scripts | Applications tierces |

### 🧩 Web Components

#### **Structure d'un Web Component**
```javascript
// ✅ Web Component complet
class TodoItem extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });

        // État du composant
        this._completed = false;
        this._text = this.getAttribute('text') || 'Todo item';
        this._priority = this.getAttribute('priority') || 'normal';

        this.render();
    }

    // Propriétés observées
    static get observedAttributes() {
        return ['text', 'completed', 'priority'];
    }

    // Cycle de vie - attribut modifié
    attributeChangedCallback(name, oldValue, newValue) {
        if (name === 'text') {
            this._text = newValue;
        } else if (name === 'completed') {
            this._completed = newValue === 'true';
        } else if (name === 'priority') {
            this._priority = newValue;
        }

        this.render();
    }

    // Cycle de vie - connexion au DOM
    connectedCallback() {
        console.log('Composant connecté');
        this.setupEventListeners();
    }

    // Cycle de vie - déconnexion du DOM
    disconnectedCallback() {
        console.log('Composant déconnecté');
        this.cleanup();
    }

    // Cycle de vie - adoption dans un nouveau document
    adoptedCallback() {
        console.log('Composant adopté');
    }

    setupEventListeners() {
        const checkbox = this.shadow.querySelector('.todo-checkbox');
        const deleteBtn = this.shadow.querySelector('.delete-btn');

        checkbox?.addEventListener('change', this.toggle.bind(this));
        deleteBtn?.addEventListener('click', this.delete.bind(this));
    }

    cleanup() {
        // Nettoyer les événements, timers, etc.
    }

    toggle() {
        this._completed = !this._completed;
        this.setAttribute('completed', this._completed.toString());

        // Émettre un événement personnalisé
        this.dispatchEvent(new CustomEvent('todoToggled', {
            detail: { completed: this._completed },
            bubbles: true
        }));
    }

    delete() {
        this.dispatchEvent(new CustomEvent('todoDeleted', {
            detail: { id: this.id },
            bubbles: true
        }));

        this.remove();
    }

    render() {
        this.shadow.innerHTML = `
            <style>
                :host {
                    display: flex;
                    align-items: center;
                    padding: 12px;
                    margin: 8px 0;
                    background: var(--todo-bg, #f8f9fa);
                    border: 1px solid var(--todo-border, #dee2e6);
                    border-radius: 8px;
                    transition: all 0.3s ease;
                }

                :host([completed]) {
                    background: #e8f5e8;
                    border-color: #28a745;
                    text-decoration: line-through;
                    opacity: 0.7;
                }

                :host([priority="high"]) {
                    border-left: 4px solid #dc3545;
                }

                :host([priority="low"]) {
                    border-left: 4px solid #17a2b8;
                }

                .todo-content {
                    flex: 1;
                    margin: 0 12px;
                }

                .todo-text {
                    font-size: 16px;
                    color: var(--todo-text, #212529);
                }

                .todo-priority {
                    font-size: 12px;
                    padding: 2px 8px;
                    border-radius: 12px;
                    background: var(--todo-priority-bg, #e9ecef);
                    color: var(--todo-priority-text, #495057);
                }

                .todo-actions {
                    display: flex;
                    gap: 8px;
                }

                .btn {
                    padding: 6px 12px;
                    border: none;
                    border-radius: 4px;
                    cursor: pointer;
                    font-size: 12px;
                    transition: all 0.2s ease;
                }

                .btn:hover {
                    transform: translateY(-1px);
                }
            </style>

            <input type="checkbox" class="todo-checkbox" ${this._completed ? 'checked' : ''}>

            <div class="todo-content">
                <div class="todo-text">${this._text}</div>
                <div class="todo-priority">${this._priority}</div>
            </div>

            <div class="todo-actions">
                <button class="btn delete-btn" style="background: #dc3545; color: white;">
                    🗑️
                </button>
            </div>
        `;
    }

    // Getters/Setters pour les propriétés
    get completed() {
        return this._completed;
    }

    set completed(value) {
        this._completed = value;
        this.setAttribute('completed', value.toString());
    }

    get text() {
        return this._text;
    }

    set text(value) {
        this._text = value;
        this.setAttribute('text', value);
    }
}

// Enregistrement
customElements.define('todo-item', TodoItem);
```

#### **Templates et slots**
```html
<!-- Template externe -->
<template id="card-template">
    <style>
        .card {
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 16px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .card-header {
            font-weight: bold;
            margin-bottom: 8px;
        }
    </style>

    <div class="card">
        <div class="card-header">
            <slot name="header">Titre par défaut</slot>
        </div>
        <div class="card-content">
            <slot>Contenu par défaut</slot>
        </div>
        <div class="card-footer">
            <slot name="footer"></slot>
        </div>
    </div>
</template>
```

```javascript
// ✅ Utilisation des templates
class CardComponent extends HTMLElement {
    constructor() {
        super();

        const template = document.getElementById('card-template');
        this.shadow = this.attachShadow({ mode: 'open' });

        // Cloner le template
        this.shadow.appendChild(template.content.cloneNode(true));
    }
}

customElements.define('custom-card', CardComponent);
```

### 🎯 Exemple pratique : Interface avec Web Components

```html
<!DOCTYPE html>
<html>
<head>
    <title>Interface Web Components</title>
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
            --border-radius: 8px;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .app {
            max-width: 1000px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .controls {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-bottom: 40px;
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: var(--border-radius);
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }

        .btn-primary {
            background: var(--primary-color);
            color: white;
        }

        .btn-success {
            background: var(--success-color);
            color: white;
        }

        .btn-danger {
            background: var(--danger-color);
            color: white;
        }

        .component-demo {
            background: white;
            border-radius: var(--border-radius);
            padding: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.15);
        }

        .component-demo h3 {
            margin-top: 0;
            color: var(--primary-color);
        }
    </style>
</head>
<body>
    <div class="app">
        <div class="header">
            <h1>🎨 Web Components Interface</h1>
            <p>Démonstration des Web Components modernes avec Shadow DOM</p>
        </div>

        <div class="controls">
            <button class="btn btn-primary" onclick="addTodo()">Ajouter Todo</button>
            <button class="btn btn-success" onclick="addCard()">Ajouter Card</button>
            <button class="btn btn-danger" onclick="clearAll()">Effacer</button>
        </div>

        <div class="dashboard">
            <div class="component-demo">
                <h3>📋 Todo List Component</h3>
                <todo-list id="todoList"></todo-list>
            </div>

            <div class="component-demo">
                <h3>📊 Stats Component</h3>
                <stats-display id="statsDisplay"></stats-display>
            </div>

            <div class="component-demo">
                <h3>🎛️ Custom Card</h3>
                <custom-card>
                    <span slot="header">Titre personnalisé</span>
                    <p>Contenu du slot par défaut</p>
                    <button slot="footer" onclick="showAlert()">Action</button>
                </custom-card>
            </div>

            <div class="component-demo">
                <h3>🎨 Theme Switcher</h3>
                <theme-switcher id="themeSwitcher"></theme-switcher>
            </div>
        </div>

        <div class="component-demo">
            <h3>📝 Modal Component</h3>
            <button class="btn btn-primary" onclick="showModal()">Ouvrir Modal</button>
            <modal-dialog id="mainModal">
                <h3 slot="header">Modal Title</h3>
                <div slot="content">
                    <p>Ceci est le contenu de la modal.</p>
                    <input type="text" placeholder="Tapez quelque chose...">
                </div>
                <div slot="footer">
                    <button class="btn" onclick="closeModal()">Annuler</button>
                    <button class="btn btn-primary" onclick="confirmModal()">Confirmer</button>
                </div>
            </modal-dialog>
        </div>
    </div>

    <!-- Templates -->
    <template id="todo-item-template">
        <style>
            :host {
                display: flex;
                align-items: center;
                padding: 12px;
                margin: 8px 0;
                background: var(--todo-bg, #f8f9fa);
                border: 1px solid var(--todo-border, #dee2e6);
                border-radius: 8px;
                transition: all 0.3s ease;
                cursor: pointer;
            }

            :host(:hover) {
                transform: translateX(5px);
                box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            }

            :host([completed]) {
                background: #e8f5e8;
                border-color: #28a745;
                text-decoration: line-through;
                opacity: 0.7;
            }

            .todo-checkbox {
                margin-right: 12px;
                transform: scale(1.2);
            }

            .todo-content {
                flex: 1;
                margin: 0 12px;
            }

            .todo-text {
                font-size: 16px;
                color: var(--todo-text, #212529);
            }

            .todo-priority {
                font-size: 12px;
                padding: 2px 8px;
                border-radius: 12px;
                background: var(--todo-priority-bg, #e9ecef);
                color: var(--todo-priority-text, #495057);
                margin-top: 4px;
            }

            .todo-actions {
                display: flex;
                gap: 8px;
            }

            .btn {
                padding: 6px 12px;
                border: none;
                border-radius: 4px;
                cursor: pointer;
                font-size: 12px;
                transition: all 0.2s ease;
            }

            .btn:hover {
                transform: translateY(-1px);
            }
        </style>

        <input type="checkbox" class="todo-checkbox">
        <div class="todo-content">
            <div class="todo-text"></div>
            <div class="todo-priority"></div>
        </div>
        <div class="todo-actions">
            <button class="btn delete-btn" style="background: #dc3545; color: white;">🗑️</button>
        </div>
    </template>

    <template id="card-template">
        <style>
            :host {
                display: block;
                background: white;
                border: 1px solid #ddd;
                border-radius: 8px;
                padding: 16px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1);
                margin: 10px 0;
            }

            .card-header {
                font-weight: bold;
                font-size: 18px;
                margin-bottom: 8px;
                color: var(--primary-color);
            }

            .card-content {
                margin-bottom: 12px;
                line-height: 1.5;
            }

            .card-footer {
                border-top: 1px solid #eee;
                padding-top: 8px;
                text-align: right;
            }
        </style>

        <div class="card-header">
            <slot name="header">Titre par défaut</slot>
        </div>
        <div class="card-content">
            <slot>Contenu par défaut</slot>
        </div>
        <div class="card-footer">
            <slot name="footer"></slot>
        </div>
    </template>

    <script>
        // Todo Item Component
        class TodoItem extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                const template = document.getElementById('todo-item-template');
                this.shadow.appendChild(template.content.cloneNode(true));

                this.textElement = this.shadow.querySelector('.todo-text');
                this.priorityElement = this.shadow.querySelector('.todo-priority');
                this.checkbox = this.shadow.querySelector('.todo-checkbox');
                this.deleteBtn = this.shadow.querySelector('.delete-btn');

                this.completed = this.getAttribute('completed') === 'true';
                this.text = this.getAttribute('text') || 'Todo item';
                this.priority = this.getAttribute('priority') || 'normal';

                this.setupEvents();
                this.render();
            }

            static get observedAttributes() {
                return ['text', 'completed', 'priority'];
            }

            attributeChangedCallback(name, oldValue, newValue) {
                if (name === 'text') this.text = newValue;
                if (name === 'completed') this.completed = newValue === 'true';
                if (name === 'priority') this.priority = newValue;

                this.render();
            }

            setupEvents() {
                this.checkbox.addEventListener('change', this.toggle.bind(this));
                this.deleteBtn.addEventListener('click', this.delete.bind(this));
            }

            toggle() {
                this.completed = this.checkbox.checked;
                this.setAttribute('completed', this.completed.toString());

                this.dispatchEvent(new CustomEvent('todoToggled', {
                    detail: { completed: this.completed },
                    bubbles: true
                }));
            }

            delete() {
                this.dispatchEvent(new CustomEvent('todoDeleted', {
                    detail: { id: this.id },
                    bubbles: true
                }));

                this.remove();
            }

            render() {
                this.textElement.textContent = this.text;
                this.priorityElement.textContent = this.priority;
                this.checkbox.checked = this.completed;

                // Classes CSS
                this.classList.toggle('completed', this.completed);

                // Styles dynamiques
                const priorityColors = {
                    high: { bg: '#f8d7da', text: '#721c24' },
                    normal: { bg: '#e9ecef', text: '#495057' },
                    low: { bg: '#d1ecf1', text: '#0c5460' }
                };

                const colors = priorityColors[this.priority] || priorityColors.normal;
                this.priorityElement.style.backgroundColor = colors.bg;
                this.priorityElement.style.color = colors.text;
            }
        }

        // Todo List Component
        class TodoList extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                this.todos = [];
                this.nextId = 1;

                this.shadow.innerHTML = `
                    <style>
                        :host {
                            display: block;
                        }

                        .todo-input {
                            width: 100%;
                            padding: 12px;
                            border: 1px solid #ddd;
                            border-radius: 4px;
                            margin-bottom: 20px;
                            font-size: 16px;
                        }

                        .todo-container {
                            max-height: 400px;
                            overflow-y: auto;
                        }

                        .todo-stats {
                            margin-top: 15px;
                            padding: 10px;
                            background: #f8f9fa;
                            border-radius: 4px;
                            font-size: 14px;
                            color: #6c757d;
                        }
                    </style>

                    <input type="text" class="todo-input" placeholder="Nouvelle tâche...">
                    <div class="todo-container"></div>
                    <div class="todo-stats"></div>
                `;

                this.input = this.shadow.querySelector('.todo-input');
                this.container = this.shadow.querySelector('.todo-container');
                this.stats = this.shadow.querySelector('.todo-stats');

                this.setupEvents();
            }

            setupEvents() {
                this.input.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        this.addTodo();
                    }
                });

                this.addEventListener('todoDeleted', this.handleTodoDeleted.bind(this));
                this.addEventListener('todoToggled', this.handleTodoToggled.bind(this));
            }

            addTodo() {
                const text = this.input.value.trim();
                if (text) {
                    const todoItem = document.createElement('todo-item');
                    todoItem.setAttribute('text', text);
                    todoItem.setAttribute('priority', this.getRandomPriority());
                    todoItem.id = `todo-${this.nextId++}`;

                    this.container.appendChild(todoItem);
                    this.input.value = '';
                    this.updateStats();
                }
            }

            getRandomPriority() {
                const priorities = ['low', 'normal', 'high'];
                return priorities[Math.floor(Math.random() * priorities.length)];
            }

            handleTodoDeleted(e) {
                this.updateStats();
            }

            handleTodoToggled(e) {
                this.updateStats();
            }

            updateStats() {
                const todos = this.container.querySelectorAll('todo-item');
                const completed = this.container.querySelectorAll('todo-item[completed]');

                this.stats.textContent = `${todos.length} tâches (${completed.length} terminées)`;
            }
        }

        // Stats Display Component
        class StatsDisplay extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                this.stats = {
                    components: 0,
                    events: 0,
                    renders: 0
                };

                this.shadow.innerHTML = `
                    <style>
                        :host {
                            display: block;
                        }

                        .stats-grid {
                            display: grid;
                            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
                            gap: 15px;
                        }

                        .stat-card {
                            background: linear-gradient(135deg, var(--primary-color), var(--info-color));
                            color: white;
                            padding: 15px;
                            border-radius: 8px;
                            text-align: center;
                            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
                        }

                        .stat-number {
                            font-size: 24px;
                            font-weight: bold;
                            margin-bottom: 5px;
                        }

                        .stat-label {
                            font-size: 12px;
                            opacity: 0.9;
                        }
                    </style>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number" id="componentsCount">0</div>
                            <div class="stat-label">Composants</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number" id="eventsCount">0</div>
                            <div class="stat-label">Événements</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number" id="rendersCount">0</div>
                            <div class="stat-label">Renders</div>
                        </div>
                    </div>
                `;

                this.componentsCount = this.shadow.getElementById('componentsCount');
                this.eventsCount = this.shadow.getElementById('eventsCount');
                this.rendersCount = this.shadow.getElementById('rendersCount');

                this.startMonitoring();
            }

            startMonitoring() {
                // Surveiller les composants
                const observer = new MutationObserver((mutations) => {
                    mutations.forEach((mutation) => {
                        this.stats.components += mutation.addedNodes.length;
                        this.stats.components -= mutation.removedNodes.length;
                        this.updateDisplay();
                    });
                });

                observer.observe(document.body, { childList: true, subtree: true });

                // Simuler des événements
                setInterval(() => {
                    this.stats.events++;
                    this.updateDisplay();
                }, 2000);

                // Simuler des renders
                setInterval(() => {
                    this.stats.renders++;
                    this.updateDisplay();
                }, 1000);

                this.updateDisplay();
            }

            updateDisplay() {
                this.componentsCount.textContent = this.stats.components;
                this.eventsCount.textContent = this.stats.events;
                this.rendersCount.textContent = this.stats.renders;
            }
        }

        // Modal Dialog Component
        class ModalDialog extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                this.isOpen = false;

                this.shadow.innerHTML = `
                    <style>
                        :host {
                            display: none;
                            position: fixed;
                            top: 0;
                            left: 0;
                            width: 100%;
                            height: 100%;
                            z-index: 1000;
                        }

                        .modal-backdrop {
                            position: absolute;
                            top: 0;
                            left: 0;
                            width: 100%;
                            height: 100%;
                            background: rgba(0,0,0,0.5);
                            backdrop-filter: blur(2px);
                        }

                        .modal-container {
                            position: absolute;
                            top: 50%;
                            left: 50%;
                            transform: translate(-50%, -50%);
                            background: white;
                            border-radius: 12px;
                            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
                            max-width: 500px;
                            width: 90%;
                            max-height: 80vh;
                            overflow-y: auto;
                        }

                        .modal-header {
                            padding: 20px;
                            border-bottom: 1px solid #eee;
                    }

                        .modal-content {
                            padding: 20px;
                        }

                        .modal-footer {
                            padding: 20px;
                            border-top: 1px solid #eee;
                            text-align: right;
                        }

                        .btn {
                            padding: 8px 16px;
                            border: none;
                            border-radius: 4px;
                            cursor: pointer;
                            margin-left: 8px;
                        }
                    </style>

                    <div class="modal-backdrop"></div>
                    <div class="modal-container">
                        <div class="modal-header">
                            <slot name="header">Modal Header</slot>
                        </div>
                        <div class="modal-content">
                            <slot name="content">Modal Content</slot>
                        </div>
                        <div class="modal-footer">
                            <slot name="footer">Modal Footer</slot>
                        </div>
                    </div>
                `;

                this.backdrop = this.shadow.querySelector('.modal-backdrop');
                this.setupEvents();
            }

            setupEvents() {
                this.backdrop.addEventListener('click', () => this.close());
                document.addEventListener('keydown', (e) => {
                    if (e.key === 'Escape' && this.isOpen) {
                        this.close();
                    }
                });
            }

            open() {
                this.style.display = 'block';
                this.isOpen = true;

                // Animation d'ouverture
                requestAnimationFrame(() => {
                    this.shadow.querySelector('.modal-container').style.transform = 'translate(-50%, -50%) scale(1)';
                    this.shadow.querySelector('.modal-container').style.opacity = '1';
                });

                // Focus management
                this.shadow.querySelector('.modal-container').focus();
            }

            close() {
                this.isOpen = false;

                // Animation de fermeture
                const container = this.shadow.querySelector('.modal-container');
                container.style.transform = 'translate(-50%, -50%) scale(0.9)';
                container.style.opacity = '0';

                setTimeout(() => {
                    this.style.display = 'none';
                    container.style.transform = 'translate(-50%, -50%) scale(0.9)';
                    container.style.opacity = '0';
                }, 300);
            }
        }

        // Theme Switcher Component
        class ThemeSwitcher extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                this.themes = ['light', 'dark', 'high-contrast'];
                this.currentTheme = 0;

                this.shadow.innerHTML = `
                    <style>
                        :host {
                            display: block;
                        }

                        .theme-switcher {
                            display: flex;
                            gap: 10px;
                            padding: 15px;
                            background: rgba(255,255,255,0.1);
                            border-radius: 8px;
                            backdrop-filter: blur(10px);
                        }

                        .theme-btn {
                            padding: 8px 16px;
                            border: 1px solid rgba(255,255,255,0.3);
                            background: transparent;
                            color: white;
                            border-radius: 20px;
                            cursor: pointer;
                            transition: all 0.3s ease;
                        }

                        .theme-btn.active {
                            background: var(--primary-color);
                            border-color: var(--primary-color);
                        }

                        .theme-btn:hover {
                            background: rgba(255,255,255,0.2);
                        }
                    </style>

                    <div class="theme-switcher">
                        <button class="theme-btn active" data-theme="light">☀️</button>
                        <button class="theme-btn" data-theme="dark">🌙</button>
                        <button class="theme-btn" data-theme="high-contrast">⚫</button>
                    </div>
                `;

                this.buttons = this.shadow.querySelectorAll('.theme-btn');
                this.setupEvents();
            }

            setupEvents() {
                this.buttons.forEach((btn, index) => {
                    btn.addEventListener('click', () => {
                        this.setTheme(index);
                    });
                });
            }

            setTheme(index) {
                this.currentTheme = index;

                // Mettre à jour l'état actif
                this.buttons.forEach((btn, i) => {
                    btn.classList.toggle('active', i === index);
                });

                // Appliquer le thème
                const theme = this.themes[index];
                document.body.className = `theme-${theme}`;

                // Émettre un événement
                this.dispatchEvent(new CustomEvent('themeChanged', {
                    detail: { theme },
                    bubbles: true
                }));
            }
        }

        // Card Component
        class CustomCard extends HTMLElement {
            constructor() {
                super();

                this.shadow = this.attachShadow({ mode: 'open' });
                const template = document.getElementById('card-template');
                this.shadow.appendChild(template.content.cloneNode(true));
            }
        }

        // Enregistrement des composants
        customElements.define('todo-item', TodoItem);
        customElements.define('todo-list', TodoList);
        customElements.define('stats-display', StatsDisplay);
        customElements.define('modal-dialog', ModalDialog);
        customElements.define('theme-switcher', ThemeSwitcher);
        customElements.define('custom-card', CustomCard);

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            console.log('Web Components initialisés');
        });

        // Fonctions globales
        function addTodo() {
            const todoList = document.getElementById('todoList');
            const input = todoList.shadow.querySelector('.todo-input');
            input.focus();

            // Simulation d'ajout
            setTimeout(() => {
                const todoItem = document.createElement('todo-item');
                todoItem.setAttribute('text', `Tâche ${Date.now()}`);
                todoItem.setAttribute('priority', 'normal');
                todoList.shadow.querySelector('.todo-container').appendChild(todoItem);
            }, 500);
        }

        function addCard() {
            const card = document.createElement('custom-card');
            card.innerHTML = `
                <span slot="header">Card ${Date.now()}</span>
                <p>Card ajoutée dynamiquement</p>
                <button slot="footer" onclick="this.parentElement.parentElement.remove()">Supprimer</button>
            `;
            document.querySelector('.component-demo:last-child').appendChild(card);
        }

        function clearAll() {
            document.querySelectorAll('todo-item, custom-card').forEach(el => el.remove());
        }

        function showModal() {
            document.getElementById('mainModal').open();
        }

        function closeModal() {
            document.getElementById('mainModal').close();
        }

        function confirmModal() {
            alert('Action confirmée !');
            closeModal();
        }

        function showAlert() {
            alert('Bouton cliqué !');
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.2.1

**Objectif :** Créer un composant de carousel

```javascript
// Implémenter un carousel avec Shadow DOM
class ImageCarousel extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.currentIndex = 0;
        this.autoplayInterval = null;
        this.isPlaying = false;

        this.images = Array.from(this.querySelectorAll('img')).map(img => ({
            src: img.src,
            alt: img.alt,
            caption: img.getAttribute('data-caption') || ''
        }));

        this.render();
        this.setupEvents();
    }

    render() {
        this.shadow.innerHTML = `
            <style>
                :host {
                    display: block;
                    width: 100%;
                    max-width: 800px;
                    margin: 0 auto;
                    border-radius: 12px;
                    overflow: hidden;
                    box-shadow: 0 8px 24px rgba(0,0,0,0.15);
                }

                .carousel-container {
                    position: relative;
                    height: 400px;
                    overflow: hidden;
                }

                .carousel-slide {
                    position: absolute;
                    top: 0;
                    left: 0;
                    width: 100%;
                    height: 100%;
                    opacity: 0;
                    transform: translateX(100%);
                    transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
                }

                .carousel-slide.active {
                    opacity: 1;
                    transform: translateX(0);
                }

                .carousel-slide.prev {
                    transform: translateX(-100%);
                }

                .carousel-slide.next {
                    transform: translateX(100%);
                }

                .carousel-image {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }

                .carousel-caption {
                    position: absolute;
                    bottom: 0;
                    left: 0;
                    right: 0;
                    background: linear-gradient(transparent, rgba(0,0,0,0.7));
                    color: white;
                    padding: 30px 20px 20px;
                    font-size: 16px;
                    transform: translateY(100%);
                    transition: transform 0.3s ease;
                }

                .carousel-slide.active .carousel-caption {
                    transform: translateY(0);
                }

                .carousel-controls {
                    position: absolute;
                    top: 50%;
                    width: 100%;
                    display: flex;
                    justify-content: space-between;
                    padding: 0 20px;
                    transform: translateY(-50%);
                }

                .carousel-btn {
                    background: rgba(255,255,255,0.9);
                    border: none;
                    width: 50px;
                    height: 50px;
                    border-radius: 50%;
                    cursor: pointer;
                    font-size: 20px;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    transition: all 0.3s ease;
                    backdrop-filter: blur(10px);
                }

                .carousel-btn:hover {
                    background: white;
                    transform: scale(1.1);
                }

                .carousel-indicators {
                    position: absolute;
                    bottom: 20px;
                    left: 50%;
                    transform: translateX(-50%);
                    display: flex;
                    gap: 8px;
                }

                .indicator {
                    width: 12px;
                    height: 12px;
                    border-radius: 50%;
                    border: 2px solid rgba(255,255,255,0.5);
                    cursor: pointer;
                    transition: all 0.3s ease;
                }

                .indicator.active {
                    background: white;
                    border-color: white;
                }

                .carousel-autoplay {
                    position: absolute;
                    top: 20px;
                    right: 20px;
                    background: rgba(0,0,0,0.5);
                    color: white;
                    border: none;
                    padding: 8px 12px;
                    border-radius: 20px;
                    cursor: pointer;
                    font-size: 12px;
                    backdrop-filter: blur(10px);
                }
            </style>

            <div class="carousel-container">
                ${this.images.map((image, index) => `
                    <div class="carousel-slide ${index === 0 ? 'active' : ''}" data-index="${index}">
                        <img src="${image.src}" alt="${image.alt}" class="carousel-image">
                        <div class="carousel-caption">${image.caption}</div>
                    </div>
                `).join('')}

                <div class="carousel-controls">
                    <button class="carousel-btn" data-action="prev">❮</button>
                    <button class="carousel-btn" data-action="next">❯</button>
                </div>

                <div class="carousel-indicators">
                    ${this.images.map((_, index) => `
                        <div class="indicator ${index === 0 ? 'active' : ''}" data-index="${index}"></div>
                    `).join('')}
                </div>

                <button class="carousel-autoplay">▶️ Lecture auto</button>
            </div>
        `;

        this.slides = this.shadow.querySelectorAll('.carousel-slide');
        this.indicators = this.shadow.querySelectorAll('.indicator');
        this.autoplayBtn = this.shadow.querySelector('.carousel-autoplay');
    }

    setupEvents() {
        // Navigation
        this.shadow.addEventListener('click', (e) => {
            const action = e.target.dataset.action;
            if (action === 'prev') {
                this.previousSlide();
            } else if (action === 'next') {
                this.nextSlide();
            }
        });

        // Indicateurs
        this.indicators.forEach((indicator, index) => {
            indicator.addEventListener('click', () => this.goToSlide(index));
        });

        // Autoplay
        this.autoplayBtn.addEventListener('click', () => this.toggleAutoplay());

        // Navigation clavier
        this.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') this.previousSlide();
            if (e.key === 'ArrowRight') this.nextSlide();
            if (e.key === ' ') this.toggleAutoplay();
        });

        // Pause au survol
        this.addEventListener('mouseenter', () => this.pauseAutoplay());
        this.addEventListener('mouseleave', () => this.resumeAutoplay());
    }

    goToSlide(index) {
        if (this.isTransitioning) return;

        this.isTransitioning = true;

        // Mettre à jour les slides
        this.slides[this.currentIndex].classList.remove('active');
        this.indicators[this.currentIndex].classList.remove('active');

        this.currentIndex = index;

        this.slides[this.currentIndex].classList.add('active');
        this.indicators[this.currentIndex].classList.add('active');

        // Animation
        requestAnimationFrame(() => {
            const direction = index > this.currentIndex ? 'next' : 'prev';

            this.slides.forEach((slide, i) => {
                slide.classList.remove('prev', 'next');

                if (i === this.currentIndex) {
                    slide.classList.add('active');
                } else if (direction === 'next' && i < this.currentIndex) {
                    slide.classList.add('prev');
                } else if (direction === 'prev' && i > this.currentIndex) {
                    slide.classList.add('next');
                }
            });

            setTimeout(() => {
                this.isTransitioning = false;
            }, 500);
        });
    }

    previousSlide() {
        const prevIndex = this.currentIndex === 0 ? this.images.length - 1 : this.currentIndex - 1;
        this.goToSlide(prevIndex);
    }

    nextSlide() {
        const nextIndex = (this.currentIndex + 1) % this.images.length;
        this.goToSlide(nextIndex);
    }

    toggleAutoplay() {
        if (this.isPlaying) {
            this.pauseAutoplay();
        } else {
            this.startAutoplay();
        }
    }

    startAutoplay() {
        this.isPlaying = true;
        this.autoplayInterval = setInterval(() => {
            this.nextSlide();
        }, 3000);

        this.autoplayBtn.textContent = '⏸️ Pause';
        this.autoplayBtn.style.background = 'rgba(220,53,69,0.8)';
    }

    pauseAutoplay() {
        if (this.autoplayInterval) {
            clearInterval(this.autoplayInterval);
            this.autoplayInterval = null;
        }
        this.isPlaying = false;
        this.autoplayBtn.textContent = '▶️ Lecture auto';
        this.autoplayBtn.style.background = 'rgba(0,0,0,0.5)';
    }

    resumeAutoplay() {
        if (this.isPlaying && !this.autoplayInterval) {
            this.startAutoplay();
        }
    }

    // Cycle de vie
    connectedCallback() {
        console.log('Carousel connected');
        this.setAttribute('tabindex', '0'); // Focusable
    }

    disconnectedCallback() {
        this.pauseAutoplay();
        console.log('Carousel disconnected');
    }
}

// Enregistrement
customElements.define('image-carousel', ImageCarousel);

// Utilisation
const carousel = document.createElement('image-carousel');
carousel.innerHTML = `
    <img src="https://picsum.photos/800/400?random=1" alt="Image 1" data-caption="Première image">
    <img src="https://picsum.photos/800/400?random=2" alt="Image 2" data-caption="Deuxième image">
    <img src="https://picsum.photos/800/400?random=3" alt="Image 3" data-caption="Troisième image">
`;

document.body.appendChild(carousel);
```

### ✅ Bonnes pratiques Web Components

#### ✓ **Encapsulation avec Shadow DOM**
```javascript
// ✅ Shadow DOM pour l'isolation
this.shadow = this.attachShadow({ mode: 'open' });

// ✅ Styles encapsulés
this.shadow.innerHTML = `
    <style>
        :host {
            display: block;
            /* Styles isolés */
        }
    </style>
    <div>Contenu</div>
`;
```

#### ✓ **Gestion du cycle de vie**
```javascript
// ✅ Cycle de vie complet
class MyComponent extends HTMLElement {
    constructor() {
        super();
        // Initialisation
    }

    connectedCallback() {
        // Connexion au DOM
        this.setupEvents();
    }

    disconnectedCallback() {
        // Déconnexion du DOM
        this.cleanup();
    }

    attributeChangedCallback(name, oldValue, newValue) {
        // Attribut modifié
        this.updateState();
    }

    adoptedCallback() {
        // Adoption dans un nouveau document
        this.reinitialize();
    }
}
```

#### ✓ **Attributs observés**
```javascript
// ✅ Propriétés réactives
static get observedAttributes() {
    return ['title', 'visible', 'data-value'];
}

attributeChangedCallback(name, oldValue, newValue) {
    switch (name) {
        case 'title':
            this.updateTitle(newValue);
            break;
        case 'visible':
            this.toggleVisibility(newValue === 'true');
            break;
    }
}
```

#### ✓ **Slots pour la composition**
```html
<!-- Template avec slots -->
<template>
    <div class="component">
        <header>
            <slot name="header">Titre par défaut</slot>
        </header>
        <main>
            <slot>Contenu par défaut</slot>
        </main>
        <footer>
            <slot name="footer"></slot>
        </footer>
    </div>
</template>
```

```javascript
// ✅ Utilisation des slots
class SlottedComponent extends HTMLElement {
    constructor() {
        super();
        const template = document.getElementById('template');
        this.shadow = this.attachShadow({ mode: 'open' });
        this.shadow.appendChild(template.content.cloneNode(true));
    }
}
```

### 📊 Performance : Web Components

| Aspect | Performance | Usage | Complexité |
|--------|-------------|-------|------------|
| **Shadow DOM** | ⭐⭐⭐⭐⭐ | Composants isolés | ⭐⭐ |
| **Templates** | ⭐⭐⭐⭐⭐ | Rendu optimisé | ⭐⭐ |
| **Slots** | ⭐⭐⭐⭐ | Composition flexible | ⭐⭐⭐ |
| **Custom Elements** | ⭐⭐⭐⭐ | Composants natifs | ⭐⭐ |
| **CSS Variables** | ⭐⭐⭐⭐⭐ | Thèmes dynamiques | ⭐⭐ |

### 🔧 Web Components avancés

#### **Form-associated custom elements**
```javascript
// ✅ Composants de formulaire
class CustomInput extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.internals = this.attachInternals();

        this.shadow.innerHTML = `
            <style>
                :host {
                    display: block;
                }

                input {
                    width: 100%;
                    padding: 8px;
                    border: 1px solid #ccc;
                    border-radius: 4px;
                }
            </style>
            <input type="text">
        `;

        this.input = this.shadow.querySelector('input');
        this.setupFormIntegration();
    }

    setupFormIntegration() {
        // Intégration avec les formulaires
        this.internals.setFormValue(this.input.value);

        this.input.addEventListener('input', () => {
            this.internals.setFormValue(this.input.value);
            this.checkValidity();
        });
    }

    checkValidity() {
        const isValid = this.input.value.length >= 3;
        this.internals.setValidity(
            isValid ? {} : { customError: 'Minimum 3 caractères' },
            isValid ? '' : 'Minimum 3 caractères'
        );
        return isValid;
    }

    // API Form
    get value() {
        return this.input.value;
    }

    set value(val) {
        this.input.value = val;
        this.internals.setFormValue(val);
    }

    get name() {
        return this.getAttribute('name');
    }

    get form() {
        return this.internals.form;
    }
}

// Enregistrement avec association de formulaire
customElements.define('custom-input', CustomInput, { extends: 'input' });
```

#### **Web Components avec hooks**
```javascript
// ✅ Hooks pour Web Components
class ComponentWithHooks extends HTMLElement {
    constructor() {
        super();
        this.hooks = [];
        this.hookIndex = 0;

        this.init();
    }

    init() {
        this.render();
        this.setupEffects();
    }

    // Hook useState
    useState(initialValue) {
        const hookIndex = this.hookIndex++;

        if (!this.hooks[hookIndex]) {
            this.hooks[hookIndex] = {
                value: initialValue,
                setValue: (newValue) => {
                    this.hooks[hookIndex].value = newValue;
                    this.update();
                }
            };
        }

        return [this.hooks[hookIndex].value, this.hooks[hookIndex].setValue];
    }

    // Hook useEffect
    useEffect(callback, dependencies) {
        const hookIndex = this.hookIndex++;

        if (!this.hooks[hookIndex]) {
            this.hooks[hookIndex] = { deps: dependencies, cleanup: null };
        }

        const hook = this.hooks[hookIndex];
        const depsChanged = !dependencies || dependencies.some((dep, index) =>
            dep !== hook.deps?.[index]
        );

        if (depsChanged) {
            if (hook.cleanup) hook.cleanup();
            hook.cleanup = callback();
            hook.deps = dependencies;
        }
    }

    update() {
        this.hookIndex = 0; // Reset pour le re-render
        this.render();
    }

    render() {
        // Implémentation du rendu
    }

    setupEffects() {
        // Configuration des effets
    }
}
```

### 🎓 Exercice avancé : Component Library

```javascript
// Créer une bibliothèque de composants
class ComponentLibrary {
    constructor() {
        this.components = new Map();
        this.registry = new Map();
        this.styles = new Set();
    }

    // Enregistrer un composant
    register(name, componentClass, options = {}) {
        this.components.set(name, componentClass);
        this.registry.set(name, options);

        // Enregistrement automatique
        if (options.autoDefine !== false) {
            customElements.define(name, componentClass);
        }

        return this;
    }

    // Créer une instance
    create(name, props = {}) {
        const componentClass = this.components.get(name);
        if (!componentClass) {
            throw new Error(`Component ${name} not found`);
        }

        const element = document.createElement(name);

        // Appliquer les propriétés
        Object.entries(props).forEach(([key, value]) => {
            if (key === 'children') {
                element.append(...(Array.isArray(value) ? value : [value]));
            } else if (key === 'style') {
                Object.assign(element.style, value);
            } else {
                element.setAttribute(key, value);
            }
        });

        return element;
    }

    // Styles globaux
    addGlobalStyles(css) {
        const style = document.createElement('style');
        style.textContent = css;
        document.head.appendChild(style);
        this.styles.add(style);

        return this;
    }

    // Thèmes
    setTheme(themeName, variables) {
        const root = document.documentElement;

        Object.entries(variables).forEach(([property, value]) => {
            root.style.setProperty(`--${themeName}-${property}`, value);
        });

        root.className = `theme-${themeName}`;

        return this;
    }

    // Utilitaires
    query(selector) {
        return document.querySelector(selector);
    }

    queryAll(selector) {
        return document.querySelectorAll(selector);
    }

    // Export/Import
    export() {
        return {
            components: Array.from(this.components.keys()),
            registry: Object.fromEntries(this.registry),
            styles: Array.from(this.styles).map(style => style.textContent)
        };
    }

    import(config) {
        config.components.forEach(name => {
            // Recréer les composants
        });

        config.styles.forEach(css => {
            this.addGlobalStyles(css);
        });

        return this;
    }
}

// Composants de la bibliothèque
class Button extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.variant = this.getAttribute('variant') || 'primary';
        this.size = this.getAttribute('size') || 'medium';
        this.disabled = this.hasAttribute('disabled');

        this.render();
    }

    static get observedAttributes() {
        return ['variant', 'size', 'disabled'];
    }

    attributeChangedCallback(name, oldValue, newValue) {
        if (name === 'variant' || name === 'size' || name === 'disabled') {
            this.render();
        }
    }

    render() {
        const variants = {
            primary: { bg: 'var(--primary-color)', color: 'white' },
            secondary: { bg: 'var(--secondary-color)', color: 'white' },
            success: { bg: 'var(--success-color)', color: 'white' },
            danger: { bg: 'var(--danger-color)', color: 'white' }
        };

        const sizes = {
            small: { padding: '6px 12px', fontSize: '12px' },
            medium: { padding: '10px 20px', fontSize: '14px' },
            large: { padding: '14px 28px', fontSize: '16px' }
        };

        const variant = variants[this.variant] || variants.primary;
        const size = sizes[this.size] || sizes.medium;

        this.shadow.innerHTML = `
            <style>
                :host {
                    display: inline-block;
                }

                button {
                    border: none;
                    border-radius: var(--border-radius, 4px);
                    cursor: pointer;
                    font-family: inherit;
                    transition: all 0.3s ease;
                    ${Object.entries(size).map(([prop, value]) => `${prop.replace(/([A-Z])/g, '-$1').toLowerCase()}: ${value};`).join('\n')}
                    ${Object.entries(variant).map(([prop, value]) => `background: ${value}; color: ${variant.color};`).join('\n')}
                }

                button:hover:not(:disabled) {
                    transform: translateY(-2px);
                    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
                }

                button:disabled {
                    opacity: 0.5;
                    cursor: not-allowed;
                    transform: none;
                }
            </style>
            <button type="button" ${this.disabled ? 'disabled' : ''}>
                <slot>Button</slot>
            </button>
        `;
    }
}

class Card extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.elevation = this.getAttribute('elevation') || '1';

        this.render();
    }

    static get observedAttributes() {
        return ['elevation'];
    }

    attributeChangedCallback(name, oldValue, newValue) {
        if (name === 'elevation') {
            this.elevation = newValue;
            this.updateElevation();
        }
    }

    render() {
        this.shadow.innerHTML = `
            <style>
                :host {
                    display: block;
                    border-radius: var(--border-radius, 8px);
                    overflow: hidden;
                    transition: box-shadow 0.3s ease;
                }

                .card-content {
                    padding: 20px;
                }
            </style>
            <div class="card-content">
                <slot></slot>
            </div>
        `;

        this.updateElevation();
    }

    updateElevation() {
        const elevations = {
            '1': '0 2px 4px rgba(0,0,0,0.1)',
            '2': '0 4px 8px rgba(0,0,0,0.12)',
            '3': '0 6px 12px rgba(0,0,0,0.15)',
            '4': '0 8px 16px rgba(0,0,0,0.18)',
            '5': '0 12px 24px rgba(0,0,0,0.2)'
        };

        this.shadow.host.style.boxShadow = elevations[this.elevation] || elevations['1'];
    }
}

// Utilisation de la bibliothèque
const library = new ComponentLibrary();

library
    .register('ui-button', Button)
    .register('ui-card', Card)
    .addGlobalStyles(`
        :root {
            --primary-color: #007bff;
            --secondary-color: #6c757d;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --border-radius: 8px;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }
    `);

// Création d'éléments
const button = library.create('ui-button', {
    variant: 'primary',
    size: 'large',
    children: 'Cliquez-moi'
});

const card = library.create('ui-card', {
    elevation: '3',
    children: [
        library.create('ui-button', { variant: 'success', children: 'Action' }),
        library.create('ui-button', { variant: 'danger', children: 'Danger' })
    ]
});

document.body.appendChild(button);
document.body.appendChild(card);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages du Shadow DOM ?
2. Comment créer un Web Component accessible ?
3. Quand utiliser les templates vs innerHTML ?
4. Comment gérer les événements dans les Web Components ?
5. Quelles sont les différences entre mode ouvert et fermé ?

**Exercice :** Créez un système de formulaires avec des composants Web Components validés.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Shadow DOM** : Encapsulation CSS et DOM
- ✅ **Web Components** : Composants natifs et réutilisables
- ✅ **Templates** : Rendu optimisé avec slots
- ✅ **Cycle de vie** : connectedCallback, disconnectedCallback
- ✅ **Attributs observés** : Réactivité automatique
- ✅ **Form integration** : Composants de formulaire

**Vocabulaire :**
- **Shadow DOM** : DOM encapsulé et isolé
- **Web Components** : Standard de composants natifs
- **Custom Elements** : Éléments HTML personnalisés
- **Templates** : Modèles HTML réutilisables
- **Slots** : Points d'insertion pour le contenu

### 🚀 Prochain chapitre

Le [Chapitre 3](chapitre3-mutation-observer.md) explore l'API MutationObserver pour surveiller les changements du DOM.

---

**📚 Référence :** [MDN Web Components](https://developer.mozilla.org/fr/docs/Web/Web_Components)
