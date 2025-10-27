# 📖 Partie 5 : Le DOM et le Web moderne

## 👁️ Chapitre 3 : L'API MutationObserver

### 🎯 Objectifs du chapitre
- Maîtriser l'API MutationObserver
- Surveiller les changements du DOM
- Détecter les modifications d'attributs
- Optimiser la surveillance des mutations
- Implémenter des systèmes de réaction aux changements

---

### 🌟 Introduction

L'API MutationObserver permet de surveiller les changements dans l'arborescence DOM de manière performante et efficace. Elle remplace les anciennes méthodes comme les événements DOM mutation qui étaient moins fiables et plus coûteuses en performance.

### 🔍 MutationObserver API

#### **Configuration de base**
```javascript
// ✅ Observer de base
const observer = new MutationObserver((mutations) => {
    mutations.forEach((mutation) => {
        console.log('Mutation détectée:', mutation.type);
    });
});

// ✅ Configuration des options
const config = {
    childList: true,     // Surveiller l'ajout/suppression d'enfants
    subtree: true,       // Surveiller tout l'arbre
    attributes: true,    // Surveiller les changements d'attributs
    attributeFilter: ['class', 'id'], // Seulement certains attributs
    attributeOldValue: true, // Conserver l'ancienne valeur
    characterData: true, // Surveiller les changements de texte
    characterDataOldValue: true // Conserver l'ancien texte
};

// ✅ Démarrer l'observation
observer.observe(targetElement, config);

// ✅ Arrêter l'observation
observer.disconnect();
```

#### **Types de mutations**
```javascript
// ✅ Gestion des types de mutations
observer.observe(document.body, {
    childList: true,
    subtree: true,
    attributes: true,
    characterData: true
});

function handleMutations(mutations) {
    mutations.forEach((mutation) => {
        switch (mutation.type) {
            case 'childList':
                handleChildListMutation(mutation);
                break;
            case 'attributes':
                handleAttributeMutation(mutation);
                break;
            case 'characterData':
                handleCharacterDataMutation(mutation);
                break;
        }
    });
}

function handleChildListMutation(mutation) {
    if (mutation.addedNodes.length > 0) {
        console.log('Éléments ajoutés:', mutation.addedNodes);
    }

    if (mutation.removedNodes.length > 0) {
        console.log('Éléments supprimés:', mutation.removedNodes);
    }
}

function handleAttributeMutation(mutation) {
    console.log(`Attribut ${mutation.attributeName} modifié:`, {
        oldValue: mutation.oldValue,
        newValue: mutation.target.getAttribute(mutation.attributeName)
    });
}

function handleCharacterDataMutation(mutation) {
    console.log('Texte modifié:', {
        oldValue: mutation.oldValue,
        newValue: mutation.target.textContent
    });
}
```

### 💡 Encadré : Options de MutationObserver

| Option | Type | Défaut | Description | Performance |
|--------|------|---------|-------------|-------------|
| **childList** | Boolean | `false` | Enfants ajoutés/supprimés | ⭐⭐⭐ |
| **subtree** | Boolean | `false` | Arbre complet | ⭐⭐ |
| **attributes** | Boolean | `false` | Changements d'attributs | ⭐⭐⭐⭐ |
| **attributeFilter** | Array | `null` | Attributs spécifiques | ⭐⭐⭐⭐⭐ |
| **attributeOldValue** | Boolean | `false` | Ancienne valeur | ⭐⭐⭐ |
| **characterData** | Boolean | `false` | Changements de texte | ⭐⭐⭐ |
| **characterDataOldValue** | Boolean | `false` | Ancien texte | ⭐⭐⭐ |

### 🎯 Exemple pratique : Surveillance DOM

