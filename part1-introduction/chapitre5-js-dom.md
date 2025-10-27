# 📖 Partie 1 : Introduction au DOM

## 💻 Chapitre 5 : Comment JavaScript interagit avec le DOM

### 🎯 Objectifs du chapitre
- Comprendre l'interface DOM API
- Maîtriser les méthodes de sélection d'éléments
- Explorer les propriétés et méthodes principales
- Utiliser les événements DOM
- Optimiser les interactions JavaScript-DOM

---

### 🌟 Introduction

JavaScript et le DOM entretiennent une relation symbiotique : JavaScript utilise le DOM pour manipuler la page, et le DOM fournit les événements pour réagir aux interactions utilisateur. Cette interaction se fait à travers une API riche et puissante.

### 🔌 L'API DOM

#### **Point d'entrée principal : `document`**
```javascript
// Objet global principal
console.log(document); // #document
console.log(window.document === document); // true

// Propriétés principales
document.title           // Titre de la page
document.URL            // URL actuelle
document.referrer       // Page précédente
document.readyState     // État du chargement
```

#### **États du document**
```javascript
// États possibles de readyState
document.readyState === 'loading';   // Document en cours de chargement
document.readyState === 'interactive'; // DOM construit, scripts en cours
document.readyState === 'complete';   // Tout chargé

// Attendre le bon moment
document.addEventListener('DOMContentLoaded', function() {
    // DOM prêt, images/CSS en cours de chargement
});

window.addEventListener('load', function() {
    // Tout chargé (DOM, CSS, images, etc.)
});
```

### 🎯 Méthodes de sélection d'éléments

#### **1. Sélection par ID (rapide)**
```javascript
// ✅ Très rapide (index unique)
const element = document.getElementById('monId');

// ❌ Erreur si ID n'existe pas
if (element) {
    element.textContent = 'Trouvé !';
}
```

#### **2. Sélection par classe (collection)**
```javascript
// Collection vivante (se met à jour automatiquement)
const elements = document.getElementsByClassName('maClasse');

// ✅ Itération
for (let element of elements) {
    element.style.backgroundColor = 'yellow';
}

// ❌ Conversion en Array pour certaines méthodes
Array.from(elements).forEach(element => {
    element.classList.add('highlight');
});
```

#### **3. Sélection par nom de balise (collection)**
```javascript
// Collection vivante
const paragraphs = document.getElementsByTagName('p');
const divs = document.getElementsByTagName('div');

// ✅ Hiérarchique
const mainParagraphs = document.getElementById('main').getElementsByTagName('p');
```

#### **4. Sélection CSS moderne (querySelector)**
```javascript
// ✅ Un seul élément
const first = document.querySelector('.maClasse');
const byId = document.querySelector('#monId');
const byTag = document.querySelector('div');
const complex = document.querySelector('div.container > p:first-child');

// ✅ Tous les éléments (NodeList statique)
const all = document.querySelectorAll('.items');
const paragraphs = document.querySelectorAll('p');
const nested = document.querySelectorAll('.container .item');
```

### 💡 Encadré : querySelector vs getElementsBy*

| Méthode | Performance | Type retour | Vivant | Polyfill |
|---------|-------------|-------------|---------|----------|
| **querySelector** | Moyenne | Element | Non | IE8+ |
| **querySelectorAll** | Moyenne | NodeList | **Non** | IE8+ |
| **getElementById** | **Rapide** | Element | Non | IE6+ |
| **getElementsBy*** | **Rapide** | HTMLCollection | **Oui** | IE6+ |

### 🔧 Manipulation du contenu

#### **Contenu textuel**
```javascript
// ✅ Texte brut (sécurisé)
element.textContent = 'Nouveau <strong>texte</strong>';
element.textContent = 'Ligne 1\nLigne 2';

// ✅ HTML interprété
element.innerHTML = '<strong>HTML</strong> <em>formaté</em>';
element.outerHTML = '<p>Nouvel élément</p>';

// ❌ Écrase tout le contenu
element.innerHTML = ''; // Vide l'élément
```

#### **Attributs et propriétés**
```javascript
// ✅ Attributs HTML
element.setAttribute('class', 'nouvelle-classe');
element.setAttribute('data-value', '123');
element.getAttribute('href');
element.removeAttribute('title');

// ✅ Propriétés JavaScript (quand possible)
element.id = 'nouveauId';
element.className = 'classe1 classe2';
element.value = 'nouvelle valeur';
element.checked = true;

// ✅ Classes CSS modernes
element.classList.add('active', 'visible');
element.classList.remove('hidden');
element.classList.toggle('highlight');
element.classList.contains('active');
```

