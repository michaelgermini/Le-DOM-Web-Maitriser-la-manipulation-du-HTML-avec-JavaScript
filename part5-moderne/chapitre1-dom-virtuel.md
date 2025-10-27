# 📖 Partie 5 : Le DOM et le Web moderne

## 🔄 Chapitre 1 : Le DOM virtuel et React

### 🎯 Objectifs du chapitre
- Comprendre le concept du DOM virtuel
- Explorer la réconciliation dans React
- Comparer DOM réel vs DOM virtuel
- Optimiser les performances avec React
- Implémenter des concepts de DOM virtuel

---

### 🌟 Introduction

Le DOM virtuel (Virtual DOM) est une abstraction qui permet de minimiser les manipulations directes du DOM réel. React et d'autres frameworks modernes l'utilisent pour optimiser les performances et simplifier le développement d'interfaces utilisateur complexes.

### 🏗️ Qu'est-ce que le DOM virtuel ?

#### **DOM réel vs DOM virtuel**
```javascript
// ❌ DOM réel - manipulation directe
const list = document.getElementById('list');
list.innerHTML = '';

// Ajouter 1000 éléments
for (let i = 0; i < 1000; i++) {
    const item = document.createElement('div');
    item.textContent = `Item ${i}`;
    list.appendChild(item); // 1000 manipulations DOM
}

// ✅ DOM virtuel - abstraction
const virtualList = [
    { id: 1, text: 'Item 1' },
    { id: 2, text: 'Item 2' },
    // ... 1000 éléments
];

// Une seule mise à jour DOM
renderVirtualList(virtualList);
```

#### **Architecture du DOM virtuel**
```
📱 Interface Utilisateur
    ↓
🔄 État de l'application
    ↓
🖥️ DOM Virtuel (JavaScript objects)
    ↓
🔄 Algorithme de réconciliation
    ↓
🌐 DOM Réel (HTML elements)
    ↓
🎨 Rendu final
```

### 💡 Encadré : Avantages du DOM virtuel

| Aspect | DOM Réel | DOM Virtuel |
|--------|----------|-------------|
| **Performance** | Manipulation directe | Batch updates |
| **Développement** | Impératif | Déclaratif |
| **Optimisation** | Manuel | Automatique |
| **Debugging** | Complexe | Abstrait |
| **Framework** | Vanille JS | React, Vue, etc. |

### ⚛️ React et le DOM virtuel

#### **Composants React**
```jsx
// ✅ Composant React avec DOM virtuel
function TodoList({ todos }) {
    return (
        <div className="todo-list">
            {todos.map(todo => (
                <div key={todo.id} className="todo-item">
                    <span>{todo.text}</span>
                    <button onClick={() => deleteTodo(todo.id)}>
                        Supprimer
                    </button>
                </div>
            ))}
        </div>
    );
}

// ✅ Équivalent en DOM virtuel manuel
function createVirtualTodoList(todos) {
    return {
        type: 'div',
        props: { className: 'todo-list' },
        children: todos.map(todo => ({
            type: 'div',
            props: { className: 'todo-item', key: todo.id },
            children: [
                { type: 'span', children: todo.text },
                {
                    type: 'button',
                    props: { onClick: () => deleteTodo(todo.id) },
                    children: 'Supprimer'
                }
            ]
        }))
    };
}
```

#### **Réconciliation (Reconciliation)**
```javascript
// ✅ Algorithme de réconciliation React
function reconcile(parentDOM, virtualNode, oldVirtualNode) {
    // 1. Comparer les types
    if (virtualNode.type !== oldVirtualNode.type) {
        // Remplacer complètement
        const newDOM = createDOMElement(virtualNode);
        parentDOM.replaceChild(newDOM, oldVirtualNode.dom);
        return;
    }

    // 2. Mettre à jour les propriétés
    updateDOMProperties(virtualNode.dom, oldVirtualNode.props, virtualNode.props);

    // 3. Réconcilier les enfants
    reconcileChildren(virtualNode.dom, virtualNode.children, oldVirtualNode.children);
}
```

### 🔄 Implémentation d'un DOM virtuel simple

