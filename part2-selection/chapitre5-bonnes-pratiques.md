# 📖 Partie 2 : Sélection et navigation dans le DOM

## ✅ Chapitre 5 : Bonnes pratiques de manipulation du DOM

### 🎯 Objectifs du chapitre
- Appliquer les bonnes pratiques de performance
- Éviter les erreurs courantes
- Optimiser la mémoire et les ressources
- Maintenir la lisibilité du code
- Respecter les standards d'accessibilité

---

### 🌟 Introduction

La manipulation du DOM peut rapidement devenir source de problèmes de performance, de fuites mémoire, et de code difficile à maintenir. Les bonnes pratiques permettent d'écrire du code DOM efficace, maintenable et respectueux des standards.

### ⚡ Optimisation des performances

#### **Minimiser les manipulations DOM**
```javascript
// ❌ Multiple reflows
elements.forEach(element => {
    element.style.width = '100px';
    element.style.height = '100px';
    element.textContent = 'Nouveau texte';
});

// ✅ Regrouper les modifications
elements.forEach(element => {
    element.style.cssText = 'width: 100px; height: 100px;';
    element.textContent = 'Nouveau texte';
});

// ✅ Ou utiliser une classe CSS
elements.forEach(element => {
    element.classList.add('large-text');
});
```

#### **Utiliser DocumentFragment pour les insertions multiples**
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
container.appendChild(listFragment);
```

#### **Éviter les requêtes DOM répétées**
```javascript
// ❌ Requêtes répétées
function updateItems() {
    const items = document.querySelectorAll('.item');
    for (let i = 0; i < items.length; i++) {
        const item = items[i];
        item.style.color = 'blue';
        item.classList.add('updated');
        item.setAttribute('data-updated', 'true');
    }
}

// ✅ Cache des références
function updateItemsOptimized() {
    const items = document.querySelectorAll('.item');
    const updateStyle = { color: 'blue' };

    for (let item of items) {
        Object.assign(item.style, updateStyle);
        item.classList.add('updated');
        item.dataset.updated = 'true';
    }
}
```

### 💾 Gestion de la mémoire

#### **Nettoyer les événements**
```javascript
// ❌ Fuite mémoire potentielle
element.addEventListener('click', function() {
    // Référence circulaire potentielle
});

// ✅ Nettoyer correctement
function createButton() {
    const button = document.createElement('button');
    button.textContent = 'Cliquez-moi';

    const handleClick = () => {
        console.log('click');
        // Nettoyer après usage
        button.removeEventListener('click', handleClick);
        button.remove();
    };

    button.addEventListener('click', handleClick);
    return button;
}
```

#### **Supprimer les références**
```javascript
// ✅ Gestion des références
class DOMManager {
    constructor() {
        this.elements = new Set();
    }

    createElement(tag, options = {}) {
        const element = document.createElement(tag);

        if (options.events) {
            Object.entries(options.events).forEach(([event, handler]) => {
                element.addEventListener(event, handler);
            });
        }

        this.elements.add(element);
        return element;
    }

    destroy() {
        this.elements.forEach(element => {
            // Supprimer tous les événements
            element.onclick = null;
            element.onmouseover = null;

            // Supprimer du DOM
            if (element.parentNode) {
                element.parentNode.removeChild(element);
            }
        });

        this.elements.clear();
    }
}
```

### 🔍 Sélection optimisée

#### **Hiérarchie des performances de sélection**
```javascript
// ✅ Ordre de préférence (du plus rapide au plus lent)
const byId = document.getElementById('uniqueId');              // O(1)
const byClass = document.getElementsByClassName('btn');        // O(n)
const byTag = document.getElementsByTagName('div');            // O(n)
const bySelector = document.querySelector('.container .btn');  // O(n)
const bySelectorAll = document.querySelectorAll('.item');      // O(n)
```

#### **Sélecteurs CSS optimisés**
```javascript
// ✅ Sélecteurs rapides
document.querySelector('#header');              // ID
document.querySelector('.btn-primary');         // Classe unique
document.querySelector('div');                  // Balise commune
document.querySelector('[data-type="button"]'); // Attribut