### 🎨 Manipulation du style

#### **Style en ligne**
```javascript
// ✅ Style direct
element.style.color = 'blue';
element.style.backgroundColor = '#ff0000';
element.style.fontSize = '18px';

// ✅ CSS personnalisé
element.style.cssText = 'color: blue; background: red; font-size: 18px;';

// ✅ Style calculé (lecture seule)
window.getComputedStyle(element).color;
window.getComputedStyle(element).fontSize;
```

#### **Gestion des classes**
```javascript
// ✅ Approche moderne
element.classList.add('active');
element.classList.remove('inactive');
element.classList.toggle('visible');
element.classList.replace('old-class', 'new-class');

// ✅ Vérifications
if (element.classList.contains('important')) {
    // Action spécifique
}
```

### ⚠️ Attention : Style vs CSS

```javascript
// ✅ CSS externe (recommandé)
element.classList.add('highlight');

// ✅ Style en ligne (spécifique)
element.style.display = 'none';

// ❌ Style en ligne pour tout (mauvais)
element.style.color = 'blue';
element.style.fontSize = '18px';
element.style.fontFamily = 'Arial';
```

### 🔄 Navigation et structure

#### **Navigation dans l'arborescence**
```javascript
// ✅ Parents
element.parentNode;
element.parentElement;
element.closest('.container'); // Ancêtre le plus proche

// ✅ Enfants
element.children;           // Éléments enfants
element.firstElementChild;  // Premier enfant
element.lastElementChild;   // Dernier enfant

// ✅ Frères
element.nextElementSibling;     // Frère suivant
element.previousElementSibling; // Frère précédent
element.nextElementChildren;    // Tous les frères suivants
```

#### **Modification de la structure**
```javascript
// ✅ Ajout d'éléments
parent.appendChild(nouveauEnfant);
parent.insertBefore(nouveauEnfant, reference);
parent.append('texte', element, 'autre texte');

// ✅ Déplacement
const element = document.getElementById('monElement');
element.parentNode.appendChild(element); // Déplacer à la fin

// ✅ Suppression
parent.removeChild(enfant);
element.remove(); // Supprimer l'élément lui-même
```

### 🎯 Exemple complet : Interface interactive

