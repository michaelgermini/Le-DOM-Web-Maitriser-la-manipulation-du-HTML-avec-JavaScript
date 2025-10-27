# 📖 Partie 2 : Sélection et navigation dans le DOM

## 🏗️ Chapitre 3 : Créer, insérer et supprimer des éléments

### 🎯 Objectifs du chapitre
- Maîtriser la création d'éléments DOM
- Comprendre les méthodes d'insertion
- Utiliser les fragments pour l'optimisation
- Gérer la suppression d'éléments
- Optimiser les performances de manipulation

---

### 🌟 Introduction

La manipulation de la structure DOM est au cœur du développement web dynamique. Créer, insérer, déplacer et supprimer des éléments permet de construire des interfaces utilisateur riches et interactives.

### 🏭 Création d'éléments

#### **Création d'éléments HTML**
```javascript
// ✅ Création de base
const div = document.createElement('div');
const p = document.createElement('p');
const button = document.createElement('button');
const img = document.createElement('img');

// ✅ Éléments avec namespace (SVG, MathML)
const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
```

#### **Création de nœuds texte**
```javascript
// ✅ Nœuds texte
const textNode = document.createTextNode('Contenu texte');
const commentNode = document.createComment('Commentaire HTML');

// ✅ Insertion de texte
const paragraph = document.createElement('p');
paragraph.appendChild(textNode);
```

#### **Configuration des propriétés**
```javascript
// ✅ Configuration complète
const card = document.createElement('div');
card.className = 'card featured';
card.id = 'main-card';
card.setAttribute('data-id', '123');
card.textContent = 'Titre de la carte';

// ✅ Style en ligne
card.style.backgroundColor = '#f8f9fa';
card.style.padding = '15px';
card.style.borderRadius = '5px';

// ✅ Attributs HTML
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.textContent = 'Lien externe';
```

### 📥 Insertion d'éléments

#### **Insertion en fin**
```javascript
// ✅ Ajouter à la fin
parent.appendChild(newChild);

// ✅ Ajouter plusieurs éléments
parent.append('texte', element1, 'autre texte', element2);
parent.append(element1, element2, element3);
```

#### **Insertion avant un élément**
```javascript
// ✅ Insérer avant un élément de référence
parent.insertBefore(newChild, referenceChild);

// ✅ Exemple pratique
const todoList = document.getElementById('todo-list');
const newTodo = document.createElement('li');
newTodo.textContent = 'Nouvelle tâche';

const firstTodo = todoList.firstElementChild;
if (firstTodo) {
    todoList.insertBefore(newTodo, firstTodo); // Insère en premier
} else {
    todoList.appendChild(newTodo); // Liste vide
}
```

#### **Insertion à une position spécifique**
```javascript
// ✅ Insérer à l'index 2
const parent = document.querySelector('.container');
const newElement = document.createElement('div');
newElement.textContent = 'Élément inséré';

const children = parent.children;
if (children.length >= 2) {
    parent.insertBefore(newElement, children[2]);
} else {
    parent.appendChild(newElement);
}
```

### 💡 Encadré : Méthodes d'insertion

| Méthode | Position | Performance | Exemple |
|---------|----------|-------------|---------|
| **appendChild** | Fin | ⭐⭐⭐⭐⭐ | `parent.appendChild(child)` |
| **insertBefore** | Avant élément | ⭐⭐⭐⭐⭐ | `parent.insertBefore(new, ref)` |
| **append** | Fin | ⭐⭐⭐⭐⭐ | `parent.append('text', child)` |
| **replaceChild** | Remplacement | ⭐⭐⭐⭐ | `parent.replaceChild(new, old)` |
| **insertAdjacentHTML** | Relative | ⭐⭐⭐⭐ | `element.insertAdjacentHTML(pos, html)` |

### 🗑️ Suppression d'éléments

#### **Suppression d'un enfant**
```javascript
// ✅ Supprimer un enfant spécifique
const childToRemove = document.querySelector('.item');
if (childToRemove.parentNode) {
    childToRemove.parentNode.removeChild(childToRemove);
}

// ✅ Méthode moderne (recommandée)
childToRemove.remove();
```

