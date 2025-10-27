# 📖 Partie 1 : Introduction au DOM

## 🔗 Chapitre 3 : Les nœuds, éléments et attributs

### 🎯 Objectifs du chapitre
- Distinguer les différents types de nœuds DOM
- Maîtriser les propriétés des éléments
- Manipuler les attributs HTML
- Comprendre la hiérarchie des objets DOM

---

### 🌟 Introduction

Le DOM est composé de différents types d'objets : des nœuds, des éléments, des attributs, et bien d'autres. Comprendre ces distinctions est crucial pour manipuler efficacement le DOM et éviter les erreurs courantes.

### 🏗️ Hiérarchie des objets DOM

```
Object (base de tout)
├── Node (nœud générique)
│   ├── Document (document complet)
│   ├── Element (élément HTML)
│   │   ├── HTMLElement (éléments HTML standards)
│   │   │   ├── HTMLDivElement (<div>)
│   │   │   ├── HTMLParagraphElement (<p>)
│   │   │   └── ...
│   │   └── SVGElement (éléments SVG)
│   ├── Text (nœud texte)
│   ├── Comment (commentaire)
│   └── ...
└── ...
```

### 📦 Les types de nœuds

#### **1. Nœud Document**
```javascript
console.log(document.nodeType); // 9
console.log(document.constructor.name); // HTMLDocument
```

**Propriétés importantes :**
- `document.documentElement` → `<html>`
- `document.head` → `<head>`
- `document.body` → `<body>`
- `document.title` → Titre de la page

#### **2. Nœud Element**
```javascript
const div = document.createElement('div');
console.log(div.nodeType); // 1
console.log(div.tagName); // DIV
```

**Propriétés des éléments :**
```javascript
// Identité
element.tagName      // "DIV"
element.nodeName     // "DIV"

// Position dans l'arbre
element.parentNode   // Parent
element.children     // Enfants
element.nextSibling  // Frère suivant

// Attributs
element.id           // ID de l'élément
element.className    // Classes CSS
element.attributes   // Tous les attributs
```

#### **3. Nœud Text**
```javascript
const textNode = document.createTextNode('Hello World');
console.log(textNode.nodeType); // 3
console.log(textNode.nodeName); // #text
console.log(textNode.textContent); // "Hello World"
```

#### **4. Nœud Comment**
```javascript
const comment = document.createComment('Ceci est un commentaire');
console.log(comment.nodeType); // 8
console.log(comment.nodeName); // #comment
```

### 💡 Encadré : Node Types Constants

```javascript
// Types de nœuds (constantes)
Node.ELEMENT_NODE                // 1
Node.TEXT_NODE                   // 3
Node.COMMENT_NODE                // 8
Node.DOCUMENT_NODE               // 9
Node.DOCUMENT_TYPE_NODE          // 10
Node.DOCUMENT_FRAGMENT_NODE      // 11
```

### 🔧 Manipulation des nœuds

#### **Création de nœuds**
```javascript
// Créer des éléments
const div = document.createElement('div');
const p = document.createElement('p');
const text = document.createTextNode('Contenu texte');
const comment = document.createComment('Commentaire');

// Créer un fragment (optimisé)
const fragment = document.createDocumentFragment();
```

#### **Insertion de nœuds**
```javascript
// Ajouter au DOM
parent.appendChild(nouveauEnfant);
parent.insertBefore(nouveauEnfant, reference);

// Ajouter plusieurs enfants
parent.append(...enfantsArray);
parent.append('texte', element, 'autre texte');
```

#### **Suppression de nœuds**
```javascript
// Supprimer un enfant
parent.removeChild(enfant);

// Supprimer l'élément lui-même
element.remove();

// Vider un élément
element.innerHTML = '';
element.textContent = '';
```

### 🏷️ Manipulation des attributs

#### **Accès aux attributs**
```javascript
// Méthodes génériques
element.getAttribute('class');
element.setAttribute('id', 'monId');
element.removeAttribute('title');

// Propriétés directes (quand possible)
element.id = 'monId';
element.className = 'maClasse';
element.title = 'Mon titre';

// Vérifier l'existence
element.hasAttribute('data-value');
```