#### **Structure de base**
```javascript
// ✅ DOM virtuel minimal
class VirtualDOM {
    constructor() {
        this.root = null;
        this.oldTree = null;
    }

    // Créer un élément virtuel
    createElement(type, props = {}, children = []) {
        return {
            type,
            props: { ...props },
            children: children.flat().map(child =>
                typeof child === 'string' ? { type: 'TEXT', props: { nodeValue: child } } : child
            )
        };
    }

    // Rendu initial
    render(virtualNode, container) {
        this.root = container;
        this.oldTree = virtualNode;

        const domElement = this.createDOMElement(virtualNode);
        container.appendChild(domElement);

        return domElement;
    }

    // Créer l'élément DOM réel
    createDOMElement(virtualNode) {
        if (virtualNode.type === 'TEXT') {
            return document.createTextNode(virtualNode.props.nodeValue);
        }

        const element = document.createElement(virtualNode.type);

        // Appliquer les propriétés
        this.updateDOMProperties(element, {}, virtualNode.props);

        // Créer les enfants
        virtualNode.children.forEach(child => {
            element.appendChild(this.createDOMElement(child));
        });

        // Stocker la référence
        virtualNode.dom = element;

        return element;
    }

    // Mettre à jour les propriétés DOM
    updateDOMProperties(element, oldProps, newProps) {
        // Supprimer les anciennes propriétés
        Object.keys(oldProps).forEach(prop => {
            if (!newProps.hasOwnProperty(prop)) {
                element.removeAttribute(prop);
            }
        });

        // Ajouter/modifier les nouvelles propriétés
        Object.entries(newProps).forEach(([prop, value]) => {
            if (oldProps[prop] !== value) {
                if (prop.startsWith('on')) {
                    // Gestionnaire d'événement
                    const eventType = prop.slice(2).toLowerCase();
                    element.removeEventListener(eventType, oldProps[prop]);
                    element.addEventListener(eventType, value);
                } else {
                    element.setAttribute(prop, value);
                }
            }
        });
    }

    // Réconcilier les arbres
    reconcile(newTree) {
        this.updateElement(this.root.firstChild, this.oldTree, newTree);
        this.oldTree = newTree;
    }

    updateElement(domElement, oldVirtualNode, newVirtualNode) {
        // Comparaison des types
        if (oldVirtualNode.type !== newVirtualNode.type) {
            // Remplacement complet
            const newDOM = this.createDOMElement(newVirtualNode);
            domElement.parentNode.replaceChild(newDOM, domElement);
            return;
        }

        // Mettre à jour les propriétés
        this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);

        // Réconcilier les enfants
        this.reconcileChildren(domElement, oldVirtualNode.children, newVirtualNode.children);
    }

    reconcileChildren(parentDOM, oldChildren, newChildren) {
        const maxLength = Math.max(oldChildren.length, newChildren.length);

        for (let i = 0; i < maxLength; i++) {
            const oldChild = oldChildren[i];
            const newChild = newChildren[i];

            if (!oldChild && newChild) {
                // Ajouter
                parentDOM.appendChild(this.createDOMElement(newChild));
            } else if (oldChild && !newChild) {
                // Supprimer
                parentDOM.removeChild(oldChild.dom);
            } else if (oldChild && newChild) {
                // Mettre à jour
                this.updateElement(oldChild.dom, oldChild, newChild);
            }
        }
    }
}

// ✅ Fonction helper JSX-like
function h(type, props, ...children) {
    return { type, props, children };
}

// Utilisation
const vdom = new VirtualDOM();

const initialTree = h('div', { className: 'app' },
    h('h1', {}, 'Todo App'),
    h('ul', { className: 'todo-list' },
        h('li', {}, 'Learn Virtual DOM'),
        h('li', {}, 'Build an app')
    )
);

const container = document.getElementById('app');
vdom.render(initialTree, container);
```

### 📊 Comparaison des performances

#### **DOM réel vs DOM virtuel**
```javascript
// ❌ DOM réel - performance test
function updateDOMReal(items) {
    const start = performance.now();

    const container = document.getElementById('list');
    container.innerHTML = '';

    items.forEach(item => {
        const element = document.createElement('div');
        element.className = 'item';
        element.textContent = item.text;
        container.appendChild(element);
    });

    return performance.now() - start;
}

// ✅ DOM virtuel - performance test
function updateVirtualDOM(items) {
    const start = performance.now();

    const newTree = h('div', { id: 'list' },
        ...items.map(item => h('div', { className: 'item' }, item.text))
    );

    vdom.reconcile(newTree);

    return performance.now() - start;
}

// Test de performance
const items = Array.from({ length: 1000 }, (_, i) => ({ text: `Item ${i}` }));

console.log('DOM Real:', updateDOMReal(items));
console.log('Virtual DOM:', updateVirtualDOM(items));
```

#### **Optimisations du DOM virtuel**
```javascript
// ✅ Réconciliation optimisée avec clés
function reconcileWithKeys(parentDOM, newChildren, oldChildren) {
    const newChildrenMap = new Map();
    const oldChildrenMap = new Map();

    // Créer des maps par clé
    newChildren.forEach((child, index) => {
        if (child.props.key) {
            newChildrenMap.set(child.props.key, { child, index });
        }
    });

    oldChildren.forEach((child, index) => {
        if (child.props.key) {
            oldChildrenMap.set(child.props.key, { child, index });
        }
    });

    // Réconcilier en utilisant les clés
    const maxLength = Math.max(newChildren.length, oldChildren.length);

    for (let i = 0; i < maxLength; i++) {
        const newChild = newChildren[i];
        const oldChild = oldChildren[i];

        if (newChild && oldChild) {
            if (newChild.props.key === oldChild.props.key) {
                // Même élément, mettre à jour
                updateElement(oldChild.dom, oldChild, newChild);
            } else {
                // Éléments différents, remplacer
                const newDOM = createDOMElement(newChild);
                parentDOM.replaceChild(newDOM, oldChild.dom);
            }
        } else if (newChild) {
            // Ajouter
            parentDOM.appendChild(createDOMElement(newChild));
        } else if (oldChild) {
            // Supprimer
            parentDOM.removeChild(oldChild.dom);
        }
    }
}
```

### 🎯 Exemple pratique : Todo App avec DOM virtuel