// ❌ Sélecteurs lents
document.querySelector('*');                    // Universel
document.querySelector('.container .btn *');    // Descendant universel
document.querySelector('[class*="btn"]');       // Attribut partiel
```

#### **Contextualisation des sélections**
```javascript
// ✅ Sélection dans un contexte
const container = document.getElementById('main');
const buttons = container.querySelectorAll('.btn');     // Plus rapide
const inputs = container.getElementsByTagName('input'); // Plus rapide

// ❌ Sélection globale puis filtrage
const allButtons = document.querySelectorAll('.btn');   // Plus lent
const filteredButtons = Array.from(allButtons).filter(btn =>
    btn.closest('#main')
);
```

### 🎨 Gestion du style

#### **Style en ligne vs classes CSS**
```javascript
// ✅ Classes CSS (recommandé)
element.classList.add('highlight', 'active');
element.classList.remove('hidden');

// ✅ Style pour les modifications dynamiques
element.style.transform = 'translateX(100px)';
element.style.opacity = '0.5';

// ❌ Style en ligne pour tout
element.style.color = 'blue';
element.style.fontSize = '16px';
element.style.fontFamily = 'Arial';
```

#### **Animations optimisées**
```javascript
// ✅ Hardware acceleration
.element {
    transform: translateZ(0); /* Force GPU */
    will-change: transform;   /* Optimisation */
}

// ✅ RequestAnimationFrame pour les animations
function animate() {
    element.style.transform = `translateX(${x}px)`;

    if (x < 100) {
        requestAnimationFrame(animate);
    }
}
```

### 📱 Accessibilité et standards

#### **Attributs ARIA**
```javascript
// ✅ Accessibilité
button.setAttribute('aria-label', 'Fermer la modal');
button.setAttribute('aria-expanded', 'false');
button.setAttribute('role', 'button');

// ✅ États dynamiques
function toggleModal() {
    const isOpen = modal.style.display === 'block';
    modal.style.display = isOpen ? 'none' : 'block';
    button.setAttribute('aria-expanded', (!isOpen).toString());
}
```

#### **Navigation clavier**
```javascript
// ✅ Gestion du focus
element.setAttribute('tabindex', '0');
element.addEventListener('keydown', function(e) {
    if (e.key === 'Enter' || e.key === ' ') {
        this.click();
    }
});

// ✅ Rôles sémantiques
const nav = document.createElement('nav');
nav.setAttribute('role', 'navigation');

