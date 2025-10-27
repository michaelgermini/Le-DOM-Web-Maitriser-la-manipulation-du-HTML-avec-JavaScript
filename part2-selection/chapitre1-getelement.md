# 📖 Partie 2 : Sélection et navigation dans le DOM

## 🎯 Chapitre 1 : getElementById, getElementsByClassName, querySelector

### 🎯 Objectifs du chapitre
- Maîtriser les méthodes de sélection par ID
- Utiliser les sélections par classe et nom de balise
- Comprendre les sélecteurs CSS avec querySelector
- Optimiser les performances de sélection
- Gérer les cas d'erreur

---

### 🌟 Introduction

La sélection d'éléments DOM est la première étape de toute manipulation. JavaScript offre plusieurs méthodes, chacune avec ses avantages et inconvénients. Le choix de la bonne méthode peut considérablement impacter les performances de votre application.

### 🏷️ Sélection par ID : `getElementById()`

#### **La méthode la plus rapide**
```javascript
// ✅ Rapide et direct
const element = document.getElementById('monId');

// ✅ Utilisation typique
const header = document.getElementById('main-header');
const sidebar = document.getElementById('sidebar');
const footer = document.getElementById('footer');
```

#### **Caractéristiques importantes :**
- **Performance** : Très rapide (accès direct par hash)
- **Retour** : Un seul élément ou `null`
- **Spécificité** : Doit être unique dans le document
- **Support** : Internet Explorer 6+

#### **Cas d'usage optimaux :**
```html
<div id="main-content">Contenu principal</div>
<div id="user-profile">Profil utilisateur</div>
<div id="shopping-cart">Panier</div>
```

```javascript
// ✅ Parfait pour ces cas
const mainContent = document.getElementById('main-content');
const userProfile = document.getElementById('user-profile');
const shoppingCart = document.getElementById('shopping-cart');
```

### 🔍 Sélection par classe : `getElementsByClassName()`

#### **Collection vivante d'éléments**
```javascript
// ✅ Collection mise à jour automatiquement
const buttons = document.getElementsByClassName('btn');
const cards = document.getElementsByClassName('card');
const items = document.getElementsByClassName('item');

// ✅ Classes multiples
const activeButtons = document.getElementsByClassName('btn active');
```

#### **Caractéristiques :**
- **Performance** : Rapide
- **Retour** : HTMLCollection vivante
- **Mise à jour** : Se met à jour si des éléments sont ajoutés/supprimés
- **Itération** : Boucle for...of ou indices

#### **Exemple complet :**
```html
<div class="product-card featured">
    <h3 class="product-title">Ordinateur</h3>
    <button class="btn buy-btn">Acheter</button>
</div>
<div class="product-card">
    <h3 class="product-title">Clavier</h3>
    <button class="btn buy-btn">Acheter</button>
</div>
```

```javascript
// Sélection et manipulation
const productCards = document.getElementsByClassName('product-card');
const buyButtons = document.getElementsByClassName('buy-btn');

// Modifier tous les boutons
for (let button of buyButtons) {
    button.textContent = 'Ajouter au panier';
    button.classList.add('cart-btn');
}

// Vérifier la collection vivante
console.log('Buttons initiaux:', buyButtons.length);

// Ajouter un nouveau bouton
const newButton = document.createElement('button');
newButton.className = 'btn buy-btn';
newButton.textContent = 'Nouveau produit';
document.body.appendChild(newButton);

console.log('Buttons après ajout:', buyButtons.length); // Augmente automatiquement !
```

### 🏷️ Sélection par nom de balise : `getElementsByTagName()`

#### **Collection par type d'élément**
```javascript
// ✅ Tous les éléments d'un type
const paragraphs = document.getElementsByTagName('p');
const divs = document.getElementsByTagName('div');
const images = document.getElementsByTagName('img');

// ✅ Spécifique à une section
const headerDivs = document.getElementById('header').getElementsByTagName('div');
```

#### **Cas d'usage :**
```javascript
// ✅ Gestion de formulaires
const inputs = document.getElementsByTagName('input');
const selects = document.getElementsByTagName('select');
const textareas = document.getElementsByTagName('textarea');

// ✅ Manipulation de médias
const images = document.getElementsByTagName('img');
const videos = document.getElementsByTagName('video');

// ✅ Gestion de tableaux
const tables = document.getElementsByTagName('table');
const rows = document.getElementsByTagName('tr');
```

### 🎨 Sélecteurs CSS : `querySelector()` et `querySelectorAll()`

#### **querySelector() - Premier élément**
```javascript
// ✅ Sélecteurs CSS standards
const firstButton = document.querySelector('.btn');
const header = document.querySelector('#header');
const firstParagraph = document.querySelector('p');

// ✅ Sélecteurs complexes
const firstChild = document.querySelector('div > p:first-child');
const lastItem = document.querySelector('ul li:last-child');
const specificButton = document.querySelector('form .btn-primary');
const nestedElement = document.querySelector('.container .card .title');
```