```html
<!DOCTYPE html>
<html>
<head>
    <title>MutationObserver - Surveillance DOM</title>
    <style>
        .mutation-logger {
            position: fixed;
            top: 20px;
            right: 20px;
            width: 300px;
            max-height: 400px;
            background: white;
            border: 1px solid #ccc;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            overflow-y: auto;
            z-index: 1000;
        }

        .log-entry {
            padding: 8px 12px;
            border-bottom: 1px solid #eee;
            font-family: monospace;
            font-size: 12px;
        }

        .log-entry.child-list {
            border-left: 3px solid #007bff;
            background: rgba(0,123,255,0.1);
        }

        .log-entry.attributes {
            border-left: 3px solid #28a745;
            background: rgba(40,167,69,0.1);
        }

        .log-entry.character-data {
            border-left: 3px solid #ffc107;
            background: rgba(255,193,7,0.1);
        }

        .log-entry.subtree {
            border-left: 3px solid #dc3545;
            background: rgba(220,53,69,0.1);
        }

        .log-time {
            color: #666;
            font-size: 10px;
        }

        .controls {
            padding: 15px;
            background: #f8f9fa;
            border-bottom: 1px solid #eee;
        }

        .btn {
            padding: 6px 12px;
            margin: 5px;
            border: 1px solid #ccc;
            background: white;
            border-radius: 4px;
            cursor: pointer;
        }

        .btn.active {
            background: #007bff;
            color: white;
        }

        .demo-area {
            padding: 20px;
            border: 2px dashed #007bff;
            margin: 20px 0;
            min-height: 200px;
        }

        .stats {
            padding: 15px;
            background: #e9ecef;
            border-radius: 4px;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div style="max-width: 1000px; margin: 0 auto; padding: 20px;">
        <h1>🔍 MutationObserver API</h1>
        <p>Surveillez les changements du DOM en temps réel</p>

        <div class="controls">
            <button class="btn active" onclick="toggleObserver('childList')">Child List</button>
            <button class="btn active" onclick="toggleObserver('attributes')">Attributes</button>
            <button class="btn" onclick="toggleObserver('characterData')">Character Data</button>
            <button class="btn" onclick="toggleObserver('subtree')">Subtree</button>
            <button class="btn" onclick="clearLog()">Effacer</button>
            <button class="btn" onclick="generateMutations()">Générer des mutations</button>
        </div>

        <div class="demo-area" id="demoArea">
            <h3>Zone de démonstration</h3>
            <p>Modifiez le contenu pour voir les mutations en temps réel</p>
            <div class="demo-content">
                <p id="textContent">Texte de démonstration</p>
                <button id="demoButton">Bouton de test</button>
            </div>
        </div>

        <div class="stats">
            <div id="stats">Mutations observées: 0</div>
        </div>
    </div>

    <div class="mutation-logger" id="mutationLogger">
        <div class="controls">
            <strong>Log des mutations</strong>
        </div>
        <div id="mutationLog"></div>
    </div>

    <script>
        class MutationObserverManager {
            constructor() {
                this.observer = null;
                this.mutationCount = 0;
                this.logContainer = document.getElementById('mutationLog');
                this.statsElement = document.getElementById('stats');
                this.demoArea = document.getElementById('demoArea');
                this.activeOptions = {
                    childList: true,
                    attributes: true,
                    characterData: false,
                    subtree: false
                };

                this.init();
            }

            init() {
                this.createObserver();
                this.setupDemoEvents();
                this.updateStats();
            }

            createObserver() {
                this.observer = new MutationObserver((mutations) => {
                    this.handleMutations(mutations);
                });

                this.startObserving();
            }

            startObserving() {
                const config = {
                    childList: this.activeOptions.childList,
                    attributes: this.activeOptions.attributes,
                    characterData: this.activeOptions.characterData,
                    subtree: this.activeOptions.subtree,
                    attributeOldValue: true,
                    characterDataOldValue: true
                };

                this.observer.observe(this.demoArea, config);
            }

            handleMutations(mutations) {
                mutations.forEach((mutation) => {
                    this.logMutation(mutation);
                    this.mutationCount++;
                });

                this.updateStats();
            }

            logMutation(mutation) {
                const entry = document.createElement('div');
                entry.className = `log-entry ${mutation.type}`;

                const time = new Date().toLocaleTimeString();
                let content = `<div class="log-time">${time}</div>`;

                switch (mutation.type) {
                    case 'childList':
                        content += this.formatChildListMutation(mutation);
                        break;
                    case 'attributes':
                        content += this.formatAttributeMutation(mutation);
                        break;
                    case 'characterData':
                        content += this.formatCharacterDataMutation(mutation);
                        break;
                }

                entry.innerHTML = content;
                this.logContainer.appendChild(entry);

                // Scroll automatique
                this.logContainer.scrollTop = this.logContainer.scrollHeight;

                // Limiter le nombre d'entrées
                while (this.logContainer.children.length > 100) {
                    this.logContainer.removeChild(this.logContainer.firstChild);
                }
            }

            formatChildListMutation(mutation) {
                let content = `<strong>Child List</strong><br>`;

                if (mutation.addedNodes.length > 0) {
                    content += `➕ Ajouté(s): ${mutation.addedNodes.length} nœud(s)<br>`;
                    mutation.addedNodes.forEach(node => {
                        content += `&nbsp;&nbsp;- ${node.tagName || 'TEXT'}: "${node.textContent?.slice(0, 30)}"<br>`;
                    });
                }

                if (mutation.removedNodes.length > 0) {
                    content += `➖ Supprimé(s): ${mutation.removedNodes.length} nœud(s)<br>`;
                    mutation.removedNodes.forEach(node => {
                        content += `&nbsp;&nbsp;- ${node.tagName || 'TEXT'}: "${node.textContent?.slice(0, 30)}"<br>`;
                    });
                }

                return content;
            }

            formatAttributeMutation(mutation) {
                return `<strong>Attribute</strong><br>
                        Attribut: ${mutation.attributeName}<br>
                        Ancienne valeur: "${mutation.oldValue}"<br>
                        Nouvelle valeur: "${mutation.target.getAttribute(mutation.attributeName)}"<br>
                        Élément: &lt;${mutation.target.tagName.toLowerCase()}&gt;`;
            }

            formatCharacterDataMutation(mutation) {
                return `<strong>Character Data</strong><br>
                        Ancien texte: "${mutation.oldValue}"<br>
                        Nouveau texte: "${mutation.target.textContent}"<br>
                        Élément: ${mutation.target.parentElement?.tagName || 'Unknown'}`;
            }

            updateStats() {
                this.statsElement.textContent = `Mutations observées: ${this.mutationCount}`;
            }

            setupDemoEvents() {
                // Événements pour générer des mutations
                document.addEventListener('click', (e) => {
                    if (e.target.matches('.demo-action')) {
                        this.performDemoAction(e.target.dataset.action);
                    }
                });
            }

            performDemoAction(action) {
                switch (action) {
                    case 'addElement':
                        this.addDemoElement();
                        break;
                    case 'removeElement':
                        this.removeDemoElement();
                        break;
                    case 'modifyAttribute':
                        this.modifyDemoAttribute();
                        break;
                    case 'changeText':
                        this.changeDemoText();
                        break;
                    case 'addNested':
                        this.addNestedElement();
                        break;
                }
            }

            addDemoElement() {
                const element = document.createElement('div');
                element.className = 'demo-element';
                element.textContent = `Élément ${Date.now()}`;
                element.style.cssText = 'padding: 10px; margin: 5px; background: #e9ecef; border-radius: 4px;';

                this.demoArea.appendChild(element);
            }

            removeDemoElement() {
                const elements = this.demoArea.querySelectorAll('.demo-element');
                if (elements.length > 0) {
                    elements[elements.length - 1].remove();
                }
            }

            modifyDemoAttribute() {
                const button = document.getElementById('demoButton');
                if (button) {
                    const colors = ['#007bff', '#28a745', '#ffc107', '#dc3545'];
                    const randomColor = colors[Math.floor(Math.random() * colors.length)];
                    button.style.backgroundColor = randomColor;
                }
            }

            changeDemoText() {
                const textElement = document.getElementById('textContent');
                if (textElement) {
                    textElement.textContent = `Texte modifié à ${new Date().toLocaleTimeString()}`;
                }
            }

            addNestedElement() {
                const nested = document.createElement('div');
                nested.className = 'nested-container';
                nested.innerHTML = `
                    <p>Contenu imbriqué</p>
                    <span>Span nested</span>
                    <div style="padding: 10px; background: #fff3cd; border-radius: 4px;">
                        <strong>Element avec subtree</strong>
                    </div>
                `;

                this.demoArea.appendChild(nested);
            }

            toggleOption(option) {
                this.activeOptions[option] = !this.activeOptions[option];

                // Mettre à jour l'interface
                const button = document.querySelector(`[onclick="toggleObserver('${option}')"]`);
                button.classList.toggle('active', this.activeOptions[option]);

                // Redémarrer l'observation
                this.observer.disconnect();
                this.startObserving();
            }

            clearLog() {
                this.logContainer.innerHTML = '';
                this.mutationCount = 0;
                this.updateStats();
            }

            generateMutations() {
                // Générer plusieurs mutations pour la démonstration
                setTimeout(() => this.addDemoElement(), 100);
                setTimeout(() => this.modifyDemoAttribute(), 300);
                setTimeout(() => this.changeDemoText(), 500);
                setTimeout(() => this.addNestedElement(), 700);
                setTimeout(() => this.removeDemoElement(), 900);
            }

            destroy() {
                this.observer.disconnect();
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.mutationManager = new MutationObserverManager();
        });

        // Fonctions globales
        function toggleObserver(option) {
            window.mutationManager.toggleOption(option);
        }

        function clearLog() {
            window.mutationManager.clearLog();
        }

        function generateMutations() {
            window.mutationManager.generateMutations();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.3.1

**Objectif :** Système de surveillance avancé

```javascript
// Créer un système de surveillance DOM avancé
class AdvancedMutationObserver {
    constructor() {
        this.observers = new Map();
        this.mutationHistory = [];
        this.filters = new Map();
        this.maxHistory = 1000;
        this.performanceMetrics = {
            mutations: 0,
            avgProcessingTime: 0,
            memoryUsage: 0
        };
    }