```html
<!DOCTYPE html>
<html>
<head>
    <title>Interface DOM Interactive</title>
    <style>
        .todo-item {
            padding: 10px;
            margin: 5px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        .todo-item.completed {
            background-color: #e8f5e8;
            text-decoration: line-through;
        }
        .todo-form { margin-bottom: 20px; }
        .btn {
            padding: 8px 16px;
            margin: 5px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        .btn-primary { background: #007bff; color: white; }
        .btn-danger { background: #dc3545; color: white; }
    </style>
</head>
<body>
    <div class="todo-app">
        <h1>Todo List DOM</h1>

        <div class="todo-form">
            <input type="text" id="todoInput" placeholder="Nouvelle tâche...">
            <button class="btn btn-primary" onclick="ajouterTodo()">Ajouter</button>
        </div>

        <div id="todoList"></div>

        <div class="todo-stats">
            <button class="btn" onclick="afficherStats()">Statistiques</button>
            <div id="stats"></div>
        </div>
    </div>

    <script>
        // État de l'application
        let todos = [
            { id: 1, text: 'Apprendre le DOM', completed: false },
            { id: 2, text: 'Créer une Todo List', completed: true },
            { id: 3, text: 'Maîtriser les événements', completed: false }
        ];

        // Rendu initial
        document.addEventListener('DOMContentLoaded', renderTodos);

        function renderTodos() {
            const todoList = document.getElementById('todoList');
            todoList.innerHTML = '';

            todos.forEach(todo => {
                const todoElement = createTodoElement(todo);
                todoList.appendChild(todoElement);
            });
        }

        function createTodoElement(todo) {
            const div = document.createElement('div');
            div.className = `todo-item ${todo.completed ? 'completed' : ''}`;
            div.setAttribute('data-id', todo.id);

            const checkbox = document.createElement('input');
            checkbox.type = 'checkbox';
            checkbox.checked = todo.completed;
            checkbox.onchange = () => toggleTodo(todo.id);

            const text = document.createElement('span');
            text.textContent = todo.text;
            text.style.flex = '1';

            const deleteBtn = document.createElement('button');
            deleteBtn.className = 'btn btn-danger';
            deleteBtn.textContent = 'Supprimer';
            deleteBtn.onclick = () => supprimerTodo(todo.id);

            div.appendChild(checkbox);
            div.appendChild(text);
            div.appendChild(deleteBtn);

            return div;
        }

        function ajouterTodo() {
            const input = document.getElementById('todoInput');
            const text = input.value.trim();

            if (text) {
                const newTodo = {
                    id: Date.now(),
                    text: text,
                    completed: false
                };

                todos.push(newTodo);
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

        function supprimerTodo(id) {
            todos = todos.filter(todo => todo.id !== id);
            renderTodos();
        }

        function afficherStats() {
            const total = todos.length;
            const completed = todos.filter(todo => todo.completed).length;
            const pending = total - completed;

            const stats = document.getElementById('stats');
            stats.innerHTML = `
                <p>Total: ${total}</p>
                <p>Terminées: ${completed}</p>
                <p>En cours: ${pending}</p>
                <p>Progression: ${total > 0 ? Math.round((completed / total) * 100) : 0}%</p>
            `;
        }

        // Raccourcis clavier
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Enter' && e.target.id === 'todoInput') {
                ajouterTodo();
            }
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.1

**Objectif :** Créer une calculatrice DOM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Calculatrice DOM</title>
    <style>
        .calculator {
            width: 200px;
            margin: 20px auto;
            padding: 20px;
            border: 1px solid #ccc;
        }
        .display {
            width: 100%;
            height: 40px;
            margin-bottom: 10px;
            text-align: right;
            font-size: 18px;
            padding: 5px;
        }
        .buttons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 5px; }
        .btn { padding: 10px; font-size: 16px; cursor: pointer; }
        .operator { background: #f0f0f0; }
        .equals { background: #007bff; color: white; }
    </style>
</head>
<body>
    <div class="calculator">
        <input type="text" class="display" id="display" readonly>
        <div class="buttons">
            <button class="btn" onclick="appendNumber('7')">7</button>
            <button class="btn" onclick="appendNumber('8')">8</button>
            <button class="btn" onclick="appendNumber('9')">9</button>
            <button class="btn operator" onclick="setOperation('/')">/</button>

            <button class="btn" onclick="appendNumber('4')">4</button>
            <button class="btn" onclick="appendNumber('5')">5</button>
            <button class="btn" onclick="appendNumber('6')">6</button>
            <button class="btn operator" onclick="setOperation('*')">×</button>

            <button class="btn" onclick="appendNumber('1')">1</button>
            <button class="btn" onclick="appendNumber('2')">2</button>
            <button class="btn" onclick="appendNumber('3')">3</button>
            <button class="btn operator" onclick="setOperation('-')">-</button>

            <button class="btn" onclick="appendNumber('0')">0</button>
            <button class="btn" onclick="appendNumber('.')">.</button>
            <button class="btn equals" onclick="calculate()">=</button>
            <button class="btn operator" onclick="setOperation('+')">+</button>
        </div>
        <button class="btn" onclick="clearDisplay()" style="width: 100%; margin-top: 10px;">C</button>
    </div>

    <script>
        let currentNumber = '';
        let previousNumber = '';
        let operation = '';

        function appendNumber(number) {
            // Votre code ici
        }

        function setOperation(op) {
            // Votre code ici
        }

        function calculate() {
            // Votre code ici
        }

        function clearDisplay() {
            // Votre code ici
        }

        function updateDisplay() {
            const display = document.getElementById('display');
            display.value = currentNumber || '0';
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.2

**Objectif :** Système de notifications

```javascript
// Créer un système de notifications
class NotificationSystem {
    constructor() {
        this.container = this.createContainer();
        document.body.appendChild(this.container);
    }

    createContainer() {
        const div = document.createElement('div');
        div.style.cssText = `
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            max-width: 300px;
        `;
        return div;
    }

    show(message, type = 'info', duration = 3000) {
        const notification = document.createElement('div');
        notification.className = `notification notification-${type}`;
        notification.style.cssText = `
            padding: 15px;
            margin-bottom: 10px;
            border-radius: 5px;
            color: white;
            opacity: 0;
            transform: translateX(100%);
            transition: all 0.3s ease;
        `;

        // Couleurs selon le type
        const colors = {
            success: '#28a745',
            error: '#dc3545',
            warning: '#ffc107',
            info: '#17a2b8'
        };
        notification.style.backgroundColor = colors[type] || colors.info;
        notification.textContent = message;

        this.container.appendChild(notification);

        // Animation d'entrée
        setTimeout(() => {
            notification.style.opacity = '1';
            notification.style.transform = 'translateX(0)';
        }, 10);

        // Fermeture automatique
        setTimeout(() => {
            notification.style.opacity = '0';
            notification.style.transform = 'translateX(100%)';
            setTimeout(() => {
                if (notification.parentNode) {
                    notification.parentNode.removeChild(notification);
                }
            }, 300);
        }, duration);

        return notification;
    }

