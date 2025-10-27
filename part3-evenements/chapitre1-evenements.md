# 📖 Partie 3 : Les événements

## 🎯 Chapitre 1 : Le modèle d'événement du navigateur

### 🎯 Objectifs du chapitre
- Comprendre le système d'événements du navigateur
- Maîtriser les phases de propagation (capturing/bubbling)
- Utiliser addEventListener et removeEventListener
- Gérer les types d'événements principaux
- Optimiser la gestion des événements

---

### 🌟 Introduction

Le modèle d'événement est le mécanisme qui permet au DOM de répondre aux interactions utilisateur et aux changements d'état. Comprendre comment les événements se propagent et comment les gérer efficacement est essentiel pour créer des interfaces interactives.

### 🏗️ Architecture du système d'événements

#### **Modèle DOM Événements**
```
🖱️ Interaction Utilisateur
         ↓
🎯 Cible (Target)
         ↓
📤 Phase de Capture (Capture Phase)
         ↓
🎯 Cible atteinte (Target Phase)
         ↓
📤 Phase de Bulle (Bubbling Phase)
         ↓
🌐 Window / Document
```

#### **Types d'événements**
```javascript
// ✅ Événements souris
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('mousedown', handler);
element.addEventListener('mouseup', handler);
element.addEventListener('mousemove', handler);

// ✅ Événements clavier
element.addEventListener('keydown', handler);
element.addEventListener('keyup', handler);
element.addEventListener('keypress', handler);

// ✅ Événements formulaire
element.addEventListener('submit', handler);
element.addEventListener('change', handler);
element.addEventListener('input', handler);
element.addEventListener('focus', handler);
element.addEventListener('blur', handler);
```

### 📤 Propagation des événements

#### **Phase de capture (Capturing)**
```javascript
// ✅ Capture : du haut vers la cible
document.addEventListener('click', handler, true);  // Capture
element.addEventListener('click', handler, false);  // Bubble (défaut)
```

#### **Phase de bulle (Bubbling)**
```html
<div class="container">
    <button class="btn">Cliquez-moi</button>
</div>
```

```javascript
// ✅ Bubbling : de la cible vers le haut
document.querySelector('.container').addEventListener('click', function(e) {
    console.log('Container cliqué'); // S'exécute après le bouton
});

document.querySelector('.btn').addEventListener('click', function(e) {
    console.log('Bouton cliqué'); // S'exécute en premier
});
```

#### **Arrêt de la propagation**
```javascript
// ✅ Empêcher la propagation
element.addEventListener('click', function(e) {
    e.stopPropagation(); // Arrête le bubbling
    e.stopImmediatePropagation(); // Arrête tous les handlers du même type
});

// ✅ Empêcher l'action par défaut
element.addEventListener('click', function(e) {
    e.preventDefault(); // Empêche le comportement par défaut (ex: submit form)
});
```

### 🎧 Gestion des événements

#### **addEventListener() - Méthode recommandée**
```javascript
// ✅ Gestionnaire moderne
const handler = function(e) {
    console.log('Événement:', e.type);
    console.log('Cible:', e.target);
    console.log('Élément actuel:', e.currentTarget);
};

element.addEventListener('click', handler);

// ✅ Multiple handlers pour le même événement
element.addEventListener('click', handler1);
element.addEventListener('click', handler2);

// ✅ Options d'événement
element.addEventListener('click', handler, {
    capture: false,     // Phase de capture
    once: false,        // S'exécuter une seule fois
    passive: false      // Ne jamais appeler preventDefault()
});
```

#### **removeEventListener() - Nettoyage**
```javascript
// ✅ Supprimer un handler
element.removeEventListener('click', handler);

// ✅ Handler anonyme (impossible à supprimer)
element.addEventListener('click', function(e) {
    // Ne peut pas être supprimé !
});

// ✅ Handler nommé (supprimable)
function namedHandler(e) {
    console.log('Handler nommé');
}
element.addEventListener('click', namedHandler);
element.removeEventListener('click', namedHandler);
```