    // Observer personnalisé
    observe(target, options = {}, filters = {}) {
        const observerId = Math.random().toString(36).substr(2, 9);

        const observer = new MutationObserver((mutations) => {
            const start = performance.now();
            this.processMutations(observerId, mutations, filters);
            const end = performance.now();

            this.performanceMetrics.mutations++;
            this.performanceMetrics.avgProcessingTime =
                (this.performanceMetrics.avgProcessingTime + (end - start)) / 2;
        });

        // Options par défaut
        const defaultOptions = {
            childList: true,
            attributes: true,
            characterData: true,
            subtree: true,
            attributeOldValue: true,
            characterDataOldValue: true
        };

        const config = { ...defaultOptions, ...options };

        observer.observe(target, config);

        this.observers.set(observerId, {
            observer,
            target,
            options: config,
            filters,
            created: Date.now()
        });

        this.filters.set(observerId, filters);

        return observerId;
    }

    processMutations(observerId, mutations, filters) {
        const processedMutations = [];

        mutations.forEach(mutation => {
            if (this.shouldProcessMutation(mutation, filters)) {
                processedMutations.push(this.enrichMutation(mutation));
            }
        });

        if (processedMutations.length > 0) {
            this.addToHistory(processedMutations);
            this.notifyObservers(observerId, processedMutations);
        }
    }

    shouldProcessMutation(mutation, filters) {
        // Filtres par type
        if (filters.types && !filters.types.includes(mutation.type)) {
            return false;
        }

        // Filtres par sélecteur
        if (filters.selector && !mutation.target.matches(filters.selector)) {
            return false;
        }

        // Filtres par attribut
        if (filters.attribute && mutation.type === 'attributes' &&
            mutation.attributeName !== filters.attribute) {
            return false;
        }

        // Filtres par contenu
        if (filters.contentFilter && mutation.type === 'characterData') {
            return filters.contentFilter.test(mutation.target.textContent);
        }

        return true;
    }

    enrichMutation(mutation) {
        return {
            ...mutation,
            id: Math.random().toString(36).substr(2, 9),
            timestamp: Date.now(),
            targetPath: this.getElementPath(mutation.target),
            targetClasses: Array.from(mutation.target.classList),
            targetAttributes: this.getElementAttributes(mutation.target),
            targetDimensions: this.getElementDimensions(mutation.target),
            performanceImpact: this.estimatePerformanceImpact(mutation)
        };
    }

    getElementPath(element) {
        const path = [];
        let current = element;

        while (current && current !== document.body) {
            let selector = current.tagName.toLowerCase();

            if (current.id) {
                selector += `#${current.id}`;
                break;
            }

            if (current.className) {
                selector += `.${current.className.split(' ')[0]}`;
            }

            path.unshift(selector);
            current = current.parentElement;
        }

        return path.join(' > ');
    }

    getElementAttributes(element) {
        const attributes = {};
        for (let attr of element.attributes) {
            attributes[attr.name] = attr.value;
        }
        return attributes;
    }

    getElementDimensions(element) {
        const rect = element.getBoundingClientRect();
        return {
            width: rect.width,
            height: rect.height,
            top: rect.top,
            left: rect.left,
            scrollWidth: element.scrollWidth,
            scrollHeight: element.scrollHeight
        };
    }