#### **Suppression de tous les enfants**
```javascript
// ✅ Vider un élément
const container = document.getElementById('container');

// Méthode 1: Supprimer un par un
while (container.firstChild) {
    container.removeChild(container.firstChild);
}

// Méthode 2: innerHTML (plus rapide)
container.innerHTML = '';

// Méthode 3: textContent (texte uniquement)
container.textContent = '';
```

#### **Remplacement d'éléments**
```javascript
// ✅ Remplacer un élément
const oldElement = document.querySelector('.old');
const newElement = document.createElement('div');
newElement.className = 'new';
newElement.textContent = 'Nouveau contenu';

if (oldElement.parentNode) {
    oldElement.parentNode.replaceChild(newElement, oldElement);
}
```

### ⚠️ Attention : Références et mémoire

#### **Gestion des références**
```javascript
// ✅ Supprimer et nettoyer
const element = document.getElementById('temp-element');
if (element) {
    element.remove();
    // La référence JavaScript existe toujours
    element = null; // Nettoyer la référence
}
```

#### **Événements et suppressions**
```javascript
// ❌ Problème : référence circulaire
button.onclick = function() {
    this.remove(); // Le bouton se supprime lui-même
    // L'événement peut encore exister
};

// ✅ Solution : supprimer l'événement
button.onclick = null;
button.remove();
```

### 🔄 Fragments de document

#### **DocumentFragment pour les performances**
```javascript
// ✅ Optimisé avec Fragment
function createList(items) {
    const fragment = document.createDocumentFragment();
    const ul = document.createElement('ul');

    items.forEach(item => {
        const li = document.createElement('li');
        li.textContent = item;
        ul.appendChild(li);
    });

    fragment.appendChild(ul);
    return fragment;
}

// ✅ Une seule insertion DOM
const listFragment = createList(['Item 1', 'Item 2', 'Item 3']);
document.body.appendChild(listFragment);
```

#### **Avantages du DocumentFragment**
```javascript
// ❌ Sans fragment : 1000 manipulations DOM
for (let i = 0; i < 1000; i++) {
    const div = document.createElement('div');
    div.textContent = `Item ${i}`;
    container.appendChild(div); // 1000 reflows
}

// ✅ Avec fragment : 1 manipulation DOM
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const div = document.createElement('div');
    div.textContent = `Item ${i}`;
    fragment.appendChild(div); // 0 reflow
}
container.appendChild(fragment); // 1 reflow
```

### 🔬 Exemple complet : Gestionnaire de tâches

