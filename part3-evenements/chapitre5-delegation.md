# 📖 Partie 3 : Les événements

## ⚡ Chapitre 5 : Délégation d'événements et performance

### 🎯 Objectifs du chapitre
- Maîtriser la délégation d'événements
- Optimiser les performances des gestionnaires
- Comprendre les patterns de gestion d'événements
- Gérer les événements sur des éléments dynamiques
- Implémenter des systèmes d'événements efficaces

---

### 🌟 Introduction

La délégation d'événements est une technique puissante qui permet de gérer les événements de manière centralisée et performante. Elle est particulièrement utile pour les interfaces dynamiques où des éléments sont ajoutés ou supprimés fréquemment.

### 🎯 Délégation d'événements

#### **Principe de base**
```javascript
// ❌ Sans délégation : événements individuels
document.querySelectorAll('.item').forEach(item => {
    item.addEventListener('click', handleItemClick);
});

// ✅ Avec délégation : un seul gestionnaire
document.getElementById('container').addEventListener('click', function(e) {
    if (e.target.matches('.item')) {
        handleItemClick(e.target);
    }
});
```

#### **Avantages de la délégation**
- **Performance** : Moins de gestionnaires d'événements
- **Mémoire** : Moins d'objets en mémoire
- **Dynamique** : Fonctionne avec les éléments ajoutés après
- **Maintenance** : Un seul point d'attache

#### **Structure HTML typique**
```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <!-- Nouveaux items ajoutés dynamiquement -->
</div>
```

### 💡 Encadré : Quand utiliser la délégation

| Scénario | Délégation | Événements individuels |
|----------|------------|----------------------|
| **Éléments statiques** | ❌ | ✅ |
| **Éléments dynamiques** | ✅ | ❌ |
| **Grand nombre d'éléments** | ✅ | ❌ |
| **Performance critique** | ✅ | ❌ |
| **Structure simple** | ❌ | ✅ |

### 🔄 Patterns de délégation

#### **Délégation simple**
```javascript
class SimpleDelegation {
    constructor(container) {
        this.container = container;
        this.init();
    }

    init() {
        // Gestionnaire unique pour tous les événements
        this.container.addEventListener('click', this.handleClick.bind(this));
        this.container.addEventListener('mouseover', this.handleMouseOver.bind(this));
    }

    handleClick(e) {
        const target = e.target;

        // Différentes actions selon la cible
        if (target.matches('.btn')) {
            this.handleButtonClick(target, e);
        } else if (target.matches('.item')) {
            this.handleItemClick(target, e);
        } else if (target.matches('.delete')) {
            this.handleDeleteClick(target, e);
        }
    }

    handleMouseOver(e) {
        if (e.target.matches('.item')) {
            this.showItemTooltip(e.target, e);
        }
    }
}
```

#### **Délégation avec sélecteurs complexes**
```javascript
class AdvancedDelegation {
    constructor(container) {
        this.container = container;
        this.selectors = new Map();
        this.init();
    }

    init() {
        this.container.addEventListener('click', this.handleEvent.bind(this));
    }

    // Enregistrer un pattern
    register(eventType, selector, handler) {
        if (!this.selectors.has(eventType)) {
            this.selectors.set(eventType, new Map());
        }
        this.selectors.get(eventType).set(selector, handler);
        return this;
    }

    handleEvent(e) {
        const eventSelectors = this.selectors.get(e.type);
        if (!eventSelectors) return;

        // Trouver le handler approprié
        for (const [selector, handler] of eventSelectors) {
            if (e.target.matches(selector) || e.target.closest(selector)) {
                handler.call(e.target, e);
                break;
            }
        }
    }
}

// Utilisation
const delegation = new AdvancedDelegation(document.getElementById('container'));
delegation
    .register('click', '.btn', handleButtonClick)
    .register('click', '.item .delete', handleItemDelete)
    .register('mouseover', '.item', showTooltip)
    .register('contextmenu', '.item', showContextMenu);
```

### 📈 Optimisation des performances

#### **Événements passifs**
```javascript
// ✅ Performance maximale pour scroll/touch
element.addEventListener('scroll', handler, { passive: true });
element.addEventListener('touchstart', handler, { passive: true });
element.addEventListener('touchmove', handler, { passive: true });

// ✅ Liste des événements qui peuvent être passifs
const passiveEvents = [
    'scroll', 'touchstart', 'touchmove', 'touchend',
    'wheel', 'mousewheel', 'DOMMouseScroll'
];
```

#### **Debouncing et throttling**
```javascript
// ✅ Debouncing : attendre la fin de l'activité
function debounce(func, wait, immediate = false) {
    let timeout;
    return function executedFunction(...args) {
        const later = () => {
            timeout = null;
            if (!immediate) func.apply(this, args);
        };
        const callNow = immediate && !timeout;
        clearTimeout(timeout);
        timeout = setTimeout(later, wait);
        if (callNow) func.apply(this, args);
    };
}

// ✅ Throttling : limiter la fréquence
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

// ✅ Utilisation
element.addEventListener('input', debounce(handleInput, 300));
window.addEventListener('resize', throttle(handleResize, 100));
window.addEventListener('scroll', throttle(handleScroll, 16)); // ~60fps
```

