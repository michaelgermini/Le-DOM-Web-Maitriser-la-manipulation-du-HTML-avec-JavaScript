# 📖 Partie 2 : Sélection et navigation dans le DOM

## 🧭 Chapitre 2 : Parcourir les enfants, parents et frères

### 🎯 Objectifs du chapitre
- Naviguer dans l'arborescence DOM
- Utiliser les propriétés de navigation parent-enfant
- Maîtriser la navigation entre frères
- Comprendre les différences entre les méthodes de navigation
- Optimiser la navigation DOM

---

### 🌟 Introduction

Une fois un élément sélectionné, il faut souvent naviguer dans l'arborescence DOM pour atteindre d'autres éléments. Le DOM offre de nombreuses propriétés pour se déplacer efficacement entre parents, enfants et frères.

### 🏠 Navigation Parent-Enfant

#### **Accès aux parents**
```javascript
// ✅ Parent direct
const child = document.querySelector('.child');
const parent = child.parentNode;        // Nœud parent
const parentElement = child.parentElement; // Élément parent

// ✅ Ancêtres
const grandParent = child.parentNode.parentNode;
const closestContainer = child.closest('.container'); // Ancêtre le plus proche
```

#### **Accès aux enfants**
```javascript
// ✅ Enfants directs (éléments uniquement)
const parent = document.querySelector('.parent');
const children = parent.children;           // HTMLCollection
const firstChild = parent.firstElementChild;    // Premier enfant
const lastChild = parent.lastElementChild;      // Dernier enfant

// ✅ Navigation par index
const secondChild = parent.children[1];
const lastChildIndex = parent.children.length - 1;
```

#### **Différence entre nœuds et éléments**
```javascript
// ❌ Inclut tous les nœuds (textes, commentaires)
const childNodes = parent.childNodes;       // NodeList
const firstNode = parent.firstChild;        // Peut être du texte
const lastNode = parent.lastChild;          // Peut être du texte

// ✅ Éléments uniquement
const elementChildren = parent.children;    // HTMLCollection
const firstElement = parent.firstElementChild; // Élément uniquement
const lastElement = parent.lastElementChild;   // Élément uniquement
```

### 🔗 Navigation entre frères

#### **Frères suivants et précédents**
```javascript
const element = document.querySelector('.middle');

// ✅ Frères éléments (recommandé)
const nextSibling = element.nextElementSibling;     // Frère suivant
const prevSibling = element.previousElementSibling; // Frère précédent

// ❌ Frères nœuds (attention aux espaces)
const nextNode = element.nextSibling;       // Peut être du texte
const prevNode = element.previousSibling;   // Peut être du texte
```

#### **Navigation dans une liste**
```html
<ul class="menu">
    <li class="item">Accueil</li>
    <li class="item active">À propos</li>
    <li class="item">Services</li>
    <li class="item">Contact</li>
</ul>
```

```javascript
// ✅ Navigation dans le menu
const activeItem = document.querySelector('.item.active');
const nextItem = activeItem.nextElementSibling;
const prevItem = activeItem.previousElementSibling;

// ✅ Boucle sur tous les frères suivants
let current = activeItem.nextElementSibling;
while (current) {
    console.log('Frère suivant:', current.textContent);
    current.classList.add('next-item');
    current = current.nextElementSibling;
}

// ✅ Boucle sur tous les frères précédents
current = activeItem.previousElementSibling;
while (current) {
    console.log('Frère précédent:', current.textContent);
    current.classList.add('prev-item');
    current = current.previousElementSibling;
}
```

### 💡 Encadré : Propriétés de navigation

