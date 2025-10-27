# 📖 Partie 5 : Le DOM et le Web moderne

## 🛠️ Chapitre 5 : Manipuler le DOM avec des frameworks

### 🎯 Objectifs du chapitre
- Comprendre l'approche des frameworks modernes
- Maîtriser React et la manipulation DOM
- Explorer Vue.js et Angular
- Optimiser les performances avec les frameworks
- Comparer les approches des différents frameworks

---

### 🌟 Introduction

Les frameworks JavaScript modernes comme React, Vue.js et Angular offrent des abstractions puissantes pour manipuler le DOM. Ils introduisent des concepts comme le DOM virtuel, la réactivité, et les composants pour simplifier le développement tout en optimisant les performances.

### ⚛️ React et la manipulation DOM

#### **DOM virtuel dans React**
```jsx
// ✅ Composant React avec DOM virtuel
import React, { useState, useEffect } from 'react';

function TodoApp() {
    const [todos, setTodos] = useState([]);
    const [inputValue, setInputValue] = useState('');

    useEffect(() => {
        // Effet secondaire - équivalent à componentDidMount
        console.log('Composant monté');
    }, []);

    useEffect(() => {
        // Effet avec dépendances
        document.title = `Todos: ${todos.length}`;
    }, [todos.length]);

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

    return (
        <div className="todo-app">
            <h1>Todo App React</h1>
            <input
                type="text"
                value={inputValue}
                onChange={(e) => setInputValue(e.target.value)}
                placeholder="Nouvelle tâche..."
            />
            <button onClick={addTodo}>Ajouter</button>

            <ul>
                {todos.map(todo => (
                    <li key={todo.id} className={todo.completed ? 'completed' : ''}>
                        <input
                            type="checkbox"
                            checked={todo.completed}
                            onChange={() => toggleTodo(todo.id)}
                        />
                        <span>{todo.text}</span>
                        <button onClick={() => setTodos(todos.filter(t => t.id !== todo.id))}>
                            Supprimer
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default TodoApp;
```

#### **Réconciliation React**
```javascript
// ✅ Réconciliation optimisée avec clés
function TodoList({ todos }) {
    return (
        <ul>
            {todos.map(todo => (
                <TodoItem
                    key={todo.id} // Clé unique pour optimiser la réconciliation
                    todo={todo}
                    onToggle={handleToggle}
                />
            ))}
        </ul>
    );
}

// ✅ Composant memoïsé
const TodoItem = React.memo(({ todo, onToggle }) => {
    console.log('TodoItem rendu:', todo.id);
    return (
        <li>
            <input type="checkbox" checked={todo.completed} onChange={onToggle} />
            <span>{todo.text}</span>
        </li>
    );
});
```

#### **Hooks pour la manipulation DOM**
```javascript
// ✅ useRef pour l'accès direct au DOM
function FocusableInput() {
    const inputRef = useRef(null);

    useEffect(() => {
        inputRef.current.focus();
    }, []);

    return <input ref={inputRef} placeholder="Je recevrai le focus" />;
}

// ✅ useCallback pour les fonctions stables
function TodoApp() {
    const [todos, setTodos] = useState([]);

    const addTodo = useCallback((text) => {
        setTodos(prev => [...prev, { id: Date.now(), text, completed: false }]);
    }, []); // Stable, ne change pas

    const toggleTodo = useCallback((id) => {
        setTodos(prev => prev.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    }, []); // Stable, ne change pas

    return (
        <TodoList todos={todos} onAdd={addTodo} onToggle={toggleTodo} />
    );
}
```

### 🌿 Vue.js et la réactivité

#### **Approche Vue.js**
```html
<!-- ✅ Template Vue.js -->
<template>
    <div class="todo-app">
        <h1>{{ title }}</h1>
        <input v-model="newTodo" @keyup.enter="addTodo" placeholder="Nouvelle tâche...">
        <button @click="addTodo">Ajouter</button>

        <ul>
            <li v-for="todo in filteredTodos" :key="todo.id" :class="{ completed: todo.completed }">
                <input type="checkbox" v-model="todo.completed" @change="updateTodo(todo)">
                <span>{{ todo.text }}</span>
                <button @click="deleteTodo(todo.id)">Supprimer</button>
            </li>
        </ul>

        <div class="filters">
            <button v-for="filter in filters"
                    :key="filter.name"
                    :class="{ active: currentFilter === filter.name }"
                    @click="setFilter(filter.name)">
                {{ filter.label }}
            </button>
        </div>
    </div>
</template>
```

```javascript
// ✅ Composant Vue.js
export default {
    name: 'TodoApp',
    data() {
        return {
            title: 'Todo App Vue.js',
            newTodo: '',
            todos: [],
            currentFilter: 'all',
            filters: [
                { name: 'all', label: 'Toutes' },
                { name: 'active', label: 'Actives' },
                { name: 'completed', label: 'Terminées' }
            ]
        };
    },

    computed: {
        filteredTodos() {
            switch (this.currentFilter) {
                case 'active':
                    return this.todos.filter(todo => !todo.completed);
                case 'completed':
                    return this.todos.filter(todo => todo.completed);
                default:
                    return this.todos;
            }
        }
    },

    methods: {
        addTodo() {
            if (this.newTodo.trim()) {
                this.todos.push({
                    id: Date.now(),
                    text: this.newTodo.trim(),
                    completed: false
                });
                this.newTodo = '';
            }
        },

        updateTodo(todo) {
            // La réactivité Vue.js met à jour automatiquement l'interface
            this.$set(todo, 'completed', todo.completed);
        },

        deleteTodo(id) {
            this.todos = this.todos.filter(todo => todo.id !== id);
        },

        setFilter(filter) {
            this.currentFilter = filter;
        }
    },

    mounted() {
        // Accès au DOM après le montage
        console.log('Composant monté:', this.$el);
    }
};
```