#### **Lazy event binding**
```javascript
// ✅ Attacher les événements seulement quand nécessaire
class LazyEventManager {
    constructor() {
        this.boundElements = new Set();
        this.observer = new IntersectionObserver(this.handleIntersection.bind(this));
    }

    handleIntersection(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                this.bindEvents(entry.target);
                this.observer.unobserve(entry.target);
            }
        });
    }

    bindEvents(element) {
        if (this.boundElements.has(element)) return;

        // Attacher les événements
        element.addEventListener('click', handleClick);
        element.addEventListener('mouseover', handleMouseOver);

        this.boundElements.add(element);
    }

    observe(element) {
        this.observer.observe(element);
    }
}
```

### 🔍 Exemple pratique : Application de tâches optimisée

```html
<!DOCTYPE html>
<html>
<head>
    <title>Todo App - Performance Optimisée</title>
    <style>
        .todo-app { max-width: 800px; margin: 20px auto; padding: 20px; }
        .todo-form { display: flex; gap: 10px; margin-bottom: 20px; }
        .todo-input { flex: 1; padding: 10px; border: 1px solid #ccc; border-radius: 4px; }
        .todo-btn { padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; }
        .todo-filters { display: flex; gap: 10px; margin-bottom: 20px; }
        .filter-btn { padding: 8px 16px; background: #e9ecef; border: 1px solid #ccc; border-radius: 4px; cursor: pointer; }
        .filter-btn.active { background: #007bff; color: white; }
        .todo-list { list-style: none; padding: 0; }
        .todo-item { display: flex; align-items: center; padding: 12px; margin: 5px 0; background: #f8f9fa; border-left: 4px solid #007bff; border-radius: 4px; }
        .todo-item.completed { background: #e8f5e8; border-color: #28a745; text-decoration: line-through; opacity: 0.7; }
        .todo-item.dragging { opacity: 0.5; transform: rotate(2deg); }
        .todo-checkbox { margin-right: 10px; }
        .todo-text { flex: 1; }
        .todo-actions { display: flex; gap: 5px; }
        .btn-small { padding: 4px 8px; font-size: 12px; border: none; border-radius: 3px; cursor: pointer; }
        .btn-edit { background: #ffc107; color: #212529; }
        .btn-delete { background: #dc3545; color: white; }
        .todo-stats { margin-top: 20px; padding: 15px; background: #e9ecef; border-radius: 4px; }
        .performance-info { margin-top: 10px; font-size: 12px; color: #6c757d; }
        .drop-zone { border: 2px dashed #007bff; background: rgba(0,123,255,0.1); padding: 20px; text-align: center; margin: 10px 0; border-radius: 4px; }
        .drop-zone.dragover { background: rgba(0,123,255,0.2); border-color: #0056b3; }
    </style>
</head>
<body>
    <div class="todo-app">
        <h1>Todo Application - Performance</h1>

        <div class="todo-form">
            <input type="text" class="todo-input" placeholder="Nouvelle tâche..." id="todoInput">
            <button class="todo-btn" id="addTodo">Ajouter</button>
        </div>

        <div class="todo-filters">
            <button class="filter-btn active" data-filter="all">Toutes</button>
            <button class="filter-btn" data-filter="active">Actives</button>
            <button class="filter-btn" data-filter="completed">Terminées</button>
        </div>

        <div class="drop-zone" id="dropZone">
            Déposez des tâches ici pour les réorganiser
        </div>

        <ul class="todo-list" id="todoList"></ul>

        <div class="todo-stats">
            <div id="stats">0 tâches au total</div>
            <div class="performance-info" id="performanceInfo"></div>
        </div>
    </div>

    <script>
        class OptimizedTodoApp {
            constructor() {
                this.todos = [];
                this.filteredTodos = [];
                this.nextId = 1;
                this.performanceMetrics = {
                    renders: 0,
                    eventHandlers: 0,
                    domMutations: 0
                };

                this.delegation = new EventDelegation(document.getElementById('todoList'));
                this.virtualization = new VirtualList(document.getElementById('todoList'));

                this.init();
            }

            init() {
                // Configuration de la délégation d'événements
                this.setupEventDelegation();

                // Configuration du drag and drop
                this.setupDragAndDrop();

                // Configuration des filtres
                this.setupFilters();

                // Configuration du clavier
                this.setupKeyboard();

                // Chargement initial
                this.loadTodos();
                this.render();

                // Observer les performances
                this.observePerformance();
            }

            setupEventDelegation() {
                // Un seul gestionnaire pour tous les événements
                this.delegation
                    .on('click', '.todo-checkbox', this.toggleTodo.bind(this))
                    .on('click', '.btn-edit', this.editTodo.bind(this))
                    .on('click', '.btn-delete', this.deleteTodo.bind(this))
                    .on('dblclick', '.todo-text', this.startEdit.bind(this))
                    .on('contextmenu', '.todo-item', this.showContextMenu.bind(this));
            }

            setupDragAndDrop() {
                const dropZone = document.getElementById('dropZone');
                const todoList = document.getElementById('todoList');

                // Drag and drop avec délégation
                todoList.addEventListener('dragstart', (e) => {
                    if (e.target.matches('.todo-item')) {
                        e.dataTransfer.setData('text/plain', e.target.dataset.id);
                        e.target.classList.add('dragging');
                    }
                });

                todoList.addEventListener('dragend', (e) => {
                    if (e.target.matches('.todo-item')) {
                        e.target.classList.remove('dragging');
                    }
                });

                todoList.addEventListener('dragover', (e) => {
                    e.preventDefault();
                    if (e.target.matches('.todo-item')) {
                        e.target.style.borderTop = '2px solid #007bff';
                    }
                });

                todoList.addEventListener('dragleave', (e) => {
                    if (e.target.matches('.todo-item')) {
                        e.target.style.borderTop = '';
                    }
                });

                todoList.addEventListener('drop', (e) => {
                    e.preventDefault();
                    if (e.target.matches('.todo-item')) {
                        e.target.style.borderTop = '';
                        const draggedId = e.dataTransfer.getData('text/plain');
                        const targetId = e.target.dataset.id;
                        this.reorderTodos(draggedId, targetId);
                    }
                });
            }

            setupFilters() {
                const filtersContainer = document.querySelector('.todo-filters');

                filtersContainer.addEventListener('click', (e) => {
                    if (e.target.matches('.filter-btn')) {
                        // Mettre à jour l'état actif
                        filtersContainer.querySelectorAll('.filter-btn').forEach(btn => {
                            btn.classList.remove('active');
                        });
                        e.target.classList.add('active');

                        // Appliquer le filtre
                        this.applyFilter(e.target.dataset.filter);
                    }
                });
            }

            setupKeyboard() {
                document.addEventListener('keydown', (e) => {
                    // Raccourcis globaux
                    if (e.target.matches('.todo-input') || e.target.matches('.todo-item input')) {
                        if (e.key === 'Enter') {
                            this.addTodo();
                        } else if (e.key === 'Escape') {
                            this.cancelEdit();
                        }
                    }

                    // Raccourcis de navigation
                    if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
                        this.navigateWithKeyboard(e);
                    }
                });
            }

            addTodo() {
                const input = document.getElementById('todoInput');
                const text = input.value.trim();

                if (text) {
                    this.todos.push({
                        id: this.nextId++,
                        text: text,
                        completed: false,
                        created: new Date().toISOString(),
                        priority: 'normal'
                    });

                    input.value = '';
                    this.saveTodos();
                    this.applyFilter(this.currentFilter || 'all');
                }
            }

            toggleTodo(todoId) {
                const todo = this.todos.find(t => t.id === parseInt(todoId));
                if (todo) {
                    todo.completed = !todo.completed;
                    this.saveTodos();
                    this.applyFilter(this.currentFilter || 'all');
                }
            }

            deleteTodo(todoId) {
                this.todos = this.todos.filter(t => t.id !== parseInt(todoId));
                this.saveTodos();
                this.applyFilter(this.currentFilter || 'all');
            }

            editTodo(todoId) {
                const todo = this.todos.find(t => t.id === parseInt(todoId));
                if (todo) {
                    const newText = prompt('Modifier la tâche:', todo.text);
                    if (newText && newText.trim()) {
                        todo.text = newText.trim();
                        todo.modified = new Date().toISOString();
                        this.saveTodos();
                        this.applyFilter(this.currentFilter || 'all');
                    }
                }
            }

            startEdit(todoId) {
                const todoItem = document.querySelector(`[data-id="${todoId}"]`);
                const textElement = todoItem.querySelector('.todo-text');

                const input = document.createElement('input');
                input.type = 'text';
                input.value = textElement.textContent;
                input.className = 'todo-edit-input';

                textElement.replaceWith(input);
                input.focus();
                input.select();

                const saveEdit = () => {
                    const todo = this.todos.find(t => t.id === parseInt(todoId));
                    if (todo && input.value.trim()) {
                        todo.text = input.value.trim();
                        todo.modified = new Date().toISOString();
                        this.saveTodos();
                        this.applyFilter(this.currentFilter || 'all');
                    }
                    document.removeEventListener('click', cancelEdit);
                };

                const cancelEdit = (e) => {
                    if (e.target !== input) {
                        this.applyFilter(this.currentFilter || 'all');
                        document.removeEventListener('click', cancelEdit);
                    }
                };

                input.addEventListener('blur', saveEdit);
                input.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        saveEdit();
                    } else if (e.key === 'Escape') {
                        cancelEdit({ target: document.body });
                    }
                });

                document.addEventListener('click', cancelEdit);
            }

            reorderTodos(draggedId, targetId) {
                const draggedIndex = this.todos.findIndex(t => t.id === parseInt(draggedId));
                const targetIndex = this.todos.findIndex(t => t.id === parseInt(targetId));

                if (draggedIndex !== -1 && targetIndex !== -1) {
                    const [draggedTodo] = this.todos.splice(draggedIndex, 1);
                    this.todos.splice(targetIndex, 0, draggedTodo);
                    this.saveTodos();
                    this.applyFilter(this.currentFilter || 'all');
                }
            }

            applyFilter(filterType) {
                this.currentFilter = filterType;

                switch (filterType) {
                    case 'active':
                        this.filteredTodos = this.todos.filter(t => !t.completed);
                        break;
                    case 'completed':
                        this.filteredTodos = this.todos.filter(t => t.completed);
                        break;
                    default:
                        this.filteredTodos = this.todos;
                }

                this.render();
            }

            render() {
                this.performanceMetrics.renders++;

                if (this.virtualization && this.filteredTodos.length > 50) {
                    // Utiliser la virtualisation pour les grandes listes
                    this.virtualization.render(this.filteredTodos);
                } else {
                    // Rendu traditionnel
                    this.renderTraditional();
                }

                this.updateStats();
            }

            renderTraditional() {
                const todoList = document.getElementById('todoList');
                const fragment = document.createDocumentFragment();

                this.filteredTodos.forEach(todo => {
                    const item = this.createTodoElement(todo);
                    fragment.appendChild(item);
                });

                todoList.innerHTML = '';
                todoList.appendChild(fragment);
            }

            createTodoElement(todo) {
                const item = document.createElement('li');
                item.className = `todo-item ${todo.completed ? 'completed' : ''}`;
                item.dataset.id = todo.id;
                item.draggable = true;

                item.innerHTML = `
                    <input type="checkbox" class="todo-checkbox" ${todo.completed ? 'checked' : ''}>
                    <span class="todo-text">${this.escapeHtml(todo.text)}</span>
                    <div class="todo-actions">
                        <button class="btn-small btn-edit">✏️</button>
                        <button class="btn-small btn-delete">🗑️</button>
                    </div>
                `;

                return item;
            }

            updateStats() {
                const total = this.todos.length;
                const completed = this.todos.filter(t => t.completed).length;
                const active = total - completed;

                document.getElementById('stats').textContent =
                    `${total} tâches au total (${active} actives, ${completed} terminées)`;

                document.getElementById('performanceInfo').textContent =
                    `Renders: ${this.performanceMetrics.renders} | ` +
                    `Handlers: ${this.performanceMetrics.eventHandlers} | ` +
                    `Mutations: ${this.performanceMetrics.domMutations}`;
            }

            observePerformance() {
                // Observer les mutations DOM
                const observer = new MutationObserver((mutations) => {
                    this.performanceMetrics.domMutations += mutations.length;
                });

                observer.observe(document.getElementById('todoList'), {
                    childList: true,
                    subtree: true
                });

                // Mesurer les performances
                setInterval(() => {
                    this.updateStats();
                }, 1000);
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

            escapeHtml(text) {
                const map = {
                    '&': '&amp;',
                    '<': '&lt;',
                    '>': '&gt;',
                    '"': '&quot;',
                    "'": '&#039;'
                };
                return text.replace(/[&<>"']/g, m => map[m]);
            }
        }

        // Classes utilitaires
        class EventDelegation {
            constructor(element) {
                this.element = element;
                this.handlers = new Map();
                this.init();
            }

            init() {
                // Gestionnaire principal pour tous les événements
                this.element.addEventListener('click', this.handleEvent.bind(this));
                this.element.addEventListener('dblclick', this.handleEvent.bind(this));
                this.element.addEventListener('contextmenu', this.handleEvent.bind(this));
            }

            on(eventType, selector, handler) {
                if (!this.handlers.has(eventType)) {
                    this.handlers.set(eventType, new Map());
                }
                this.handlers.get(eventType).set(selector, handler);
                return this;
            }

            handleEvent(e) {
                const eventHandlers = this.handlers.get(e.type);
                if (!eventHandlers) return;

                // Trouver le handler approprié
                for (const [selector, handler] of eventHandlers) {
                    if (e.target.matches(selector) || e.target.closest(selector)) {
                        handler.call(e.target, e);
                        break;
                    }
                }
            }
        }

        class VirtualList {
            constructor(container, itemHeight = 50) {
                this.container = container;
                this.itemHeight = itemHeight;
                this.visibleItems = [];
                this.scrollTop = 0;
                this.containerHeight = 0;

                this.init();
            }

            init() {
                this.container.addEventListener('scroll', this.handleScroll.bind(this));
                this.updateContainerHeight();
            }

            updateContainerHeight() {
                this.containerHeight = this.container.clientHeight;
            }

            render(items) {
                const startIndex = Math.floor(this.scrollTop / this.itemHeight);
                const endIndex = Math.min(
                    startIndex + Math.ceil(this.containerHeight / this.itemHeight) + 1,
                    items.length - 1
                );

                const visibleItems = items.slice(startIndex, endIndex + 1);
                const totalHeight = items.length * this.itemHeight;

                // Créer le fragment
                const fragment = document.createDocumentFragment();

                // Espacement du haut
                if (startIndex > 0) {
                    const spacer = document.createElement('div');
                    spacer.style.height = (startIndex * this.itemHeight) + 'px';
                    fragment.appendChild(spacer);
                }

                // Items visibles
                visibleItems.forEach((item, index) => {
                    const element = this.createTodoElement(item);
                    element.style.top = ((startIndex + index) * this.itemHeight) + 'px';
                    fragment.appendChild(element);
                });

                // Espacement du bas
                if (endIndex < items.length - 1) {
                    const spacer = document.createElement('div');
                    spacer.style.height = ((items.length - 1 - endIndex) * this.itemHeight) + 'px';
                    fragment.appendChild(spacer);
                }

                this.container.innerHTML = '';
                this.container.appendChild(fragment);
                this.container.style.height = totalHeight + 'px';
            }

            createTodoElement(todo) {
                const item = document.createElement('li');
                item.className = `todo-item ${todo.completed ? 'completed' : ''}`;
                item.dataset.id = todo.id;

                item.innerHTML = `
                    <input type="checkbox" class="todo-checkbox" ${todo.completed ? 'checked' : ''}>
                    <span class="todo-text">${todo.text}</span>
                    <div class="todo-actions">
                        <button class="btn-small btn-edit">✏️</button>
                        <button class="btn-small btn-delete">🗑️</button>
                    </div>
                `;

                return item;
            }

            handleScroll(e) {
                this.scrollTop = e.target.scrollTop;
                // La virtualisation mettrait à jour l'affichage ici
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.todoApp = new OptimizedTodoApp();
        });

        // Fonctions globales pour les boutons
        function addTodo() {
            document.getElementById('todoInput').focus();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.5.1

**Objectif :** Système d'événements performant

```javascript
// Créer un système d'événements ultra-performant
class HighPerformanceEventSystem {
    constructor() {
        this.handlers = new Map();
        this.delegatedHandlers = new Map();
        this.performanceMetrics = {
            eventCount: 0,
            avgHandlingTime: 0,
            memoryUsage: 0
        };
        this.measurePerformance = true;

        this.init();
    }

