# 📖 Partie 3 : Les événements

## 🎧 Chapitre 2 : addEventListener et le bubbling/capturing

### 🎯 Objectifs du chapitre
- Maîtriser addEventListener et ses options
- Comprendre le bubbling et capturing en détail
- Utiliser les options d'événement avancées
- Optimiser la gestion des événements multiples
- Gérer les événements avec des patterns avancés

---

### 🌟 Introduction

`addEventListener` est la méthode standard et recommandée pour gérer les événements DOM. Elle offre un contrôle précis sur la propagation, permet de gérer plusieurs handlers pour le même événement, et propose des options avancées pour optimiser les performances.

### 🔧 Syntaxe et utilisation de base

#### **Syntaxe complète**
```javascript
// ✅ Syntaxe complète
element.addEventListener(eventType, handler, options);

// ✅ Options disponibles
element.addEventListener('click', handler, {
    capture: false,      // Phase de capture (true) ou bubble (false)
    once: false,         // S'exécuter une seule fois
    passive: false,      // Ne jamais appeler preventDefault()
    signal: abortController.signal  // Annulation avec AbortController
});
```

#### **Comparaison avec les anciennes méthodes**
```javascript
// ❌ Obsolète (ne pas utiliser)
element.onclick = function() { /* ... */ };

// ✅ Moderne (recommandé)
element.addEventListener('click', function() { /* ... */ });

// ✅ Avantages d'addEventListener
element.addEventListener('click', handler1);    // Multiple handlers
element.addEventListener('click', handler2);    // Même événement
element.removeEventListener('click', handler1); // Suppression précise
```

### 📤 Comprendre le Bubbling et Capturing

#### **Anatomie de la propagation**
```html
<div class="grand-parent">
    <div class="parent">
        <button class="child">Cliquez</button>
    </div>
</div>
```

```javascript
// ✅ Capture phase (du haut vers la cible)
document.querySelector('.grand-parent').addEventListener('click', function(e) {
    console.log('1. CAPTURE - Grand-parent');
}, true);

document.querySelector('.parent').addEventListener('click', function(e) {
    console.log('2. CAPTURE - Parent');
}, true);

// ✅ Target phase (cible atteinte)
document.querySelector('.child').addEventListener('click', function(e) {
    console.log('3. TARGET - Child');
});

// ✅ Bubble phase (de la cible vers le haut)
document.querySelector('.parent').addEventListener('click', function(e) {
    console.log('4. BUBBLE - Parent');
});

document.querySelector('.grand-parent').addEventListener('click', function(e) {
    console.log('5. BUBBLE - Grand-parent');
});
```

#### **Ordre d'exécution**
```
📥 Capture Phase (capture: true)
1. Grand-parent (capture)
2. Parent (capture)
3. Child (target) ← Cible atteinte
📤 Bubble Phase (capture: false)
4. Parent (bubble)
5. Grand-parent (bubble)
```

### 🎛️ Options avancées d'addEventListener

#### **Option capture**
```javascript
// ✅ Capture uniquement (phase descendante)
element.addEventListener('click', handler, true);  // Capture
element.addEventListener('click', handler, false); // Bubble (défaut)
element.addEventListener('click', handler, { capture: true }); // Capture
```

#### **Option once**
```javascript
// ✅ S'exécute une seule fois
element.addEventListener('click', function(e) {
    console.log('Exécuté une fois seulement');
}, { once: true });

// ✅ Équivalent manuel
let executed = false;
element.addEventListener('click', function(e) {
    if (executed) return;
    executed = true;
    console.log('Exécuté une fois');
    element.removeEventListener('click', arguments.callee);
});
```

#### **Option passive**
```javascript
// ✅ Événements passifs (performance)
element.addEventListener('scroll', handler, { passive: true });
element.addEventListener('touchstart', handler, { passive: true });

// ✅ Utilisation typique
window.addEventListener('scroll', function(e) {
    // Ne jamais appeler preventDefault() sur un scroll passif
}, { passive: true });
```