#### **Directives Vue.js**
```javascript
// ✅ Directives personnalisées
Vue.directive('focus', {
    inserted(el) {
        el.focus();
    },
    update(el, binding) {
        if (binding.value) {
            el.focus();
        }
    }
});

// ✅ Utilisation
Vue.component('custom-input', {
    template: `<input v-focus="shouldFocus" @input="updateValue">`,
    props: ['value', 'shouldFocus'],
    methods: {
        updateValue(e) {
            this.$emit('input', e.target.value);
        }
    }
});
```

### 📐 Angular et la détection de changement

#### **Composants Angular**
```typescript
// ✅ Composant Angular
import { Component, OnInit, OnDestroy } from '@angular/core';

@Component({
    selector: 'app-todo',
    template: `
        <div class="todo-app">
            <h1>{{ title }}</h1>
            <input [(ngModel)]="newTodo" (keyup.enter)="addTodo()" placeholder="Nouvelle tâche...">
            <button (click)="addTodo()">Ajouter</button>

            <ul>
                <li *ngFor="let todo of filteredTodos; trackBy: trackByFn"
                    [class.completed]="todo.completed">
                    <input type="checkbox"
                           [(ngModel)]="todo.completed"
                           (change)="updateTodo(todo)">
                    <span>{{ todo.text }}</span>
                    <button (click)="deleteTodo(todo.id)">Supprimer</button>
                </li>
            </ul>

            <div class="filters">
                <button *ngFor="let filter of filters"
                        [class.active]="currentFilter === filter.name"
                        (click)="setFilter(filter.name)">
                    {{ filter.label }}
                </button>
            </div>
        </div>
    `,
    styleUrls: ['./todo.component.css']
})
export class TodoComponent implements OnInit, OnDestroy {
    title = 'Todo App Angular';
    newTodo = '';
    todos: Todo[] = [];
    currentFilter = 'all';
    filters = [
        { name: 'all', label: 'Toutes' },
        { name: 'active', label: 'Actives' },
        { name: 'completed', label: 'Terminées' }
    ];

    private destroy$ = new Subject<void>();

    ngOnInit() {
        // Initialisation
        this.loadTodos();
    }

    ngOnDestroy() {
        // Nettoyage
        this.destroy$.next();
        this.destroy$.complete();
    }

    get filteredTodos() {
        switch (this.currentFilter) {
            case 'active':
                return this.todos.filter(todo => !todo.completed);
            case 'completed':
                return this.todos.filter(todo => todo.completed);
            default:
                return this.todos;
        }
    }

    addTodo() {
        if (this.newTodo.trim()) {
            this.todos.push({
                id: Date.now(),
                text: this.newTodo.trim(),
                completed: false
            });
            this.newTodo = '';
            this.saveTodos();
        }
    }

    updateTodo(todo: Todo) {
        // Angular détecte automatiquement les changements
        this.saveTodos();
    }

    deleteTodo(id: number) {
        this.todos = this.todos.filter(todo => todo.id !== id);
        this.saveTodos();
    }

    setFilter(filter: string) {
        this.currentFilter = filter;
    }

    trackByFn(index: number, todo: Todo) {
        return todo.id; // Optimisation de la réconciliation
    }

    private loadTodos() {
        const saved = localStorage.getItem('todos');
        if (saved) {
            this.todos = JSON.parse(saved);
        }
    }

    private saveTodos() {
        localStorage.setItem('todos', JSON.stringify(this.todos));
    }
}

interface Todo {
    id: number;
    text: string;
    completed: boolean;
}
```

#### **Change Detection Angular**
```typescript
// ✅ Optimisation de la détection de changement
@Component({
    selector: 'app-optimized-list',
    template: `
        <ul>
            <li *ngFor="let item of items; trackBy: trackById">
                {{ item.name }}
            </li>
        </ul>
    `,
    changeDetection: ChangeDetectionStrategy.OnPush // Stratégie optimisée
})
export class OptimizedListComponent implements OnChanges {
    @Input() items: Item[] = [];

    trackById(index: number, item: Item) {
        return item.id; // Clé stable pour la réconciliation
    }

    ngOnChanges(changes: SimpleChanges) {
        // Seulement si les inputs changent
        if (changes.items) {
            console.log('Items mis à jour');
        }
    }
}
```

### 💡 Encadré : Comparaison des frameworks

| Framework | DOM Virtuel | Réactivité | Composants | Performance |
|-----------|-------------|------------|------------|-------------|
| **React** | ✅ Oui | Hooks/Props | JSX | ⭐⭐⭐⭐⭐ |
| **Vue.js** | ✅ Oui | Data/Computed | Templates | ⭐⭐⭐⭐⭐ |
| **Angular** | ❌ Non | Change Detection | Templates | ⭐⭐⭐⭐ |
| **Vanille JS** | ❌ Non | Manuel | Manuel | ⭐⭐⭐ |

### 🎯 Exemple pratique : Migration vers les frameworks