```html
<!DOCTYPE html>
<html>
<head>
    <title>Todo App - DOM Virtuel</title>
    <style>
        .app {
            max-width: 600px;
            margin: 20px auto;
            padding: 20px;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }

        .todo-input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            margin-bottom: 20px;
            font-size: 16px;
        }

        .todo-list {
            list-style: none;
            padding: 0;
        }

        .todo-item {
            display: flex;
            align-items: center;
            padding: 12px;
            margin: 8px 0;
            background: #f8f9fa;
            border: 1px solid #dee2e6;
            border-radius: 4px;
            transition: all 0.3s ease;
        }

        .todo-item.completed {
            background: #e8f5e8;
            border-color: #28a745;
            text-decoration: line-through;
            opacity: 0.7;
        }

        .todo-item:hover {
            transform: translateX(5px);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .todo-checkbox {
            margin-right: 12px;
        }

        .todo-text {
            flex: 1;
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

        .btn-edit {
            background: #ffc107;
            color: #212529;
        }

        .btn-delete {
            background: #dc3545;
            color: white;
        }

        .stats {
            margin-top: 20px;
            padding: 15px;
            background: #e9ecef;
            border-radius: 4px;
        }

        .performance-info {
            margin-top: 10px;
            font-size: 12px;
            color: #6c757d;
        }
    </style>
</head>
<body>
    <div class="app" id="app">
        <h1>Todo App avec DOM Virtuel</h1>

        <input type="text" class="todo-input" placeholder="Nouvelle tâche..." id="todoInput">

        <ul class="todo-list" id="todoList"></ul>

        <div class="stats">
            <div id="stats">0 tâches au total</div>
            <div class="performance-info" id="performanceInfo"></div>
        </div>

        <div style="margin-top: 20px;">
            <button class="btn" onclick="addManyTodos()">Ajouter 100 tâches</button>
            <button class="btn" onclick="clearTodos()">Effacer</button>
            <button class="btn" onclick="updateRandomTodos()">Mettre à jour aléatoirement</button>
        </div>
    </div>

    <script>
        class VirtualDOMTodoApp {
            constructor() {
                this.todos = [];
                this.nextId = 1;
                this.vdom = new VirtualDOM();
                this.performanceMetrics = {
                    renders: 0,
                    totalTime: 0,
                    avgTime: 0
                };

                this.init();
            }

            init() {
                this.input = document.getElementById('todoInput');
                this.list = document.getElementById('todoList');
                this.stats = document.getElementById('stats');
                this.performanceInfo = document.getElementById('performanceInfo');

                this.setupEventListeners();
                this.render();

                // Performance monitoring
                setInterval(() => this.updatePerformanceInfo(), 1000);
            }

            setupEventListeners() {
                this.input.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        this.addTodo();
                    }
                });

                document.addEventListener('click', (e) => {
                    if (e.target.matches('.todo-checkbox')) {
                        this.toggleTodo(e.target.dataset.id);
                    } else if (e.target.matches('.btn-delete')) {
                        this.deleteTodo(e.target.dataset.id);
                    } else if (e.target.matches('.btn-edit')) {
                        this.editTodo(e.target.dataset.id);
                    }
                });
            }

            addTodo() {
                const text = this.input.value.trim();
                if (text) {
                    this.todos.push({
                        id: this.nextId++,
                        text: text,
                        completed: false,
                        created: new Date().toISOString()
                    });

                    this.input.value = '';
                    this.render();
                }
            }

            toggleTodo(id) {
                const todo = this.todos.find(t => t.id === parseInt(id));
                if (todo) {
                    todo.completed = !todo.completed;
                    this.render();
                }
            }

            deleteTodo(id) {
                this.todos = this.todos.filter(t => t.id !== parseInt(id));
                this.render();
            }

            editTodo(id) {
                const todo = this.todos.find(t => t.id === parseInt(id));
                if (todo) {
                    const newText = prompt('Modifier la tâche:', todo.text);
                    if (newText && newText.trim()) {
                        todo.text = newText.trim();
                        todo.modified = new Date().toISOString();
                        this.render();
                    }
                }
            }

            addManyTodos() {
                const start = performance.now();

                for (let i = 0; i < 100; i++) {
                    this.todos.push({
                        id: this.nextId++,
                        text: `Tâche ${this.nextId}`,
                        completed: Math.random() > 0.5,
                        created: new Date().toISOString()
                    });
                }

                this.render();

                const end = performance.now();
                console.log(`Ajout de 100 tâches: ${end - start}ms`);
            }

            clearTodos() {
                this.todos = [];
                this.nextId = 1;
                this.render();
            }

            updateRandomTodos() {
                const start = performance.now();

                // Modifier aléatoirement quelques tâches
                const count = Math.min(10, this.todos.length);
                for (let i = 0; i < count; i++) {
                    const randomIndex = Math.floor(Math.random() * this.todos.length);
                    const todo = this.todos[randomIndex];
                    todo.completed = !todo.completed;
                    todo.text = `Tâche mise à jour ${todo.id}`;
                }

                this.render();

                const end = performance.now();
                console.log(`Mise à jour de ${count} tâches: ${end - start}ms`);
            }

            render() {
                const start = performance.now();

                const virtualTree = this.createVirtualTree();
                this.vdom.reconcile(virtualTree);

                const end = performance.now();

                this.performanceMetrics.renders++;
                this.performanceMetrics.totalTime += (end - start);
                this.performanceMetrics.avgTime = this.performanceMetrics.totalTime / this.performanceMetrics.renders;

                this.updateStats();
            }

            createVirtualTree() {
                return h('div', {},
                    h('ul', { className: 'todo-list' },
                        ...this.todos.map(todo =>
                            h('li', {
                                className: `todo-item ${todo.completed ? 'completed' : ''}`,
                                'data-id': todo.id
                            },
                                h('input', {
                                    type: 'checkbox',
                                    className: 'todo-checkbox',
                                    'data-id': todo.id,
                                    checked: todo.completed
                                }),
                                h('span', { className: 'todo-text' }, todo.text),
                                h('div', { className: 'todo-actions' },
                                    h('button', {
                                        className: 'btn btn-edit',
                                        'data-id': todo.id
                                    }, '✏️'),
                                    h('button', {
                                        className: 'btn btn-delete',
                                        'data-id': todo.id
                                    }, '🗑️')
                                )
                            )
                        )
                    )
                );
            }

            updateStats() {
                const total = this.todos.length;
                const completed = this.todos.filter(t => t.completed).length;
                const active = total - completed;

                this.stats.textContent = `${total} tâches au total (${active} actives, ${completed} terminées)`;
            }

            updatePerformanceInfo() {
                this.performanceInfo.textContent =
                    `Renders: ${this.performanceMetrics.renders} | ` +
                    `Temps moyen: ${this.performanceMetrics.avgTime.toFixed(2)}ms | ` +
                    `Temps total: ${this.performanceMetrics.totalTime.toFixed(2)}ms`;
            }
        }

        // Classes utilitaires
        class VirtualDOM {
            constructor() {
                this.oldTree = null;
            }

            createElement(type, props = {}, children = []) {
                return {
                    type,
                    props: { ...props },
                    children: children.flat().map(child =>
                        typeof child === 'string' ? { type: 'TEXT', props: { nodeValue: child } } : child
                    )
                };
            }

            render(virtualNode, container) {
                this.oldTree = virtualNode;

                const domElement = this.createDOMElement(virtualNode);
                container.appendChild(domElement);

                return domElement;
            }

            createDOMElement(virtualNode) {
                if (virtualNode.type === 'TEXT') {
                    return document.createTextNode(virtualNode.props.nodeValue);
                }

                const element = document.createElement(virtualNode.type);

                this.updateDOMProperties(element, {}, virtualNode.props);

                virtualNode.children.forEach(child => {
                    element.appendChild(this.createDOMElement(child));
                });

                virtualNode.dom = element;
                return element;
            }

            updateDOMProperties(element, oldProps, newProps) {
                // Supprimer les anciennes propriétés
                Object.keys(oldProps).forEach(prop => {
                    if (!newProps.hasOwnProperty(prop)) {
                        if (prop.startsWith('on')) {
                            const eventType = prop.slice(2).toLowerCase();
                            element.removeEventListener(eventType, oldProps[prop]);
                        } else {
                            element.removeAttribute(prop);
                        }
                    }
                });

                // Ajouter/modifier les nouvelles propriétés
                Object.entries(newProps).forEach(([prop, value]) => {
                    if (oldProps[prop] !== value) {
                        if (prop.startsWith('on')) {
                            const eventType = prop.slice(2).toLowerCase();
                            element.addEventListener(eventType, value);
                        } else if (prop === 'checked' || prop === 'value') {
                            element[prop] = value;
                        } else {
                            element.setAttribute(prop, value);
                        }
                    }
                });
            }

            reconcile(newTree) {
                if (this.oldTree) {
                    this.updateElement(document.getElementById('todoList').firstChild, this.oldTree, newTree);
                } else {
                    this.render(newTree, document.getElementById('todoList'));
                }
                this.oldTree = newTree;
            }

            updateElement(domElement, oldVirtualNode, newVirtualNode) {
                if (oldVirtualNode.type !== newVirtualNode.type) {
                    const newDOM = this.createDOMElement(newVirtualNode);
                    domElement.parentNode.replaceChild(newDOM, domElement);
                    return;
                }

                this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);
                this.reconcileChildren(domElement, oldVirtualNode.children, newVirtualNode.children);
            }

            reconcileChildren(parentDOM, oldChildren, newChildren) {
                const maxLength = Math.max(oldChildren.length, newChildren.length);

                for (let i = 0; i < maxLength; i++) {
                    const oldChild = oldChildren[i];
                    const newChild = newChildren[i];

                    if (!oldChild && newChild) {
                        parentDOM.appendChild(this.createDOMElement(newChild));
                    } else if (oldChild && !newChild) {
                        parentDOM.removeChild(oldChild.dom);
                    } else if (oldChild && newChild) {
                        this.updateElement(oldChild.dom, oldChild, newChild);
                    }
                }
            }
        }

        // Fonction helper
        function h(type, props, ...children) {
            return { type, props: props || {}, children };
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.todoApp = new VirtualDOMTodoApp();
        });

        // Fonctions globales
        function addManyTodos() { window.todoApp.addManyTodos(); }
        function clearTodos() { window.todoApp.clearTodos(); }
        function updateRandomTodos() { window.todoApp.updateRandomTodos(); }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.1.1

**Objectif :** Implémenter un DOM virtuel avec hooks

```javascript
// Créer un DOM virtuel avec système de hooks
class VirtualDOMWithHooks {
    constructor() {
        this.components = new Map();
        this.hooks = new Map();
        this.currentComponent = null;
        this.hookIndex = 0;
    }