#### **Propriétés d'événement obsolètes**
```javascript
// ❌ Obsolète (ne pas utiliser)
element.onclick = function() { /* ... */ };
element.onmouseover = function() { /* ... */ };

// ✅ Moderne (recommandé)
element.addEventListener('click', handler);
element.addEventListener('mouseover', handler);
```

### 💡 Encadré : Propriétés de l'objet Event

| Propriété | Type | Description | Exemple |
|-----------|------|-------------|---------|
| **type** | String | Type d'événement | `'click'`, `'keydown'` |
| **target** | Element | Élément qui a déclenché | Le bouton cliqué |
| **currentTarget** | Element | Élément avec le handler | L'élément écouté |
| **bubbles** | Boolean | Propagation en bubbling | `true` pour click |
| **cancelable** | Boolean | Peut être annulé | `true` pour submit |
| **defaultPrevented** | Boolean | preventDefault appelé | Vérification |
| **timestamp** | Number | Timestamp en ms | `Date.now()` |

### 🔍 Exemple de propagation

```html
<!DOCTYPE html>
<html>
<head>
    <title>Propagation des Événements</title>
    <style>
        .grand-parent { padding: 20px; background: #e9ecef; border: 2px solid #495057; }
        .parent { padding: 15px; background: #dee2e6; border: 2px solid #6c757d; }
        .child { padding: 10px; background: #ced4da; border: 2px solid #868e96; }
        .btn { padding: 8px 16px; background: #007bff; color: white; border: none; cursor: pointer; }
        .log { margin: 10px 0; padding: 10px; background: #f8f9fa; border-left: 3px solid #007bff; font-family: monospace; }
    </style>
</head>
<body>
    <h1>Propagation des Événements</h1>

    <div class="grand-parent">
        <div class="parent">
            <div class="child">
                <button class="btn">Cliquez-moi</button>
            </div>
        </div>
    </div>

    <div id="log"></div>

    <script>
        const log = document.getElementById('log');

        function logEvent(message, type = 'info') {
            const entry = document.createElement('div');
            entry.className = `log log-${type}`;
            entry.innerHTML = `<strong>${new Date().toLocaleTimeString()}</strong> ${message}`;
            log.appendChild(entry);

            // Garder seulement les 10 derniers logs
            while (log.children.length > 10) {
                log.removeChild(log.firstChild);
            }
        }

        // Handler pour le grand-parent (capture)
        document.querySelector('.grand-parent').addEventListener('click', function(e) {
            logEvent(`🎯 CAPTURE - Grand-parent (${e.eventPhase})`, 'capture');
        }, true);

        // Handler pour le parent (capture)
        document.querySelector('.parent').addEventListener('click', function(e) {
            logEvent(`🎯 CAPTURE - Parent (${e.eventPhase})`, 'capture');
        }, true);

        // Handler pour le child (capture)
        document.querySelector('.child').addEventListener('click', function(e) {
            logEvent(`🎯 CAPTURE - Child (${e.eventPhase})`, 'capture');
        }, true);

        // Handler pour le bouton (target)
        document.querySelector('.btn').addEventListener('click', function(e) {
            logEvent(`🎯 TARGET - Bouton (${e.eventPhase})`, 'target');
        });

        // Handler pour le child (bubble)
        document.querySelector('.child').addEventListener('click', function(e) {
            logEvent(`📤 BUBBLE - Child (${e.eventPhase})`, 'bubble');
        });

        // Handler pour le parent (bubble)
        document.querySelector('.parent').addEventListener('click', function(e) {
            logEvent(`📤 BUBBLE - Parent (${e.eventPhase})`, 'bubble');
        });

        // Handler pour le grand-parent (bubble)
        document.querySelector('.grand-parent').addEventListener('click', function(e) {
            logEvent(`📤 BUBBLE - Grand-parent (${e.eventPhase})`, 'bubble');
        });

        // Explication des phases
        document.addEventListener('click', function(e) {
            logEvent(`📊 Event Phase: ${e.eventPhase} (1=Capture, 2=Target, 3=Bubble)`, 'info');
        });
    </script>
</body>
</html>
```

### 🖱️ Événements souris