```html
<!DOCTYPE html>
<html>
<head>
    <title>Migration vers les Frameworks</title>
    <style>
        .comparison {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .framework-demo {
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 15px;
            background: white;
        }

        .framework-demo h3 {
            margin-top: 0;
            color: var(--framework-color);
        }

        .react-demo {
            --framework-color: #61dafb;
        }

        .vue-demo {
            --framework-color: #4fc08d;
        }

        .angular-demo {
            --framework-color: #dd0031;
        }

        .vanilla-demo {
            --framework-color: #f7df1e;
        }

        .todo-item {
            display: flex;
            align-items: center;
            padding: 8px;
            margin: 5px 0;
            border: 1px solid #eee;
            border-radius: 4px;
        }

        .todo-item.completed {
            background: #e8f5e8;
            text-decoration: line-through;
        }

        .code-example {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            border-radius: 4px;
            padding: 15px;
            margin: 15px 0;
            font-family: 'Courier New', monospace;
            font-size: 12px;
            overflow-x: auto;
        }

        .performance-stats {
            background: #f8f9fa;
            border: 1px solid #e9ecef;
            border-radius: 4px;
            padding: 15px;
            margin: 15px 0;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 10px;
        }

        .stat {
            text-align: center;
            padding: 10px;
            background: white;
            border-radius: 4px;
        }

        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--framework-color);
        }

        .stat-label {
            font-size: 12px;
            color: #666;
        }
    </style>
</head>
<body>
    <div style="max-width: 1200px; margin: 0 auto; padding: 20px;">
        <h1>🛠️ Manipulation DOM : Frameworks vs Vanille JS</h1>
        <p>Comparaison des approches pour manipuler le DOM</p>

        <div class="comparison">
            <!-- React Demo -->
            <div class="framework-demo react-demo">
                <h3>⚛️ React</h3>
                <div id="react-app"></div>
                <div class="performance-stats">
                    <h4>Performance React</h4>
                    <div class="stats-grid">
                        <div class="stat">
                            <div class="stat-value" id="react-renders">0</div>
                            <div class="stat-label">Renders</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="react-time">0ms</div>
                            <div class="stat-label">Temps</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="react-memory">0</div>
                            <div class="stat-label">Éléments</div>
                        </div>
                    </div>
                </div>
                <div class="code-example">
React.createElement('div', { className: 'todo-item' },
  React.createElement('input', { type: 'checkbox' }),
  React.createElement('span', {}, todo.text),
  React.createElement('button', { onClick: deleteTodo }, 'Supprimer')
);
                </div>
            </div>

            <!-- Vue Demo -->
            <div class="framework-demo vue-demo">
                <h3>🌿 Vue.js</h3>
                <div id="vue-app"></div>
                <div class="performance-stats">
                    <h4>Performance Vue</h4>
                    <div class="stats-grid">
                        <div class="stat">
                            <div class="stat-value" id="vue-renders">0</div>
                            <div class="stat-label">Renders</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="vue-time">0ms</div>
                            <div class="stat-label">Temps</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="vue-memory">0</div>
                            <div class="stat-label">Éléments</div>
                        </div>
                    </div>
                </div>
                <div class="code-example">
&lt;li v-for="todo in todos" :key="todo.id" class="todo-item"&gt;
  &lt;input type="checkbox" v-model="todo.completed"&gt;
  &lt;span&gt;{{ todo.text }}&lt;/span&gt;
  &lt;button @click="deleteTodo(todo.id)"&gt;Supprimer&lt;/button&gt;
&lt;/li&gt;
                </div>
            </div>

            <!-- Angular Demo -->
            <div class="framework-demo angular-demo">
                <h3>📐 Angular</h3>
                <div id="angular-app"></div>
                <div class="performance-stats">
                    <h4>Performance Angular</h4>
                    <div class="stats-grid">
                        <div class="stat">
                            <div class="stat-value" id="angular-renders">0</div>
                            <div class="stat-label">Renders</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="angular-time">0ms</div>
                            <div class="stat-label">Temps</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="angular-memory">0</div>
                            <div class="stat-label">Éléments</div>
                        </div>
                    </div>
                </div>
                <div class="code-example">
&lt;li *ngFor="let todo of todos; trackBy: trackById"
    [class.completed]="todo.completed"&gt;
  &lt;input type="checkbox"
         [(ngModel)]="todo.completed"
         (change)="updateTodo(todo)"&gt;
  &lt;span&gt;{{ todo.text }}&lt;/span&gt;
  &lt;button (click)="deleteTodo(todo.id)"&gt;Supprimer&lt;/button&gt;
&lt;/li&gt;
                </div>
            </div>

            <!-- Vanilla JS Demo -->
            <div class="framework-demo vanilla-demo">
                <h3>🍦 Vanilla JS</h3>
                <div id="vanilla-app"></div>
                <div class="performance-stats">
                    <h4>Performance Vanilla</h4>
                    <div class="stats-grid">
                        <div class="stat">
                            <div class="stat-value" id="vanilla-renders">0</div>
                            <div class="stat-label">Renders</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="vanilla-time">0ms</div>
                            <div class="stat-label">Temps</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value" id="vanilla-memory">0</div>
                            <div class="stat-label">Éléments</div>
                        </div>
                    </div>
                </div>
                <div class="code-example">
const item = document.createElement('li');
item.className = 'todo-item';
item.innerHTML = `
  &lt;input type="checkbox"&gt;
  &lt;span&gt;${todo.text}&lt;/span&gt;
  &lt;button&gt;Supprimer&lt;/button&gt;