#### **Attributs spéciaux**
```javascript
// Classes CSS
element.classList.add('active');
element.classList.remove('hidden');
element.classList.toggle('visible');
element.classList.contains('active');

// Attributs data-*
element.dataset.userId = '123';
console.log(element.dataset.userId);
```

### ⚠️ Attention : Attributs vs Propriétés

```javascript
// ✅ Correct
const input = document.createElement('input');
input.type = 'text';           // Propriété
input.setAttribute('value', 'défaut'); // Attribut

// ❌ Confusion possible
input.value = 'nouveau';       // Change la valeur visible
input.getAttribute('value');   // Retourne la valeur par défaut
```

### 🔍 Exemple complet : Construction DOM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Construction DOM</title>
    <style>
        .card { border: 1px solid #ccc; padding: 10px; margin: 10px; }
        .highlight { background-color: yellow; }
    </style>
</head>
<body>
    <div id="container"></div>
    <button onclick="construireCarte()">Créer une carte</button>
    <button onclick="modifierCarte()">Modifier</button>

    <script>
        function construireCarte() {
            // Créer la structure
            const card = document.createElement('div');
            card.className = 'card';

            const title = document.createElement('h3');
            title.textContent = 'Titre de la carte';

            const content = document.createElement('p');
            content.textContent = 'Contenu de la carte';

            const button = document.createElement('button');
            button.textContent = 'Cliquez-moi';
            button.onclick = () => card.classList.toggle('highlight');

            // Assembler
            card.appendChild(title);
            card.appendChild(content);
            card.appendChild(button);

            // Ajouter au DOM
            document.getElementById('container').appendChild(card);
        }

        function modifierCarte() {
            const cards = document.querySelectorAll('.card');
            cards.forEach(card => {
                // Modifier les attributs
                card.setAttribute('data-modified', 'true');

                // Changer le style
                card.style.borderColor = 'blue';

                // Modifier le contenu
                const title = card.querySelector('h3');
                if (title) {
                    title.textContent = 'Titre modifié !';
                }
            });
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.1

**Objectif :** Analyser les types de nœuds

```html
<!DOCTYPE html>
<html>
<head>
    <title>Analyse des nœuds</title>
</head>
<body>
    <div id="test">
        <!-- Commentaire -->
        <p>Paragraphe</p>
        Texte entre les éléments
        <span>Span</span>
    </div>

    <script>
        const div = document.getElementById('test');

        // Analyser tous les nœuds enfants
        function analyserNoeuds(element) {
            console.log(`=== Analyse de ${element.tagName} ===`);

            for (let i = 0; i < element.childNodes.length; i++) {
                const node = element.childNodes[i];
                console.log(`Nœud ${i}:`, {
                    type: node.nodeType,
                    name: node.nodeName,
                    value: node.textContent?.trim() || node.nodeValue
                });
            }
        }

        analyserNoeuds(div);
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.2

**Objectif :** Construire une liste dynamique

```javascript
// Créer une liste de courses
function creerListeCourses(items) {
    const ul = document.createElement('ul');

    items.forEach(item => {
        const li = document.createElement('li');
        li.textContent = item.nom;
        li.className = item.achete ? 'achete' : 'a-acheter';

        // Ajouter un attribut data
        li.setAttribute('data-quantite', item.quantite);

        // Bouton pour marquer comme acheté
        const bouton = document.createElement('button');
        bouton.textContent = item.achete ? '✓' : '+';
        bouton.onclick = () => {
            li.classList.toggle('achete');
            bouton.textContent = li.classList.contains('achete') ? '✓' : '+';
        };

        li.appendChild(bouton);
        ul.appendChild(li);
    });

    return ul;
}

// Utilisation
const courses = [
    { nom: 'Pain', quantite: 1, achete: false },
    { nom: 'Lait', quantite: 2, achete: true },
    { nom: 'Œufs', quantite: 6, achete: false }
];

document.body.appendChild(creerListeCourses(courses));
```

### ✅ Bonnes pratiques avec les nœuds

#### ✓ **Utiliser createDocumentFragment pour les performances**
```javascript
// ✅ Efficace
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const div = document.createElement('div');
    div.textContent = `Item ${i}`;
    fragment.appendChild(div);
}
container.appendChild(fragment);

// ❌ Moins efficace (1000 manipulations DOM)
for (let i = 0; i < 1000; i++) {
    const div = document.createElement('div');
    div.textContent = `Item ${i}`;
    container.appendChild(div);
}
```

#### ✓ **Préférer textContent à innerHTML pour le texte**
```javascript
// ✅ Sécurisé
element.textContent = 'Contenu <script>malveillant</script>';

// ❌ Dangereux (exécute le script)
element.innerHTML = 'Contenu <script>malveillant</script>';
```

#### ✓ **Vérifier le type de nœud**
```javascript
// ✅ Sécurisé
if (node.nodeType === Node.ELEMENT_NODE) {
    // Traiter comme élément
} else if (node.nodeType === Node.TEXT_NODE) {
    // Traiter comme texte
}

// ❌ Moins robuste
if (node.tagName) {
    // Suppose que c'est un élément
}
```

### 📊 Tableau des méthodes de manipulation

| Méthode | Description | Exemple |
|---------|-------------|---------|
| **appendChild** | Ajouter un enfant à la fin | `parent.appendChild(child)` |
| **insertBefore** | Insérer avant un élément | `parent.insertBefore(new, ref)` |
| **removeChild** | Supprimer un enfant | `parent.removeChild(child)` |
| **replaceChild** | Remplacer un enfant | `parent.replaceChild(new, old)` |
| **cloneNode** | Cloner un nœud | `node.cloneNode(deep)` |

### 🎓 Exercice avancé : DOM Builder

```javascript
// Créer une fonction de construction DOM
function createElement(tag, attributes = {}, children = []) {
    const element = document.createElement(tag);

    // Ajouter les attributs
    Object.entries(attributes).forEach(([key, value]) => {
        if (key === 'className') {
            element.className = value;
        } else if (key === 'dataset') {
            Object.assign(element.dataset, value);
        } else {
            element.setAttribute(key, value);
        }
    });

    // Ajouter les enfants
    children.forEach(child => {
        if (typeof child === 'string') {
            element.appendChild(document.createTextNode(child));
        } else {
            element.appendChild(child);
        }
    });

    return element;
}

// Utilisation
const card = createElement('div', { className: 'card' }, [
    createElement('h3', {}, ['Titre']),
    createElement('p', {}, ['Description']),
    createElement('button', { onclick: 'alert("click")' }, ['Cliquez'])
]);

document.body.appendChild(card);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les principaux types de nœuds DOM ?
2. Quelle est la différence entre `textContent` et `innerHTML` ?
3. Comment créer un fragment de document ?
4. Quelles sont les bonnes pratiques pour manipuler les attributs ?
5. Pourquoi utiliser `createDocumentFragment` ?

**Exercice :** Écrivez une fonction qui compte le nombre de chaque type de nœud dans un élément.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Node** (type 1-12) : Base de tous les objets DOM
- ✅ **Element** (type 1) : Éléments HTML/SVG avec attributs
- ✅ **Text** (type 3) : Contenu textuel des éléments
- ✅ **Document** (type 9) : Représente le document complet
- ✅ **Attributs** : Propriétés des éléments (id, class, data-*)

**Vocabulaire :**
- **Nœud** : Objet de base du DOM
- **Élément** : Nœud HTML avec balise
- **Attribut** : Propriété d'un élément
- **Fragment** : Conteneur temporaire optimisé
- **textContent** : Contenu textuel pur

### 🚀 Prochain chapitre

Le [Chapitre 4](chapitre4-moteur-rendu.md) explore le rôle du navigateur et du moteur de rendu dans la construction du DOM.

---

**📚 Référence :** [MDN Node Interface](https://developer.mozilla.org/fr/docs/Web/API/Node)