#### **Événements de base**
```javascript
// ✅ Clics
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);
element.addEventListener('contextmenu', handler); // Clic droit

// ✅ Mouvement
element.addEventListener('mousedown', handler);  // Bouton pressé
element.addEventListener('mouseup', handler);    // Bouton relâché
element.addEventListener('mousemove', handler);  // Mouvement

// ✅ Entrée/Sortie
element.addEventListener('mouseenter', handler); // Entrée (pas de bubble)
element.addEventListener('mouseleave', handler); // Sortie (pas de bubble)
element.addEventListener('mouseover', handler);  // Entrée (bubble)
element.addEventListener('mouseout', handler);   // Sortie (bubble)
```

#### **Propriétés des événements souris**
```javascript
element.addEventListener('click', function(e) {
    console.log('Position:', e.clientX, e.clientY);        // Position viewport
    console.log('Page:', e.pageX, e.pageY);               // Position page
    console.log('Screen:', e.screenX, e.screenY);         // Position écran
    console.log('Bouton:', e.button);                     // 0=gauche, 1=milieu, 2=droit
    console.log('Touches:', e.ctrlKey, e.shiftKey, e.altKey); // Modificateurs
});
```

### ⌨️ Événements clavier

#### **Types d'événements**
```javascript
// ✅ Événements de frappe
element.addEventListener('keydown', handler);   // Touche pressée
element.addEventListener('keyup', handler);     // Touche relâchée
element.addEventListener('keypress', handler);  // Caractère (obsolète)

// ✅ Événements de composition
element.addEventListener('input', handler);     // Valeur modifiée
element.addEventListener('change', handler);    // Perte de focus
element.addEventListener('focus', handler);     // Gain de focus
element.addEventListener('blur', handler);      // Perte de focus
```

#### **Propriétés des événements clavier**
```javascript
element.addEventListener('keydown', function(e) {
    console.log('Touche:', e.key);              // 'a', 'Enter', 'ArrowUp'
    console.log('Code:', e.code);               // 'KeyA', 'Enter', 'ArrowUp'
    console.log('Char:', e.charCode);           // Code caractère (keypress)
    console.log('KeyCode:', e.keyCode);         // Code touche (obsolète)
    console.log('Modificateurs:', {
        ctrl: e.ctrlKey,
        shift: e.shiftKey,
        alt: e.altKey,
        meta: e.metaKey
    });
});
```

### 📝 Événements formulaire

#### **Événements de formulaire**
```javascript
// ✅ Soumission
form.addEventListener('submit', function(e) {
    e.preventDefault(); // Empêcher la soumission
    // Traitement personnalisé
});

// ✅ Modification
input.addEventListener('input', handler);   // À chaque modification
input.addEventListener('change', handler);  // Perte de focus
select.addEventListener('change', handler); // Sélection changée

// ✅ Focus
input.addEventListener('focus', handler);   // Gain de focus
input.addEventListener('blur', handler);    // Perte de focus
```

#### **Validation de formulaire**
```javascript
// ✅ Validation en temps réel
function validateInput(input, validator) {
    function handleInput(e) {
        const isValid = validator(e.target.value);

        // Style visuel
        e.target.classList.toggle('valid', isValid);
        e.target.classList.toggle('invalid', !isValid);

        // Message d'erreur
        const errorElement = e.target.nextElementSibling;
        if (errorElement && errorElement.classList.contains('error')) {
            errorElement.textContent = isValid ? '' : 'Valeur invalide';
        }
    }

    input.addEventListener('input', handleInput);
    input.addEventListener('blur', handleInput);
}

// Utilisation
validateInput(emailInput, (value) => {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
});
```

### ⚠️ Attention : Gestion des événements