`;
list.appendChild(item);
                </div>
            </div>
        </div>

        <div style="text-align: center; margin-top: 40px;">
            <button class="btn" onclick="runPerformanceTest()">Test de Performance</button>
            <button class="btn" onclick="addTodosToAll()">Ajouter 100 Todos</button>
            <button class="btn" onclick="clearAllTodos()">Effacer tout</button>
        </div>

        <div class="performance-stats">
            <h3>📊 Résultats de performance</h3>
            <div id="performance-results"></div>
        </div>
    </div>

    <!-- React CDN -->
    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <!-- Vue CDN -->
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

    <script>
        // Simulation des frameworks (simplifiée pour la démonstration)

        class FrameworkDemo {
            constructor(name, container, color) {
                this.name = name;
                this.container = container;
                this.color = color;
                this.todos = [];
                this.renders = 0;
                this.totalTime = 0;

                this.init();
            }

            init() {
                this.createUI();
                this.updateStats();
            }

            createUI() {
                this.container.innerHTML = `
                    <input type="text" placeholder="Nouvelle tâche..." class="todo-input">
                    <ul class="todo-list"></ul>
                `;

                this.input = this.container.querySelector('.todo-input');
                this.list = this.container.querySelector('.todo-list');

                this.setupEvents();
            }

            setupEvents() {
                this.input.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        this.addTodo();
                    }
                });

                this.list.addEventListener('click', (e) => {
                    if (e.target.matches('.todo-checkbox')) {
                        this.toggleTodo(e.target.dataset.id);
                    } else if (e.target.matches('.delete-btn')) {
                        this.deleteTodo(e.target.dataset.id);
                    }
                });
            }

            addTodo() {
                const text = this.input.value.trim();
                if (text) {
                    const start = performance.now();

                    this.todos.push({
                        id: Date.now(),
                        text: text,
                        completed: false
                    });

                    this.render();
                    this.input.value = '';

                    const end = performance.now();
                    this.totalTime += (end - start);
                    this.renders++;
                    this.updateStats();
                }
            }

            toggleTodo(id) {
                const todo = this.todos.find(t => t.id === parseInt(id));
                if (todo) {
                    todo.completed = !todo.completed;
                    this.render();
                    this.updateStats();
                }
            }

            deleteTodo(id) {
                this.todos = this.todos.filter(t => t.id !== parseInt(id));
                this.render();
                this.updateStats();
            }

            render() {
                const start = performance.now();

                const fragment = document.createDocumentFragment();

                this.todos.forEach(todo => {
                    const item = document.createElement('li');
                    item.className = `todo-item ${todo.completed ? 'completed' : ''}`;

                    item.innerHTML = `
                        <input type="checkbox" class="todo-checkbox" ${todo.completed ? 'checked' : ''} data-id="${todo.id}">
                        <span>${todo.text}</span>
                        <button class="delete-btn" data-id="${todo.id}">Supprimer</button>
                    `;

                    fragment.appendChild(item);
                });

                this.list.innerHTML = '';
                this.list.appendChild(fragment);

                const end = performance.now();
                this.totalTime += (end - start);
                this.renders++;
                this.updateStats();
            }

            updateStats() {
                document.getElementById(`${this.name}-renders`).textContent = this.renders;
                document.getElementById(`${this.name}-time`).textContent = this.totalTime.toFixed(2);
                document.getElementById(`${this.name}-memory`).textContent = this.todos.length;
            }

            clear() {
                this.todos = [];
                this.renders = 0;
                this.totalTime = 0;
                this.render();
                this.updateStats();
            }
        }

        // Demos des frameworks
        const reactDemo = new FrameworkDemo('react', document.getElementById('react-app'), '#61dafb');
        const vueDemo = new FrameworkDemo('vue', document.getElementById('vue-app'), '#4fc08d');
        const angularDemo = new FrameworkDemo('angular', document.getElementById('angular-app'), '#dd0031');
        const vanillaDemo = new FrameworkDemo('vanilla', document.getElementById('vanilla-app'), '#f7df1e');

        // Test de performance
        function runPerformanceTest() {
            const results = [];

            // Test d'ajout
            [reactDemo, vueDemo, angularDemo, vanillaDemo].forEach((demo, index) => {
                const start = performance.now();
                for (let i = 0; i < 100; i++) {
                    demo.todos.push({
                        id: Date.now() + i,
                        text: `Test todo ${i}`,
                        completed: false
                    });
                }
                demo.render();
                const end = performance.now();

                results.push({
                    framework: demo.name,
                    operation: 'add',
                    time: end - start,
                    elements: demo.todos.length
                });
            });

            // Test de mise à jour
            [reactDemo, vueDemo, angularDemo, vanillaDemo].forEach((demo, index) => {
                const start = performance.now();
                demo.todos.forEach(todo => {
                    todo.completed = !todo.completed;
                });
                demo.render();
                const end = performance.now();

                results.push({
                    framework: demo.name,
                    operation: 'update',
                    time: end - start,
                    elements: demo.todos.length
                });
            });

            // Afficher les résultats
            displayPerformanceResults(results);
        }

        function displayPerformanceResults(results) {
            const container = document.getElementById('performance-results');
            const groupedResults = {};

            results.forEach(result => {
                if (!groupedResults[result.framework]) {
                    groupedResults[result.framework] = {};
                }
                groupedResults[result.framework][result.operation] = result;
            });

            let html = '<table style="width: 100%; border-collapse: collapse;">';
            html += '<tr><th>Framework</th><th>Ajout (ms)</th><th>Mise à jour (ms)</th><th>Éléments</th></tr>';

            Object.entries(groupedResults).forEach(([framework, operations]) => {
                html += '<tr>';
                html += `<td>${framework}</td>`;
                html += `<td>${operations.add.time.toFixed(2)}</td>`;
                html += `<td>${operations.update.time.toFixed(2)}</td>`;
                html += `<td>${operations.add.elements}</td>`;
                html += '</tr>';
            });

            html += '</table>';
            container.innerHTML = html;
        }

        function addTodosToAll() {
            const todoText = `Todo ${Date.now()}`;

            // Ajouter simultanément à tous les frameworks
            [reactDemo, vueDemo, angularDemo, vanillaDemo].forEach(demo => {
                demo.input.value = todoText;
                demo.addTodo();
            });
        }

        function clearAllTodos() {
            reactDemo.clear();
            vueDemo.clear();
            angularDemo.clear();
            vanillaDemo.clear();
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            console.log('Démos de frameworks initialisées');
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.5.1

**Objectif :** Intégration framework avec DOM natif

```javascript
// Créer une passerelle entre frameworks et DOM natif
class FrameworkBridge {
    constructor() {
        this.eventListeners = new Map();
        this.mountedComponents = new Map();
        this.performanceMetrics = {
            mountTime: 0,
            updateTime: 0,
            unmountTime: 0
        };
    }

    // Montage d'un composant React-like
    mount(component, container, props = {}) {
        const start = performance.now();

        // Créer l'instance du composant
        const componentInstance = new component(props);
        this.mountedComponents.set(container, componentInstance);

        // Rendu initial
        this.renderComponent(componentInstance, container);

        const end = performance.now();
        this.performanceMetrics.mountTime += (end - start);

        return componentInstance;
    }