    init() {
        // Utiliser un gestionnaire principal pour tous les événements
        this.masterHandler = this.createMasterHandler();
        document.addEventListener('click', this.masterHandler, true);
        document.addEventListener('input', this.masterHandler, true);
        document.addEventListener('keydown', this.masterHandler, true);
    }

    createMasterHandler() {
        return (e) => {
            if (!this.measurePerformance) return this.routeEvent(e);

            const start = performance.now();
            this.routeEvent(e);
            const end = performance.now();

            this.performanceMetrics.eventCount++;
            this.performanceMetrics.avgHandlingTime =
                (this.performanceMetrics.avgHandlingTime + (end - start)) / 2;
        };
    }

    routeEvent(e) {
        // Vérifier les handlers délégués en premier (plus spécifiques)
        const delegatedHandlers = this.delegatedHandlers.get(e.type);
        if (delegatedHandlers) {
            for (const { selector, handler } of delegatedHandlers) {
                if (e.target.matches(selector) || e.target.closest(selector)) {
                    handler.call(e.target, e);
                    return;
                }
            }
        }

        // Handlers normaux
        const handlers = this.handlers.get(e.type);
        if (handlers) {
            handlers.forEach(handler => handler(e));
        }
    }

    // Ajouter un handler normal
    on(eventType, handler) {
        if (!this.handlers.has(eventType)) {
            this.handlers.set(eventType, new Set());
        }
        this.handlers.get(eventType).add(handler);
        return this;
    }

