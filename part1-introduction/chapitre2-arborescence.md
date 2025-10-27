# 📖 Partie 1 : Introduction au DOM

## 🌳 Chapitre 2 : L'arborescence d'un document HTML

### 🎯 Objectifs du chapitre
- Comprendre la structure arborescente du DOM
- Identifier les relations parent-enfant dans le DOM
- Maîtriser la navigation dans l'arborescence
- Utiliser les propriétés de navigation DOM

---

### 🌟 Introduction

Le DOM n'est pas une simple liste d'éléments HTML. C'est une **arborescence hiérarchique** où chaque élément a des relations spécifiques avec les autres. Comprendre cette structure est essentiel pour naviguer efficacement dans le DOM.

### 🏗️ La structure arborescente

#### Analogie : L'arbre généalogique
```
🏛️ document (arrière-grand-parent)
├── 👨‍💼 html (grand-parent)
│   ├── 📋 head (parent)
│   │   ├── 🏷️ title (enfant)
│   │   └── 🔖 meta (enfant)
│   └── 🏠 body (parent)
│       ├── 🏰 header (enfant)
│       ├── 🏛️ main (enfant)
│       │   ├── 🏰 h1 (petit-enfant)
│       │   ├── 📝 p (petit-enfant)
│       │   └── 🏗️ div (petit-enfant)
│       └── 🏠 footer (enfant)
```

#### Structure HTML correspondante
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mon Site</title>
    <meta charset="UTF-8">
</head>
<body>
    <header>
        <h1>Titre Principal</h1>
    </header>
    <main>
        <p>Paragraphe principal</p>
        <div>
            <span>Texte dans un span</span>
        </div>
    </main>
    <footer>
        <p>Pied de page</p>
    </footer>
</body>
</html>
```

### 🔗 Relations dans l'arborescence

#### **Parent - Enfant**
```javascript
// Accès au parent
const span = document.querySelector('span');
console.log(span.parentNode); // <div>
console.log(span.parentElement); // <div>

// Accès aux enfants
const main = document.querySelector('main');
console.log(main.children); // HTMLCollection des enfants directs
console.log(main.childNodes); // NodeList avec tous les nœuds
```

#### **Frères et sœurs (Siblings)**
```javascript
// Navigation entre frères
const h1 = document.querySelector('h1');
console.log(h1.nextSibling); // Nœud suivant (y compris les espaces)
console.log(h1.nextElementSibling); // Élément suivant uniquement
console.log(h1.previousElementSibling); // Élément précédent
```

### 💡 Encadré : Différence NodeList vs HTMLCollection

| Collection | Type | Contenu | Méthodes |
|------------|------|---------|----------|
| **NodeList** | Statique/Dynamique | Tous nœuds (textes, commentaires) | `forEach()`, `item()` |
| **HTMLCollection** | Dynamique | Éléments HTML uniquement | `namedItem()`, `item()` |

### 🧭 Navigation DOM complète

```javascript
// Exemple complet de navigation
const main = document.querySelector('main');

// Descendre dans l'arborescence
console.log(main.firstChild); // Premier nœud enfant
console.log(main.firstElementChild); // Premier élément enfant
console.log(main.lastElementChild); // Dernier élément enfant
console.log(main.children[0]); // Premier enfant par index

// Remonter dans l'arborescence
console.log(main.parentNode); // Parent direct
console.log(main.parentElement); // Parent élément

// Navigation horizontale
console.log(main.nextSibling); // Frère suivant (nœud)
console.log(main.nextElementSibling); // Frère suivant (élément)
console.log(main.previousElementSibling); // Frère précédent
```

### ⚠️ Attention : Espaces et retours à la ligne

```html
<div>
    <p>Paragraphe 1</p>
    <p>Paragraphe 2</p>
</div>
```

**Dans le DOM :**
```javascript
const div = document.querySelector('div');
console.log(div.children.length); // 2 (seulement les <p>)
console.log(div.childNodes.length); // 5 (y compris les espaces)
```

### 🔍 Exploration pratique

```html
<!DOCTYPE html>
<html>
<head>
    <title>Exploration DOM</title>
</head>
<body>
    <header>
        <h1>Mon Site</h1>
        <nav>
            <ul>
                <li><a href="#">Accueil</a></li>
                <li><a href="#">À propos</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <article>
            <h2>Article Principal</h2>
            <p>Contenu de l'article</p>
        </article>
    </main>
</body>
</html>
```

**JavaScript d'exploration :**
```javascript
// Explorer l'arborescence
function explorerArborescence(element, profondeur = 0) {
    const indent = '  '.repeat(profondeur);
    console.log(indent + element.tagName + (element.id ? `#${element.id}` : '') + (element.className ? `.${element.className}` : ''));

    // Parcourir les enfants
    for (let enfant of element.children) {
        explorerArborescence(enfant, profondeur + 1);
    }
}

// Utilisation
explorerArborescence(document.body);
```

### ✅ Bonnes pratiques de navigation

#### ✓ **Utiliser les bonnes propriétés**
```javascript
// ✅ Recommandé
element.children          // Enfants éléments uniquement
element.firstElementChild // Premier enfant élément
element.lastElementChild  // Dernier enfant élément

// ❌ Éviter (moins performant)
element.childNodes        // Inclut les nœuds texte
element.firstChild        // Peut être un nœud texte
```

#### ✓ **Vérifier l'existence des éléments**
```javascript
// ✅ Sécurisé
const suivant = element.nextElementSibling;
if (suivant) {
    // Traiter l'élément suivant
}