    estimatePerformanceImpact(mutation) {
        let impact = 0;

        switch (mutation.type) {
            case 'childList':
                impact += mutation.addedNodes.length * 10;
                impact += mutation.removedNodes.length * 5;
                break;
            case 'attributes':
                impact += 2;
                break;
            case 'characterData':
                impact += 1;
                break;
        }

        if (mutation.target.closest('video, canvas, iframe')) {
            impact *= 3; // Médias plus coûteux
        }

        return impact;
    }

    addToHistory(mutations) {
        this.mutationHistory.push(...mutations);

        if (this.mutationHistory.length > this.maxHistory) {
            this.mutationHistory = this.mutationHistory.slice(-this.maxHistory);
        }
    }

    notifyObservers(observerId, mutations) {
        // Notification des callbacks enregistrés
        const observerData = this.observers.get(observerId);
        if (observerData && observerData.callback) {
            observerData.callback(mutations);
        }
    }

    // API publique
    onMutation(observerId, callback) {
        const observerData = this.observers.get(observerId);
        if (observerData) {
            observerData.callback = callback;
        }
        return this;
    }

    // Filtres avancés
    addFilter(observerId, filterType, filterValue) {
        const filters = this.filters.get(observerId) || {};
        filters[filterType] = filterValue;
        this.filters.set(observerId, filters);

        // Redémarrer l'observation avec les nouveaux filtres
        this.restartObserver(observerId);
        return this;
    }

    restartObserver(observerId) {
        const observerData = this.observers.get(observerId);
        if (observerData) {
            observerData.observer.disconnect();
            observerData.observer.observe(observerData.target, observerData.options);
        }
    }

    // Recherche dans l'historique
    searchHistory(query) {
        return this.mutationHistory.filter(mutation => {
            return mutation.targetPath.includes(query) ||
                   mutation.targetAttributes.id?.includes(query) ||
                   mutation.targetAttributes.class?.includes(query) ||
                   mutation.oldValue?.includes(query) ||
                   mutation.target.textContent?.includes(query);
        });
    }

    // Statistiques
    getStats() {
        return {
            observers: this.observers.size,
            totalMutations: this.mutationHistory.length,
            performance: this.performanceMetrics,
            historySize: this.mutationHistory.length,
            memoryUsage: this.estimateMemoryUsage()
        };
    }

    estimateMemoryUsage() {
        let size = 0;
        size += this.mutationHistory.length * 200; // Estimation par mutation
        size += this.observers.size * 100; // Estimation par observer
        return size;
    }

    // Nettoyage
    destroy() {
        this.observers.forEach(({ observer }) => observer.disconnect());
        this.observers.clear();
        this.filters.clear();
        this.mutationHistory = [];
    }
}

// Utilisation avancée
const observerManager = new AdvancedMutationObserver();

// Observer avec filtres
const mainObserver = observerManager.observe(document.body, {
    childList: true,
    attributes: true,
    subtree: true
}, {
    types: ['childList', 'attributes'],
    selector: '.content, .sidebar',
    attribute: 'class'
});

// Callbacks pour les mutations
observerManager.onMutation(mainObserver, (mutations) => {
    console.log('Mutations filtrées:', mutations);

    mutations.forEach(mutation => {
        if (mutation.type === 'childList' && mutation.addedNodes.length > 0) {
            // Nouveaux éléments ajoutés
            mutation.addedNodes.forEach(node => {
                if (node.matches && node.matches('.lazy-image')) {
                    // Chargement lazy des images
                    loadImageLazy(node);
                }
            });
        }

        if (mutation.type === 'attributes' && mutation.attributeName === 'class') {
            // Changement de classe
            handleClassChange(mutation.target, mutation.oldValue, mutation.target.className);
        }
    });
});

// Recherche dans l'historique
setTimeout(() => {
    const searchResults = observerManager.searchHistory('button');
    console.log('Mutations avec "button":', searchResults);
}, 5000);
```

### 🎯 Exercice pratique 5.3.2

**Objectif :** Système de réaction aux changements

```javascript
// Créer un système qui réagit automatiquement aux changements DOM
class ReactiveDOMSystem {
    constructor() {
        this.observers = new Map();
        this.reactions = new Map();
        this.dependencies = new Map();
        this.computedValues = new Map();
        this.effects = new Set();
    }

    // Observer réactif
    observe(target, options = {}) {
        const observerId = Math.random().toString(36).substr(2, 9);

        const observer = new MutationObserver((mutations) => {
            this.processReactiveMutations(observerId, mutations);
        });

        const config = {
            childList: true,
            attributes: true,
            characterData: true,
            subtree: true,
            ...options
        };

        observer.observe(target, config);

        this.observers.set(observerId, {
            observer,
            target,
            options: config,
            reactions: new Set()
        });

        return observerId;
    }

    // Réaction automatique
    react(observerId, trigger, reaction) {
        const observerData = this.observers.get(observerId);
        if (observerData) {
            observerData.reactions.add({ trigger, reaction });
        }
        return this;
    }

    // Computed values
    computed(getter, setter) {
        const computedId = Math.random().toString(36).substr(2, 9);

        const computed = {
            id: computedId,
            getter,
            setter,
            value: undefined,
            dependencies: new Set(),
            observers: new Set()
        };

        this.computedValues.set(computedId, computed);

        // Premier calcul
        this.calculateComputed(computed);

        return computedId;
    }

    calculateComputed(computed) {
        const newValue = computed.getter();
        computed.value = newValue;
        return newValue;
    }

    // Effets
    effect(callback) {
        const effectId = Math.random().toString(36).substr(2, 9);

        const effect = {
            id: effectId,
            callback,
            dependencies: new Set(),
            cleanup: null
        };

        this.effects.add(effect);

        // Exécuter l'effet
        this.runEffect(effect);

        return () => this.effects.delete(effect);
    }