    // Hook useState
    useState(initialValue) {
        const component = this.currentComponent;

        if (!this.hooks.has(component)) {
            this.hooks.set(component, []);
        }

        const hooks = this.hooks.get(component);

        if (hooks.length <= this.hookIndex) {
            hooks.push({ value: initialValue, setValue: null });
        }

        const hook = hooks[this.hookIndex];
        this.hookIndex++;

        if (!hook.setValue) {
            hook.setValue = (newValue) => {
                hook.value = newValue;
                this.rerender(component);
            };
        }

        return [hook.value, hook.setValue];
    }

    // Hook useEffect
    useEffect(callback, dependencies) {
        const component = this.currentComponent;

        if (!this.hooks.has(component)) {
            this.hooks.set(component, []);
        }

        const hooks = this.hooks.get(component);

        if (hooks.length <= this.hookIndex) {
            hooks.push({ effect: callback, deps: dependencies, cleanup: null });
        }

        const hook = hooks[this.hookIndex];

        // Vérifier les dépendances
        const depsChanged = !hook.deps || dependencies.some((dep, index) => dep !== hook.deps[index]);

        if (depsChanged) {
            // Nettoyer l'ancien effet
            if (hook.cleanup) {
                hook.cleanup();
            }

            // Exécuter le nouvel effet
            hook.cleanup = callback();
            hook.deps = dependencies;
        }

        this.hookIndex++;
    }