| Propriété | Type | Description | Exemple |
|-----------|------|-------------|---------|
| **parentNode** | Node | Parent nœud | `div.parentNode` |
| **parentElement** | Element | Parent élément | `div.parentElement` |
| **children** | HTMLCollection | Enfants éléments | `div.children` |
| **childNodes** | NodeList | Enfants nœuds | `div.childNodes` |
| **firstElementChild** | Element | Premier enfant | `div.firstElementChild` |
| **lastElementChild** | Element | Dernier enfant | `div.lastElementChild` |
| **nextElementSibling** | Element | Frère suivant | `div.nextElementSibling` |
| **previousElementSibling** | Element | Frère précédent | `div.previousElementSibling` |

### ⚠️ Attention : Espaces et retours à ligne

#### **Le problème des espaces**
```html
<div class="parent">
    <span>Premier</span>
    <span>Deuxième</span>
    <span>Troisième</span>
</div>
```

**DOM réel :**
```
div.parent
├── #text (retour à la ligne + espaces)
├── span (Premier)
├── #text (retour à la ligne + espaces)
├── span (Deuxième)
├── #text (retour à la ligne + espaces)
└── span (Troisième)
```

```javascript
// ❌ Résultat inattendu
const parent = document.querySelector('.parent');
console.log(parent.children.length);        // 3 (correct)
console.log(parent.childNodes.length);       // 7 (avec les espaces)
console.log(parent.firstChild.nodeName);     // #text (pas <span>)
console.log(parent.firstElementChild.textContent); // Premier (correct)
```

#### **Solution : Utiliser les propriétés Element**
```javascript
// ✅ Ignorer les nœuds texte
const firstSpan = parent.firstElementChild;
const lastSpan = parent.lastElementChild;
const secondSpan = firstSpan.nextElementSibling;

// ✅ Parcourir uniquement les éléments
for (let child of parent.children) {
    console.log(child.textContent);
}
```

### 🔍 Exemple pratique : Arbre de navigation