    runEffect(effect) {
        if (effect.cleanup) {
            effect.cleanup();
        }

        effect.cleanup = effect.callback();
    }

    processReactiveMutations(observerId, mutations) {
        const observerData = this.observers.get(observerId);

        mutations.forEach(mutation => {
            // Déclencher les réactions
            observerData.reactions.forEach(({ trigger, reaction }) => {
                if (this.shouldTriggerReaction(mutation, trigger)) {
                    reaction(mutation);
                }
            });

            // Mettre à jour les computed values
            this.updateComputedValues(mutation);

            // Exécuter les effets
            this.runEffects(mutation);
        });
    }

    shouldTriggerReaction(mutation, trigger) {
        if (trigger.selector && !mutation.target.matches(trigger.selector)) {
            return false;
        }

        if (trigger.type && mutation.type !== trigger.type) {
            return false;
        }

        if (trigger.attribute && mutation.attributeName !== trigger.attribute) {
            return false;
        }

        return true;
    }

    updateComputedValues(mutation) {
        this.computedValues.forEach(computed => {
            if (this.mutationAffectsComputed(mutation, computed)) {
                this.calculateComputed(computed);
                this.notifyComputedObservers(computed);
            }
        });
    }

    mutationAffectsComputed(mutation, computed) {
        // Vérifier si la mutation affecte les dépendances du computed
        const affectedElements = this.getAffectedElements(mutation);

        return computed.dependencies.some(dep =>
            affectedElements.some(element => element.contains(dep) || dep.contains(element))
        );
    }

    getAffectedElements(mutation) {
        const elements = [mutation.target];

        if (mutation.addedNodes) {
            mutation.addedNodes.forEach(node => {
                if (node.nodeType === Node.ELEMENT_NODE) {
                    elements.push(node);
                }
            });
        }

        if (mutation.removedNodes) {
            mutation.removedNodes.forEach(node => {
                if (node.nodeType === Node.ELEMENT_NODE) {
                    elements.push(node);
                }
            });
        }

        return elements;
    }

    notifyComputedObservers(computed) {
        computed.observers.forEach(observer => {
            observer(computed.value);
        });
    }

    runEffects(mutation) {
        this.effects.forEach(effect => {
            if (this.mutationAffectsEffect(mutation, effect)) {
                this.runEffect(effect);
            }
        });
    }

    mutationAffectsEffect(mutation, effect) {
        // Vérifier si la mutation affecte les dépendances de l'effet
        return true; // Simplifié pour l'exemple
    }

    // API pour les réactions
    onElementAdded(selector, callback) {
        return this.react(this.mainObserver, {
            type: 'childList',
            selector
        }, (mutation) => {
            mutation.addedNodes.forEach(node => {
                if (node.matches && node.matches(selector)) {
                    callback(node, mutation);
                }
            });
        });
    }

    onElementRemoved(selector, callback) {
        return this.react(this.mainObserver, {
            type: 'childList',
            selector
        }, (mutation) => {
            mutation.removedNodes.forEach(node => {
                if (node.matches && node.matches(selector)) {
                    callback(node, mutation);
                }
            });
        });
    }

    onAttributeChange(selector, attribute, callback) {
        return this.react(this.mainObserver, {
            type: 'attributes',
            selector,
            attribute
        }, (mutation) => {
            if (mutation.attributeName === attribute) {
                callback(mutation.target, mutation.oldValue, mutation.target.getAttribute(attribute), mutation);
            }
        });
    }

    onTextChange(selector, callback) {
        return this.react(this.mainObserver, {
            type: 'characterData',
            selector
        }, (mutation) => {
            callback(mutation.target, mutation.oldValue, mutation.target.textContent, mutation);
        });
    }

    // Utilitaires
    getComputed(computedId) {
        const computed = this.computedValues.get(computedId);
        return computed ? computed.value : undefined;
    }

    destroy() {
        this.observers.forEach(({ observer }) => observer.disconnect());
        this.observers.clear();
        this.reactions.clear();
        this.computedValues.clear();
        this.effects.clear();
    }
}

// Utilisation
const reactiveSystem = new ReactiveDOMSystem();

// Observer principal
reactiveSystem.mainObserver = reactiveSystem.observe(document.body, {
    childList: true,
    attributes: true,
    characterData: true,
    subtree: true
});

// Réactions automatiques
reactiveSystem
    .onElementAdded('.todo-item', (element, mutation) => {
        console.log('Nouveau todo ajouté:', element.textContent);
        // Animation d'entrée
        element.style.opacity = '0';
        element.style.transform = 'translateY(-20px)';

        requestAnimationFrame(() => {
            element.style.transition = 'all 0.3s ease';
            element.style.opacity = '1';
            element.style.transform = 'translateY(0)';
        });
    })
    .onElementRemoved('.todo-item', (element, mutation) => {
        console.log('Todo supprimé:', element.textContent);
        // Animation de sortie
        element.style.transition = 'all 0.3s ease';
        element.style.opacity = '0';
        element.style.transform = 'scale(0.8)';
    })
    .onAttributeChange('.todo-item', 'completed', (element, oldValue, newValue, mutation) => {
        console.log('Todo status changed:', oldValue, '->', newValue);

        if (newValue === 'true') {
            element.style.backgroundColor = '#e8f5e8';
            element.style.borderColor = '#28a745';
        } else {
            element.style.backgroundColor = '#f8f9fa';
            element.style.borderColor = '#dee2e6';
        }
    })
    .onTextChange('.todo-text', (element, oldText, newText, mutation) => {
        console.log('Todo text changed:', oldText, '->', newText);
        // Mettre à jour les statistiques
        updateTodoStats();
    });