```html
<!DOCTYPE html>
<html>
<head>
    <title>Gestionnaire de Tâches DOM</title>
    <style>
        .todo-app { max-width: 600px; margin: 20px auto; padding: 20px; }
        .todo-form { margin-bottom: 20px; }
        .todo-input { padding: 8px; width: 300px; margin-right: 10px; }
        .todo-btn { padding: 8px 16px; background: #007bff; color: white; border: none; cursor: pointer; }
        .todo-list { list-style: none; padding: 0; }
        .todo-item { padding: 10px; margin: 5px 0; background: #f8f9fa; border-left: 4px solid #007bff; display: flex; justify-content: space-between; align-items: center; }
        .todo-item.completed { background: #e8f5e8; border-color: #28a745; text-decoration: line-through; }
        .todo-text { flex: 1; }
        .todo-actions { display: flex; gap: 5px; }
        .btn-small { padding: 4px 8px; font-size: 12px; border: none; cursor: pointer; }
        .btn-complete { background: #28a745; color: white; }
        .btn-delete { background: #dc3545; color: white; }
        .todo-stats { margin-top: 20px; padding: 10px; background: #e9ecef; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="todo-app">
        <h1>Gestionnaire de Tâches</h1>

        <div class="todo-form">
            <input type="text" class="todo-input" placeholder="Nouvelle tâche..." id="todoInput">
            <button class="todo-btn" onclick="addTodo()">Ajouter</button>
        </div>

        <ul class="todo-list" id="todoList"></ul>

        <div class="todo-stats" id="todoStats"></div>
    </div>

    <script>
        let todos = [
            { id: 1, text: 'Apprendre le DOM', completed: false },
            { id: 2, text: 'Créer une Todo List', completed: true },
            { id: 3, text: 'Maîtriser les événements', completed: false }
        ];

        // Rendu initial
        document.addEventListener('DOMContentLoaded', renderTodos);

        function addTodo() {
            const input = document.getElementById('todoInput');
            const text = input.value.trim();

            if (text) {
                const newTodo = {
                    id: Date.now(),
                    text: text,
                    completed: false
                };

                todos.unshift(newTodo); // Ajouter en premier
                input.value = '';
                renderTodos();
            }
        }

        function toggleTodo(id) {
            todos = todos.map(todo =>
                todo.id === id ? { ...todo, completed: !todo.completed } : todo
            );
            renderTodos();
        }

        function deleteTodo(id) {
            todos = todos.filter(todo => todo.id !== id);
            renderTodos();
        }

        function renderTodos() {
            const todoList = document.getElementById('todoList');

            // Utiliser un fragment pour l'optimisation
            const fragment = document.createDocumentFragment();

            todos.forEach(todo => {
                const todoElement = createTodoElement(todo);
                fragment.appendChild(todoElement);
            });

            // Remplacer tout le contenu en une fois
            todoList.innerHTML = '';
            todoList.appendChild(fragment);

            updateStats();
        }

        function createTodoElement(todo) {
            const li = document.createElement('li');
            li.className = `todo-item ${todo.completed ? 'completed' : ''}`;
            li.setAttribute('data-id', todo.id);

            const textSpan = document.createElement('span');
            textSpan.className = 'todo-text';
            textSpan.textContent = todo.text;

            const actionsDiv = document.createElement('div');
            actionsDiv.className = 'todo-actions';

            const completeBtn = document.createElement('button');
            completeBtn.className = 'btn-small btn-complete';
            completeBtn.textContent = todo.completed ? '✓' : '○';
            completeBtn.onclick = () => toggleTodo(todo.id);

            const deleteBtn = document.createElement('button');
            deleteBtn.className = 'btn-small btn-delete';
            deleteBtn.textContent = '×';
            deleteBtn.onclick = () => deleteTodo(todo.id);

            actionsDiv.appendChild(completeBtn);
            actionsDiv.appendChild(deleteBtn);

            li.appendChild(textSpan);
            li.appendChild(actionsDiv);

            return li;
        }

        function updateStats() {
            const stats = document.getElementById('todoStats');
            const total = todos.length;
            const completed = todos.filter(todo => todo.completed).length;
            const pending = total - completed;

            stats.innerHTML = `
                <strong>Statistiques:</strong>
                Total: ${total} |
                Terminées: ${completed} |
                En cours: ${pending} |
                Progression: ${total > 0 ? Math.round((completed / total) * 100) : 0}%
            `;
        }

        // Raccourcis clavier
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Enter' && e.target.classList.contains('todo-input')) {
                addTodo();
            }
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.3.1

**Objectif :** Créer une galerie d'images dynamique

```javascript
// Fonction pour créer une galerie
function createImageGallery(images) {
    const gallery = document.createElement('div');
    gallery.className = 'image-gallery';

    images.forEach((imageData, index) => {
        const item = document.createElement('div');
        item.className = 'gallery-item';

        const img = document.createElement('img');
        img.src = imageData.url;
        img.alt = imageData.title;
        img.loading = 'lazy';

        const title = document.createElement('h3');
        title.textContent = imageData.title;

        const description = document.createElement('p');
        description.textContent = imageData.description;

        const deleteBtn = document.createElement('button');
        deleteBtn.textContent = 'Supprimer';
        deleteBtn.className = 'delete-btn';
        deleteBtn.onclick = () => {
            item.remove();
        };

        item.appendChild(img);
        item.appendChild(title);
        item.appendChild(description);
        item.appendChild(deleteBtn);

        gallery.appendChild(item);
    });

    return gallery;
}

// Utilisation
const images = [
    {
        url: 'https://picsum.photos/300/200?random=1',
        title: 'Image 1',
        description: 'Première image de la galerie'
    },
    {
        url: 'https://picsum.photos/300/200?random=2',
        title: 'Image 2',
        description: 'Deuxième image de la galerie'
    }
];