#### **Option signal (AbortController)**
```javascript
// ✅ Annulation moderne
const controller = new AbortController();

element.addEventListener('click', handler, {
    signal: controller.signal
});

// ✅ Annulation des événements
controller.abort(); // Supprime tous les handlers avec ce signal
```

### 💡 Encadré : Options d'addEventListener

| Option | Type | Défaut | Description | Usage |
|--------|------|---------|-------------|-------|
| **capture** | Boolean | `false` | Phase de capture | Événements prioritaires |
| **once** | Boolean | `false` | Exécution unique | Actions temporaires |
| **passive** | Boolean | `false` | Pas de preventDefault | Performance scroll/touch |
| **signal** | AbortSignal | `null` | Contrôle d'annulation | Gestion lifecycle |

### 🔄 Gestion de plusieurs handlers

#### **Priorité d'exécution**
```javascript
// ✅ Ordre d'ajout = ordre d'exécution (même phase)
element.addEventListener('click', handler1); // Exécuté en premier
element.addEventListener('click', handler2); // Exécuté en second
element.addEventListener('click', handler3); // Exécuté en troisième
```

#### **Gestion des handlers multiples**
```javascript
class EventManager {
    constructor() {
        this.handlers = new Map();
    }

    add(element, eventType, handler, options = {}) {
        const key = this.getKey(element, eventType);

        if (!this.handlers.has(key)) {
            this.handlers.set(key, new Set());
        }

        this.handlers.get(key).add(handler);
        element.addEventListener(eventType, handler, options);
    }

    remove(element, eventType, handler = null) {
        const key = this.getKey(element, eventType);

        if (this.handlers.has(key)) {
            if (handler) {
                this.handlers.get(key).delete(handler);
                element.removeEventListener(eventType, handler);
            } else {
                // Supprimer tous les handlers
                this.handlers.get(key).forEach(h => {
                    element.removeEventListener(eventType, h);
                });
                this.handlers.delete(key);
            }
        }
    }

    getKey(element, eventType) {
        return `${element.id || element.className}_${eventType}`;
    }
}

// Utilisation
const manager = new EventManager();
manager.add(button, 'click', handleClick1);
manager.add(button, 'click', handleClick2);
```

### 🛑 Contrôle de la propagation

#### **stopPropagation()**
```javascript
// ✅ Arrêter la propagation
element.addEventListener('click', function(e) {
    console.log('Handler exécuté');
    e.stopPropagation(); // Arrête le bubbling/capturing
});
```

#### **stopImmediatePropagation()**
```javascript
// ✅ Arrêter tous les handlers suivants
element.addEventListener('click', function(e) {
    console.log('Premier handler');
    e.stopImmediatePropagation();
});

element.addEventListener('click', function(e) {
    console.log('Second handler'); // Ne s'exécute pas
});
```

#### **preventDefault()**
```javascript
// ✅ Empêcher le comportement par défaut
link.addEventListener('click', function(e) {
    e.preventDefault(); // Empêche la navigation
    // Action personnalisée
});

form.addEventListener('submit', function(e) {
    e.preventDefault(); // Empêche la soumission
    // Validation personnalisée
});
```

### 🎯 Exemple pratique : Menu déroulant