// Computed values
const todoCount = reactiveSystem.computed(() => {
    return document.querySelectorAll('.todo-item').length;
}, (value) => {
    document.getElementById('todo-count').textContent = value;
});

const completedCount = reactiveSystem.computed(() => {
    return document.querySelectorAll('.todo-item[completed]').length;
}, (value) => {
    document.getElementById('completed-count').textContent = value;
});

// Effets
reactiveSystem.effect(() => {
    const total = reactiveSystem.getComputed(todoCount);
    const completed = reactiveSystem.getComputed(completedCount);
    const percentage = total > 0 ? Math.round((completed / total) * 100) : 0;

    document.getElementById('completion-percentage').textContent = `${percentage}%`;
});
```

### ✅ Bonnes pratiques avec MutationObserver

#### ✓ **Configuration optimisée**
```javascript
// ✅ Configuration minimale
const config = {
    attributes: true,
    attributeFilter: ['class', 'data-state'] // Seulement les attributs nécessaires
};

// ✅ Observer spécifique
observer.observe(specificElement, config);

// ❌ Observer global sans filtre
observer.observe(document.body, { subtree: true }); // Moins performant
```

#### ✓ **Gestion des performances**
```javascript
// ✅ Batch des mutations
let mutationBatch = [];
let batchTimeout;

function handleMutations(mutations) {
    mutationBatch.push(...mutations);

    if (batchTimeout) {
        clearTimeout(batchTimeout);
    }

    batchTimeout = setTimeout(() => {
        processMutationBatch(mutationBatch);
        mutationBatch = [];
    }, 16); // 60fps
}

function processMutationBatch(mutations) {
    // Traiter toutes les mutations en une fois
    console.log(`Traitement de ${mutations.length} mutations`);
}
```

#### ✓ **Nettoyage des observers**
```javascript
// ✅ Gestion du cycle de vie
class ComponentWithObserver {
    constructor() {
        this.observers = [];
        this.init();
    }

    init() {
        this.observer = new MutationObserver(this.handleMutations.bind(this));
        this.observer.observe(this.element, { childList: true });

        this.observers.push(this.observer);
    }

    destroy() {
        this.observers.forEach(observer => observer.disconnect());
        this.observers = [];
    }
}
```

#### ✓ **Surveillance intelligente**
```javascript
// ✅ Observer conditionnel
class SmartObserver {
    constructor() {
        this.activeTargets = new Set();
        this.observer = new MutationObserver(this.handleMutations.bind(this));
    }

    observeElement(element) {
        if (this.activeTargets.has(element)) return;

        this.observer.observe(element, {
            childList: true,
            attributes: true,
            subtree: true
        });

        this.activeTargets.add(element);
    }

    stopObserving(element) {
        if (this.activeTargets.has(element)) {
            // L'observer continue mais on ignore les mutations de cet élément
            this.activeTargets.delete(element);
        }
    }

    handleMutations(mutations) {
        mutations.forEach(mutation => {
            if (this.activeTargets.has(mutation.target)) {
                this.processMutation(mutation);
            }
        });
    }
}
```

### 📊 Performance : MutationObserver

| Configuration | Performance | Usage | Complexité |
|---------------|-------------|-------|------------|
| **childList only** | ⭐⭐⭐⭐⭐ | Structure DOM | ⭐⭐ |
| **attributes only** | ⭐⭐⭐⭐⭐ | Changements d'état | ⭐⭐ |
| **subtree** | ⭐⭐⭐ | Arbre complet | ⭐⭐⭐ |
| **all options** | ⭐⭐ | Surveillance complète | ⭐⭐⭐⭐ |
| **with filters** | ⭐⭐⭐⭐⭐ | Surveillance ciblée | ⭐⭐⭐ |

### 🔧 Patterns avancés

#### **Observer en cascade**
```javascript
// ✅ Observers en cascade pour la performance
class CascadingObserver {
    constructor() {
        this.rootObserver = null;
        this.elementObservers = new Map();
        this.mutationQueue = [];
        this.processing = false;
    }

    init() {
        // Observer racine
        this.rootObserver = new MutationObserver((mutations) => {
            this.queueMutations(mutations);
        });

        this.rootObserver.observe(document.body, {
            childList: true,
            subtree: true
        });
    }

    queueMutations(mutations) {
        this.mutationQueue.push(...mutations);

        if (!this.processing) {
            this.processing = true;
            requestAnimationFrame(() => this.processQueue());
        }
    }

    processQueue() {
        const mutations = this.mutationQueue;
        this.mutationQueue = [];

        mutations.forEach(mutation => {
            if (mutation.type === 'childList') {
                this.handleNewElements(mutation.addedNodes);
                this.handleRemovedElements(mutation.removedNodes);
            }
        });

        this.processing = false;
    }

    handleNewElements(nodes) {
        Array.from(nodes).forEach(node => {
            if (node.nodeType === Node.ELEMENT_NODE) {
                this.setupElementObserver(node);
            }
        });
    }

    handleRemovedElements(nodes) {
        Array.from(nodes).forEach(node => {
            if (node.nodeType === Node.ELEMENT_NODE) {
                this.cleanupElementObserver(node);
            }
        });
    }

    setupElementObserver(element) {
        if (this.elementObservers.has(element)) return;

        const observer = new MutationObserver((mutations) => {
            this.handleElementMutations(element, mutations);
        });

        observer.observe(element, {
            attributes: true,
            characterData: true
        });

        this.elementObservers.set(element, observer);
    }

    cleanupElementObserver(element) {
        const observer = this.elementObservers.get(element);
        if (observer) {
            observer.disconnect();
            this.elementObservers.delete(element);
        }
    }
}
```

#### **Observer avec rollback**
```javascript
// ✅ Observer avec capacité de rollback
class ReversibleObserver {
    constructor() {
        this.observer = new MutationObserver(this.handleMutations.bind(this));
        this.history = [];
        this.maxHistory = 100;
        this.currentIndex = -1;
    }