    renderComponent(componentInstance, container) {
        // Rendu du composant (simplifié)
        const virtualTree = componentInstance.render();
        this.updateDOM(container, virtualTree);
    }

    updateDOM(container, virtualTree) {
        // Réconciliation avec le DOM existant
        if (container.firstChild) {
            this.reconcile(container.firstChild, container.firstChild._virtualNode || {}, virtualTree);
        } else {
            const domElement = this.createDOMElement(virtualTree);
            container.appendChild(domElement);
        }

        // Stocker la référence
        container.firstChild._virtualNode = virtualTree;
    }

    createDOMElement(virtualNode) {
        if (virtualNode.type === 'TEXT') {
            return document.createTextNode(virtualNode.props.nodeValue);
        }

        const element = document.createElement(virtualNode.type);

        // Propriétés
        Object.entries(virtualNode.props).forEach(([key, value]) => {
            if (key.startsWith('on')) {
                const eventType = key.slice(2).toLowerCase();
                element.addEventListener(eventType, value);
                this.eventListeners.set(element, eventType);
            } else if (key === 'className') {
                element.className = value;
            } else {
                element.setAttribute(key, value);
            }
        });

        // Enfants
        virtualNode.children.forEach(child => {
            element.appendChild(this.createDOMElement(child));
        });

        return element;
    }

    reconcile(domElement, oldVirtualNode, newVirtualNode) {
        if (oldVirtualNode.type !== newVirtualNode.type) {
            const newDOM = this.createDOMElement(newVirtualNode);
            domElement.parentNode.replaceChild(newDOM, domElement);
            return;
        }

        // Mettre à jour les propriétés
        this.updateDOMProperties(domElement, oldVirtualNode.props, newVirtualNode.props);

        // Réconcilier les enfants
        this.reconcileChildren(domElement, oldVirtualNode.children, newVirtualNode.children);
    }

    updateDOMProperties(element, oldProps, newProps) {
        // Supprimer les anciennes
        Object.keys(oldProps).forEach(key => {
            if (!newProps.hasOwnProperty(key)) {
                if (key.startsWith('on')) {
                    const eventType = key.slice(2).toLowerCase();
                    element.removeEventListener(eventType, oldProps[key]);
                } else {
                    element.removeAttribute(key);
                }
            }
        });

        // Ajouter/modifier les nouvelles
        Object.entries(newProps).forEach(([key, value]) => {
            if (oldProps[key] !== value) {
                if (key.startsWith('on')) {
                    const eventType = key.slice(2).toLowerCase();
                    element.addEventListener(eventType, value);
                } else if (key === 'className') {
                    element.className = value;
                } else {
                    element.setAttribute(key, value);
                }
            }
        });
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
                this.reconcile(oldChild.dom, oldChild, newChild);
            }
        }
    }

    // Démontage
    unmount(container) {
        const start = performance.now();

        const componentInstance = this.mountedComponents.get(container);
        if (componentInstance && componentInstance.componentWillUnmount) {
            componentInstance.componentWillUnmount();
        }

        // Nettoyer les événements
        this.cleanupEvents(container);

        // Supprimer du DOM
        container.innerHTML = '';

        this.mountedComponents.delete(container);

        const end = performance.now();
        this.performanceMetrics.unmountTime += (end - start);
    }

    cleanupEvents(element) {
        // Nettoyer récursivement tous les événements
        if (this.eventListeners.has(element)) {
            this.eventListeners.get(element).forEach(eventType => {
                element.removeEventListener(eventType, this.eventListeners.get(element).get(eventType));
            });
            this.eventListeners.delete(element);
        }

        element.querySelectorAll('*').forEach(child => {
            this.cleanupEvents(child);
        });
    }

    // Hooks simulation
    useState(initialValue) {
        // Simulation de hook (simplifiée)
        return [initialValue, (newValue) => {
            initialValue = newValue;
            // Trigger re-render
        }];
    }

    useEffect(callback, dependencies) {
        // Simulation d'effet (simplifiée)
        callback();
    }

    // Métriques de performance
    getMetrics() {
        return this.performanceMetrics;
    }

    // Intégration avec React
    integrateWithReact(reactComponent, container, props) {
        // Convertir un composant React en composant natif
        class ReactBridge extends HTMLElement {
            constructor() {
                super();

                this.props = props;
                this.state = {};

                // Montage
                this.reactInstance = ReactDOM.render(
                    React.createElement(reactComponent, this.props),
                    this
                );
            }

            attributeChangedCallback(name, oldValue, newValue) {
                if (this.props[name] !== newValue) {
                    this.props[name] = newValue;
                    this.update();
                }
            }

            update() {
                ReactDOM.render(
                    React.createElement(reactComponent, this.props),
                    this
                );
            }

            disconnectedCallback() {
                ReactDOM.unmountComponentAtNode(this);
            }
        }

        ReactBridge.observedAttributes = Object.keys(props);
        customElements.define('react-bridge', ReactBridge);

        return ReactBridge;
    }
}

// Composants d'exemple
class TodoApp {
    constructor(props) {
        this.props = props;
        this.state = {
            todos: props.todos || [],
            inputValue: ''
        };
    }

    addTodo() {
        if (this.state.inputValue.trim()) {
            this.state.todos.push({
                id: Date.now(),
                text: this.state.inputValue.trim(),
                completed: false
            });
            this.state.inputValue = '';
            this.render();
        }
    }

    toggleTodo(id) {
        const todo = this.state.todos.find(t => t.id === id);
        if (todo) {
            todo.completed = !todo.completed;
            this.render();
        }
    }

    deleteTodo(id) {
        this.state.todos = this.state.todos.filter(t => t.id !== id);
        this.render();
    }

