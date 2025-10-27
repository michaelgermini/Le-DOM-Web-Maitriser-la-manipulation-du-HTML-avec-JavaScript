# 📖 Partie 6 : Projets pratiques

## ✅ Chapitre 4 : Une Todo List avec stockage local

### 🎯 Objectifs du chapitre
- Créer une liste de tâches interactive
- Implémenter le stockage local
- Gérer les filtres et la recherche
- Ajouter des animations et transitions
- Optimiser les performances

---

### 🌟 Introduction

La Todo List est un projet complet qui combine toutes les techniques apprises : manipulation DOM, gestion d'événements, stockage local, animations, et accessibilité. Ce projet démontre comment créer une application web fonctionnelle et performante.

### 🎨 Structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Todo List - Stockage Local</title>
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
            --shadow: 0 8px 24px rgba(0,0,0,0.1);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .todo-app {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            overflow: hidden;
        }

        .todo-header {
            background: linear-gradient(135deg, var(--primary-color), var(--info-color));
            color: white;
            padding: 30px;
            text-align: center;
        }

        .todo-title {
            margin: 0 0 10px 0;
            font-size: 2.5rem;
        }

        .todo-subtitle {
            margin: 0;
            opacity: 0.9;
            font-size: 1.1rem;
        }

        .todo-form {
            padding: 30px;
            background: #f8f9fa;
            border-bottom: 1px solid #dee2e6;
        }

        .form-row {
            display: flex;
            gap: 15px;
            margin-bottom: 15px;
        }

        .form-group {
            flex: 1;
        }

        .form-label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: var(--dark-color);
        }

        .form-input {
            width: 100%;
            padding: 12px 16px;
            border: 1px solid #ddd;
            border-radius: var(--border-radius);
            font-size: 16px;
            transition: var(--transition);
        }

        .form-input:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(0,123,255,0.25);
        }

        .form-input.error {
            border-color: var(--danger-color);
        }

        .form-input.success {
            border-color: var(--success-color);
        }

        .form-help {
            font-size: 12px;
            color: #666;
            margin-top: 4px;
        }

        .form-error {
            color: var(--danger-color);
            font-size: 12px;
            margin-top: 4px;
        }

        .todo-controls {
            padding: 20px 30px;
            background: white;
            border-bottom: 1px solid #dee2e6;
        }

        .controls-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
        }

        .filter-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 8px 16px;
            border: 1px solid var(--primary-color);
            background: white;
            color: var(--primary-color);
            border-radius: 25px;
            cursor: pointer;
            font-size: 14px;
            transition: var(--transition);
        }

        .filter-btn:hover {
            background: var(--primary-color);
            color: white;
        }

        .filter-btn.active {
            background: var(--primary-color);
            color: white;
        }

        .search-input {
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: var(--border-radius);
            font-size: 14px;
            min-width: 200px;
        }

        .search-input:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .bulk-actions {
            display: flex;
            gap: 10px;
        }

        .bulk-btn {
            padding: 6px 12px;
            border: 1px solid #ddd;
            background: white;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            transition: var(--transition);
        }

        .bulk-btn:hover {
            background: #f8f9fa;
        }

        .todo-list {
            padding: 20px 30px;
            background: white;
        }

        .todo-item {
            display: flex;
            align-items: center;
            padding: 16px;
            margin: 8px 0;
            background: #f8f9fa;
            border: 1px solid #dee2e6;
            border-radius: var(--border-radius);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .todo-item.completed {
            background: #e8f5e8;
            border-color: var(--success-color);
            text-decoration: line-through;
            opacity: 0.7;
        }

        .todo-item:hover {
            transform: translateX(5px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .todo-checkbox {
            width: 20px;
            height: 20px;
            margin-right: 15px;
            cursor: pointer;
            transform: scale(1.2);
        }

        .todo-content {
            flex: 1;
        }

        .todo-text {
            font-size: 16px;
            color: var(--dark-color);
            margin-bottom: 4px;
        }

        .todo-meta {
            font-size: 12px;
            color: #666;
        }

        .todo-priority {
            display: inline-block;
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 11px;
            font-weight: bold;
            margin-left: 10px;
        }

        .priority-high {
            background: var(--danger-color);
            color: white;
        }

        .priority-normal {
            background: var(--primary-color);
            color: white;
        }

        .priority-low {
            background: var(--info-color);
            color: white;
        }

        .todo-actions {
            display: flex;
            gap: 8px;
        }

        .action-btn {
            padding: 6px 10px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            transition: var(--transition);
        }

        .btn-edit {
            background: var(--warning-color);
            color: var(--dark-color);
        }

        .btn-delete {
            background: var(--danger-color);
            color: white;
        }

        .action-btn:hover {
            transform: translateY(-1px);
        }

        .todo-stats {
            padding: 20px 30px;
            background: #f8f9fa;
            border-top: 1px solid #dee2e6;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
        }

        .stat-card {
            text-align: center;
            padding: 15px;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .stat-number {
            font-size: 2rem;
            font-weight: bold;
            color: var(--primary-color);
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 12px;
            color: #666;
        }

        .todo-settings {
            margin-top: 20px;
            padding: 15px;
            background: white;
            border-radius: var(--border-radius);
        }

        .settings-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
        }

        .setting-group {
            text-align: left;
        }

        .setting-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }

        .setting-group input,
        .setting-group select {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            opacity: 0;
            transform: translateX(100%);
            transition: var(--transition);
            z-index: 1000;
        }

        .notification.show {
            opacity: 1;
            transform: translateX(0);
        }

        .notification.success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .notification.error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .notification.info {
            background: #d1ecf1;
            color: #0c5460;
            border: 1px solid #bee5eb;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: #666;
        }

        .loading-spinner {
            display: inline-block;
            width: 40px;
            height: 40px;
            border: 4px solid #f3f3f3;
            border-top: 4px solid var(--primary-color);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @media (max-width: 768px) {
            .todo-app {
                margin: 0;
                border-radius: 0;
            }

            .form-row {
                flex-direction: column;
            }

            .controls-row {
                flex-direction: column;
                align-items: stretch;
            }

            .filter-buttons {
                justify-content: center;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <div class="todo-app">
        <div class="todo-header">
            <h1 class="todo-title">✅ Todo List</h1>
            <p class="todo-subtitle">Gérez vos tâches avec stockage local</p>
        </div>

        <form class="todo-form" id="todoForm">
            <div class="form-row">
                <div class="form-group">
                    <label class="form-label" for="taskInput">Tâche</label>
                    <input type="text"
                           class="form-input"
                           id="taskInput"
                           placeholder="Que devez-vous faire ?"
                           required>
                    <div class="form-help">Tapez votre tâche et appuyez sur Entrée</div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="prioritySelect">Priorité</label>
                    <select class="form-input" id="prioritySelect">
                        <option value="low">Faible</option>
                        <option value="normal" selected>Normale</option>
                        <option value="high">Élevée</option>
                    </select>
                </div>

                <div class="form-group">
                    <label class="form-label" for="categoryInput">Catégorie</label>
                    <input type="text"
                           class="form-input"
                           id="categoryInput"
                           placeholder="Travail, Personnel, etc.">
                </div>
            </div>

            <div class="form-row">
                <div class="form-group">
                    <label class="form-label" for="dueDateInput">Date d'échéance</label>
                    <input type="date" class="form-input" id="dueDateInput">
                </div>

                <div class="form-group">
                    <label class="form-label" for="notesInput">Notes</label>
                    <input type="text"
                           class="form-input"
                           id="notesInput"
                           placeholder="Notes supplémentaires">
                </div>

                <div class="form-group">
                    <label>&nbsp;</label>
                    <button type="submit" class="btn btn-primary" style="width: 100%; padding: 12px;">Ajouter la tâche</button>
                </div>
            </div>
        </form>

        <div class="todo-controls">
            <div class="controls-row">
                <div class="filter-buttons">
                    <button class="filter-btn active" data-filter="all">Toutes</button>
                    <button class="filter-btn" data-filter="active">Actives</button>
                    <button class="filter-btn" data-filter="completed">Terminées</button>
                    <button class="filter-btn" data-filter="overdue">En retard</button>
                </div>

                <div style="display: flex; gap: 10px; align-items: center;">
                    <input type="text"
                           class="search-input"
                           id="searchInput"
                           placeholder="Rechercher...">
                    <div class="bulk-actions">
                        <button class="bulk-btn" id="selectAll">Tout sélectionner</button>
                        <button class="bulk-btn" id="bulkDelete">Supprimer sélection</button>
                        <button class="bulk-btn" id="exportTodos">Exporter</button>
                    </div>
                </div>
            </div>
        </div>

        <div id="loading" class="loading">
            <div class="loading-spinner"></div>
            <p>Chargement des tâches...</p>
        </div>

        <div class="todo-list" id="todoList" style="display: none;">
            <!-- Les tâches seront ajoutées dynamiquement -->
        </div>

        <div class="todo-stats">
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-number" id="totalTasks">0</div>
                    <div class="stat-label">Tâches total</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="activeTasks">0</div>
                    <div class="stat-label">Actives</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="completedTasks">0</div>
                    <div class="stat-label">Terminées</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="overdueTasks">0</div>
                    <div class="stat-label">En retard</div>
                </div>
            </div>
        </div>

        <div class="todo-settings">
            <h3>⚙️ Paramètres d'affichage</h3>
            <div class="settings-grid">
                <div class="setting-group">
                    <label for="sortBy">Trier par:</label>
                    <select id="sortBy">
                        <option value="dateCreated">Date de création</option>
                        <option value="dueDate">Date d'échéance</option>
                        <option value="priority">Priorité</option>
                        <option value="alphabetical">Alphabétique</option>
                    </select>
                </div>

                <div class="setting-group">
                    <label for="itemsPerPage">Éléments par page:</label>
                    <select id="itemsPerPage">
                        <option value="10">10</option>
                        <option value="25">25</option>
                        <option value="50">50</option>
                        <option value="100">100</option>
                    </select>
                </div>

                <div class="setting-group">
                    <label>
                        <input type="checkbox" id="showCompleted">
                        Afficher les tâches terminées
                    </label>
                </div>

                <div class="setting-group">
                    <label>
                        <input type="checkbox" id="showOverdue">
                        Surligner les tâches en retard
                    </label>
                </div>
            </div>
        </div>
    </div>

    <!-- Notifications -->
    <div id="notifications"></div>

    <script>
        class TodoListApp {
            constructor() {
                this.todos = [];
                this.filteredTodos = [];
                this.currentFilter = 'all';
                this.searchQuery = '';
                this.selectedTodos = new Set();
                this.sortBy = 'dateCreated';
                this.itemsPerPage = 10;
                this.currentPage = 1;

                this.loadSettings();
                this.init();
            }

            init() {
                this.bindElements();
                this.setupEventListeners();
                this.setupKeyboardShortcuts();
                this.loadTodos();
                this.updateStats();
            }

            bindElements() {
                this.todoForm = document.getElementById('todoForm');
                this.taskInput = document.getElementById('taskInput');
                this.prioritySelect = document.getElementById('prioritySelect');
                this.categoryInput = document.getElementById('categoryInput');
                this.dueDateInput = document.getElementById('dueDateInput');
                this.notesInput = document.getElementById('notesInput');
                this.todoList = document.getElementById('todoList');
                this.loading = document.getElementById('loading');
                this.searchInput = document.getElementById('searchInput');

                this.stats = {
                    totalTasks: document.getElementById('totalTasks'),
                    activeTasks: document.getElementById('activeTasks'),
                    completedTasks: document.getElementById('completedTasks'),
                    overdueTasks: document.getElementById('overdueTasks')
                };
            }

            setupEventListeners() {
                // Formulaire d'ajout
                this.todoForm.addEventListener('submit', (e) => {
                    e.preventDefault();
                    this.addTodo();
                });

                // Filtres
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        const filter = e.target.dataset.filter;
                        this.applyFilter(filter);
                    });
                });

                // Recherche
                this.searchInput.addEventListener('input', (e) => {
                    this.searchQuery = e.target.value;
                    this.applyFilters();
                });

                // Actions en lot
                document.getElementById('selectAll').addEventListener('click', () => this.selectAllTodos());
                document.getElementById('bulkDelete').addEventListener('click', () => this.bulkDelete());

                // Paramètres
                document.getElementById('sortBy').addEventListener('change', (e) => {
                    this.sortBy = e.target.value;
                    this.applyFilters();
                });

                document.getElementById('itemsPerPage').addEventListener('change', (e) => {
                    this.itemsPerPage = parseInt(e.target.value);
                    this.applyFilters();
                });

                document.getElementById('showCompleted').addEventListener('change', (e) => {
                    this.applyFilters();
                });

                document.getElementById('showOverdue').addEventListener('change', (e) => {
                    this.applyFilters();
                });

                // Actions sur les todos
                this.todoList.addEventListener('click', (e) => {
                    const todoItem = e.target.closest('.todo-item');
                    if (!todoItem) return;

                    const todoId = parseInt(todoItem.dataset.id);

                    if (e.target.matches('.todo-checkbox')) {
                        this.toggleTodo(todoId);
                    } else if (e.target.matches('.btn-edit')) {
                        this.editTodo(todoId);
                    } else if (e.target.matches('.btn-delete')) {
                        this.deleteTodo(todoId);
                    } else if (e.target.matches('.todo-item')) {
                        this.selectTodo(todoId);
                    }
                });

                // Export
                document.getElementById('exportTodos').addEventListener('click', () => {
                    this.exportTodos();
                });
            }

            setupKeyboardShortcuts() {
                document.addEventListener('keydown', (e) => {
                    if (e.target.matches('input, textarea')) return;

                    switch (e.key) {
                        case 'n':
                        case 'N':
                            e.preventDefault();
                            this.taskInput.focus();
                            break;
                        case 'f':
                        case 'F':
                            e.preventDefault();
                            this.searchInput.focus();
                            break;
                        case 'a':
                        case 'A':
                            e.preventDefault();
                            this.applyFilter('all');
                            break;
                        case 'c':
                        case 'C':
                            e.preventDefault();
                            this.applyFilter('completed');
                            break;
                        case 'e':
                        case 'E':
                            e.preventDefault();
                            this.exportTodos();
                            break;
                        case 'Delete':
                            if (this.selectedTodos.size > 0) {
                                this.bulkDelete();
                            }
                            break;
                    }
                });
            }

            addTodo() {
                const text = this.taskInput.value.trim();
                if (!text) return;

                const todo = {
                    id: Date.now(),
                    text,
                    priority: this.prioritySelect.value,
                    category: this.categoryInput.value.trim(),
                    dueDate: this.dueDateInput.value,
                    notes: this.notesInput.value.trim(),
                    completed: false,
                    created: new Date().toISOString(),
                    completedDate: null
                };

                this.todos.unshift(todo);
                this.saveTodos();
                this.clearForm();
                this.applyFilters();

                this.showNotification('success', 'Tâche ajoutée', `La tâche "${text}" a été ajoutée`);
            }

            toggleTodo(id) {
                const todo = this.todos.find(t => t.id === id);
                if (todo) {
                    todo.completed = !todo.completed;
                    todo.completedDate = todo.completed ? new Date().toISOString() : null;
                    this.saveTodos();
                    this.applyFilters();
                    this.updateStats();

                    const action = todo.completed ? 'terminée' : 'réactivée';
                    this.showNotification('info', 'Tâche mise à jour', `Tâche "${todo.text}" ${action}`);
                }
            }

            editTodo(id) {
                const todo = this.todos.find(t => t.id === id);
                if (!todo) return;

                const newText = prompt('Modifier la tâche:', todo.text);
                if (newText && newText.trim()) {
                    todo.text = newText.trim();
                    todo.edited = new Date().toISOString();
                    this.saveTodos();
                    this.applyFilters();

                    this.showNotification('info', 'Tâche modifiée', `Tâche mise à jour`);
                }
            }

            deleteTodo(id) {
                const todo = this.todos.find(t => t.id === id);
                if (todo && confirm(`Supprimer la tâche "${todo.text}" ?`)) {
                    this.todos = this.todos.filter(t => t.id !== id);
                    this.saveTodos();
                    this.applyFilters();
                    this.updateStats();

                    this.showNotification('info', 'Tâche supprimée', `Tâche "${todo.text}" supprimée`);
                }
            }

            selectTodo(id) {
                if (this.selectedTodos.has(id)) {
                    this.selectedTodos.delete(id);
                } else {
                    this.selectedTodos.add(id);
                }

                this.updateSelectionDisplay();
            }

            selectAllTodos() {
                const visibleTodos = this.getVisibleTodos();
                const allSelected = visibleTodos.every(todo => this.selectedTodos.has(todo.id));

                if (allSelected) {
                    // Désélectionner tout
                    this.selectedTodos.clear();
                } else {
                    // Sélectionner tout
                    visibleTodos.forEach(todo => this.selectedTodos.add(todo.id));
                }

                this.updateSelectionDisplay();
            }

            bulkDelete() {
                if (this.selectedTodos.size === 0) {
                    this.showNotification('warning', 'Aucune sélection', 'Veuillez sélectionner des tâches à supprimer');
                    return;
                }

                if (confirm(`Supprimer ${this.selectedTodos.size} tâche(s) sélectionnée(s) ?`)) {
                    this.todos = this.todos.filter(todo => !this.selectedTodos.has(todo.id));
                    this.selectedTodos.clear();
                    this.saveTodos();
                    this.applyFilters();
                    this.updateStats();

                    this.showNotification('info', 'Tâches supprimées', `${this.selectedTodos.size} tâche(s) supprimée(s)`);
                }
            }

            updateSelectionDisplay() {
                document.querySelectorAll('.todo-item').forEach(item => {
                    const id = parseInt(item.dataset.id);
                    item.classList.toggle('selected', this.selectedTodos.has(id));
                });
            }

            applyFilter(filter) {
                this.currentFilter = filter;

                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.classList.remove('active');
                });

                document.querySelector(`[data-filter="${filter}"]`).classList.add('active');

                this.applyFilters();
            }

            applyFilters() {
                let filtered = [...this.todos];

                // Filtre par statut
                switch (this.currentFilter) {
                    case 'active':
                        filtered = filtered.filter(todo => !todo.completed);
                        break;
                    case 'completed':
                        filtered = filtered.filter(todo => todo.completed);
                        break;
                    case 'overdue':
                        filtered = filtered.filter(todo => this.isOverdue(todo) && !todo.completed);
                        break;
                }

                // Recherche
                if (this.searchQuery) {
                    filtered = filtered.filter(todo =>
                        todo.text.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
                        todo.category.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
                        todo.notes.toLowerCase().includes(this.searchQuery.toLowerCase())
                    );
                }

                // Tri
                filtered = this.sortTodos(filtered);

                this.filteredTodos = filtered;
                this.currentPage = 1;
                this.renderTodos();
                this.updateStats();
            }

            sortTodos(todos) {
                return todos.sort((a, b) => {
                    switch (this.sortBy) {
                        case 'dateCreated':
                            return new Date(b.created) - new Date(a.created);
                        case 'dueDate':
                            if (!a.dueDate && !b.dueDate) return 0;
                            if (!a.dueDate) return 1;
                            if (!b.dueDate) return -1;
                            return new Date(a.dueDate) - new Date(b.dueDate);
                        case 'priority':
                            const priorityOrder = { high: 3, normal: 2, low: 1 };
                            return priorityOrder[b.priority] - priorityOrder[a.priority];
                        case 'alphabetical':
                            return a.text.localeCompare(b.text);
                        default:
                            return 0;
                    }
                });
            }

            renderTodos() {
                if (this.todos.length === 0) {
                    this.todoList.innerHTML = '<p style="text-align: center; color: #666; padding: 40px;">Aucune tâche. Ajoutez votre première tâche !</p>';
                    return;
                }

                const startIndex = (this.currentPage - 1) * this.itemsPerPage;
                const endIndex = startIndex + this.itemsPerPage;
                const todosToShow = this.filteredTodos.slice(startIndex, endIndex);

                const fragment = document.createDocumentFragment();

                todosToShow.forEach(todo => {
                    const item = this.createTodoElement(todo);
                    fragment.appendChild(item);
                });

                this.todoList.innerHTML = '';
                this.todoList.appendChild(fragment);

                this.updatePagination();
            }

            createTodoElement(todo) {
                const item = document.createElement('div');
                item.className = `todo-item ${todo.completed ? 'completed' : ''}`;
                item.dataset.id = todo.id;

                const overdue = this.isOverdue(todo);
                const priorityClass = `priority-${todo.priority}`;

                item.innerHTML = `
                    <input type="checkbox" class="todo-checkbox" ${todo.completed ? 'checked' : ''}>
                    <div class="todo-content">
                        <div class="todo-text">${this.escapeHtml(todo.text)}</div>
                        <div class="todo-meta">
                            ${todo.category ? `<span>📂 ${todo.category}</span>` : ''}
                            ${todo.dueDate ? `<span>📅 ${new Date(todo.dueDate).toLocaleDateString()}</span>` : ''}
                            ${overdue ? '<span style="color: var(--danger-color);">⚠️ En retard</span>' : ''}
                        </div>
                        ${todo.notes ? `<div style="font-size: 12px; color: #666; margin-top: 4px;">📝 ${todo.notes}</div>` : ''}
                    </div>
                    <span class="todo-priority ${priorityClass}">${todo.priority}</span>
                    <div class="todo-actions">
                        <button class="action-btn btn-edit">✏️</button>
                        <button class="action-btn btn-delete">🗑️</button>
                    </div>
                `;

                return item;
            }

            updatePagination() {
                const totalPages = Math.ceil(this.filteredTodos.length / this.itemsPerPage);

                if (totalPages > 1) {
                    // Créer la pagination si nécessaire
                    let pagination = document.querySelector('.pagination');
                    if (!pagination) {
                        pagination = document.createElement('div');
                        pagination.className = 'pagination';
                        pagination.style.cssText = 'text-align: center; margin-top: 20px;';
                        this.todoList.parentNode.insertBefore(pagination, this.todoList.nextSibling);
                    }

                    pagination.innerHTML = `
                        <button onclick="changePage(1)" ${this.currentPage === 1 ? 'disabled' : ''}>⏪</button>
                        <button onclick="changePage(${this.currentPage - 1})" ${this.currentPage === 1 ? 'disabled' : ''}>◀️</button>
                        <span>Page ${this.currentPage}/${totalPages}</span>
                        <button onclick="changePage(${this.currentPage + 1})" ${this.currentPage === totalPages ? 'disabled' : ''}>▶️</button>
                        <button onclick="changePage(${totalPages})" ${this.currentPage === totalPages ? 'disabled' : ''}>⏩</button>
                    `;
                }
            }

            isOverdue(todo) {
                if (!todo.dueDate || todo.completed) return false;
                return new Date(todo.dueDate) < new Date();
            }

            updateStats() {
                const total = this.todos.length;
                const completed = this.todos.filter(t => t.completed).length;
                const active = total - completed;
                const overdue = this.todos.filter(t => this.isOverdue(t)).length;

                this.stats.totalTasks.textContent = total;
                this.stats.activeTasks.textContent = active;
                this.stats.completedTasks.textContent = completed;
                this.stats.overdueTasks.textContent = overdue;
            }

            clearForm() {
                this.taskInput.value = '';
                this.categoryInput.value = '';
                this.dueDateInput.value = '';
                this.notesInput.value = '';
                this.prioritySelect.value = 'normal';
                this.taskInput.focus();
            }

            saveTodos() {
                localStorage.setItem('todos', JSON.stringify(this.todos));
            }

            loadTodos() {
                const saved = localStorage.getItem('todos');
                if (saved) {
                    try {
                        this.todos = JSON.parse(saved);
                        this.applyFilters();
                        this.updateStats();
                    } catch (error) {
                        console.error('Erreur lors du chargement:', error);
                        this.showNotification('error', 'Erreur', 'Impossible de charger les tâches');
                    }
                }

                this.loading.style.display = 'none';
                this.todoList.style.display = 'block';
            }

            loadSettings() {
                const saved = localStorage.getItem('todoSettings');
                if (saved) {
                    const settings = JSON.parse(saved);
                    this.sortBy = settings.sortBy || 'dateCreated';
                    this.itemsPerPage = settings.itemsPerPage || 10;
                    document.getElementById('sortBy').value = this.sortBy;
                    document.getElementById('itemsPerPage').value = this.itemsPerPage;
                }
            }

            exportTodos() {
                const data = {
                    todos: this.todos,
                    exportDate: new Date().toISOString(),
                    version: '1.0'
                };

                const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);

                const a = document.createElement('a');
                a.href = url;
                a.download = `todos-${new Date().toISOString().split('T')[0]}.json`;
                a.click();

                URL.revokeObjectURL(url);

                this.showNotification('success', 'Exporté', 'Tâches exportées avec succès');
            }

            showNotification(type, title, message) {
                const notification = document.createElement('div');
                notification.className = `notification ${type}`;
                notification.innerHTML = `
                    <div style="display: flex; align-items: center; gap: 10px;">
                        <strong>${title}</strong>
                        <span>${message}</span>
                        <button onclick="this.parentElement.parentElement.remove()"
                                style="background: none; border: none; cursor: pointer; margin-left: auto;">✕</button>
                    </div>
                `;

                document.getElementById('notifications').appendChild(notification);

                requestAnimationFrame(() => {
                    notification.classList.add('show');
                });

                setTimeout(() => {
                    notification.classList.remove('show');
                    setTimeout(() => {
                        if (notification.parentNode) {
                            notification.parentNode.removeChild(notification);
                        }
                    }, 300);
                }, 4000);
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

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.todoApp = new TodoListApp();
        });

        // Fonctions globales pour la pagination
        function changePage(page) {
            window.todoApp.currentPage = page;
            window.todoApp.renderTodos();
        }
    </script>
</body>
</html>