    observe(target, options) {
        this.observer.observe(target, options);
    }

    handleMutations(mutations) {
        // Sauvegarder l'état avant les mutations
        this.saveState();

        // Ajouter les mutations à l'historique
        this.history.push({
            mutations,
            timestamp: Date.now(),
            canUndo: true
        });

        this.currentIndex = this.history.length - 1;

        // Limiter l'historique
        if (this.history.length > this.maxHistory) {
            this.history.shift();
            this.currentIndex--;
        }
    }

    saveState() {
        // Sauvegarder l'état actuel du DOM
        const state = {
            html: document.body.innerHTML,
            scrollTop: window.pageYOffset
        };

        // Ajouter à l'historique si nécessaire
        if (this.currentIndex >= 0) {
            this.history[this.currentIndex].state = state;
        }
    }

    undo() {
        if (this.currentIndex <= 0) return false;

        const previousEntry = this.history[this.currentIndex - 1];
        if (previousEntry && previousEntry.state) {
            document.body.innerHTML = previousEntry.state.html;
            window.scrollTo(0, previousEntry.state.scrollTop);

            this.currentIndex--;
            return true;
        }

        return false;
    }

    redo() {
        if (this.currentIndex >= this.history.length - 1) return false;

        const nextEntry = this.history[this.currentIndex + 1];
        if (nextEntry && nextEntry.state) {
            document.body.innerHTML = nextEntry.state.html;
            window.scrollTo(0, nextEntry.state.scrollTop);

            this.currentIndex++;
            return true;
        }

        return false;
    }

    getHistory() {
        return this.history.map((entry, index) => ({
            index,
            timestamp: entry.timestamp,
            mutations: entry.mutations.length,
            canUndo: index === this.currentIndex
        }));
    }
}
```

### 🎓 Exercice avancé : DOM Watcher

```javascript
// Créer un système de surveillance DOM complet
class DOMWatcher {
    constructor() {
        this.observers = new Map();
        this.plugins = new Map();
        this.filters = new Map();
        this.history = [];
        this.maxHistory = 500;
        this.performanceMonitor = new PerformanceMonitor();
        this.autoCleanup = true;
    }

    // Observer avec plugins
    observe(target, options = {}, plugins = []) {
        const observerId = Math.random().toString(36).substr(2, 9);

        const observer = new MutationObserver((mutations) => {
            const start = performance.now();
            this.processMutationsWithPlugins(observerId, mutations, plugins);
            const end = performance.now();

            this.performanceMonitor.record(end - start, mutations.length);
        });

        const config = {
            childList: true,
            attributes: true,
            characterData: true,
            subtree: true,
            attributeOldValue: true,
            characterDataOldValue: true,
            ...options
        };

        observer.observe(target, config);

        this.observers.set(observerId, {
            observer,
            target,
            options: config,
            plugins,
            created: Date.now(),
            mutationCount: 0
        });

        return observerId;
    }

    processMutationsWithPlugins(observerId, mutations, plugins) {
        const processedMutations = mutations.map(mutation =>
            this.enrichMutation(mutation)
        );

        // Exécuter les plugins
        plugins.forEach(plugin => {
            if (plugin.process) {
                plugin.process(processedMutations);
            }
        });

        // Ajouter à l'historique
        this.addToHistory(processedMutations);

        // Mettre à jour les statistiques
        this.updateObserverStats(observerId, processedMutations.length);
    }

    enrichMutation(mutation) {
        return {
            ...mutation,
            id: Math.random().toString(36).substr(2, 9),
            timestamp: Date.now(),
            targetInfo: this.getTargetInfo(mutation.target),
            impact: this.calculateImpact(mutation),
            performanceCost: this.estimatePerformanceCost(mutation)
        };
    }

    getTargetInfo(element) {
        return {
            tagName: element.tagName,
            id: element.id,
            classes: Array.from(element.classList),
            attributes: this.getElementAttributes(element),
            dimensions: this.getElementDimensions(element),
            position: this.getElementPosition(element),
            depth: this.getElementDepth(element)
        };
    }

    calculateImpact(mutation) {
        let impact = 0;

        switch (mutation.type) {
            case 'childList':
                impact += mutation.addedNodes.length * 5;
                impact += mutation.removedNodes.length * 3;
                break;
            case 'attributes':
                impact += 1;
                if (mutation.attributeName === 'style') impact += 3;
                break;
            case 'characterData':
                impact += 0.5;
                break;
        }

        // Impact selon le type d'élément
        if (mutation.target.matches('video, canvas, iframe, img')) {
            impact *= 2;
        }

        return impact;
    }

    estimatePerformanceCost(mutation) {
        const baseCost = this.calculateImpact(mutation);
        const elementCost = this.getElementCost(mutation.target);
        return baseCost * elementCost;
    }

    getElementCost(element) {
        // Coût approximatif selon le type d'élément
        const costs = {
            'SCRIPT': 10,
            'VIDEO': 8,
            'CANVAS': 7,
            'IFRAME': 6,
            'IMG': 4,
            'DIV': 1,
            'SPAN': 0.5,
            'TEXT': 0.1
        };

        return costs[element.tagName] || 1;
    }

    getElementDepth(element) {
        let depth = 0;
        let current = element.parentElement;

        while (current) {
            depth++;
            current = current.parentElement;
        }

        return depth;
    }

    addToHistory(mutations) {
        this.history.push(...mutations);

        if (this.history.length > this.maxHistory) {
            this.history = this.history.slice(-this.maxHistory);
        }
    }

    updateObserverStats(observerId, mutationCount) {
        const observerData = this.observers.get(observerId);
        if (observerData) {
            observerData.mutationCount += mutationCount;
        }
    }