    // Délégation d'événements
    delegate(eventType, selector, handler) {
        if (!this.delegatedHandlers.has(eventType)) {
            this.delegatedHandlers.set(eventType, []);
        }
        this.delegatedHandlers.get(eventType).push({ selector, handler });
        return this;
    }

    // Supprimer un handler
    off(eventType, handler = null) {
        if (handler) {
            if (this.handlers.has(eventType)) {
                this.handlers.get(eventType).delete(handler);
            }
        } else {
            this.handlers.delete(eventType);
        }
        return this;
    }

    // Mesures de performance
    getMetrics() {
        return {
            ...this.performanceMetrics,
            handlerCount: Array.from(this.handlers.values()).reduce((sum, handlers) => sum + handlers.size, 0),
            delegatedHandlerCount: Array.from(this.delegatedHandlers.values()).reduce((sum, handlers) => sum + handlers.length, 0)
        };
    }

    // Optimisation mémoire
    optimize() {
        // Supprimer les handlers sans références
        this.handlers.forEach((handlers, eventType) => {
            for (const handler of handlers) {
                if (typeof handler === 'function' && handler.name === '') {
                    // Handler anonyme probable, vérifier s'il est encore référencé
                    handlers.delete(handler);
                }
            }
        });

        return this;
    }
}