```html
<!DOCTYPE html>
<html>
<head>
    <title>Menu Déroulant avec addEventListener</title>
    <style>
        .menu { position: relative; display: inline-block; }
        .menu-button { padding: 10px 20px; background: #007bff; color: white; border: none; cursor: pointer; }
        .dropdown { position: absolute; top: 100%; left: 0; background: white; border: 1px solid #ccc; min-width: 200px; display: none; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .dropdown.show { display: block; }
        .dropdown-item { padding: 10px; cursor: pointer; border-bottom: 1px solid #eee; }
        .dropdown-item:hover { background: #f8f9fa; }
        .dropdown-item:last-child { border-bottom: none; }
        .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 999; }
    </style>
</head>
<body>
    <div class="menu">
        <button class="menu-button">Menu</button>
        <div class="dropdown">
            <div class="dropdown-item">Option 1</div>
            <div class="dropdown-item">Option 2</div>
            <div class="dropdown-item">Option 3</div>
        </div>
    </div>

    <script>
        class DropdownMenu {
            constructor(menuElement) {
                this.menu = menuElement;
                this.button = menuElement.querySelector('.menu-button');
                this.dropdown = menuElement.querySelector('.dropdown');
                this.items = menuElement.querySelectorAll('.dropdown-item');
                this.overlay = null;
                this.isOpen = false;

                this.init();
            }

            init() {
                // Événements avec options avancées
                this.button.addEventListener('click', this.toggle.bind(this), {
                    once: false,
                    capture: false
                });

                // Fermer sur les items
                this.items.forEach(item => {
                    item.addEventListener('click', this.selectItem.bind(this), {
                        once: false,
                        capture: false
                    });
                });

                // Fermer avec Escape
                document.addEventListener('keydown', this.handleKeydown.bind(this), {
                    passive: false,
                    capture: false
                });

                // Fermer en cliquant dehors
                document.addEventListener('click', this.handleOutsideClick.bind(this), {
                    once: false,
                    capture: true // Important pour la capture
                });
            }

            toggle(e) {
                e.stopPropagation();

                if (this.isOpen) {
                    this.close();
                } else {
                    this.open();
                }
            }

            open() {
                this.dropdown.classList.add('show');
                this.isOpen = true;

                // Créer l'overlay
                this.overlay = document.createElement('div');
                this.overlay.className = 'overlay';
                this.overlay.addEventListener('click', this.close.bind(this));
                document.body.appendChild(this.overlay);

                // Focus management
                this.button.setAttribute('aria-expanded', 'true');
                this.items[0]?.focus();
            }

            close() {
                this.dropdown.classList.remove('show');
                this.isOpen = false;

                // Supprimer l'overlay
                if (this.overlay) {
                    document.body.removeChild(this.overlay);
                    this.overlay = null;
                }

                // Focus management
                this.button.setAttribute('aria-expanded', 'false');
                this.button.focus();
            }

            selectItem(e) {
                const item = e.currentTarget;
                console.log('Item sélectionné:', item.textContent);

                // Fermer après sélection
                this.close();

                // Émettre un événement personnalisé
                this.menu.dispatchEvent(new CustomEvent('itemSelected', {
                    detail: { item: item.textContent },
                    bubbles: true
                }));
            }

            handleKeydown(e) {
                if (!this.isOpen) return;

                if (e.key === 'Escape') {
                    e.preventDefault();
                    this.close();
                } else if (e.key === 'ArrowDown') {
                    e.preventDefault();
                    this.focusNextItem();
                } else if (e.key === 'ArrowUp') {
                    e.preventDefault();
                    this.focusPreviousItem();
                }
            }

            focusNextItem() {
                const currentIndex = Array.from(this.items).findIndex(item => item === document.activeElement);
                const nextIndex = (currentIndex + 1) % this.items.length;
                this.items[nextIndex].focus();
            }

            focusPreviousItem() {
                const currentIndex = Array.from(this.items).findIndex(item => item === document.activeElement);
                const prevIndex = currentIndex === 0 ? this.items.length - 1 : currentIndex - 1;
                this.items[prevIndex].focus();
            }

            handleOutsideClick(e) {
                // Vérifier si le clic est en dehors du menu
                if (!this.menu.contains(e.target)) {
                    this.close();
                }
            }

            destroy() {
                // Nettoyer tous les événements
                this.button.removeEventListener('click', this.toggle);
                this.items.forEach(item => {
                    item.removeEventListener('click', this.selectItem);
                });
                document.removeEventListener('keydown', this.handleKeydown);
                document.removeEventListener('click', this.handleOutsideClick);
            }
        }

        // Utilisation
        const menu = new DropdownMenu(document.querySelector('.menu'));

        // Écouter les événements personnalisés
        menu.menu.addEventListener('itemSelected', function(e) {
            console.log('Menu item selected:', e.detail.item);
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.2.1

**Objectif :** Système d'événements avec priorités

```javascript
// Créer un système avec gestion des priorités
class PriorityEventManager {
    constructor() {
        this.handlers = new Map(); // element -> eventType -> handlers[]
    }