    render() {
        return {
            type: 'div',
            props: { className: 'todo-app' },
            children: [
                { type: 'h1', children: this.props.title || 'Todo App' },
                {
                    type: 'input',
                    props: {
                        type: 'text',
                        value: this.state.inputValue,
                        onInput: (e) => { this.state.inputValue = e.target.value; },
                        placeholder: 'Nouvelle tâche...'
                    }
                },
                {
                    type: 'button',
                    props: { onClick: () => this.addTodo() },
                    children: 'Ajouter'
                },
                {
                    type: 'ul',
                    children: this.state.todos.map(todo => ({
                        type: 'li',
                        props: {
                            key: todo.id,
                            className: `todo-item ${todo.completed ? 'completed' : ''}`,
                            onClick: () => this.toggleTodo(todo.id)
                        },
                        children: [
                            { type: 'span', children: todo.text },
                            {
                                type: 'button',
                                props: { onClick: (e) => {
                                    e.stopPropagation();
                                    this.deleteTodo(todo.id);
                                }},
                                children: 'Supprimer'
                            }
                        ]
                    }))
                }
            ]
        };
    }
}

// Utilisation de la passerelle
const bridge = new FrameworkBridge();

// Montage d'un composant
const todoApp = new TodoApp({
    title: 'Todo App Bridge',
    todos: [
        { id: 1, text: 'Apprendre les frameworks', completed: false },
        { id: 2, text: 'Maîtriser React', completed: true }
    ]
});

bridge.mount(todoApp, document.getElementById('app'));

// Intégration avec React
const ReactTodoApp = () => {
    const [todos, setTodos] = React.useState([
        { id: 1, text: 'React Todo 1', completed: false },
        { id: 2, text: 'React Todo 2', completed: false }
    ]);

    return React.createElement('div', { className: 'react-todo' },
        React.createElement('h2', {}, 'React Integration'),
        React.createElement('ul', {},
            todos.map(todo =>
                React.createElement('li', { key: todo.id },
                    React.createElement('span', {}, todo.text),
                    React.createElement('button', {
                        onClick: () => setTodos(todos.filter(t => t.id !== todo.id))
                    }, 'Supprimer')
                )
            )
        )
    );
};

// Bridge vers Web Component
const ReactBridgeComponent = bridge.integrateWithReact(ReactTodoApp, null, {});
document.body.appendChild(new ReactBridgeComponent());
```

### ✅ Bonnes pratiques avec les frameworks

#### ✓ **Optimisation React**
```jsx
// ✅ Composants optimisés
const TodoItem = React.memo(({ todo, onToggle }) => {
    return (
        <li>
            <input type="checkbox" checked={todo.completed} onChange={() => onToggle(todo.id)} />
            <span>{todo.text}</span>
        </li>
    );
});

// ✅ Callbacks stables
const TodoApp = () => {
    const [todos, setTodos] = useState([]);

    const toggleTodo = useCallback((id) => {
        setTodos(prev => prev.map(todo =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
        ));
    }, []); // Stable

    return (
        <ul>
            {todos.map(todo => (
                <TodoItem key={todo.id} todo={todo} onToggle={toggleTodo} />
            ))}
        </ul>
    );
};
```

#### ✓ **Réactivité Vue.js**
```javascript
// ✅ Computed properties optimisées
export default {
    data() {
        return {
            todos: [],
            filter: 'all'
        };
    },

    computed: {
        filteredTodos() {
            // Calculé automatiquement et mis en cache
            return this.todos.filter(todo => {
                if (this.filter === 'active') return !todo.completed;
                if (this.filter === 'completed') return todo.completed;
                return true;
            });
        },

        activeCount() {
            return this.todos.filter(todo => !todo.completed).length;
        }
    },

    watch: {
        // Observer les changements
        todos: {
            handler(newTodos, oldTodos) {
                console.log('Todos changés:', newTodos.length);
            },
            deep: true // Observer les changements profonds
        }
    }
};
```

#### ✓ **Change Detection Angular**
```typescript
// ✅ Stratégie OnPush optimisée
@Component({
    selector: 'app-todo-list',
    template: `
        <ul>
            <li *ngFor="let todo of todos; trackBy: trackById">
                {{ todo.text }}
            </li>
        </ul>
    `,
    changeDetection: ChangeDetectionStrategy.OnPush
})
export class TodoListComponent {
    @Input() todos: Todo[] = [];

    trackById(index: number, todo: Todo) {
        return todo.id; // Clé stable
    }

    // Déclencher manuellement la détection
    updateTodos(newTodos: Todo[]) {
        this.todos = newTodos;
        this.cdr.markForCheck(); // ChangeDetectorRef
    }
}
```

#### ✓ **Migration progressive**
```javascript
// ✅ Migration de Vanilla JS vers React
class VanillaToReactMigrator {
    constructor() {
        this.components = new Map();
    }

    // Convertir un élément DOM en composant React
    convertElementToComponent(element) {
        const componentName = element.tagName.toLowerCase();

        return class extends React.Component {
            componentDidMount() {
                // Copier les attributs
                Object.entries(element.attributes).forEach(([name, attr]) => {
                    this.element.setAttribute(name, attr.value);
                });

                // Copier le contenu
                this.element.innerHTML = element.innerHTML;
            }

            render() {
                return React.createElement(componentName, {
                    ...this.props,
                    ref: (el) => { this.element = el; }
                });
            }
        };
    }

    // Migration par étapes
    migrateStepByStep() {
        // 1. Identifier les composants répétitifs
        const repeatedElements = this.findRepeatedElements();

        // 2. Convertir en composants
        repeatedElements.forEach(element => {
            this.createReactComponent(element);
        });

        // 3. Remplacer dans le DOM
        repeatedElements.forEach(element => {
            this.replaceWithReactComponent(element);
        });
    }