    // Composant fonctionnel
    createComponent(renderFunction, props = {}) {
        const componentId = Math.random().toString(36).substr(2, 9);

        const component = {
            id: componentId,
            renderFunction,
            props,
            virtualNode: null,
            domNode: null,
            hooks: []
        };

        this.components.set(componentId, component);
        return componentId;
    }

    renderComponent(componentId, container) {
        const component = this.components.get(componentId);
        if (!component) return;

        // Reset des hooks
        this.currentComponent = componentId;
        this.hookIndex = 0;

        // Rendu du composant
        component.virtualNode = component.renderFunction(component.props);

        // Créer le DOM
        if (!component.domNode) {
            component.domNode = this.createDOMElement(component.virtualNode);
            container.appendChild(component.domNode);
        } else {
            this.updateElement(component.domNode, component.oldVirtualNode || {}, component.virtualNode);
        }

        component.oldVirtualNode = component.virtualNode;
        this.currentComponent = null;
    }

    rerender(componentId) {
        const component = this.components.get(componentId);
        if (component) {
            this.renderComponent(componentId, component.domNode.parentNode);
        }
    }

    createDOMElement(virtualNode) {
        if (virtualNode.type === 'TEXT') {
            return document.createTextNode(virtualNode.props.nodeValue);
        }

        const element = document.createElement(virtualNode.type);

        this.updateDOMProperties(element, {}, virtualNode.props);

        virtualNode.children.forEach(child => {
            element.appendChild(this.createDOMElement(child));
        });

        virtualNode.dom = element;
        return element;
    }

    updateDOMProperties(element, oldProps, newProps) {
        // Supprimer les anciennes propriétés
        Object.keys(oldProps).forEach(prop => {
            if (!newProps.hasOwnProperty(prop)) {
                if (prop.startsWith('on')) {
                    const eventType = prop.slice(2).toLowerCase();
                    element.removeEventListener(eventType, oldProps[prop]);
                } else {
                    element.removeAttribute(prop);
                }
            }
        });

        // Ajouter/modifier les nouvelles propriétés
        Object.entries(newProps).forEach(([prop, value]) => {
            if (oldProps[prop] !== value) {
                if (prop.startsWith('on')) {
                    const eventType = prop.slice(2).toLowerCase();
                    element.addEventListener(eventType, value);
                } else if (prop === 'checked' || prop === 'value') {
                    element[prop] = value;
                } else {
                    element.setAttribute(prop, value);
                }
            }
        });
    }

    updateElement(domElement, oldVirtualNode, newVirtualNode) {
        if (oldVirtualNode.type !== newVirtualNode.type) {
            const newDOM = this.createDOMElement(newVirtualNode);
            domElement.parentNode.replaceChild(newDOM, domElement);
            return;
        }

        this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);
        this.reconcileChildren(domElement, oldVirtualNode.children, newVirtualNode.children);
    }

    reconcileChildren(parentDOM, oldChildren, newChildren) {
        const maxLength = Math.max(oldChildren.length, newChildren.length);

        for (let i = 0; i < maxLength; i++) {
            const oldChild = oldChildren[i];
            const newChild = newChildren[i];

            if (!oldChild && newChild) {
                parentDOM.appendChild(this.createDOMElement(newChild));
            } else if (oldChild && !newChild) {
                parentDOM.removeChild(oldChild.dom);
            } else if (oldChild && newChild) {
                this.updateElement(oldChild.dom, oldChild, newChild);
            }
        }
    }
}