#### **Éviter les fuites mémoire**
```javascript
// ❌ Fuite mémoire potentielle
element.addEventListener('click', function() {
    // Référence circulaire
});

// ✅ Nettoyer correctement
class EventManager {
    constructor() {
        this.handlers = new Map();
    }

    addEvent(element, event, handler) {
        element.addEventListener(event, handler);
        if (!this.handlers.has(element)) {
            this.handlers.set(element, new Map());
        }
        this.handlers.get(element).set(event, handler);
    }

    removeAllEvents(element) {
        if (this.handlers.has(element)) {
            const elementHandlers = this.handlers.get(element);
            elementHandlers.forEach((handler, event) => {
                element.removeEventListener(event, handler);
            });
            this.handlers.delete(element);
        }
    }

    destroy() {
        this.handlers.forEach((elementHandlers, element) => {
            this.removeAllEvents(element);
        });
        this.handlers.clear();
    }
}
```

#### **Performance des événements**
```javascript
// ✅ Événements passifs (pour le scroll)
element.addEventListener('scroll', handler, { passive: true });

// ✅ Debouncing pour les événements fréquents
function debounce(func, wait) {
    let timeout;
    return function executedFunction(...args) {
        const later = () => {
            clearTimeout(timeout);
            func(...args);
        };
        clearTimeout(timeout);
        timeout = setTimeout(later, wait);
    };
}

// Utilisation
const debouncedResize = debounce(function() {
    console.log('Redimensionnement');
}, 250);

window.addEventListener('resize', debouncedResize);
```

### 🎯 Exercice pratique 3.1.1

**Objectif :** Créer un système de logging d'événements

```html
<!DOCTYPE html>
<html>
<head>
    <title>Event Logger</title>
    <style>
        .event-logger { display: flex; gap: 20px; padding: 20px; }
        .controls { width: 200px; }
        .demo-area { flex: 1; padding: 20px; border: 2px dashed #ccc; min-height: 300px; }
        .log { width: 300px; max-height: 400px; overflow-y: auto; background: #f8f9fa; padding: 10px; }
        .log-entry { margin: 5px 0; padding: 5px; border-left: 3px solid #007bff; font-family: monospace; font-size: 12px; }
        .log-entry.target { border-color: #28a745; background: #d4edda; }
        .log-entry.capture { border-color: #ffc107; background: #fff3cd; }
        .log-entry.bubble { border-color: #dc3545; background: #f8d7da; }
        .btn { padding: 5px 10px; margin: 5px; border: 1px solid #ccc; background: white; cursor: pointer; }
        .btn.active { background: #007bff; color: white; }
    </style>
</head>
<body>
    <h1>Système de Logging d'Événements</h1>

    <div class="event-logger">
        <div class="controls">
            <h3>Événements à écouter</h3>
            <button class="btn" onclick="toggleEvent('click')">Click</button>
            <button class="btn" onclick="toggleEvent('mousedown')">MouseDown</button>
            <button class="btn" onclick="toggleEvent('mousemove')">MouseMove</button>
            <button class="btn" onclick="toggleEvent('keydown')">KeyDown</button>
            <button class="btn" onclick="toggleEvent('focus')">Focus</button>
            <button class="btn" onclick="clearLog()">Effacer</button>
        </div>

        <div class="demo-area">
            <h3>Zone de démonstration</h3>
            <button>Button 1</button>
            <button>Button 2</button>
            <input type="text" placeholder="Input field">
            <div class="nested">
                <span>Span nested</span>
            </div>
        </div>

        <div class="log" id="eventLog"></div>
    </div>

    <script>
        const activeEvents = new Set();
        const eventLog = document.getElementById('eventLog');

        function toggleEvent(eventType) {
            const button = event.getElementsByTagName('button').find(btn =>
                btn.textContent.toLowerCase().includes(eventType.toLowerCase())
            );

            if (activeEvents.has(eventType)) {
                activeEvents.delete(eventType);
                button.classList.remove('active');
                removeEventListeners(eventType);
            } else {
                activeEvents.add(eventType);
                button.classList.add('active');
                addEventListeners(eventType);
            }
        }

        function addEventListeners(eventType) {
            const demoArea = document.querySelector('.demo-area');

            // Capture phase
            demoArea.addEventListener(eventType, (e) => {
                logEvent(e, 'capture');
            }, true);

            // Bubble phase
            demoArea.addEventListener(eventType, (e) => {
                logEvent(e, 'bubble');
            });
        }

        function removeEventListeners(eventType) {
            const demoArea = document.querySelector('.demo-area');
            // Note: removeEventListener nécessite une référence à la fonction exacte
            // Pour simplifier, on réinitialise tous les événements
            demoArea.innerHTML = demoArea.innerHTML; // Recréer les éléments
            activeEvents.forEach(type => addEventListeners(type));
        }

        function logEvent(e, phase) {
            const entry = document.createElement('div');
            entry.className = `log-entry ${phase}`;

            if (e.target === e.currentTarget) {
                entry.classList.add('target');
            }

            const time = new Date().toLocaleTimeString();
            entry.innerHTML = `
                <strong>${time}</strong> ${e.type} on ${e.target.tagName.toLowerCase()}
                (${phase}, ${e.eventPhase})
                ${e.target.textContent?.trim() ? '- ' + e.target.textContent.trim() : ''}
            `;

            eventLog.appendChild(entry);

            // Scroll automatique
            eventLog.scrollTop = eventLog.scrollHeight;

            // Garder seulement 100 entrées
            while (eventLog.children.length > 100) {
                eventLog.removeChild(eventLog.firstChild);
            }
        }

        function clearLog() {
            eventLog.innerHTML = '';
        }

        // Initialisation avec le click
        toggleEvent('click');
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.1.2

**Objectif :** Gestionnaire d'événements avancés

```javascript
// Créer un système d'événements personnalisé
class AdvancedEventManager {
    constructor() {
        this.events = new Map();
        this.handlers = new Map();
        this.options = new Map();
    }