// Utilisation
const eventSystem = new HighPerformanceEventSystem();

// Délégation d'événements (performant)
eventSystem
    .delegate('click', '.btn', handleButtonClick)
    .delegate('click', '.item', handleItemClick)
    .delegate('input', 'input[type="text"]', debounce(handleTextInput, 300))
    .delegate('keydown', '.editor', handleKeyboardShortcuts);

// Handlers normaux (pour les événements spécifiques)
eventSystem
    .on('resize', throttle(handleResize, 100))
    .on('scroll', handleScroll);

// Mesurer les performances
setInterval(() => {
    console.log('Event System Metrics:', eventSystem.getMetrics());
}, 5000);
```

### 🎯 Exercice pratique 3.5.2

**Objectif :** Virtual scrolling

```javascript
// Implémenter le virtual scrolling pour les grandes listes
class VirtualScroller {
    constructor(container, itemHeight = 50) {
        this.container = container;
        this.itemHeight = itemHeight;
        this.items = [];
        this.visibleRange = { start: 0, end: 0 };
        this.scrollTop = 0;
        this.containerHeight = 0;

        this.init();
    }

    init() {
        this.setupContainer();
        this.container.addEventListener('scroll', this.handleScroll.bind(this));
        this.updateDimensions();
    }

    setupContainer() {
        this.container.style.position = 'relative';
        this.container.style.overflowY = 'auto';
        this.container.style.height = '400px'; // Hauteur fixe
    }