    // Plugins
    registerPlugin(name, plugin) {
        this.plugins.set(name, plugin);
        return this;
    }

    usePlugin(observerId, pluginName) {
        const observerData = this.observers.get(observerId);
        const plugin = this.plugins.get(pluginName);

        if (observerData && plugin) {
            observerData.plugins.push(plugin);
        }

        return this;
    }

    // Recherche et analyse
    searchMutations(query) {
        return this.history.filter(mutation => {
            return this.matchMutation(mutation, query);
        });
    }

    matchMutation(mutation, query) {
        if (query.type && mutation.type !== query.type) return false;
        if (query.target && !mutation.target.matches(query.target)) return false;
        if (query.attribute && mutation.attributeName !== query.attribute) return false;
        if (query.text && !mutation.target.textContent?.includes(query.text)) return false;

        return true;
    }

    // Analyse de performance
    analyzePerformance() {
        return {
            totalMutations: this.history.length,
            avgProcessingTime: this.performanceMonitor.getAverageTime(),
            highImpactMutations: this.history.filter(m => m.impact > 10),
            performanceBottlenecks: this.identifyBottlenecks(),
            recommendations: this.generateRecommendations()
        };
    }

    identifyBottlenecks() {
        const bottlenecks = [];

        this.observers.forEach((data, id) => {
            if (data.mutationCount > 100) {
                bottlenecks.push({
                    observerId: id,
                    target: data.target.tagName,
                    mutationCount: data.mutationCount,
                    impact: 'high'
                });
            }
        });

        return bottlenecks;
    }

    generateRecommendations() {
        const recommendations = [];

        if (this.performanceMonitor.getAverageTime() > 10) {
            recommendations.push('Optimiser les filtres de mutation');
        }

        if (this.history.length > 200) {
            recommendations.push('Réduire la portée de l\'observation');
        }

        return recommendations;
    }

    // Nettoyage automatique
    enableAutoCleanup() {
        this.autoCleanup = true;

        setInterval(() => {
            this.cleanupInactiveObservers();
        }, 30000); // Toutes les 30 secondes
    }

    cleanupInactiveObservers() {
        const now = Date.now();
        const toRemove = [];

        this.observers.forEach((data, id) => {
            if (now - data.created > 300000) { // 5 minutes
                data.observer.disconnect();
                toRemove.push(id);
            }
        });

        toRemove.forEach(id => {
            this.observers.delete(id);
        });
    }

    destroy() {
        this.observers.forEach(({ observer }) => observer.disconnect());
        this.observers.clear();
        this.history = [];
        this.performanceMonitor.reset();
    }
}

class PerformanceMonitor {
    constructor() {
        this.times = [];
        this.maxSamples = 100;
    }

    record(time, mutationCount) {
        this.times.push({ time, mutationCount, timestamp: Date.now() });

        if (this.times.length > this.maxSamples) {
            this.times.shift();
        }
    }

    getAverageTime() {
        if (this.times.length === 0) return 0;
        return this.times.reduce((sum, entry) => sum + entry.time, 0) / this.times.length;
    }

    getMetrics() {
        return {
            averageTime: this.getAverageTime(),
            totalSamples: this.times.length,
            maxTime: Math.max(...this.times.map(t => t.time)),
            minTime: Math.min(...this.times.map(t => t.time))
        };
    }

    reset() {
        this.times = [];
    }
}

// Utilisation
const watcher = new DOMWatcher();

// Observer avec plugins
watcher.registerPlugin('logger', {
    process: (mutations) => {
        mutations.forEach(mutation => {
            console.log('Mutation:', mutation.type, mutation.targetInfo.tagName);
        });
    }
});

watcher.registerPlugin('analytics', {
    process: (mutations) => {
        mutations.forEach(mutation => {
            // Envoi des données analytics
            sendAnalytics('dom_mutation', {
                type: mutation.type,
                target: mutation.targetInfo.tagName,
                impact: mutation.impact
            });
        });
    }
});

// Observer principal
const observer = watcher.observe(document.body, {
    childList: true,
    attributes: true,
    subtree: true
}, ['logger', 'analytics']);

// Recherche de mutations
setTimeout(() => {
    const buttonMutations = watcher.searchMutations({
        target: 'button',
        type: 'attributes'
    });

    console.log('Mutations sur les boutons:', buttonMutations);
}, 5000);
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les types de mutations surveillés par MutationObserver ?
2. Comment optimiser les performances de MutationObserver ?
3. Quand utiliser les filtres d'attributs ?
4. Comment gérer l'historique des mutations ?
5. Quelles sont les bonnes pratiques pour les observers multiples ?

**Exercice :** Créez un système qui détecte automatiquement les éléments ajoutés dynamiquement et leur applique des styles ou des comportements.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **MutationObserver** : API moderne pour surveiller le DOM
- ✅ **Types** : childList, attributes, characterData
- ✅ **Options** : subtree, attributeFilter, performance
- ✅ **Performance** : Batch processing, filtres, cleanup
- ✅ **Plugins** : Systèmes extensibles, analyse
- ✅ **Histoire** : Historique, rollback, recherche

**Vocabulaire :**
- **MutationObserver** : API de surveillance des changements DOM
- **MutationRecord** : Objet décrivant une mutation
- **childList** : Ajout/suppression d'enfants
- **attributeFilter** : Filtrage des attributs surveillés
- **subtree** : Surveillance de l'arbre complet

### 🚀 Prochain chapitre

Le [Chapitre 4](chapitre4-dom-accessibilite.md) explore le DOM et l'accessibilité (ARIA) pour créer des interfaces inclusives.

---

**📚 Référence :** [MDN MutationObserver](https://developer.mozilla.org/fr/docs/Web/API/MutationObserver)