#### **querySelectorAll() - Tous les éléments**
```javascript
// ✅ NodeList statique (ne se met pas à jour)
const allButtons = document.querySelectorAll('.btn');
const allCards = document.querySelectorAll('.card');
const allItems = document.querySelectorAll('.item');

// ✅ Itération avec forEach
allButtons.forEach(button => {
    button.style.backgroundColor = 'blue';
});

// ✅ Conversion en Array si nécessaire
const buttonArray = Array.from(allButtons);
const activeButtons = buttonArray.filter(btn => btn.classList.contains('active'));
```

### 💡 Encadré : Performance des sélecteurs

| Méthode | Performance | Type de retour | Vivant | Complexité |
|---------|-------------|----------------|---------|------------|
| **getElementById** | ⭐⭐⭐⭐⭐ | Element | ❌ | O(1) |
| **getElementsByClassName** | ⭐⭐⭐⭐ | HTMLCollection | ✅ | O(n) |
| **getElementsByTagName** | ⭐⭐⭐⭐ | HTMLCollection | ✅ | O(n) |
| **querySelector** | ⭐⭐⭐ | Element | ❌ | O(n) |
| **querySelectorAll** | ⭐⭐ | NodeList | ❌ | O(n) |

### ⚠️ Attention : Collections vivantes vs statiques

#### **Collections vivantes (HTMLCollection)**
```javascript
// ✅ Se met à jour automatiquement
const paragraphs = document.getElementsByTagName('p');

console.log('Initial:', paragraphs.length); // 3

// Ajouter un paragraphe
const newP = document.createElement('p');
newP.textContent = 'Nouveau paragraphe';
document.body.appendChild(newP);

console.log('Après ajout:', paragraphs.length); // 4 (mis à jour !)
```

#### **Collections statiques (NodeList)**
```javascript
// ❌ Ne se met pas à jour
const paragraphs = document.querySelectorAll('p');

console.log('Initial:', paragraphs.length); // 3

// Ajouter un paragraphe
const newP = document.createElement('p');
newP.textContent = 'Nouveau paragraphe';
document.body.appendChild(newP);

console.log('Après ajout:', paragraphs.length); // 3 (inchangé !)
```

### 🔬 Exemple pratique : Comparaison des méthodes

```html
<!DOCTYPE html>
<html>
<head>
    <title>Comparaison des sélecteurs</title>
    <style>
        .benchmark { font-family: monospace; padding: 10px; }
        .result { margin: 5px 0; padding: 5px; border-left: 3px solid #007bff; }
        .time { color: #666; font-size: 0.9em; }
    </style>
</head>
<body>
    <h1>Test de performance des sélecteurs</h1>

    <div id="test-container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
        <!-- ... 1000 items supplémentaires -->
    </div>

    <button onclick="runBenchmarks()">Lancer les tests</button>
    <div id="results" class="benchmark"></div>

    <script>
        // Générer plus d'éléments pour le test
        function generateTestData() {
            const container = document.getElementById('test-container');
            for (let i = 4; i <= 1000; i++) {
                const div = document.createElement('div');
                div.className = 'item';
                div.textContent = `Item ${i}`;
                container.appendChild(div);
            }
        }

        generateTestData();

        function runBenchmarks() {
            const results = document.getElementById('results');
            results.innerHTML = '';

            // Test 1: getElementById
            timeTest('getElementById', () => {
                return document.getElementById('test-container');
            });

            // Test 2: getElementsByClassName
            timeTest('getElementsByClassName', () => {
                return document.getElementsByClassName('item');
            });

            // Test 3: getElementsByTagName
            timeTest('getElementsByTagName', () => {
                return document.getElementsByTagName('div');
            });

            // Test 4: querySelector
            timeTest('querySelector', () => {
                return document.querySelector('.item');
            });

            // Test 5: querySelectorAll
            timeTest('querySelectorAll', () => {
                return document.querySelectorAll('.item');
            });
        }

        function timeTest(name, testFunction) {
            const iterations = 10000;
            const start = performance.now();

            for (let i = 0; i < iterations; i++) {
                testFunction();
            }

            const end = performance.now();
            const avgTime = (end - start) / iterations;

            const result = document.createElement('div');
            result.className = 'result';
            result.innerHTML = `
                <strong>${name}</strong>: ${avgTime.toFixed(4)}ms
                <span class="time">(${iterations} itérations)</span>
            `;
            document.getElementById('results').appendChild(result);
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.1

**Objectif :** Créer un sélecteur intelligent

```javascript
// Fonction de sélection avec fallback
function smartSelect(selector) {
    // Si c'est un ID
    if (selector.startsWith('#')) {
        return document.getElementById(selector.slice(1));
    }

    // Si c'est une classe
    if (selector.startsWith('.')) {
        const elements = document.getElementsByClassName(selector.slice(1));
        return elements.length === 1 ? elements[0] : elements;
    }

    // Si c'est une balise
    if (/^[a-zA-Z][a-zA-Z0-9]*$/.test(selector)) {
        const elements = document.getElementsByTagName(selector);
        return elements.length === 1 ? elements[0] : elements;
    }

    // Sinon, utiliser querySelector
    return document.querySelector(selector);
}