```html
<!DOCTYPE html>
<html>
<head>
    <title>Navigation DOM Interactive</title>
    <style>
        .tree { font-family: monospace; margin: 20px; }
        .node { padding: 5px; cursor: pointer; border: 1px solid transparent; }
        .node:hover { background-color: #f0f0f0; border-color: #ccc; }
        .selected { background-color: yellow; border-color: #007bff; }
        .info { margin: 10px 0; padding: 10px; background: #f8f9fa; border-left: 3px solid #007bff; }
    </style>
</head>
<body>
    <h1>Navigateur DOM</h1>

    <div class="tree" id="tree"></div>

    <div class="info" id="info"></div>

    <!-- Structure de test -->
    <div class="site">
        <header class="header">
            <h1 class="title">Mon Site</h1>
            <nav class="nav">
                <ul class="menu">
                    <li class="item"><a href="#" class="link">Accueil</a></li>
                    <li class="item"><a href="#" class="link">À propos</a></li>
                    <li class="item"><a href="#" class="link">Contact</a></li>
                </ul>
            </nav>
        </header>
        <main class="main">
            <article class="article">
                <h2 class="subtitle">Article principal</h2>
                <p class="content">Contenu de l'article</p>
            </article>
        </main>
    </div>

    <script>
        let selectedElement = null;

        function createTree(element, depth = 0) {
            const tree = document.getElementById('tree');
            const node = document.createElement('div');
            node.className = 'node';
            node.style.marginLeft = (depth * 20) + 'px';

            // Information sur l'élément
            const tag = element.tagName.toLowerCase();
            const classes = element.className ? ` class="${element.className}"` : '';
            const id = element.id ? ` id="${element.id}"` : '';
            const text = element.textContent?.trim().slice(0, 30);

            node.innerHTML = `
                <strong>&lt;${tag}${id}${classes}&gt;</strong>
                ${text ? `<br><small>${text}...</small>` : ''}
            `;

            // Navigation au clic
            node.onclick = (e) => {
                e.stopPropagation();

                // Désélectionner l'ancien
                if (selectedElement) {
                    selectedElement.classList.remove('selected');
                }

                // Sélectionner le nouveau
                selectedElement = node;
                node.classList.add('selected');

                // Afficher les informations
                showElementInfo(element);
            };

            tree.appendChild(node);

            // Ajouter les enfants
            for (let child of element.children) {
                createTree(child, depth + 1);
            }
        }

        function showElementInfo(element) {
            const info = document.getElementById('info');
            const parent = element.parentElement;
            const children = element.children;
            const siblings = getSiblings(element);

            info.innerHTML = `
                <h3>Informations sur l'élément</h3>
                <p><strong>Tag:</strong> ${element.tagName}</p>
                <p><strong>ID:</strong> ${element.id || 'Aucun'}</p>
                <p><strong>Classes:</strong> ${element.className || 'Aucune'}</p>
                <p><strong>Parent:</strong> ${parent ? parent.tagName.toLowerCase() : 'Aucun'}</p>
                <p><strong>Enfants:</strong> ${children.length}</p>
                <p><strong>Frères:</strong> ${siblings.length}</p>
                <p><strong>Contenu:</strong> ${element.textContent?.trim().slice(0, 100)}...</p>

                <h4>Navigation</h4>
                <p><strong>Premier enfant:</strong> ${children[0]?.tagName.toLowerCase() || 'Aucun'}</p>
                <p><strong>Dernier enfant:</strong> ${children[children.length - 1]?.tagName.toLowerCase() || 'Aucun'}</p>
                <p><strong>Frère suivant:</strong> ${element.nextElementSibling?.tagName.toLowerCase() || 'Aucun'}</p>
                <p><strong>Frère précédent:</strong> ${element.previousElementSibling?.tagName.toLowerCase() || 'Aucun'}</p>
            `;
        }

        function getSiblings(element) {
            if (!element.parentElement) return [];
            return Array.from(element.parentElement.children).filter(child => child !== element);
        }

        // Initialiser l'arbre
        document.addEventListener('DOMContentLoaded', () => {
            createTree(document.querySelector('.site'));
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.2.1

**Objectif :** Créer un navigateur DOM

```javascript
// Fonction pour explorer l'arborescence DOM
function exploreDOM(startElement = document.body, maxDepth = 5) {
    function traverse(element, depth = 0) {
        if (depth > maxDepth) return;

        console.log('  '.repeat(depth) + `${element.tagName.toLowerCase()}`, {
            id: element.id,
            classes: element.className,
            children: element.children.length,
            text: element.textContent?.trim().slice(0, 30)
        });

        // Navigation parent-enfant
        if (element.children.length > 0) {
            console.log('  '.repeat(depth + 1) + '└── Enfants:');
            for (let child of element.children) {
                traverse(child, depth + 2);
            }
        }

        // Navigation frères
        if (element.nextElementSibling) {
            console.log('  '.repeat(depth + 1) + '└── Frère suivant:', element.nextElementSibling.tagName.toLowerCase());
        }
    }

    console.log('=== Exploration DOM ===');
    traverse(startElement);
}