    // Ajouter un handler avec priorité
    add(element, eventType, handler, options = {}) {
        const key = this.getKey(element, eventType);

        if (!this.handlers.has(key)) {
            this.handlers.set(key, []);
        }

        const handlerInfo = {
            handler,
            priority: options.priority || 0,
            options: options
        };

        this.handlers.get(key).push(handlerInfo);

        // Trier par priorité (plus haut = plus prioritaire)
        this.handlers.get(key).sort((a, b) => b.priority - a.priority);

        // Ré-attacher les événements dans le nouvel ordre
        this.rebindEvents(element, eventType);

        return this;
    }

    // Exécuter les handlers dans l'ordre de priorité
    executeHandlers(element, eventType, event) {
        const key = this.getKey(element, eventType);
        const handlers = this.handlers.get(key) || [];

        let shouldContinue = true;

        for (const handlerInfo of handlers) {
            if (shouldContinue || !handlerInfo.options.stopAfter) {
                const result = handlerInfo.handler.call(element, event);

                // Vérifier si on doit arrêter
                if (handlerInfo.options.stopAfter && result === false) {
                    shouldContinue = false;
                }
            }
        }
    }

    // Ré-attacher les événements
    rebindEvents(element, eventType) {
        const key = this.getKey(element, eventType);
        const handlers = this.handlers.get(key) || [];

        // Supprimer l'ancien handler global
        element.removeEventListener(eventType, this.getGlobalHandler(element, eventType));

        // Créer le nouveau handler global
        const globalHandler = this.createGlobalHandler(element, eventType);
        element.addEventListener(eventType, globalHandler, handlers[0]?.options || {});
    }

    // Handler global qui exécute tous les handlers prioritaires
    createGlobalHandler(element, eventType) {
        return (event) => {
            this.executeHandlers(element, eventType, event);
        };
    }

    // Clé unique
    getKey(element, eventType) {
        return `${element.id || element.className}_${eventType}`;
    }

    // Supprimer un handler
    remove(element, eventType, handler) {
        const key = this.getKey(element, eventType);

        if (this.handlers.has(key)) {
            const handlers = this.handlers.get(key);
            const index = handlers.findIndex(h => h.handler === handler);

            if (index !== -1) {
                handlers.splice(index, 1);
                this.rebindEvents(element, eventType);
            }
        }
    }
}

// Utilisation
const priorityManager = new PriorityEventManager();