// Tests
console.log(smartSelect('#header'));        // getElementById
console.log(smartSelect('.btn'));           // getElementsByClassName
console.log(smartSelect('div'));            // getElementsByTagName
console.log(smartSelect('div > p'));        // querySelector
```

### 🎯 Exercice pratique 2.2

**Objectif :** Système de recherche DOM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Recherche DOM</title>
    <style>
        .search-container { margin: 20px; }
        .search-input { padding: 8px; width: 300px; }
        .search-btn { padding: 8px 16px; margin-left: 10px; }
        .results { margin-top: 20px; border: 1px solid #ccc; max-height: 300px; overflow-y: auto; }
        .result-item { padding: 10px; border-bottom: 1px solid #eee; cursor: pointer; }
        .result-item:hover { background-color: #f8f9fa; }
        .highlight { background-color: yellow; }
    </style>
</head>
<body>
    <div class="search-container">
        <h2>Recherche dans le DOM</h2>
        <input type="text" class="search-input" placeholder="Sélecteur CSS...">
        <button class="search-btn" onclick="searchDOM()">Rechercher</button>
        <button onclick="clearResults()">Effacer</button>

        <div class="results" id="results"></div>
    </div>

    <!-- Contenu de test -->
    <div class="content">
        <div class="section">
            <h3>Section 1</h3>
            <p class="description">Paragraphe de description</p>
            <button class="btn primary">Bouton principal</button>
        </div>
        <div class="section">
            <h3>Section 2</h3>
            <p class="description">Autre paragraphe</p>
            <button class="btn secondary">Bouton secondaire</button>
        </div>
    </div>

    <script>
        function searchDOM() {
            const input = document.querySelector('.search-input');
            const selector = input.value.trim();
            const results = document.getElementById('results');

            if (!selector) {
                alert('Veuillez entrer un sélecteur');
                return;
            }

            results.innerHTML = '';

            try {
                // Test querySelector
                const elements = document.querySelectorAll(selector);
                displayResults(elements, selector, 'querySelectorAll');

                // Test getElementsByClassName si c'est une classe
                if (selector.startsWith('.')) {
                    const classElements = document.getElementsByClassName(selector.slice(1));
                    displayResults(Array.from(classElements), selector, 'getElementsByClassName');
                }

                // Test getElementsByTagName si c'est une balise
                if (/^[a-zA-Z][a-zA-Z0-9]*$/.test(selector)) {
                    const tagElements = document.getElementsByTagName(selector);
                    displayResults(Array.from(tagElements), selector, 'getElementsByTagName');
                }

            } catch (error) {
                results.innerHTML = `<div class="result-item error">Erreur: ${error.message}</div>`;
            }
        }

        function displayResults(elements, selector, method) {
            const results = document.getElementById('results');

            const methodResult = document.createElement('div');
            methodResult.className = 'result-item method-result';
            methodResult.innerHTML = `<strong>${method}</strong> pour "${selector}": ${elements.length} résultat(s)`;
            results.appendChild(methodResult);

            elements.forEach((element, index) => {
                const resultItem = document.createElement('div');
                resultItem.className = 'result-item';
                resultItem.innerHTML = `
                    <strong>${index + 1}.</strong> &lt;${element.tagName.toLowerCase()}&gt;
                    ${element.className ? ` class="${element.className}"` : ''}
                    ${element.id ? ` id="${element.id}"` : ''}
                    ${element.textContent ? `<br><small>${element.textContent.slice(0, 50)}...</small>` : ''}
                `;

                resultItem.onclick = () => {
                    // Supprimer les highlights précédents
                    document.querySelectorAll('.highlight').forEach(el => {
                        el.classList.remove('highlight');
                    });

                    // Highlight l'élément sélectionné
                    element.classList.add('highlight');
                    element.scrollIntoView({ behavior: 'smooth' });
                };

                results.appendChild(resultItem);
            });
        }

        function clearResults() {
            document.getElementById('results').innerHTML = '';
            document.querySelector('.search-input').value = '';

            // Supprimer les highlights
            document.querySelectorAll('.highlight').forEach(el => {
                el.classList.remove('highlight');
            });
        }
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques de sélection

#### ✓ **Utiliser l'ID pour les éléments uniques**
```javascript
// ✅ Excellent pour les éléments principaux
const header = document.getElementById('main-header');
const sidebar = document.getElementById('sidebar');
const footer = document.getElementById('footer');
```

#### ✓ **Préférer les classes aux balises**
```javascript
// ✅ Mieux que getElementsByTagName
const buttons = document.getElementsByClassName('button');
const cards = document.getElementsByClassName('card');