// Composants avec hooks
function TodoApp(props) {
    const [todos, setTodos] = vdom.useState([]);
    const [inputValue, setInputValue] = vdom.useState('');

    vdom.useEffect(() => {
        console.log('Todos mis à jour:', todos);
    }, [todos]);

    const addTodo = () => {
        if (inputValue.trim()) {
            setTodos([...todos, {
                id: Date.now(),
                text: inputValue.trim(),
                completed: false
            }]);
            setInputValue('');
        }
    };

    const toggleTodo = (id) => {
        setTodos(todos.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    };

    return h('div', { className: 'todo-app' },
        h('h1', {}, 'Todo App avec Hooks'),
        h('input', {
            type: 'text',
            value: inputValue,
            onInput: (e) => setInputValue(e.target.value),
            placeholder: 'Nouvelle tâche...'
        }),
        h('button', { onClick: addTodo }, 'Ajouter'),
        h('ul', {},
            ...todos.map(todo =>
                h('li', {
                    className: `todo-item ${todo.completed ? 'completed' : ''}`,
                    onClick: () => toggleTodo(todo.id)
                }, todo.text)
            )
        )
    );
}

// Utilisation
const vdom = new VirtualDOMWithHooks();
const appComponent = vdom.createComponent(TodoApp, {});
vdom.renderComponent(appComponent, document.getElementById('app'));
```

### 🎯 Exercice pratique 5.1.2

**Objectif :** Réconciliation optimisée

```javascript
// Implémenter une réconciliation optimisée avec clés
class OptimizedVirtualDOM {
    constructor() {
        this.root = null;
        this.oldTree = null;
        this.keyedElements = new Map();
    }

    render(virtualNode, container) {
        this.root = container;

        if (!this.oldTree) {
            // Premier rendu
            const domElement = this.createDOMElement(virtualNode);
            container.appendChild(domElement);
        } else {
            // Réconciliation
            this.reconcile(container.firstChild, this.oldTree, virtualNode);
        }

        this.oldTree = virtualNode;
    }

    createDOMElement(virtualNode) {
        if (virtualNode.type === 'TEXT') {
            return document.createTextNode(virtualNode.props.nodeValue);
        }

        const element = document.createElement(virtualNode.type);

        this.updateDOMProperties(element, {}, virtualNode.props);

        virtualNode.children.forEach(child => {
            element.appendChild(this.createDOMElement(child));
        });

        virtualNode.dom = element;

        // Stocker par clé si elle existe
        if (virtualNode.props.key) {
            this.keyedElements.set(virtualNode.props.key, virtualNode);
        }

        return element;
    }

    reconcile(domElement, oldVirtualNode, newVirtualNode) {
        if (oldVirtualNode.type !== newVirtualNode.type) {
            // Remplacement complet
            const newDOM = this.createDOMElement(newVirtualNode);
            domElement.parentNode.replaceChild(newDOM, domElement);
            return;
        }

        this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);

        // Réconciliation optimisée avec clés
        this.reconcileChildrenOptimized(domElement, oldVirtualNode.children, newVirtualNode.children);
    }

    reconcileChildrenOptimized(parentDOM, oldChildren, newChildren) {
        const oldChildrenByKey = new Map();
        const oldChildrenWithoutKey = [];
        const newChildrenByKey = new Map();
        const newChildrenWithoutKey = [];

        // Classifier les enfants
        oldChildren.forEach((child, index) => {
            if (child.props.key) {
                oldChildrenByKey.set(child.props.key, { child, index });
            } else {
                oldChildrenWithoutKey.push({ child, index });
            }
        });

        newChildren.forEach((child, index) => {
            if (child.props.key) {
                newChildrenByKey.set(child.props.key, { child, index });
            } else {
                newChildrenWithoutKey.push({ child, index });
            }
        });

        // Réconcilier les éléments avec clés
        for (const [key, { child: newChild }] of newChildrenByKey) {
            const oldChildData = oldChildrenByKey.get(key);

            if (oldChildData) {
                // Mettre à jour l'élément existant
                this.updateElement(oldChildData.child.dom, oldChildData.child, newChild);

                // Supprimer de la map
                oldChildrenByKey.delete(key);
            } else {
                // Créer un nouvel élément
                parentDOM.appendChild(this.createDOMElement(newChild));
            }
        }

        // Supprimer les anciens éléments avec clés non réutilisés
        for (const { child: oldChild } of oldChildrenByKey.values()) {
            parentDOM.removeChild(oldChild.dom);
        }

        // Réconcilier les éléments sans clés (ordre séquentiel)
        this.reconcileSequentialChildren(parentDOM, oldChildrenWithoutKey, newChildrenWithoutKey);
    }

    reconcileSequentialChildren(parentDOM, oldChildren, newChildren) {
        const maxLength = Math.max(oldChildren.length, newChildren.length);

        for (let i = 0; i < maxLength; i++) {
            const oldChildData = oldChildren[i];
            const newChildData = newChildren[i];

            if (!oldChildData && newChildData) {
                // Ajouter
                parentDOM.appendChild(this.createDOMElement(newChildData.child));
            } else if (oldChildData && !newChildData) {
                // Supprimer
                parentDOM.removeChild(oldChildData.child.dom);
            } else if (oldChildData && newChildData) {
                // Mettre à jour
                this.updateElement(oldChildData.child.dom, oldChildData.child, newChildData.child);
            }
        }
    }

    updateElement(domElement, oldVirtualNode, newVirtualNode) {
        if (oldVirtualNode.type !== newVirtualNode.type) {
            const newDOM = this.createDOMElement(newVirtualNode);
            domElement.parentNode.replaceChild(newDOM, domElement);
            return;
        }

        this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);
        this.reconcileChildrenOptimized(domElement, oldVirtualNode.children, newVirtualNode.children);
    }

    updateDOMProperties(element, oldProps, newProps) {
        // Supprimer les anciennes propriétés
        Object.keys(oldProps).forEach(prop => {
            if (!newProps.hasOwnProperty(prop)) {
                if (prop.startsWith('on')) {
                    const eventType = prop.slice(2).toLowerCase();
                    element.removeEventListener(eventType, oldProps[prop]);
                } else if (prop !== 'key') {
                    element.removeAttribute(prop);
                }
            }
        });

        // Ajouter/modifier les nouvelles propriétés
        Object.entries(newProps).forEach(([prop, value]) => {
            if (oldProps[prop] !== value && prop !== 'key') {
                if (prop.startsWith('on')) {
                    const eventType = prop.slice(2).toLowerCase();
                    element.addEventListener(eventType, value);
                } else if (prop === 'checked' || prop === 'value') {
                    element[prop] = value;
                } else {
                    element.setAttribute(prop, value);
                }
            }
        });
    }
}

// Fonction helper
function h(type, props, ...children) {
    return { type, props: props || {}, children };
}

// Utilisation
const optimizedVdom = new OptimizedVirtualDOM();

// Arbre avec clés
const listWithKeys = h('ul', {},
    h('li', { key: 'item-1', className: 'item' }, 'Premier'),
    h('li', { key: 'item-2', className: 'item' }, 'Deuxième'),
    h('li', { key: 'item-3', className: 'item' }, 'Troisième')
);

// Arbre mis à jour (réorganisation)
const updatedList = h('ul', {},
    h('li', { key: 'item-3', className: 'item' }, 'Troisième'),
    h('li', { key: 'item-1', className: 'item' }, 'Premier'),
    h('li', { key: 'item-2', className: 'item' }, 'Deuxième')
);