document.body.appendChild(createImageGallery(images));
```

### 🎯 Exercice pratique 2.3.2

**Objectif :** Système de drag and drop

```html
<!DOCTYPE html>
<html>
<head>
    <title>Drag and Drop DOM</title>
    <style>
        .container { display: flex; gap: 20px; padding: 20px; }
        .list { border: 2px dashed #ccc; padding: 10px; min-height: 200px; }
        .item { padding: 8px; margin: 5px 0; background: #f8f9fa; border: 1px solid #dee2e6; cursor: move; }
        .dragging { opacity: 0.5; }
        .dragover { border-color: #007bff; background: #e7f3ff; }
    </style>
</head>
<body>
    <h1>Système Drag and Drop</h1>

    <div class="container">
        <div class="list" id="list1">
            <h3>Liste 1</h3>
        </div>
        <div class="list" id="list2">
            <h3>Liste 2</h3>
        </div>
    </div>

    <button onclick="addItem()">Ajouter un élément</button>

    <script>
        let draggedElement = null;

        // Configuration du drag and drop
        document.querySelectorAll('.list').forEach(list => {
            list.addEventListener('dragover', handleDragOver);
            list.addEventListener('drop', handleDrop);
        });

        function addItem() {
            const item = document.createElement('div');
            item.className = 'item';
            item.textContent = `Item ${Date.now()}`;
            item.draggable = true;

            item.addEventListener('dragstart', handleDragStart);
            item.addEventListener('dragend', handleDragEnd);

            // Ajouter à la première liste
            document.getElementById('list1').appendChild(item);
        }

        function handleDragStart(e) {
            draggedElement = this;
            this.classList.add('dragging');
        }

        function handleDragEnd(e) {
            this.classList.remove('dragging');
            draggedElement = null;
        }

        function handleDragOver(e) {
            e.preventDefault(); // Permettre le drop
            this.classList.add('dragover');
        }

        function handleDragLeave(e) {
            this.classList.remove('dragover');
        }

        function handleDrop(e) {
            e.preventDefault();
            this.classList.remove('dragover');

            if (draggedElement) {
                // Insérer l'élément dans la nouvelle liste
                this.appendChild(draggedElement);
            }
        }

        // Ajouter quelques éléments initiaux
        document.addEventListener('DOMContentLoaded', () => {
            for (let i = 1; i <= 3; i++) {
                addItem();
            }
        });
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques de manipulation

#### ✓ **Utiliser DocumentFragment pour les performances**
```javascript
// ✅ Optimisé
function createMultipleElements(count) {
    const fragment = document.createDocumentFragment();

    for (let i = 0; i < count; i++) {
        const element = document.createElement('div');
        element.textContent = `Item ${i}`;
        fragment.appendChild(element);
    }

    return fragment;
}

// ✅ Une seule insertion
container.appendChild(createMultipleElements(1000));
```

#### ✓ **Préférer innerHTML pour structures complexes**
```javascript
// ✅ Rapide pour HTML complexe
const html = `
    <div class="card">
        <h3>Titre</h3>
        <p>Description</p>
        <button>Cliquez</button>
    </div>
`;
container.innerHTML = html;

// ❌ Lourd pour modifications simples
container.innerHTML += '<div>Nouvel élément</div>';
```

#### ✓ **Nettoyer les événements avant suppression**
```javascript
// ✅ Nettoyer correctement
function removeElement(element) {
    // Supprimer tous les événements
    element.onclick = null;
    element.onmouseover = null;

    // Supprimer les événements des enfants
    element.querySelectorAll('*').forEach(child => {
        child.onclick = null;
    });

    // Supprimer l'élément
    element.remove();
}
```

#### ✓ **Gérer les références circulaires**
```javascript
// ❌ Fuite mémoire potentielle
element.onclick = function() {
    this.remove(); // Référence circulaire
};

// ✅ Nettoyer les références
element.onclick = function() {
    this.onclick = null;
    this.remove();
};
```

### 📊 Performance : Insertion vs innerHTML

| Opération | createElement | innerHTML | Recommandation |
|-----------|---------------|-----------|----------------|
| **1-10 éléments** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | createElement |
| **HTML complexe** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | innerHTML |
| **Modifications fréquentes** | ⭐⭐⭐⭐⭐ | ⭐⭐ | createElement |
| **Performance critique** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Fragment |

### 🔧 Insertion relative : insertAdjacentHTML

#### **Positions d'insertion**
```javascript
// ✅ Positions disponibles
element.insertAdjacentHTML('beforebegin', '<p>Avant</p>');
element.insertAdjacentHTML('afterbegin', '<p>Début</p>');
element.insertAdjacentHTML('beforeend', '<p>Fin</p>');
element.insertAdjacentHTML('afterend', '<p>Après</p>');
```

#### **Exemple visuel**
```html
<!-- Position initiale -->
<div class="container">
    <p>Contenu existant</p>
</div>

<!-- Résultats selon la position -->
<!-- beforebegin: <p>AVANT</p><div class="container">... -->
<!-- afterbegin: <div class="container"><p>DEBUT</p><p>Contenu...</p> -->
<!-- beforeend: <div class="container"><p>Contenu...</p><p>FIN</p> -->
<!-- afterend: <div class="container">...</div><p>APRES</p> -->
```

### 🎓 Exercice avancé : DOM Builder

```javascript
// Créer un constructeur DOM avancé
class DOMBuilder {
    constructor() {
        this.fragment = document.createDocumentFragment();
    }

    // Création d'éléments
    create(tag, options = {}, children = []) {
        const element = document.createElement(tag);

        // Attributs
        if (options.attributes) {
            Object.entries(options.attributes).forEach(([key, value]) => {
                element.setAttribute(key, value);
            });
        }

        // Propriétés
        if (options.properties) {
            Object.entries(options.properties).forEach(([key, value]) => {
                element[key] = value;
            });
        }

        // Style
        if (options.style) {
            Object.assign(element.style, options.style);
        }

        // Événements
        if (options.events) {
            Object.entries(options.events).forEach(([event, handler]) => {
                element.addEventListener(event, handler);
            });
        }

        // Classes
        if (options.classes) {
            if (Array.isArray(options.classes)) {
                element.classList.add(...options.classes);
            } else {
                element.className = options.classes;
            }
        }

        // Contenu
        if (options.text) {
            element.textContent = options.text;
        }

        if (options.html) {
            element.innerHTML = options.html;
        }

        // Enfants
        children.forEach(child => {
            if (typeof child === 'string') {
                element.appendChild(document.createTextNode(child));
            } else {
                element.appendChild(child);
            }
        });

        return element;
    }

    // Ajouter au fragment
    add(element) {
        this.fragment.appendChild(element);
        return this;
    }

    // Construire la structure
    build() {
        return this.fragment;
    }
}

// Utilisation
const builder = new DOMBuilder();

const card = builder.create('div', {
    classes: ['card', 'featured'],
    attributes: { 'data-id': '123' },
    style: { padding: '15px', backgroundColor: '#f8f9fa' }
}, [
    builder.create('h3', { text: 'Titre' }),
    builder.create('p', { text: 'Description' }),
    builder.create('button', {
        text: 'Cliquez',
        events: { click: () => console.log('click') }
    })
]);

document.body.appendChild(card);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les principales méthodes de création d'éléments ?
2. Comment optimiser les insertions multiples ?
3. Quelle est la différence entre appendChild et insertBefore ?
4. Quand utiliser DocumentFragment ?
5. Comment nettoyer les références après suppression ?

**Exercice :** Créez une fonction qui clone un élément et tous ses événements.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Création** : `createElement()`, `createTextNode()`, `createDocumentFragment()`
- ✅ **Insertion** : `appendChild()`, `insertBefore()`, `append()`
- ✅ **Suppression** : `removeChild()`, `remove()`
- ✅ **Remplacement** : `replaceChild()`
- ✅ **Performance** : DocumentFragment, innerHTML pour structures complexes
- ✅ **Nettoyage** : Supprimer événements et références

**Vocabulaire :**
- **Fragment** : Conteneur temporaire optimisé
- **Reflow** : Recalcul du layout après manipulation
- **Référence circulaire** : Objet qui se référence lui-même
- **innerHTML** : HTML interprété (attention sécurité)
- **textContent** : Texte brut sécurisé

### 🚀 Prochain chapitre

Le [Chapitre 4](chapitre4-attributs.md) explore la manipulation des attributs et du contenu des éléments.

---

**📚 Référence :** [MDN Element Creation](https://developer.mozilla.org/fr/docs/Web/API/Document/createElement)