    // Ajouter un handler avec options
    on(element, eventType, handler, options = {}) {
        const key = this.getKey(element, eventType);

        if (!this.events.has(key)) {
            this.events.set(key, new Set());
            this.handlers.set(key, new Map());
            this.options.set(key, options);

            const wrappedHandler = (e) => {
                // Vérifier les conditions
                if (options.selector && !e.target.matches(options.selector)) {
                    return;
                }

                // Exécuter le handler
                handler.call(element, e);

                // Exécuter une seule fois
                if (options.once) {
                    this.off(element, eventType, handler);
                }
            };

            this.handlers.get(key).set(handler, wrappedHandler);
            element.addEventListener(eventType, wrappedHandler, options);
        }
    }

    // Supprimer un handler
    off(element, eventType, handler) {
        const key = this.getKey(element, eventType);

        if (this.handlers.has(key)) {
            const wrappedHandler = this.handlers.get(key).get(handler);
            if (wrappedHandler) {
                element.removeEventListener(eventType, wrappedHandler);
                this.handlers.get(key).delete(handler);

                if (this.handlers.get(key).size === 0) {
                    this.events.delete(key);
                    this.handlers.delete(key);
                    this.options.delete(key);
                }
            }
        }
    }

    // Émettre un événement personnalisé
    emit(element, eventType, data = {}) {
        const event = new CustomEvent(eventType, {
            detail: data,
            bubbles: true,
            cancelable: true
        });

        element.dispatchEvent(event);
        return event;
    }

    // Délégation d'événements
    delegate(parent, eventType, selector, handler, options = {}) {
        this.on(parent, eventType, function(e) {
            const target = e.target.closest(selector);
            if (target) {
                handler.call(target, e);
            }
        }, options);
    }

    // Clé unique pour l'élément et l'événement
    getKey(element, eventType) {
        return `${element.id || element.className}_${eventType}`;
    }

    // Nettoyer tous les événements
    destroy() {
        this.events.forEach((handlers, key) => {
            const [elementId, eventType] = key.split('_');
            const element = document.getElementById(elementId) || document.querySelector(`.${elementId}`);

            if (element) {
                handlers.forEach(handler => {
                    this.off(element, eventType, handler);
                });
            }
        });

        this.events.clear();
        this.handlers.clear();
        this.options.clear();
    }
}

// Utilisation
const eventManager = new AdvancedEventManager();

// Événements avec options
eventManager.on(button, 'click', handleClick, { once: true });
eventManager.on(input, 'input', handleInput, { passive: true });