optimizedVdom.render(listWithKeys, document.getElementById('list'));
setTimeout(() => {
    optimizedVdom.render(updatedList, document.getElementById('list'));
}, 2000);
```

### ✅ Bonnes pratiques avec le DOM virtuel

#### ✓ **Utiliser des clés uniques**
```javascript
// ✅ Clés pour optimiser la réconciliation
const todoItems = todos.map(todo =>
    h('div', { key: todo.id, className: 'todo-item' },
        h('span', {}, todo.text),
        h('button', { onClick: () => deleteTodo(todo.id) }, 'Supprimer')
    )
);

// ❌ Sans clés (re-création complète)
const todoItemsBad = todos.map(todo =>
    h('div', { className: 'todo-item' },
        h('span', {}, todo.text)
    )
);
```

#### ✓ **Minimiser les re-renders**
```javascript
// ✅ Composants avec memo
function MemoizedTodoItem({ todo, onDelete }) {
    return h('div', { key: todo.id },
        h('span', {}, todo.text),
        h('button', { onClick: () => onDelete(todo.id) }, 'Supprimer')
    );
}

// ✅ Utiliser des callbacks stables
function TodoList({ todos }) {
    const handleDelete = useCallback((id) => {
        deleteTodo(id);
    }, []); // Stable, ne change pas

    return h('div', {},
        ...todos.map(todo =>
            h(MemoizedTodoItem, { todo, onDelete: handleDelete })
        )
    );
}
```

#### ✓ **Optimiser les mises à jour**
```javascript
// ✅ Batch des mises à jour
class OptimizedComponent {
    constructor() {
        this.state = {};
        this.pendingUpdates = new Map();
    }

    setState(newState) {
        // Accumuler les mises à jour
        Object.assign(this.pendingUpdates, newState);

        // Batch l'exécution
        if (!this.updateScheduled) {
            this.updateScheduled = true;
            requestAnimationFrame(() => {
                this.applyUpdates();
                this.updateScheduled = false;
            });
        }
    }

    applyUpdates() {
        const updates = this.pendingUpdates;
        this.pendingUpdates = new Map();

        // Appliquer toutes les mises à jour en une fois
        this.state = { ...this.state, ...Object.fromEntries(updates) };
        this.render();
    }
}
```

#### ✓ **Gestion des effets**
```javascript
// ✅ Effets optimisés
function useOptimizedEffect(callback, dependencies) {
    const previousDeps = useRef();

    if (!previousDeps.current || !dependencies.every((dep, index) =>
        Object.is(dep, previousDeps.current[index])
    )) {
        previousDeps.current = dependencies;
        return callback();
    }
}
```

### 📊 Performance : DOM réel vs DOM virtuel

| Métrique | DOM Réel | DOM Virtuel | Recommandation |
|----------|----------|-------------|----------------|
| **Mise à jour simple** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | DOM réel |
| **Liste dynamique** | ⭐⭐ | ⭐⭐⭐⭐⭐ | DOM virtuel |
| **Interface complexe** | ⭐⭐ | ⭐⭐⭐⭐⭐ | DOM virtuel |
| **Animations** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | DOM virtuel |
| **État global** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | DOM virtuel |

### 🔧 Intégration avec React

#### **React Fiber**
```javascript
// ✅ Architecture Fiber de React
class FiberNode {
    constructor(type, props, children) {
        this.type = type;
        this.props = props;
        this.children = children;
        this.dom = null;
        this.parent = null;
        this.child = null;
        this.sibling = null;
        this.effectTag = null; // PLACEMENT, UPDATE, DELETION
        this.alternate = null; // Ancienne version
    }
}

// ✅ Réconciliation Fiber
function reconcileFiber(currentFiber, newVirtualNode) {
    if (!currentFiber) {
        // Création
        return createFiber(newVirtualNode);
    }

    if (currentFiber.type !== newVirtualNode.type) {
        // Remplacement
        currentFiber.effectTag = 'DELETION';
        return createFiber(newVirtualNode);
    }

    // Mise à jour
    currentFiber.props = newVirtualNode.props;
    currentFiber.effectTag = 'UPDATE';

    return currentFiber;
}
```

#### **Hooks personnalisés**
```javascript
// ✅ Hooks pour DOM virtuel
function useVirtualList(items, itemHeight) {
    const [scrollTop, setScrollTop] = useState(0);
    const [containerHeight, setContainerHeight] = useState(400);

    const startIndex = Math.floor(scrollTop / itemHeight);
    const visibleCount = Math.ceil(containerHeight / itemHeight);
    const endIndex = Math.min(startIndex + visibleCount + 1, items.length);

    const visibleItems = items.slice(startIndex, endIndex);
    const totalHeight = items.length * itemHeight;

    return {
        visibleItems,
        totalHeight,
        startIndex,
        scrollTop,
        setScrollTop,
        containerHeight,
        setContainerHeight
    };
}
```

### 🎓 Exercice avancé : React-like Framework

```javascript
// Créer un framework React-like
class ReactLikeFramework {
    constructor() {
        this.components = new Map();
        this.hooks = new Map();
        this.currentComponent = null;
        this.hookIndex = 0;
        this.reconciler = new OptimizedVirtualDOM();
    }

    // Hook useState
    useState(initialValue) {
        const component = this.currentComponent;

        if (!this.hooks.has(component)) {
            this.hooks.set(component, []);
        }

        const hooks = this.hooks.get(component);

        if (hooks.length <= this.hookIndex) {
            hooks.push({
                value: initialValue,
                setValue: (newValue) => {
                    hooks[this.hookIndex].value = newValue;
                    this.rerender(component);
                }
            });
        }

        this.hookIndex++;
        return [hooks[this.hookIndex - 1].value, hooks[this.hookIndex - 1].setValue];
    }