// ❌ Moins spécifique
const divs = document.getElementsByTagName('div');
```

#### ✓ **Cacher les références DOM**
```javascript
// ✅ Cache des références
const DOM = {
    container: document.getElementById('container'),
    buttons: document.getElementsByClassName('btn'),
    forms: document.querySelectorAll('form')
};

// ✅ Utilisation
DOM.buttons.forEach(btn => btn.classList.add('active'));
```

#### ✓ **Vérifier l'existence**
```javascript
// ✅ Sécurisé
const element = document.getElementById('monElement');
if (element) {
    element.textContent = 'Trouvé !';
} else {
    console.warn('Élément non trouvé');
}
```

### 📊 Comparaison des méthodes de sélection

| Critère | getElementById | getElementsByClassName | getElementsByTagName | querySelector | querySelectorAll |
|---------|----------------|------------------------|----------------------|---------------|------------------|
| **Performance** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Précision** | ID unique | Classes | Balises | CSS complet | CSS complet |
| **Type retour** | Element | HTMLCollection | HTMLCollection | Element | NodeList |
| **Vivante** | ❌ | ✅ | ✅ | ❌ | ❌ |
| **Complexité** | O(1) | O(n) | O(n) | O(n) | O(n) |

### 🎓 Exercice avancé : Sélecteur polyvalent

```javascript
// Créer une fonction de sélection avancée
class DOMSelector {
    constructor(context = document) {
        this.context = context;
    }

    // Sélection unique
    select(selector) {
        // ID
        if (selector.startsWith('#')) {
            return this.context.getElementById(selector.slice(1));
        }

        // Classe unique
        if (selector.startsWith('.')) {
            const elements = this.context.getElementsByClassName(selector.slice(1));
            return elements.length === 1 ? elements[0] : elements;
        }

        // Balise unique
        if (/^[a-zA-Z][a-zA-Z0-9]*$/.test(selector)) {
            const elements = this.context.getElementsByTagName(selector);
            return elements.length === 1 ? elements[0] : elements;
        }

        // CSS
        return this.context.querySelector(selector);
    }

    // Sélection multiple
    selectAll(selector) {
        // Classe
        if (selector.startsWith('.')) {
            return this.context.getElementsByClassName(selector.slice(1));
        }

        // Balise
        if (/^[a-zA-Z][a-zA-Z0-9]*$/.test(selector)) {
            return this.context.getElementsByTagName(selector);
        }

        // CSS
        return this.context.querySelectorAll(selector);
    }

    // Recherche dans un contexte spécifique
    find(selector) {
        return new DOMSelector(this.select(selector));
    }
}

// Utilisation
const selector = new DOMSelector();
const header = selector.select('#header');
const buttons = selector.selectAll('.btn');
const nestedSelector = selector.find('.container');
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelle est la méthode de sélection la plus rapide ?
2. Quelle est la différence entre HTMLCollection et NodeList ?
3. Quand utiliser querySelector au lieu de getElementsByClassName ?
4. Comment vérifier si un élément existe avant de le manipuler ?
5. Quelles sont les bonnes pratiques de performance ?

**Exercice :** Comparez les performances des différentes méthodes de sélection avec 1000 éléments.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **getElementById** : Ultra-rapide pour les IDs uniques
- ✅ **getElementsByClassName** : Rapide, collection vivante
- ✅ **getElementsByTagName** : Par type d'élément, collection vivante
- ✅ **querySelector** : CSS moderne, premier élément
- ✅ **querySelectorAll** : CSS moderne, collection statique
- ✅ **Performance** : ID > Classe/Balise > querySelector

**Vocabulaire :**
- **HTMLCollection** : Collection vivante d'éléments
- **NodeList** : Collection statique d'éléments
- **Sélecteur CSS** : Expression pour cibler des éléments
- **Contexte** : Élément dans lequel chercher
- **Spécificité** : Priorité des sélecteurs

### 🚀 Prochain chapitre

Le [Chapitre 2](chapitre2-navigation.md) explore la navigation dans l'arborescence DOM (parent, enfants, frères).

---

**📚 Référence :** [MDN Element Selection](https://developer.mozilla.org/fr/docs/Web/API/Document)