// ❌ Dangereux
const suivant2 = element.nextElementSibling;
suivant2.textContent = 'Nouveau texte'; // Erreur si null
```

#### ✓ **Navigation optimisée**
```javascript
// ✅ Efficace : une seule requête DOM
const container = document.querySelector('.container');
const premierEnfant = container.firstElementChild;
const dernierEnfant = container.lastElementChild;

// ❌ Moins efficace : plusieurs requêtes DOM
const enfants = container.children;
const premier = enfants[0];
const dernier = enfants[enfants.length - 1];
```

### 🎯 Exercice pratique 2.1

**Objectif :** Naviguer dans une arborescence DOM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Exercice Navigation</title>
</head>
<body>
    <div class="grand-parent">
        <div class="parent">
            <div class="enfant">Enfant 1</div>
            <div class="enfant">Enfant 2</div>
            <div class="enfant">Enfant 3</div>
        </div>
    </div>

    <script>
        // Exercice : Afficher la structure dans la console
        function afficherStructure(element, profondeur = 0) {
            // Votre code ici
        }

        // Lancer l'exploration
        afficherStructure(document.body);
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.2

**Objectif :** Modifier la structure DOM

1. Sélectionner le premier enfant du parent
2. Changer son contenu
3. Ajouter un nouveau frère
4. Supprimer le dernier enfant

```javascript
// Code à compléter
const parent = document.querySelector('.parent');

// 1. Premier enfant
const premier = parent.____;

// 2. Modifier le contenu
premier.____ = 'Nouveau contenu';

// 3. Ajouter un frère
const nouveauFrere = document.createElement('div');
nouveauFrere.className = 'enfant';
nouveauFrere.textContent = 'Enfant 4';
parent.____(nouveauFrere);

// 4. Supprimer le dernier
const dernier = parent.____;
parent.____(dernier);
```

### 📊 Schéma de l'arborescence DOM

```
document
├── DOCTYPE (document.doctype)
├── html (document.documentElement)
│   ├── head (document.head)
│   │   ├── meta
│   │   ├── title
│   │   └── ...
│   └── body (document.body)
│       ├── header
│       │   ├── h1
│       │   └── nav
│       │       └── ul
│       │           └── li (x2)
│       ├── main
│       │   └── article
│       │       ├── h2
│       │       └── p
│       └── script
```

### 🔬 Exemple avancé : Arbre DOM interactif

```html
<!DOCTYPE html>
<html>
<head>
    <title>Arbre DOM Interactif</title>
    <style>
        .highlight { background-color: yellow; }
        .arbre { font-family: monospace; margin: 20px; }
    </style>
</head>
<body>
    <div class="arbre" id="arbre"></div>
    <button onclick="explorer()">Explorer DOM</button>

    <script>
        function afficherArbre(element, profondeur = 0, target) {
            const indent = '  '.repeat(profondeur);
            const div = document.createElement('div');
            div.textContent = indent + '<' + element.tagName.toLowerCase() + '>';

            if (element.id) div.textContent += ` id="${element.id}"`;
            if (element.className) div.textContent += ` class="${element.className}"`;

            div.onclick = () => {
                // Supprimer highlight précédent
                document.querySelectorAll('.highlight').forEach(el => {
                    el.classList.remove('highlight');
                });
                // Highlight actuel
                element.classList.add('highlight');
            };

            target.appendChild(div);

            for (let enfant of element.children) {
                afficherArbre(enfant, profondeur + 1, target);
            }
        }

        function explorer() {
            const arbre = document.getElementById('arbre');
            arbre.innerHTML = '';
            afficherArbre(document.body, 0, arbre);
        }

        // Exploration automatique au chargement
        document.addEventListener('DOMContentLoaded', explorer);
    </script>
</body>
</html>
```

### 📝 Évaluation du chapitre

**Questions :**
1. Qu'est-ce qu'une arborescence DOM ?
2. Quelle est la différence entre `children` et `childNodes` ?
3. Comment accéder au parent d'un élément ?
4. Quelle propriété utilise-t-on pour naviguer vers le frère suivant ?
5. Pourquoi faut-il être prudent avec les espaces dans le DOM ?

**Exercice :** Créez une fonction qui compte le nombre total d'éléments dans une arborescence DOM.

### 🔄 Résumé du chapitre

**Points clés à retenir :**
- ✅ Le DOM est une structure arborescente hiérarchique
- ✅ Chaque élément a des relations parent-enfant et frères-sœurs
- ✅ `children` vs `childNodes` : éléments uniquement vs tous nœuds
- ✅ Navigation : `firstElementChild`, `lastElementChild`, `nextElementSibling`
- ✅ Les espaces texte sont des nœuds dans le DOM

**Vocabulaire :**
- **Arborescence** : Structure hiérarchique du DOM
- **Parent** : Élément contenant d'autres éléments
- **Enfant** : Élément contenu dans un parent
- **Frère/Sœur** : Éléments au même niveau
- **Racine** : `document` - point de départ du DOM

### 🚀 Prochain chapitre

Le [Chapitre 3](chapitre3-noeuds.md) explore en détail les différents types de nœuds et leurs propriétés spécifiques.

---

**📚 Référence :** [MDN DOM Navigation](https://developer.mozilla.org/fr/docs/Web/API/Node)