const main = document.createElement('main');
main.setAttribute('role', 'main');
```

### 🛡️ Sécurité

#### **Échappement du contenu**
```javascript
// ✅ Fonction d'échappement
function escapeHtml(text) {
    const map = {
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#039;'
    };
    return text.replace(/[&<>"']/g, m => map[m]);
}

// ✅ Utilisation sécurisée
element.textContent = userInput; // Automatiquement échappé
element.innerHTML = escapeHtml(userInput); // Manuellement échappé
```

#### **Validation des attributs**
```javascript
// ✅ Validation des URLs
function setSafeUrl(element, url) {
    try {
        new URL(url); // Validation
        element.href = url;
    } catch (e) {
        console.error('URL invalide:', url);
    }
}

// ✅ Attributs autorisés uniquement
const allowedAttributes = ['id', 'class', 'data-*', 'aria-*'];
function setSafeAttribute(element, name, value) {
    if (allowedAttributes.some(attr => name.match(new RegExp(attr.replace('*', '.*'))))) {
        element.setAttribute(name, value);
    }
}
```

### 💡 Encadré : Anti-patterns à éviter

#### **❌ Patterns problématiques**
```javascript
// ❌ innerHTML dans une boucle
for (let i = 0; i < 1000; i++) {
    container.innerHTML += `<div>Item ${i}</div>`; // Lent et dangereux
}

// ❌ Accès DOM dans les getters
Object.defineProperty(obj, 'element', {
    get: () => document.querySelector('.expensive-selector') // Requête à chaque accès
});

// ❌ Événements non nettoyés
document.addEventListener('scroll', handleScroll); // Pas de removeEventListener
```

#### **✅ Solutions alternatives**
```javascript
// ✅ DocumentFragment
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    fragment.appendChild(createElement(`Item ${i}`));
}
container.appendChild(fragment);

// ✅ Cache des références
const cachedElement = document.querySelector('.expensive-selector');

// ✅ Nettoyage des événements
const handleScroll = () => { /* ... */ };
document.addEventListener('scroll', handleScroll);
// Plus tard...
document.removeEventListener('scroll', handleScroll);
```

### 🔬 Exemple complet : Application optimisée

```html
<!DOCTYPE html>
<html>
<head>
    <title>Application DOM Optimisée</title>
    <style>
        .app { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; }
        .header { background: #f8f9fa; padding: 20px; border-radius: 8px; margin-bottom: 20px; }
        .stats { display: flex; gap: 20px; margin: 20px 0; }
        .stat-card { background: white; padding: 15px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); flex: 1; text-align: center; }
        .stat-number { font-size: 2em; font-weight: bold; color: #007bff; }
        .controls { margin: 20px 0; }
        .btn { padding: 10px 20px; margin: 5px; border: none; border-radius: 4px; cursor: pointer; }
        .btn-primary { background: #007bff; color: white; }
        .btn-secondary { background: #6c757d; color: white; }
        .btn-danger { background: #dc3545; color: white; }
        .item-list { list-style: none; padding: 0; }
        .item { padding: 10px; margin: 5px 0; background: #f8f9fa; border-left: 4px solid #007bff; }
        .item:nth-child(even) { background: #e9ecef; }
        .loading { text-align: center; padding: 20px; }
        .error { color: #dc3545; padding: 10px; background: #f8d7da; border: 1px solid #f5c6cb; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="app">
        <div class="header">
            <h1>Application DOM Optimisée</h1>
            <div class="stats">
                <div class="stat-card">
                    <div class="stat-number" id="totalItems">0</div>
                    <div>Items Totaux</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="activeItems">0</div>
                    <div>Items Actifs</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="memoryUsage">0</div>
                    <div>Éléments DOM</div>
                </div>
            </div>
        </div>

        <div class="controls">
            <button class="btn btn-primary" onclick="addItems()">Ajouter 1000 Items</button>
            <button class="btn btn-secondary" onclick="clearItems()">Effacer</button>
            <button class="btn btn-secondary" onclick="updateItems()">Mettre à Jour</button>
            <button class="btn btn-danger" onclick="stressTest()">Test de Stress</button>
        </div>

        <div id="loading" class="loading" style="display: none;">Chargement...</div>
        <div id="error" class="error" style="display: none;"></div>

        <ul class="item-list" id="itemList"></ul>
    </div>

    <script>
        class OptimizedApp {
            constructor() {
                this.items = [];
                this.isLoading = false;
                this.cache = new Map();
                this.performanceMarks = new Map();

                this.init();
            }

            init() {
                // Cache des références DOM
                this.cache.set('itemList', document.getElementById('itemList'));
                this.cache.set('totalItems', document.getElementById('totalItems'));
                this.cache.set('activeItems', document.getElementById('activeItems'));
                this.cache.set('memoryUsage', document.getElementById('memoryUsage'));
                this.cache.set('loading', document.getElementById('loading'));
                this.cache.set('error', document.getElementById('error'));

                // Nettoyage au déchargement
                window.addEventListener('beforeunload', () => this.destroy());

                this.updateStats();
            }

            // Ajout optimisé d'éléments
            addItems(count = 1000) {
                this.markPerformance('addItems-start');

                if (this.isLoading) return;
                this.isLoading = true;
                this.showLoading();

                // Simulation asynchrone
                setTimeout(() => {
                    this.addItemsSync(count);
                    this.isLoading = false;
                    this.hideLoading();
                    this.markPerformance('addItems-end');
                }, 10);
            }

            addItemsSync(count) {
                const fragment = document.createDocumentFragment();
                const startId = this.items.length;

                for (let i = 0; i < count; i++) {
                    const item = this.createItemElement({
                        id: startId + i,
                        text: `Item ${startId + i}`,
                        active: Math.random() > 0.5
                    });

                    fragment.appendChild(item);
                    this.items.push({ id: startId + i, active: Math.random() > 0.5 });
                }

                this.cache.get('itemList').appendChild(fragment);
                this.updateStats();
            }

            createItemElement(item) {
                const li = document.createElement('li');
                li.className = `item ${item.active ? 'active' : ''}`;
                li.setAttribute('data-id', item.id);
                li.textContent = item.text;

                // Événements optimisés
                const handleClick = (e) => this.toggleItem(item.id);
                li.addEventListener('click', handleClick);

                // Stockage de la référence pour le nettoyage
                li._cleanup = () => {
                    li.removeEventListener('click', handleClick);
                    li._cleanup = null;
                };

                return li;
            }

            toggleItem(id) {
                const item = this.items.find(item => item.id === id);
                if (item) {
                    item.active = !item.active;
                    const element = this.cache.get('itemList').querySelector(`[data-id="${id}"]`);
                    if (element) {
                        element.classList.toggle('active');
                    }
                    this.updateStats();
                }
            }

            updateItems() {
                this.markPerformance('updateItems-start');

                // Mise à jour par lot
                const elements = this.cache.get('itemList').children;
                const updateStyle = {
                    backgroundColor: this.items[Math.floor(Math.random() * this.items.length)].active ? '#e8f5e8' : '#f8f9fa',
                    transform: 'scale(1.02)'
                };

                // Animation avec requestAnimationFrame
                requestAnimationFrame(() => {
                    for (let element of elements) {
                        Object.assign(element.style, updateStyle);
                    }

                    setTimeout(() => {
                        for (let element of elements) {
                            element.style.transform = 'scale(1)';
                        }
                    }, 200);
                });

                this.updateStats();
                this.markPerformance('updateItems-end');
            }

            clearItems() {
                this.markPerformance('clearItems-start');

                // Nettoyage des événements
                const elements = this.cache.get('itemList').children;
                for (let element of elements) {
                    if (element._cleanup) {
                        element._cleanup();
                    }
                }

                // Vidage optimisé
                this.cache.get('itemList').innerHTML = '';
                this.items = [];
                this.updateStats();

                this.markPerformance('clearItems-end');
            }

            stressTest() {
                console.log('=== Test de Stress ===');
                const iterations = 5;

                for (let i = 0; i < iterations; i++) {
                    setTimeout(() => {
                        console.log(`Itération ${i + 1}:`);
                        this.addItems(200);
                        if (i === 2) this.updateItems();
                        if (i === 4) this.clearItems();
                    }, i * 1000);
                }
            }

            updateStats() {
                const activeCount = this.items.filter(item => item.active).length;

                this.cache.get('totalItems').textContent = this.items.length;
                this.cache.get('activeItems').textContent = activeCount;
                this.cache.get('memoryUsage').textContent = document.querySelectorAll('*').length;
            }

            showLoading() {
                this.cache.get('loading').style.display = 'block';
            }

            hideLoading() {
                this.cache.get('loading').style.display = 'none';
            }

            markPerformance(name) {
                this.performanceMarks.set(name, performance.now());
            }

            getPerformanceReport() {
                const report = {};
                const marks = Array.from(this.performanceMarks.entries());

                for (let i = 0; i < marks.length; i += 2) {
                    const start = marks[i];
                    const end = marks[i + 1];

                    if (start && end && start[0].includes('start') && end[0].includes('end')) {
                        const operation = start[0].replace('-start', '');
                        report[operation] = end[1] - start[1];
                    }
                }

                return report;
            }

            destroy() {
                // Nettoyage complet
                this.clearItems();
                this.cache.clear();
                this.performanceMarks.clear();
            }
        }

        // Exposition globale des méthodes pour les boutons
        const app = new OptimizedApp();

        function addItems() { app.addItems(); }
        function clearItems() { app.clearItems(); }
        function updateItems() { app.updateItems(); }
        function stressTest() { app.stressTest(); }

        // Affichage des performances
        setInterval(() => {
            const report = app.getPerformanceReport();
            if (Object.keys(report).length > 0) {
                console.log('Rapport de performance:', report);
                app.performanceMarks.clear();
            }
        }, 10000);
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.5.1

**Objectif :** Optimiser une fonction DOM lente

```javascript
// Fonction à optimiser
function slowFunction() {
    const container = document.getElementById('container');

    for (let i = 0; i < 1000; i++) {
        const div = document.createElement('div');
        div.textContent = `Item ${i}`;
        div.style.backgroundColor = `rgb(${Math.random()*255}, ${Math.random()*255}, ${Math.random()*255})`;
        div.onclick = function() {
            this.style.display = 'none';
        };
        container.appendChild(div);
    }
}

// Version optimisée
function optimizedFunction() {
    const container = document.getElementById('container');
    const fragment = document.createDocumentFragment();

    // Pré-calculer les couleurs
    const colors = [];
    for (let i = 0; i < 1000; i++) {
        colors.push(`rgb(${Math.random()*255}, ${Math.random()*255}, ${Math.random()*255})`);
    }

    for (let i = 0; i < 1000; i++) {
        const div = document.createElement('div');
        div.textContent = `Item ${i}`;
        div.style.backgroundColor = colors[i];

        // Événement optimisé
        div.addEventListener('click', function() {
            this.style.display = 'none';
        });

        fragment.appendChild(div);
    }

    // Une seule insertion DOM
    container.appendChild(fragment);
}
```

### 🎯 Exercice pratique 2.5.2

**Objectif :** Système de cache DOM

```javascript
// Créer un système de cache intelligent
class DOMCache {
    constructor() {
        this.cache = new Map();
        this.selectors = new Map();
        this.lifetime = 5000; // 5 secondes
    }

    // Cache avec expiration
    get(selector, context = document) {
        const key = `${context === document ? '' : context.id || context.className}_${selector}`;

        if (this.cache.has(key)) {
            const cached = this.cache.get(key);
            if (Date.now() - cached.timestamp < this.lifetime) {
                return cached.elements;
            } else {
                this.cache.delete(key);
            }
        }

        // Nouvelle sélection
        let elements;
        if (selector.startsWith('#')) {
            elements = [context.getElementById(selector.slice(1))].filter(Boolean);
        } else if (selector.startsWith('.')) {
            elements = Array.from(context.getElementsByClassName(selector.slice(1)));
        } else {
            elements = Array.from(context.querySelectorAll(selector));
        }

        this.cache.set(key, {
            elements,
            timestamp: Date.now()
        });

        this.selectors.set(key, selector);
        return elements;
    }

    // Invalidation du cache
    invalidate(selector = null) {
        if (selector) {
            // Invalider un sélecteur spécifique
            for (let [key, cachedSelector] of this.selectors) {
                if (cachedSelector === selector) {
                    this.cache.delete(key);
                    this.selectors.delete(key);
                }
            }
        } else {
            // Invalider tout le cache
            this.cache.clear();
            this.selectors.clear();
        }
    }

    // Nettoyage automatique
    cleanup() {
        const now = Date.now();
        for (let [key, cached] of this.cache) {
            if (now - cached.timestamp > this.lifetime) {
                this.cache.delete(key);
                this.selectors.delete(key);
            }
        }
    }

    // Statistiques
    getStats() {
        return {
            cacheSize: this.cache.size,
            selectors: Array.from(this.selectors.values()),
            memoryUsage: this.estimateMemoryUsage()
        };
    }

    estimateMemoryUsage() {
        let size = 0;
        for (let cached of this.cache.values()) {
            size += cached.elements.length * 50; // Estimation approximative
        }
        return size;
    }
}

// Utilisation
const cache = new DOMCache();

// Nettoyage automatique
setInterval(() => cache.cleanup(), 10000);

// Exemples d'utilisation
const header = cache.get('#header');
const buttons = cache.get('.btn');
const items = cache.get('.item', document.getElementById('container'));
```

### ✅ Bonnes pratiques récapitulatives

#### ✓ **Performance**
- Utiliser `DocumentFragment` pour les insertions multiples
- Cacher les références DOM dans des variables
- Regrouper les modifications de style
- Préférer les classes CSS au style en ligne

#### ✓ **Mémoire**
- Nettoyer les événements avec `removeEventListener`
- Supprimer les références circulaires
- Utiliser des destructeurs pour les objets complexes
- Vider les collections avant suppression

#### ✓ **Sélection**
- `getElementById` pour les IDs uniques
- `getElementsByClassName` pour les classes
- `querySelector` pour les sélecteurs complexes
- Contextualiser les sélections

#### ✓ **Accessibilité**
- Utiliser les attributs ARIA
- Gérer la navigation clavier
- Respecter les rôles sémantiques
- Maintenir les états dynamiques

#### ✓ **Sécurité**
- Échapper le contenu utilisateur
- Valider les URLs et attributs
- Éviter l'injection XSS
- Sanitiser les données

### 📊 Checklist des bonnes pratiques

| Catégorie | ✅ À faire | ❌ À éviter |
|-----------|------------|-------------|
| **Performance** | DocumentFragment, cache, batch | Requêtes répétées, innerHTML en boucle |
| **Mémoire** | removeEventListener, références null | Fuites mémoire, références circulaires |
| **Sélection** | Hiérarchie optimisée, contexte | Sélecteurs lents, querySelectorAll universel |
| **Style** | classList, CSS classes | Style en ligne excessif |
| **Accessibilité** | ARIA, rôles sémantiques | États incohérents |
| **Sécurité** | Échappement, validation | innerHTML non sécurisé |

### 🔧 Outils de développement

#### **Console de performance**
```javascript
// Mesurer les performances
console.time('DOM Operation');
performDOMOperation();
console.timeEnd('DOM Operation');

// Observer les mutations
const observer = new MutationObserver((mutations) => {
    console.log('DOM modifié:', mutations.length, 'mutations');
});
observer.observe(document.body, { childList: true, subtree: true });
```

#### **Memory monitoring**
```javascript
// Surveillance mémoire
if (window.performance && window.performance.memory) {
    console.log('Mémoire utilisée:', performance.memory.usedJSHeapSize);
    console.log('Limite mémoire:', performance.memory.jsHeapSizeLimit);
}
```

### 🎓 Exercice avancé : DOM Performance Monitor

```javascript
// Créer un moniteur de performance DOM
class DOMPerformanceMonitor {
    constructor() {
        this.metrics = {
            selections: 0,
            insertions: 0,
            deletions: 0,
            modifications: 0,
            reflows: 0,
            repaints: 0
        };

        this.startTime = performance.now();
        this.observer = new PerformanceObserver(this.handlePerformanceEntry.bind(this));
        this.observer.observe({ entryTypes: ['measure', 'layout-shift'] });

        this.patchDOMMethods();
    }

    patchDOMMethods() {
        // Intercepter les méthodes DOM
        const originalQuerySelector = document.querySelector;
        const originalQuerySelectorAll = document.querySelectorAll;
        const originalCreateElement = document.createElement;

        document.querySelector = (...args) => {
            this.metrics.selections++;
            return originalQuerySelector.apply(document, args);
        };

        document.querySelectorAll = (...args) => {
            this.metrics.selections++;
            return originalQuerySelectorAll.apply(document, args);
        };

        document.createElement = (...args) => {
            this.metrics.insertions++;
            return originalCreateElement.apply(document, args);
        };

        // Observer les mutations
        const mutationObserver = new MutationObserver((mutations) => {
            mutations.forEach((mutation) => {
                this.metrics.modifications += mutation.addedNodes.length + mutation.removedNodes.length;
            });
        });

        mutationObserver.observe(document.body, {
            childList: true,
            subtree: true
        });
    }

    handlePerformanceEntry(list) {
        list.getEntries().forEach((entry) => {
            if (entry.entryType === 'layout-shift') {
                this.metrics.reflows++;
            }
        });
    }

    getReport() {
        const elapsed = performance.now() - this.startTime;

        return {
            elapsedTime: elapsed,
            operationsPerSecond: {
                selections: (this.metrics.selections / elapsed) * 1000,
                insertions: (this.metrics.insertions / elapsed) * 1000,
                modifications: (this.metrics.modifications / elapsed) * 1000,
                reflows: (this.metrics.reflows / elapsed) * 1000
            },
            totals: this.metrics,
            recommendations: this.getRecommendations()
        };
    }

    getRecommendations() {
        const recommendations = [];

        if (this.metrics.selections > this.metrics.insertions * 10) {
            recommendations.push('Trop de sélections DOM - envisager le cache');
        }

        if (this.metrics.reflows > 100) {
            recommendations.push('Trop de reflows - optimiser les modifications de style');
        }

        if (this.metrics.modifications > this.metrics.insertions * 5) {
            recommendations.push('Trop de modifications - utiliser DocumentFragment');

        return recommendations;
    }

    destroy() {
        this.observer.disconnect();
    }
}

// Utilisation
const monitor = new DOMPerformanceMonitor();

// Après quelques opérations
setTimeout(() => {
    const report = monitor.getReport();
    console.log('Rapport de performance DOM:', report);
    monitor.destroy();
}, 5000);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les principales optimisations de performance DOM ?
2. Comment éviter les fuites mémoire ?
3. Quand utiliser DocumentFragment ?
4. Quelles sont les bonnes pratiques de sécurité ?
5. Comment maintenir l'accessibilité lors des manipulations DOM ?

**Exercice :** Analysez et optimisez ce code DOM :
```javascript
for (let i = 0; i < 100; i++) {
    const div = document.createElement('div');
    div.innerHTML = `<strong>Item ${i}</strong>`;
    div.style.left = i * 10 + 'px';
    document.body.appendChild(div);
}
```

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Performance** : DocumentFragment, cache, batch updates
- ✅ **Mémoire** : Nettoyer événements, références, collections
- ✅ **Sélection** : Hiérarchie optimisée, contextualisation
- ✅ **Style** : classList, CSS, hardware acceleration
- ✅ **Accessibilité** : ARIA, rôles, navigation clavier
- ✅ **Sécurité** : Échappement, validation, sanitisation

**Vocabulaire :**
- **Reflow** : Recalcul du layout
- **Repaint** : Redessinage des pixels
- **Fragment** : Conteneur temporaire optimisé
- **Cache** : Stockage temporaire des références
- **Accessibilité** : Respect des standards WCAG

### 🚀 Prochain chapitre

La [Partie 3](part3-evenements/chapitre1-evenements.md) explore le système d'événements du DOM et les interactions utilisateur.

---

**📚 Référence :** [MDN Performance](https://developer.mozilla.org/fr/docs/Web/Performance)