    updateDimensions() {
        this.containerHeight = this.container.clientHeight;
        this.visibleRange.end = Math.ceil(this.containerHeight / this.itemHeight);
    }

    setItems(items) {
        this.items = items;
        this.updateTotalHeight();
        this.updateVisibleRange();
        this.render();
    }

    updateTotalHeight() {
        const totalHeight = this.items.length * this.itemHeight;
        this.container.style.height = this.containerHeight + 'px';

        // Créer un élément spacer pour la hauteur totale
        let spacer = this.container.querySelector('.virtual-spacer');
        if (!spacer) {
            spacer = document.createElement('div');
            spacer.className = 'virtual-spacer';
            spacer.style.position = 'absolute';
            spacer.style.top = '0';
            spacer.style.left = '0';
            spacer.style.width = '100%';
            spacer.style.height = totalHeight + 'px';
            this.container.appendChild(spacer);
        } else {
            spacer.style.height = totalHeight + 'px';
        }
    }

    updateVisibleRange() {
        const start = Math.floor(this.scrollTop / this.itemHeight);
        const visibleCount = Math.ceil(this.containerHeight / this.itemHeight) + 2; // Buffer
        const end = Math.min(start + visibleCount, this.items.length);

        this.visibleRange = { start, end };
    }

    render() {
        const fragment = document.createDocumentFragment();
        const { start, end } = this.visibleRange;

        // Nettoyer les éléments existants
        const existingItems = this.container.querySelectorAll('.virtual-item');
        existingItems.forEach(item => item.remove());

        // Créer les éléments visibles
        for (let i = start; i < end; i++) {
            const item = this.createItemElement(this.items[i], i);
            fragment.appendChild(item);
        }

        this.container.appendChild(fragment);
    }

    createItemElement(item, index) {
        const element = document.createElement('div');
        element.className = 'virtual-item';
        element.style.position = 'absolute';
        element.style.top = (index * this.itemHeight) + 'px';
        element.style.left = '0';
        element.style.width = '100%';
        element.style.height = this.itemHeight + 'px';
        element.style.display = 'flex';
        element.style.alignItems = 'center';
        element.style.padding = '0 10px';
        element.style.borderBottom = '1px solid #eee';
        element.style.background = index % 2 === 0 ? '#f8f9fa' : 'white';

        element.innerHTML = `
            <span>${item.title}</span>
            <span style="margin-left: auto; color: #6c757d;">${item.description}</span>
        `;

        return element;
    }

    handleScroll(e) {
        this.scrollTop = e.target.scrollTop;
        this.updateVisibleRange();
        this.render();
    }

    scrollToIndex(index) {
        const scrollTop = index * this.itemHeight;
        this.container.scrollTop = scrollTop;
    }

    getIndexAtPosition(y) {
        return Math.floor((this.scrollTop + y) / this.itemHeight);
    }
}

// Utilisation
const scroller = new VirtualScroller(document.getElementById('listContainer'));

// Données de test (1000 éléments)
const items = Array.from({ length: 1000 }, (_, i) => ({
    title: `Item ${i + 1}`,
    description: `Description ${i + 1}`
}));

scroller.setItems(items);

// Navigation
document.addEventListener('keydown', (e) => {
    if (e.target.matches('#listContainer')) {
        let targetIndex = scroller.visibleRange.start;

        switch (e.key) {
            case 'ArrowUp':
                targetIndex--;
                break;
            case 'ArrowDown':
                targetIndex++;
                break;
            case 'PageUp':
                targetIndex -= 10;
                break;
            case 'PageDown':
                targetIndex += 10;
                break;
            case 'Home':
                targetIndex = 0;
                break;
            case 'End':
                targetIndex = items.length - 1;
                break;
        }

        if (targetIndex >= 0 && targetIndex < items.length) {
            scroller.scrollToIndex(targetIndex);
        }
    }
});
```

### ✅ Bonnes pratiques de performance

#### ✓ **Délégation d'événements**
```javascript
// ✅ Un gestionnaire pour plusieurs éléments
container.addEventListener('click', function(e) {
    if (e.target.matches('.item')) {
        handleItem(e.target);
    } else if (e.target.matches('.btn')) {
        handleButton(e.target);
    }
});