// Handlers avec priorités
priorityManager.add(button, 'click', lowPriorityHandler, { priority: 1 });
priorityManager.add(button, 'click', highPriorityHandler, { priority: 10 });
priorityManager.add(button, 'click', validationHandler, {
    priority: 5,
    stopAfter: true // Arrête si retourne false
});
```

### 🎯 Exercice pratique 3.2.2

**Objectif :** Event delegation avancée

```html
<!DOCTYPE html>
<html>
<head>
    <title>Event Delegation Avancée</title>
    <style>
        .todo-app { max-width: 600px; margin: 20px auto; padding: 20px; }
        .todo-input { padding: 8px; width: 300px; margin-right: 10px; }
        .todo-btn { padding: 8px 16px; background: #007bff; color: white; border: none; cursor: pointer; }
        .todo-list { list-style: none; padding: 0; margin-top: 20px; }
        .todo-item { padding: 10px; margin: 5px 0; background: #f8f9fa; border-left: 4px solid #007bff; display: flex; justify-content: space-between; align-items: center; }
        .todo-item.completed { background: #e8f5e8; border-color: #28a745; text-decoration: line-through; }
        .todo-actions { display: flex; gap: 5px; }
        .btn-small { padding: 4px 8px; font-size: 12px; border: none; cursor: pointer; }
        .btn-complete { background: #28a745; color: white; }
        .btn-delete { background: #dc3545; color: white; }
        .stats { margin-top: 20px; padding: 10px; background: #e9ecef; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="todo-app">
        <h1>Todo List - Event Delegation</h1>

        <input type="text" class="todo-input" placeholder="Nouvelle tâche..." id="todoInput">
        <button class="todo-btn" id="addTodo">Ajouter</button>

        <ul class="todo-list" id="todoList"></ul>

        <div class="stats" id="stats"></div>
    </div>

    <script>
        class TodoApp {
            constructor() {
                this.todos = [];
                this.nextId = 1;
                this.init();
            }

            init() {
                // Event delegation au lieu d'événements individuels
                document.getElementById('addTodo').addEventListener('click', this.addTodo.bind(this));

                document.getElementById('todoList').addEventListener('click', this.handleTodoClick.bind(this));

                document.getElementById('todoInput').addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        this.addTodo();
                    }
                });

                // Charger depuis localStorage
                this.loadTodos();
                this.render();
            }

            addTodo() {
                const input = document.getElementById('todoInput');
                const text = input.value.trim();

                if (text) {
                    this.todos.push({
                        id: this.nextId++,
                        text: text,
                        completed: false,
                        created: new Date().toISOString()
                    });

                    input.value = '';
                    this.saveTodos();
                    this.render();
                }
            }

            handleTodoClick(e) {
                const target = e.target;
                const todoItem = target.closest('.todo-item');

                if (!todoItem) return;

                const todoId = parseInt(todoItem.dataset.id);

                if (target.matches('.btn-complete')) {
                    this.toggleTodo(todoId);
                } else if (target.matches('.btn-delete')) {
                    this.deleteTodo(todoId);
                } else if (target.matches('.todo-item')) {
                    // Toggle en cliquant sur l'item
                    this.toggleTodo(todoId);
                }
            }

            toggleTodo(id) {
                const todo = this.todos.find(t => t.id === id);
                if (todo) {
                    todo.completed = !todo.completed;
                    this.saveTodos();
                    this.render();
                }
            }

            deleteTodo(id) {
                this.todos = this.todos.filter(t => t.id !== id);
                this.saveTodos();
                this.render();
            }

            render() {
                const todoList = document.getElementById('todoList');
                const stats = document.getElementById('stats');

                // Utiliser un fragment pour l'optimisation
                const fragment = document.createDocumentFragment();

                this.todos.forEach(todo => {
                    const item = this.createTodoElement(todo);
                    fragment.appendChild(item);
                });

                todoList.innerHTML = '';
                todoList.appendChild(fragment);

                // Mettre à jour les statistiques
                const completed = this.todos.filter(t => t.completed).length;
                const total = this.todos.length;

                stats.innerHTML = `
                    <strong>Statistiques:</strong>
                    Total: ${total} | Terminées: ${completed} | En cours: ${total - completed}
                    ${total > 0 ? `| Progression: ${Math.round((completed / total) * 100)}%` : ''}
                `;
            }

            createTodoElement(todo) {
                const item = document.createElement('li');
                item.className = `todo-item ${todo.completed ? 'completed' : ''}`;
                item.dataset.id = todo.id;

                item.innerHTML = `
                    <span class="todo-text">${todo.text}</span>
                    <div class="todo-actions">
                        <button class="btn-small btn-complete">
                            ${todo.completed ? '✓' : '○'}
                        </button>
                        <button class="btn-small btn-delete">×</button>
                    </div>
                `;

                return item;
            }

            saveTodos() {
                localStorage.setItem('todos', JSON.stringify(this.todos));
            }

            loadTodos() {
                const saved = localStorage.getItem('todos');
                if (saved) {
                    this.todos = JSON.parse(saved);
                    this.nextId = Math.max(...this.todos.map(t => t.id), 0) + 1;
                }
            }
        }

        // Initialisation
        const app = new TodoApp();
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques avec addEventListener

#### ✓ **Utiliser les options pour optimiser**
```javascript
// ✅ Performance optimisée
element.addEventListener('scroll', handler, { passive: true });
element.addEventListener('click', handler, { once: true });

// ✅ Annulation avec AbortController
const controller = new AbortController();
element.addEventListener('click', handler, { signal: controller.signal });

// Annulation plus tard
controller.abort();
```

#### ✓ **Nettoyer les événements**
```javascript
// ✅ Nettoyage automatique
class Component {
    constructor(element) {
        this.element = element;
        this.handlers = [];

        this.init();
    }

    init() {
        const handleClick = this.handleClick.bind(this);
        this.element.addEventListener('click', handleClick);
        this.handlers.push({ event: 'click', handler: handleClick });
    }

    destroy() {
        this.handlers.forEach(({ event, handler }) => {
            this.element.removeEventListener(event, handler);
        });
        this.handlers = [];
    }
}
```

#### ✓ **Utiliser la délégation pour les éléments dynamiques**
```javascript
// ✅ Éléments ajoutés dynamiquement
container.addEventListener('click', function(e) {
    if (e.target.matches('.dynamic-item')) {
        handleDynamicItem(e.target);
    }
});

// ❌ Événements individuels (ne fonctionne pas pour les éléments dynamiques)
document.querySelectorAll('.dynamic-item').forEach(item => {
    item.addEventListener('click', handler); // Ne capture pas les nouveaux éléments
});
```

#### ✓ **Gérer les priorités avec capture/bubble**
```javascript
// ✅ Validation avant action
form.addEventListener('submit', validateForm, true); // Capture - validation
form.addEventListener('submit', submitForm);        // Bubble - soumission

// ✅ Logging avant traitement
document.addEventListener('click', logClick, true);  // Capture - logging
element.addEventListener('click', handleClick);      // Target - traitement
```

### 📊 Performance : Options d'EventListener

| Option | Impact Performance | Usage recommandé |
|--------|-------------------|------------------|
| **capture: true** | ⭐⭐⭐⭐ | Événements prioritaires |
| **once: true** | ⭐⭐⭐⭐⭐ | Actions temporaires |
| **passive: true** | ⭐⭐⭐⭐⭐ | Scroll, touch, wheel |
| **signal** | ⭐⭐⭐⭐ | Contrôle du lifecycle |

### 🔧 Patterns avancés

#### **Event delegation avec filtres**
```javascript
// ✅ Delegation avec conditions complexes
container.addEventListener('click', function(e) {
    const target = e.target;

    // Multiple conditions
    if (target.matches('.btn:not(.disabled)')) {
        handleEnabledButton(target);
    } else if (target.matches('.item[data-type="special"]')) {
        handleSpecialItem(target);
    } else if (target.matches('input[type="checkbox"]')) {
        handleCheckbox(target);
    }
});
```

#### **Event batching**
```javascript
// ✅ Regrouper les événements similaires
class EventBatcher {
    constructor() {
        this.events = [];
        this.timeout = null;
    }

    add(event) {
        this.events.push(event);

        if (!this.timeout) {
            this.timeout = setTimeout(() => {
                this.processBatch();
                this.timeout = null;
            }, 16); // ~60fps
        }
    }

    processBatch() {
        // Traiter tous les événements en une fois
        console.log(`Traitement de ${this.events.length} événements`);
        this.events = [];
    }
}

// Utilisation
const batcher = new EventBatcher();
element.addEventListener('input', (e) => batcher.add(e));
```

### 🎓 Exercice avancé : Event System Framework

```javascript
// Créer un framework d'événements complet
class EventFramework {
    constructor() {
        this.events = new Map();
        this.middlewares = [];
        this.plugins = new Map();
    }

    // Middleware system
    use(middleware) {
        this.middlewares.push(middleware);
        return this;
    }

    // Plugin system
    install(plugin) {
        plugin.install(this);
        this.plugins.set(plugin.name, plugin);
        return this;
    }

    // Gestion des événements
    on(element, eventType, handler, options = {}) {
        const key = this.getKey(element, eventType);

        if (!this.events.has(key)) {
            this.events.set(key, []);
        }

        const wrappedHandler = this.wrapHandler(handler, options);
        this.events.get(key).push({
            originalHandler: handler,
            wrappedHandler,
            options
        });

        element.addEventListener(eventType, wrappedHandler, options);
        return this;
    }

    // Wrapper avec middlewares
    wrapHandler(handler, options) {
        return (event) => {
            // Exécuter les middlewares
            let shouldContinue = true;

            for (const middleware of this.middlewares) {
                if (!middleware(event, options)) {
                    shouldContinue = false;
                    break;
                }
            }

            if (shouldContinue) {
                return handler.call(event.currentTarget, event);
            }
        };
    }

    // Émettre des événements
    emit(element, eventType, data = {}) {
        const event = new CustomEvent(eventType, {
            detail: data,
            bubbles: true,
            cancelable: true
        });

        element.dispatchEvent(event);
        return event;
    }

    // Clé unique
    getKey(element, eventType) {
        return `${element.id || element.className}_${eventType}`;
    }

    // Nettoyage
    destroy() {
        this.events.forEach((handlers, key) => {
            const [elementId, eventType] = key.split('_');
            const element = document.getElementById(elementId) ||
                          document.querySelector(`.${elementId}`);

            if (element) {
                handlers.forEach(({ wrappedHandler }) => {
                    element.removeEventListener(eventType, wrappedHandler);
                });
            }
        });

        this.events.clear();
        this.middlewares = [];
        this.plugins.clear();
    }
}

// Middlewares exemple
const loggingMiddleware = (event, options) => {
    console.log(`Event: ${event.type} on ${event.target.tagName}`);
    return true; // Continue
};

const timingMiddleware = (event, options) => {
    const start = performance.now();
    return true; // Continue, le timing sera fait après
};

// Plugin exemple
const AnalyticsPlugin = {
    name: 'analytics',
    install(framework) {
        framework.on(document, 'click', (e) => {
            // Tracker les clics
            this.track('click', {
                element: e.target.tagName,
                className: e.target.className,
                timestamp: Date.now()
            });
        });
    },

    track(eventType, data) {
        // Envoi des données analytics
        console.log('Analytics:', eventType, data);
    }
};

// Utilisation
const framework = new EventFramework();
framework.use(loggingMiddleware)
         .install(AnalyticsPlugin)
         .on(button, 'click', handleClick, { once: true });
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les options disponibles pour addEventListener ?
2. Comment fonctionne la propagation capture vs bubble ?
3. Quand utiliser stopPropagation() vs stopImmediatePropagation() ?
4. Comment optimiser les événements avec les options ?
5. Quelle est la différence entre once et la suppression manuelle ?

**Exercice :** Créez un système d'événements avec logging automatique de la propagation.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **addEventListener** : Méthode standard avec options avancées
- ✅ **Propagation** : Capture (descendante) → Target → Bubble (ascendante)
- ✅ **Options** : capture, once, passive, signal
- ✅ **Contrôle** : stopPropagation, stopImmediatePropagation, preventDefault
- ✅ **Performance** : Passive events, event delegation, cleanup
- ✅ **Patterns** : Priority system, middleware, plugins

**Vocabulaire :**
- **Capture** : Phase descendante de propagation
- **Bubble** : Phase ascendante de propagation
- **Handler** : Fonction de gestion d'événement
- **Middleware** : Fonction d'interception des événements
- **Delegation** : Gestion centralisée des événements

### 🚀 Prochain chapitre

Le [Chapitre 3](chapitre3-formulaires.md) explore la gestion des formulaires et la validation avec les événements.

---

**📚 Référence :** [MDN addEventListener](https://developer.mozilla.org/fr/docs/Web/API/EventTarget/addEventListener)