// Délégation d'événements
eventManager.delegate(container, 'click', '.btn', function(e) {
    console.log('Bouton cliqué:', this.textContent);
});

// Événements personnalisés
eventManager.emit(element, 'custom:event', { data: 'test' });
```

### ✅ Bonnes pratiques d'événements

#### ✓ **Utiliser addEventListener**
```javascript
// ✅ Recommandé
element.addEventListener('click', handler);

// ❌ Obsolète
element.onclick = handler;
```

#### ✓ **Nettoyer les événements**
```javascript
// ✅ Nettoyer correctement
const handler = () => { /* ... */ };
element.addEventListener('click', handler);

// Plus tard...
element.removeEventListener('click', handler);
```

#### ✓ **Utiliser la délégation pour les éléments dynamiques**
```javascript
// ✅ Délégation d'événements
container.addEventListener('click', function(e) {
    if (e.target.matches('.dynamic-btn')) {
        handleDynamicClick(e.target);
    }
});
```

#### ✓ **Événements passifs pour les performances**
```javascript
// ✅ Performance optimisée
element.addEventListener('scroll', handler, { passive: true });
element.addEventListener('touchstart', handler, { passive: true });
```

#### ✓ **Débouncing pour les événements fréquents**
```javascript
// ✅ Éviter les exécutions excessives
function debounce(func, wait) {
    let timeout;
    return function(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => func.apply(this, args), wait);
    };
}

window.addEventListener('resize', debounce(handleResize, 250));
```

### 📊 Performance des événements

| Technique | Performance | Usage |
|-----------|-------------|-------|
| **addEventListener** | ⭐⭐⭐⭐⭐ | Standard moderne |
| **Délégation** | ⭐⭐⭐⭐⭐ | Éléments dynamiques |
| **Passive events** | ⭐⭐⭐⭐⭐ | Scroll, touch |
| **Debouncing** | ⭐⭐⭐⭐⭐ | Resize, input |
| **Propriétés on*** | ⭐⭐⭐ | Simple, obsolète |

### 🔧 Événements personnalisés

#### **Création d'événements custom**
```javascript
// ✅ Événements personnalisés
const customEvent = new CustomEvent('user:login', {
    detail: {
        userId: 123,
        username: 'john_doe'
    },
    bubbles: true,
    cancelable: true
});

element.dispatchEvent(customEvent);

// ✅ Écoute d'événements personnalisés
element.addEventListener('user:login', function(e) {
    console.log('Utilisateur connecté:', e.detail);
});
```

#### **Système d'événements pub/sub**
```javascript
// ✅ Pattern Publisher/Subscriber
class EventBus {
    constructor() {
        this.events = new Map();
    }

    subscribe(event, handler) {
        if (!this.events.has(event)) {
            this.events.set(event, new Set());
        }
        this.events.get(event).add(handler);

        // Retourner une fonction de désabonnement
        return () => {
            this.events.get(event).delete(handler);
            if (this.events.get(event).size === 0) {
                this.events.delete(event);
            }
        };
    }

    publish(event, data) {
        if (this.events.has(event)) {
            this.events.get(event).forEach(handler => {
                handler(data);
            });
        }
    }
}

// Utilisation
const bus = new EventBus();
const unsubscribe = bus.subscribe('user:login', (data) => {
    console.log('Login:', data);
});

bus.publish('user:login', { userId: 123 });
```

### 🎓 Exercice avancé : Event System

```javascript
// Créer un système d'événements complet
class EventSystem {
    constructor() {
        this.events = new Map();
        this.handlers = new Map();
        this.options = new Map();
        this.customEvents = new Map();
    }

    // Gestion des événements natifs
    on(element, eventType, handler, options = {}) {
        const key = this.generateKey(element, eventType);

        if (!this.events.has(key)) {
            this.events.set(key, new Set());
            this.handlers.set(key, new Map());
            this.options.set(key, options);

            const wrappedHandler = this.createWrappedHandler(element, eventType, handler, options);
            this.handlers.get(key).set(handler, wrappedHandler);

            element.addEventListener(eventType, wrappedHandler, options);
        }

        return this;
    }