    // Hook useEffect
    useEffect(callback, dependencies) {
        const component = this.currentComponent;

        if (!this.hooks.has(component)) {
            this.hooks.set(component, []);
        }

        const hooks = this.hooks.get(component);

        if (hooks.length <= this.hookIndex) {
            hooks.push({ deps: dependencies, cleanup: null });
        }

        const hook = hooks[this.hookIndex];

        const depsChanged = !hook.deps || dependencies.some((dep, index) =>
            !Object.is(dep, hook.deps[index])
        );

        if (depsChanged) {
            if (hook.cleanup) {
                hook.cleanup();
            }

            hook.cleanup = callback();
            hook.deps = dependencies;
        }

        this.hookIndex++;
    }

    // Composant
    createComponent(renderFunction, props = {}) {
        const componentId = Math.random().toString(36).substr(2, 9);

        const component = {
            id: componentId,
            renderFunction,
            props,
            virtualNode: null,
            domNode: null
        };

        this.components.set(componentId, component);
        return componentId;
    }

    renderComponent(componentId, container) {
        const component = this.components.get(componentId);
        if (!component) return;

        // Reset des hooks
        this.currentComponent = componentId;
        this.hookIndex = 0;

        // Rendu du composant
        component.virtualNode = component.renderFunction(component.props);

        // Réconciliation
        if (!component.domNode) {
            component.domNode = this.reconciler.createDOMElement(component.virtualNode);
            container.appendChild(component.domNode);
        } else {
            this.reconciler.updateElement(component.domNode, component.oldVirtualNode || {}, component.virtualNode);
        }

        component.oldVirtualNode = component.virtualNode;
        this.currentComponent = null;
    }

    rerender(componentId) {
        const component = this.components.get(componentId);
        if (component) {
            this.renderComponent(componentId, component.domNode.parentNode);
        }
    }

    // JSX-like function
    createElement(type, props, ...children) {
        return { type, props: props || {}, children };
    }
}

// Composants d'exemple
function Counter() {
    const [count, setCount] = framework.useState(0);
    const [step, setStep] = framework.useState(1);

    framework.useEffect(() => {
        document.title = `Compteur: ${count}`;
    }, [count]);

    return framework.createElement('div', { className: 'counter' },
        framework.createElement('h2', {}, `Compteur: ${count}`),
        framework.createElement('div', {},
            framework.createElement('button', {
                onClick: () => setCount(count + step)
            }, '+'),
            framework.createElement('button', {
                onClick: () => setCount(count - step)
            }, '-')
        ),
        framework.createElement('div', {},
            framework.createElement('label', {}, 'Step:'),
            framework.createElement('input', {
                type: 'number',
                value: step,
                onInput: (e) => setStep(parseInt(e.target.value) || 1)
            })
        )
    );
}

function TodoList() {
    const [todos, setTodos] = framework.useState([]);
    const [input, setInput] = framework.useState('');

    const addTodo = () => {
        if (input.trim()) {
            setTodos([...todos, {
                id: Date.now(),
                text: input.trim(),
                completed: false
            }]);
            setInput('');
        }
    };

    const toggleTodo = (id) => {
        setTodos(todos.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    };

    return framework.createElement('div', { className: 'todo-list' },
        framework.createElement('h2', {}, 'Todo List'),
        framework.createElement('div', {},
            framework.createElement('input', {
                value: input,
                onInput: (e) => setInput(e.target.value),
                placeholder: 'Nouvelle tâche...'
            }),
            framework.createElement('button', { onClick: addTodo }, 'Ajouter')
        ),
        framework.createElement('ul', {},
            ...todos.map(todo =>
                framework.createElement('li', {
                    key: todo.id,
                    className: `todo-item ${todo.completed ? 'completed' : ''}`,
                    onClick: () => toggleTodo(todo.id)
                }, todo.text)
            )
        )
    );
}

// Utilisation
const framework = new ReactLikeFramework();

const counterComponent = framework.createComponent(Counter);
const todoComponent = framework.createComponent(TodoList);

framework.renderComponent(counterComponent, document.getElementById('counter'));
framework.renderComponent(todoComponent, document.getElementById('todos'));
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages du DOM virtuel ?
2. Comment fonctionne la réconciliation dans React ?
3. Quand utiliser des clés dans les listes ?
4. Comment optimiser les performances du DOM virtuel ?
5. Quelles sont les différences entre DOM réel et DOM virtuel ?

**Exercice :** Implémentez un système de memo pour éviter les re-renders inutiles.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **DOM Virtuel** : Abstraction JavaScript du DOM réel
- ✅ **Réconciliation** : Algorithme de mise à jour optimisée
- ✅ **React** : Framework basé sur le DOM virtuel
- ✅ **Performance** : Batch updates, clés, memoization
- ✅ **Hooks** : useState, useEffect pour la logique
- ✅ **Clés** : Optimisation de la réconciliation des listes

**Vocabulaire :**
- **DOM Virtuel** : Représentation JavaScript du DOM
- **Réconciliation** : Processus de mise à jour du DOM réel
- **Fiber** : Architecture de réconciliation de React
- **Hooks** : Fonctions pour la logique des composants
- **Memoization** : Cache des calculs pour les performances

### 🚀 Prochain chapitre

Le [Chapitre 2](chapitre2-shadow-dom.md) explore le Shadow DOM et les Web Components.

---

**📚 Référence :** [React Documentation](https://react.dev/learn/thinking-in-react)