    findRepeatedElements() {
        const elements = document.querySelectorAll('*');
        const counts = new Map();

        elements.forEach(element => {
            const signature = `${element.tagName}.${element.className}`;
            counts.set(signature, (counts.get(signature) || 0) + 1);
        });

        return Array.from(counts.entries())
            .filter(([_, count]) => count > 3)
            .map(([signature]) => document.querySelector(signature));
    }
}
```

### 📊 Performance : Frameworks vs Vanilla

| Framework | Bundle Size | Performance | Learning Curve | Usage |
|-----------|-------------|-------------|----------------|-------|
| **React** | 40KB | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Applications complexes |
| **Vue.js** | 30KB | ⭐⭐⭐⭐⭐ | ⭐⭐ | Équipes polyvalentes |
| **Angular** | 150KB | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Entreprises |
| **Vanilla JS** | 0KB | ⭐⭐⭐⭐ | ⭐⭐ | Petits projets |

### 🔧 Intégration avancée

#### **Web Components avec frameworks**
```javascript
// ✅ Web Component compatible React
class ReactWebComponent extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.props = {};
        this.state = {};

        this.updateProps();
        this.render();
    }

    static get observedAttributes() {
        return ['title', 'items'];
    }

    attributeChangedCallback(name, oldValue, newValue) {
        this.props[name] = this.parseAttributeValue(newValue);
        this.render();
    }

    parseAttributeValue(value) {
        try {
            return JSON.parse(value);
        } catch {
            return value;
        }
    }

    updateProps() {
        // Synchroniser les attributs avec les props
        this.getAttributeNames().forEach(name => {
            this.props[name] = this.parseAttributeValue(this.getAttribute(name));
        });
    }

    render() {
        // Rendu React dans le Shadow DOM
        const reactElement = React.createElement(ReactApp, this.props);

        ReactDOM.render(reactElement, this.shadow);
    }

    disconnectedCallback() {
        ReactDOM.unmountComponentAtNode(this.shadow);
    }
}

customElements.define('react-component', ReactWebComponent);
```

#### **Framework interoperability**
```javascript
// ✅ Communication entre frameworks
class FrameworkInteroperability {
    constructor() {
        this.components = new Map();
        this.events = new EventEmitter();
    }

    // Enregistrer un composant d'un framework
    registerComponent(framework, name, component) {
        this.components.set(`${framework}-${name}`, component);
        return this;
    }

    // Communication entre composants
    emit(event, data) {
        this.events.emit(event, data);

        // Notifier tous les frameworks
        this.components.forEach((component, key) => {
            if (component.onEvent) {
                component.onEvent(event, data);
            }
        });

        return this;
    }

    // Synchronisation d'état
    syncState(stateKey, value) {
        this.components.forEach((component, key) => {
            if (component.setState) {
                component.setState({ [stateKey]: value });
            }
        });

        return this;
    }

    // Migration entre frameworks
    migrate(fromFramework, toFramework, componentName) {
        const fromComponent = this.components.get(`${fromFramework}-${componentName}`);
        const toComponent = this.components.get(`${toFramework}-${componentName}`);

        if (fromComponent && toComponent) {
            // Migration de l'état
            const state = fromComponent.getState ? fromComponent.getState() : {};
            if (toComponent.setState) {
                toComponent.setState(state);
            }

            // Migration du DOM
            const fromDOM = fromComponent.element || fromComponent.$el;
            const toDOM = toComponent.element || toComponent.$el;

            if (fromDOM && toDOM) {
                fromDOM.parentNode.replaceChild(toDOM, fromDOM);
            }
        }

        return this;
    }
}
```

### 🎓 Exercice avancé : Universal Component System

```javascript
// Créer un système de composants universel
class UniversalComponentSystem {
    constructor() {
        this.componentRegistry = new Map();
        this.instances = new Map();
        this.frameworkAdapters = new Map();
        this.performanceMonitor = new PerformanceMonitor();
    }

    // Enregistrer un composant pour tous les frameworks
    register(name, definition) {
        this.componentRegistry.set(name, definition);

        // Créer les adaptateurs pour chaque framework
        this.createReactAdapter(name, definition);
        this.createVueAdapter(name, definition);
        this.createAngularAdapter(name, definition);
        this.createVanillaAdapter(name, definition);

        return this;
    }

    createReactAdapter(name, definition) {
        const ReactComponent = (props) => {
            const [state, setState] = React.useState(definition.initialState || {});

            React.useEffect(() => {
                // Lifecycle
                if (definition.mounted) definition.mounted(props, state, setState);
                return () => {
                    if (definition.unmounted) definition.unmounted();
                };
            }, []);

            return React.createElement('div', {
                className: `${name} ${definition.className || ''}`,
                style: definition.styles
            }, definition.render ? definition.render(props, state) : props.children);
        };

        this.frameworkAdapters.set(`react-${name}`, ReactComponent);
        return this;
    }

    createVueAdapter(name, definition) {
        const VueComponent = {
            name,
            props: definition.props || {},
            data() {
                return definition.initialState || {};
            },
            mounted() {
                if (definition.mounted) definition.mounted(this.$props, this.$data, this.$set);
            },
            unmounted() {
                if (definition.unmounted) definition.unmounted();
            },
            template: definition.template || `
                <div class="${name} ${definition.className || ''}">
                    ${definition.render ?
                        '<component :is="renderComponent" />' :
                        '<slot></slot>'}
                </div>
            `,
            methods: definition.methods || {}
        };

        this.frameworkAdapters.set(`vue-${name}`, VueComponent);
        return this;
    }

    createVanillaAdapter(name, definition) {
        class VanillaComponent extends HTMLElement {
            constructor() {
                super();

                this.state = { ...definition.initialState };
                this.props = {};

                this.updateProps();
                this.render();
            }

            static get observedAttributes() {
                return definition.props ? Object.keys(definition.props) : [];
            }

            attributeChangedCallback(name, oldValue, newValue) {
                this.props[name] = definition.props[name].type === 'number' ?
                    parseFloat(newValue) : newValue;
                this.render();
            }

            updateProps() {
                this.getAttributeNames().forEach(name => {
                    this.props[name] = this.getAttribute(name);
                });
            }

            render() {
                const template = definition.template ||
                    `<div class="${name}">${this.props.children || ''}</div>`;

                this.innerHTML = template;
            }

            connectedCallback() {
                if (definition.mounted) {
                    definition.mounted(this.props, this.state, (newState) => {
                        this.state = { ...this.state, ...newState };
                        this.render();
                    });
                }
            }

            disconnectedCallback() {
                if (definition.unmounted) definition.unmounted();
            }
        }

        customElements.define(name, VanillaComponent);
        this.frameworkAdapters.set(`vanilla-${name}`, VanillaComponent);

        return this;
    }