    success(message) { return this.show(message, 'success'); }
    error(message) { return this.show(message, 'error'); }
    warning(message) { return this.show(message, 'warning'); }
    info(message) { return this.show(message, 'info'); }
}

// Utilisation
const notifications = new NotificationSystem();
notifications.success('Opération réussie !');
notifications.error('Erreur lors du traitement');
```

### ✅ Bonnes pratiques JavaScript-DOM

#### ✓ **Attendre le DOM**
```javascript
// ✅ Correct
document.addEventListener('DOMContentLoaded', init);

// ✅ Alternative moderne
if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
} else {
    init();
}
```

#### ✓ **Utiliser des références en cache**
```javascript
// ✅ Efficace
const elements = {
    container: document.getElementById('container'),
    button: document.querySelector('.btn'),
    items: document.querySelectorAll('.item')
};

// ✅ Éviter les requêtes répétées
function updateItems() {
    elements.items.forEach(item => {
        item.classList.add('updated');
    });
}
```

#### ✓ **Gestion d'erreurs**
```javascript
// ✅ Sécurisé
function safeQuery(selector) {
    const element = document.querySelector(selector);
    if (!element) {
        console.warn(`Élément non trouvé: ${selector}`);
        return null;
    }
    return element;
}
```

### 🔬 Exemple avancé : DOM Event System

```javascript
// Système d'événements customisé
class DOMEventSystem {
    constructor() {
        this.events = new Map();
    }

    on(eventType, selector, handler) {
        const event = {
            selector,
            handler,
            delegated: false
        };

        if (!this.events.has(eventType)) {
            this.events.set(eventType, []);
            // Attacher l'événement au document
            document.addEventListener(eventType, this.handle.bind(this), true);
        }

        this.events.get(eventType).push(event);
    }

    handle(event) {
        const events = this.events.get(event.type) || [];

        for (const eventConfig of events) {
            if (eventConfig.delegated) continue;

            let target = event.target;
            while (target && target !== document) {
                if (target.matches && target.matches(eventConfig.selector)) {
                    eventConfig.handler.call(target, event);
                    break;
                }
                target = target.parentNode;
            }
        }
    }

    delegate(eventType, selector, handler) {
        // Version déléguée pour les événements futurs
        this.on(eventType, selector, handler);
        const event = this.events.get(eventType).find(e => e.selector === selector);
        if (event) event.delegated = true;
    }
}

// Utilisation
const eventSystem = new DOMEventSystem();
eventSystem.on('click', '.btn', function(e) {
    console.log('Bouton cliqué:', this.textContent);
});
eventSystem.delegate('click', '.dynamic-btn', function(e) {
    console.log('Bouton dynamique cliqué');
});
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les principales méthodes de sélection DOM ?
2. Quelle est la différence entre `textContent` et `innerHTML` ?
3. Comment attendre que le DOM soit prêt ?
4. Quelles sont les bonnes pratiques pour les performances ?
5. Comment gérer les erreurs de sélection DOM ?

**Exercice :** Créez une fonction qui vérifie si un élément existe avant de le manipuler.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Sélection** : getElementById, querySelector, getElementsByClassName
- ✅ **Contenu** : textContent (sécurisé), innerHTML (HTML)
- ✅ **Attributs** : setAttribute, classList, dataset
- ✅ **Style** : element.style, getComputedStyle
- ✅ **Structure** : appendChild, insertBefore, remove
- ✅ **Événements** : addEventListener, DOMContentLoaded

**Vocabulaire :**
- **API DOM** : Interface JavaScript-DOM
- **NodeList** : Collection statique d'éléments
- **HTMLCollection** : Collection vivante
- **Reflow** : Recalcul du layout
- **Repaint** : Redessinage des pixels

### 🚀 Prochain chapitre

La [Partie 2](part2-selection/chapitre1-getelement.md) explore en détail les méthodes de sélection et de navigation dans le DOM.

---

**📚 Référence :** [MDN DOM API](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model)