    off(element, eventType, handler = null) {
        const key = this.generateKey(element, eventType);

        if (this.handlers.has(key)) {
            if (handler) {
                // Supprimer un handler spécifique
                const wrappedHandler = this.handlers.get(key).get(handler);
                if (wrappedHandler) {
                    element.removeEventListener(eventType, wrappedHandler);
                    this.handlers.get(key).delete(handler);
                }
            } else {
                // Supprimer tous les handlers
                this.handlers.get(key).forEach((wrappedHandler, originalHandler) => {
                    element.removeEventListener(eventType, wrappedHandler);
                });
                this.events.delete(key);
                this.handlers.delete(key);
                this.options.delete(key);
            }
        }

        return this;
    }

    // Délégation d'événements
    delegate(parent, eventType, selector, handler, options = {}) {
        this.on(parent, eventType, function(e) {
            const target = e.target.closest(selector);
            if (target) {
                handler.call(target, e);
            }
        }, options);

        return this;
    }

    // Événements personnalisés
    emit(element, eventType, data = {}) {
        const customEvent = new CustomEvent(eventType, {
            detail: data,
            bubbles: true,
            cancelable: true
        });

        element.dispatchEvent(customEvent);
        return customEvent;
    }

    // Handler wrapper avec options
    createWrappedHandler(element, eventType, handler, options) {
        return (e) => {
            // Vérifier les conditions
            if (options.selector && !e.target.matches(options.selector)) {
                return;
            }

            if (options.filter && !options.filter(e)) {
                return;
            }

            // Exécuter le handler
            const result = handler.call(element, e);

            // Exécuter une seule fois
            if (options.once) {
                this.off(element, eventType, handler);
            }

            return result;
        };
    }

    // Clé unique
    generateKey(element, eventType) {
        const id = element.id || element.className || element.tagName;
        return `${id}_${eventType}`;
    }

    // Nettoyage
    destroy() {
        this.events.forEach((handlers, key) => {
            const [elementId, eventType] = key.split('_');
            const element = document.getElementById(elementId) ||
                          document.querySelector(`.${elementId}`) ||
                          document.querySelector(elementId);

            if (element) {
                this.off(element, eventType);
            }
        });

        this.events.clear();
        this.handlers.clear();
        this.options.clear();
        this.customEvents.clear();
    }
}

// Utilisation avancée
const eventSystem = new EventSystem();

// Événements avec filtres
eventSystem.on(input, 'keydown', handleKey, {
    filter: (e) => e.key.length === 1 // Seulement les caractères
});

// Délégation avec conditions
eventSystem.delegate(container, 'click', '.btn', handleButtonClick, {
    filter: (e) => !e.target.disabled
});

// Événements personnalisés
eventSystem.emit(app, 'app:ready', { version: '1.0' });
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les phases de propagation des événements ?
2. Comment arrêter la propagation d'un événement ?
3. Quelle est la différence entre target et currentTarget ?
4. Quand utiliser la délégation d'événements ?
5. Comment optimiser les performances des événements ?

**Exercice :** Créez une fonction qui log les propriétés principales d'un événement.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Propagation** : Capture → Target → Bubble
- ✅ **Gestion** : addEventListener, removeEventListener
- ✅ **Types** : Souris, clavier, formulaire, personnalisés
- ✅ **Performance** : Passive events, debouncing, délégation
- ✅ **Nettoyage** : Éviter les fuites mémoire
- ✅ **Custom** : Événements personnalisés avec CustomEvent

**Vocabulaire :**
- **Bubbling** : Propagation vers les parents
- **Capturing** : Propagation vers les enfants
- **Target** : Élément qui déclenche l'événement
- **Handler** : Fonction de gestion d'événement
- **Délégation** : Gestion centralisée des événements

### 🚀 Prochain chapitre

Le [Chapitre 2](chapitre2-addEventListener.md) explore en détail l'utilisation avancée d'addEventListener et les options d'événement.

---

**📚 Référence :** [MDN Event Reference](https://developer.mozilla.org/fr/docs/Web/Events)