    // Création d'instances
    create(framework, name, props = {}, container) {
        const adapter = this.frameworkAdapters.get(`${framework}-${name}`);
        if (!adapter) {
            throw new Error(`Component ${name} not found for framework ${framework}`);
        }

        const start = performance.now();

        let instance;

        switch (framework) {
            case 'react':
                instance = ReactDOM.render(
                    React.createElement(adapter, props),
                    container
                );
                break;

            case 'vue':
                instance = new Vue({
                    render: h => h(adapter, { props })
                }).$mount(container);
                break;

            case 'vanilla':
                instance = document.createElement(name);
                Object.entries(props).forEach(([key, value]) => {
                    instance.setAttribute(key, value);
                });
                container.appendChild(instance);
                break;
        }

        const end = performance.now();
        this.performanceMonitor.record(end - start, framework, name);

        return instance;
    }

    // Communication inter-frameworks
    communicate(fromFramework, toFramework, event, data) {
        const fromComponents = Array.from(this.instances.values())
            .filter(instance => instance.framework === fromFramework);

        const toComponents = Array.from(this.instances.values())
            .filter(instance => instance.framework === toFramework);

        // Communication via événements personnalisés
        toComponents.forEach(component => {
            component.dispatchEvent(new CustomEvent(event, { detail: data }));
        });

        return this;
    }

    // Performance et métriques
    getMetrics() {
        return {
            registeredComponents: this.componentRegistry.size,
            activeInstances: this.instances.size,
            performance: this.performanceMonitor.getReport(),
            frameworkUsage: this.getFrameworkUsage()
        };
    }

    getFrameworkUsage() {
        const usage = new Map();

        this.instances.forEach(instance => {
            const framework = instance.framework || 'vanilla';
            usage.set(framework, (usage.get(framework) || 0) + 1);
        });

        return Object.fromEntries(usage);
    }

    // Migration entre frameworks
    migrateComponent(name, fromFramework, toFramework, container) {
        // Exporter l'état
        const currentInstance = Array.from(this.instances.values())
            .find(instance => instance.name === name && instance.framework === fromFramework);

        if (!currentInstance) return;

        const state = currentInstance.getState ? currentInstance.getState() : {};

        // Supprimer l'ancienne instance
        currentInstance.destroy ? currentInstance.destroy() : currentInstance.remove();

        // Créer la nouvelle instance
        const newInstance = this.create(toFramework, name, state, container);

        return newInstance;
    }

    destroy() {
        this.instances.forEach(instance => {
            if (instance.destroy) instance.destroy();
            if (instance.$destroy) instance.$destroy();
        });

        this.instances.clear();
        this.componentRegistry.clear();
        this.frameworkAdapters.clear();
    }
}

// Composants universels
const universalSystem = new UniversalComponentSystem();

universalSystem.register('todo-item', {
    props: {
        text: { type: 'string', default: '' },
        completed: { type: 'boolean', default: false }
    },
    initialState: { isEditing: false },

    // Template universel
    template: `
        <li class="todo-item {{ completed ? 'completed' : '' }}">
            {{#if isEditing}}
                <input type="text" value="{{ text }}" class="edit-input">
            {{else}}
                <input type="checkbox" {{ completed ? 'checked' : '' }}>
                <span>{{ text }}</span>
            {{/if}}
            <button class="edit-btn">✏️</button>
            <button class="delete-btn">🗑️</button>
        </li>
    `,

    // Méthodes universelles
    methods: {
        toggle() {
            this.setState({ completed: !this.state.completed });
        },

        edit() {
            this.setState({ isEditing: true });
        },

        save() {
            this.setState({ isEditing: false });
        }
    }
});

// Utilisation
const reactTodo = universalSystem.create('react', 'todo-item', {
    text: 'React Todo',
    completed: false
}, document.getElementById('react-container'));

const vueTodo = universalSystem.create('vue', 'todo-item', {
    text: 'Vue Todo',
    completed: true
}, document.getElementById('vue-container'));

const vanillaTodo = universalSystem.create('vanilla', 'todo-item', {
    text: 'Vanilla Todo',
    completed: false
}, document.getElementById('vanilla-container'));
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages du DOM virtuel dans React ?
2. Comment optimiser les performances dans Vue.js ?
3. Quand utiliser Angular vs React vs Vue ?
4. Comment migrer du code vanilla vers un framework ?
5. Quelles sont les bonnes pratiques d'interopérabilité ?

**Exercice :** Créez un système de composants qui fonctionne avec plusieurs frameworks simultanément.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **React** : DOM virtuel, hooks, réconciliation
- ✅ **Vue.js** : Réactivité, computed, templates
- ✅ **Angular** : Change detection, modules, services
- ✅ **Performance** : Optimisations spécifiques à chaque framework
- ✅ **Migration** : Transition progressive vers les frameworks
- ✅ **Interopérabilité** : Communication entre frameworks

**Vocabulaire :**
- **DOM Virtuel** : Abstraction JavaScript du DOM
- **Réconciliation** : Mise à jour optimisée du DOM
- **Change Detection** : Détection des changements d'état
- **Computed Properties** : Valeurs calculées réactives
- **Lifecycle Hooks** : Points du cycle de vie des composants

### 🚀 Prochain chapitre

La [Partie 6](part6-projets/chapitre1-compteur.md) explore les projets pratiques avec des exemples concrets d'application du DOM.

---

**📚 Référence :** [React Documentation](https://react.dev/)