// ❌ Événements individuels (lourd)
items.forEach(item => {
    item.addEventListener('click', handleItem);
});
```

#### ✓ **Lazy loading des événements**
```javascript
// ✅ Attacher les événements seulement quand visible
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            bindEvents(entry.target);
            observer.unobserve(entry.target);
        }
    });
});

elements.forEach(element => observer.observe(element));
```

#### ✓ **Gestion mémoire**
```javascript
// ✅ Nettoyer les références
class Component {
    constructor(element) {
        this.element = element;
        this.handlers = [];
        this.init();
    }

    init() {
        const handleClick = this.handleClick.bind(this);
        this.element.addEventListener('click', handleClick);
        this.handlers.push(() => {
            this.element.removeEventListener('click', handleClick);
        });
    }

    destroy() {
        this.handlers.forEach(cleanup => cleanup());
        this.handlers = [];
    }
}
```

#### ✓ **Batch DOM updates**
```javascript
// ✅ Regrouper les modifications
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const element = document.createElement('div');
    element.textContent = `Item ${i}`;
    fragment.appendChild(element);
}
container.appendChild(fragment); // Une seule modification DOM
```

### 📊 Comparaison des techniques

| Technique | Performance | Mémoire | Complexité | Usage |
|-----------|-------------|---------|------------|-------|
| **Délégation** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Éléments dynamiques |
| **Direct binding** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | Éléments statiques |
| **Virtual scrolling** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Grandes listes |
| **Passive events** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | Scroll, touch |
| **Debouncing** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Input fréquent |

### 🔧 Patterns avancés

#### **Event pooling**
```javascript
// ✅ Réutiliser les objets d'événement
class EventPool {
    constructor() {
        this.pool = [];
        this.maxSize = 100;
    }

    getEvent(type, data) {
        let event = this.pool.pop();
        if (!event) {
            event = { type, data, timestamp: Date.now() };
        } else {
            event.type = type;
            event.data = data;
            event.timestamp = Date.now();
        }
        return event;
    }

    releaseEvent(event) {
        if (this.pool.length < this.maxSize) {
            this.pool.push(event);
        }
    }
}
```

#### **Event-driven architecture**
```javascript
// ✅ Architecture pilotée par les événements
class EventDrivenApp {
    constructor() {
        this.eventBus = new EventBus();
        this.components = new Map();
        this.state = {};
    }

    registerComponent(name, component) {
        this.components.set(name, component);
        component.app = this;
        return this;
    }

    emit(eventType, data) {
        this.eventBus.publish(eventType, data);
        return this;
    }

    updateState(newState) {
        this.state = { ...this.state, ...newState };
        this.emit('state:changed', this.state);
        return this;
    }
}

// Utilisation
const app = new EventDrivenApp();
app.registerComponent('todoList', new TodoListComponent());
app.registerComponent('stats', new StatsComponent());

app.updateState({ todos: [], filter: 'all' });
```

### 🎓 Exercice avancé : Event System Framework

```javascript
// Créer un framework d'événements complet
class EventFramework {
    constructor() {
        this.handlers = new Map();
        this.delegatedHandlers = new Map();
        this.middlewares = [];
        this.plugins = new Map();
        this.performanceMetrics = {
            totalEvents: 0,
            avgHandlingTime: 0,
            memoryUsage: 0
        };

        this.init();
    }

    init() {
        // Master handler pour tous les événements
        this.masterHandler = this.createMasterHandler();
        this.attachMasterHandler();
    }

    attachMasterHandler() {
        const events = ['click', 'input', 'keydown', 'submit', 'change', 'focus', 'blur'];

        events.forEach(eventType => {
            document.addEventListener(eventType, this.masterHandler, {
                capture: true,
                passive: eventType === 'input' || eventType === 'keydown'
            });
        });
    }

    createMasterHandler() {
        return (e) => {
            const start = performance.now();

            // Appliquer les middlewares
            let shouldContinue = true;
            for (const middleware of this.middlewares) {
                if (!middleware(e)) {
                    shouldContinue = false;
                    break;
                }
            }

            if (shouldContinue) {
                this.routeEvent(e);
            }

            const end = performance.now();
            this.updateMetrics(end - start);
        };
    }

    routeEvent(e) {
        // Handlers délégués (priorité haute)
        const delegated = this.delegatedHandlers.get(e.type);
        if (delegated) {
            for (const { selector, handler } of delegated) {
                if (e.target.matches(selector) || e.target.closest(selector)) {
                    handler.call(e.target, e);
                    return;
                }
            }
        }

        // Handlers normaux
        const handlers = this.handlers.get(e.type);
        if (handlers) {
            handlers.forEach(handler => handler(e));
        }
    }