// Utilisation
exploreDOM();
```

### 🎯 Exercice pratique 2.2.2

**Objectif :** Système de navigation par breadcrumb

```html
<!DOCTYPE html>
<html>
<head>
    <title>Breadcrumb Navigation</title>
    <style>
        .breadcrumb { padding: 10px; background: #f8f9fa; border-bottom: 1px solid #dee2e6; }
        .breadcrumb a { color: #007bff; text-decoration: none; }
        .breadcrumb a:hover { text-decoration: underline; }
        .separator { margin: 0 5px; color: #6c757d; }
        .current { font-weight: bold; color: #495057; }
    </style>
</head>
<body>
    <div class="breadcrumb" id="breadcrumb"></div>

    <div class="content">
        <div class="section">
            <h2>Section principale</h2>
            <div class="subsection">
                <h3>Sous-section</h3>
                <div class="item">
                    <h4>Item spécifique</h4>
                    <p>Contenu de l'item</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        function generateBreadcrumb(element) {
            const breadcrumb = document.getElementById('breadcrumb');
            const path = [];

            // Construire le chemin
            let current = element;
            while (current && current !== document.body) {
                path.unshift(current);
                current = current.parentElement;
            }

            // Générer le HTML du breadcrumb
            breadcrumb.innerHTML = path.map((el, index) => {
                const isLast = index === path.length - 1;
                const tag = el.tagName.toLowerCase();
                const text = el.textContent?.trim().slice(0, 20) || tag;

                if (isLast) {
                    return `<span class="current">${text}</span>`;
                }

                return `<a href="#" onclick="selectElement(this)" data-element="${getPath(el)}">${text}</a>`;
            }).join('<span class="separator">></span>');
        }

        function getPath(element) {
            // Générer un sélecteur unique pour l'élément
            if (element.id) return `#${element.id}`;
            if (element.className) return `${element.tagName.toLowerCase()}.${element.className.split(' ')[0]}`;
            return element.tagName.toLowerCase();
        }

        function selectElement(link) {
            const path = link.getAttribute('data-element');
            const element = document.querySelector(path);
            if (element) {
                // Scroll vers l'élément
                element.scrollIntoView({ behavior: 'smooth' });

                // Highlight temporaire
                element.style.backgroundColor = 'yellow';
                setTimeout(() => {
                    element.style.backgroundColor = '';
                }, 2000);

                generateBreadcrumb(element);
            }
        }

        // Navigation au clic
        document.addEventListener('click', function(e) {
            let target = e.target;

            // Trouver l'élément le plus proche avec une balise significative
            while (target && target !== document.body) {
                if (['DIV', 'SECTION', 'ARTICLE', 'H1', 'H2', 'H3', 'H4', 'P'].includes(target.tagName)) {
                    generateBreadcrumb(target);
                    break;
                }
                target = target.parentElement;
            }
        });

        // Breadcrumb initial
        document.addEventListener('DOMContentLoaded', () => {
            generateBreadcrumb(document.body);
        });
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques de navigation

#### ✓ **Utiliser les propriétés Element (recommandé)**
```javascript
// ✅ Éléments uniquement
element.children
element.firstElementChild
element.lastElementChild
element.nextElementSibling
element.previousElementSibling

// ❌ Nœuds (attention aux espaces)
element.childNodes
element.firstChild
element.lastChild
element.nextSibling
element.previousSibling
```

#### ✓ **Vérifier l'existence avant navigation**
```javascript
// ✅ Sécurisé
const nextElement = element.nextElementSibling;
if (nextElement) {
    nextElement.classList.add('next');
}

// ✅ Navigation conditionnelle
let current = element.firstElementChild;
while (current) {
    console.log(current.textContent);
    current = current.nextElementSibling;
}
```

#### ✓ **Utiliser closest() pour les ancêtres**
```javascript
// ✅ Ancêtre le plus proche
const container = element.closest('.container');
const form = element.closest('form');
const modal = element.closest('.modal');

// ✅ Plus efficace que la navigation manuelle
// const grandParent = element.parentElement.parentElement.parentElement;
```

#### ✓ **Optimiser les boucles de navigation**
```javascript
// ✅ Efficace : une seule collection
const children = parent.children;
for (let i = 0; i < children.length; i++) {
    children[i].classList.add('item');
}

// ❌ Moins efficace : requêtes répétées
for (let child of parent.children) {
    child.classList.add('item');
}
```

### 🔬 Navigation avancée : Arbres DOM

#### **Parcours en profondeur (Depth-First)**
```javascript
function traverseDepthFirst(element, callback) {
    callback(element);

    for (let child of element.children) {
        traverseDepthFirst(child, callback);
    }
}

// Utilisation
traverseDepthFirst(document.body, (element) => {
    console.log(element.tagName);
});
```

#### **Parcours en largeur (Breadth-First)**
```javascript
function traverseBreadthFirst(element, callback) {
    const queue = [element];

    while (queue.length > 0) {
        const current = queue.shift();
        callback(current);

        for (let child of current.children) {
            queue.push(child);
        }
    }
}

// Utilisation
traverseBreadthFirst(document.body, (element) => {
    console.log(element.tagName);
});
```

### 📊 Performance de navigation

| Opération | Performance | Description |
|-----------|-------------|-------------|
| **children** | ⭐⭐⭐⭐⭐ | Accès direct |
| **firstElementChild** | ⭐⭐⭐⭐⭐ | Accès direct |
| **nextElementSibling** | ⭐⭐⭐⭐⭐ | Accès direct |
| **parentElement** | ⭐⭐⭐⭐⭐ | Accès direct |
| **closest()** | ⭐⭐⭐⭐ | Recherche ascendante |
| **childNodes** | ⭐⭐⭐ | Inclut les nœuds texte |
| **querySelector()** | ⭐⭐ | Recherche complète |

### 🎓 Exercice avancé : DOM Tree Walker

```javascript
// Créer un système de parcours DOM avancé
class DOMTreeWalker {
    constructor(root = document.body) {
        this.root = root;
        this.current = root;
        this.path = [];
    }

    // Navigation
    goTo(element) {
        this.current = element;
        this.updatePath();
        return this;
    }

    up() {
        if (this.current.parentElement) {
            this.current = this.current.parentElement;
            this.updatePath();
        }
        return this;
    }

    down(index = 0) {
        if (this.current.children[index]) {
            this.current = this.current.children[index];
            this.updatePath();
        }
        return this;
    }

    next() {
        if (this.current.nextElementSibling) {
            this.current = this.current.nextElementSibling;
            this.updatePath();
        }
        return this;
    }

    previous() {
        if (this.current.previousElementSibling) {
            this.current = this.current.previousElementSibling;
            this.updatePath();
        }
        return this;
    }

    // Recherche
    find(selector) {
        return this.current.querySelector(selector);
    }

    findAll(selector) {
        return this.current.querySelectorAll(selector);
    }

    // Informations
    getInfo() {
        return {
            tag: this.current.tagName,
            id: this.current.id,
            classes: this.current.className,
            children: this.current.children.length,
            parent: this.current.parentElement?.tagName,
            path: this.path.join(' > ')
        };
    }

    updatePath() {
        this.path = [];
        let element = this.current;
        while (element && element !== this.root) {
            this.path.unshift(element.tagName.toLowerCase());
            element = element.parentElement;
        }
    }
}

// Utilisation
const walker = new DOMTreeWalker();
console.log(walker.getInfo()); // Info sur body

walker.down(0).next(); // Aller au premier enfant puis au suivant
console.log(walker.getInfo()); // Info sur le nouvel élément
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelle est la différence entre `children` et `childNodes` ?
2. Comment naviguer vers le parent d'un élément ?
3. Quelles sont les bonnes pratiques pour éviter les espaces texte ?
4. Comment utiliser `closest()` efficacement ?
5. Quelle est la performance relative des différentes méthodes de navigation ?

**Exercice :** Créez une fonction qui compte le nombre total d'éléments descendants d'un élément.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Parent** : `parentNode`, `parentElement`, `closest()`
- ✅ **Enfants** : `children`, `firstElementChild`, `lastElementChild`
- ✅ **Frères** : `nextElementSibling`, `previousElementSibling`
- ✅ **Navigation** : Éviter les nœuds texte avec les propriétés Element
- ✅ **Performance** : Accès direct aux relations élémentaires

**Vocabulaire :**
- **Arborescence** : Structure hiérarchique du DOM
- **Ancêtre** : Parent d'un parent
- **Descendant** : Enfant d'un enfant
- **Frère** : Élément au même niveau
- **Feuille** : Élément sans enfant

### 🚀 Prochain chapitre

Le [Chapitre 3](chapitre3-creation.md) explore la création, insertion et suppression d'éléments dans le DOM.

---

**📚 Référence :** [MDN DOM Navigation](https://developer.mozilla.org/fr/docs/Web/API/Node)