    // API publique
    on(eventType, handler, options = {}) {
        if (options.selector) {
            this.delegate(eventType, options.selector, handler);
        } else {
            if (!this.handlers.has(eventType)) {
                this.handlers.set(eventType, new Set());
            }
            this.handlers.get(eventType).add(handler);
        }
        return this;
    }

    delegate(eventType, selector, handler) {
        if (!this.delegatedHandlers.has(eventType)) {
            this.delegatedHandlers.set(eventType, []);
        }
        this.delegatedHandlers.get(eventType).push({ selector, handler });
        return this;
    }

    off(eventType, handler = null) {
        if (handler) {
            if (this.handlers.has(eventType)) {
                this.handlers.get(eventType).delete(handler);
            }
        } else {
            this.handlers.delete(eventType);
        }
        return this;
    }

    // Middlewares
    use(middleware) {
        this.middlewares.push(middleware);
        return this;
    }

    // Plugins
    install(plugin) {
        plugin.install(this);
        this.plugins.set(plugin.name, plugin);
        return this;
    }

    // Métriques
    updateMetrics(handlingTime) {
        this.performanceMetrics.totalEvents++;
        this.performanceMetrics.avgHandlingTime =
            (this.performanceMetrics.avgHandlingTime + handlingTime) / 2;
    }

    getMetrics() {
        return {
            ...this.performanceMetrics,
            handlers: this.handlers.size,
            delegatedHandlers: Array.from(this.delegatedHandlers.values()).reduce((sum, h) => sum + h.length, 0),
            middlewares: this.middlewares.length,
            plugins: this.plugins.size
        };
    }

    // Optimisation
    optimize() {
        // Supprimer les handlers non utilisés
        for (const [eventType, handlers] of this.handlers) {
            if (handlers.size === 0) {
                this.handlers.delete(eventType);
            }
        }

        // Nettoyer les délégations
        for (const [eventType, handlers] of this.delegatedHandlers) {
            if (handlers.length === 0) {
                this.delegatedHandlers.delete(eventType);
            }
        }

        return this;
    }

    destroy() {
        // Détacher le master handler
        const events = ['click', 'input', 'keydown', 'submit', 'change', 'focus', 'blur'];
        events.forEach(eventType => {
            document.removeEventListener(eventType, this.masterHandler, true);
        });

        // Nettoyer tout
        this.handlers.clear();
        this.delegatedHandlers.clear();
        this.middlewares = [];
        this.plugins.clear();
    }
}

// Middlewares exemple
const loggingMiddleware = (e) => {
    console.log(`Event: ${e.type} on ${e.target.tagName}`);
    return true;
};

const performanceMiddleware = (e) => {
    console.time(`Event ${e.type}`);
    setTimeout(() => console.timeEnd(`Event ${e.type}`), 0);
    return true;
};

// Plugin exemple
const AnalyticsPlugin = {
    name: 'analytics',
    install(framework) {
        framework.on('click', (e) => {
            this.track('click', {
                element: e.target.tagName,
                className: e.target.className,
                page: window.location.pathname
            });
        });
    },

    track(eventType, data) {
        // Simulation d'envoi analytics
        console.log('Analytics:', eventType, data);
    }
};

// Utilisation
const framework = new EventFramework();
framework
    .use(loggingMiddleware)
    .use(performanceMiddleware)
    .install(AnalyticsPlugin)
    .on('submit', handleFormSubmit)
    .delegate('click', '.btn', handleButtonClick)
    .delegate('input', 'input[type="search"]', debounce(handleSearch, 300));
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages de la délégation d'événements ?
2. Quand utiliser le debouncing vs throttling ?
3. Comment optimiser les événements pour les interfaces tactiles ?
4. Quelles sont les techniques pour gérer la mémoire des événements ?
5. Comment mesurer les performances d'un système d'événements ?

**Exercice :** Créez un système qui compare les performances entre délégation et événements individuels.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Délégation** : Gestion centralisée des événements
- ✅ **Performance** : Passive events, debouncing, throttling
- ✅ **Virtualisation** : Rendu optimisé des grandes listes
- ✅ **Mémoire** : Nettoyage des références et handlers
- ✅ **Architecture** : Patterns avancés et frameworks
- ✅ **Mesures** : Métriques et optimisation continue

**Vocabulaire :**
- **Délégation** : Gestion indirecte des événements
- **Virtualisation** : Rendu partiel des éléments
- **Debouncing** : Attendre la fin de l'activité
- **Throttling** : Limiter la fréquence d'exécution
- **Event Pooling** : Réutilisation des objets d'événement

### 🚀 Prochain chapitre

La [Partie 4](part4-styles/chapitre1-styles.md) explore la manipulation des styles et des animations avec JavaScript.

---

**📚 Référence :** [MDN Event Performance](https://developer.mozilla.org/fr/docs/Web/Events)
