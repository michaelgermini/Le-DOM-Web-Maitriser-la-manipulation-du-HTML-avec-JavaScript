# 📖 Partie 4 : Styles, classes et animations

## 🎬 Chapitre 3 : Transitions CSS déclenchées par le DOM

### 🎯 Objectifs du chapitre
- Maîtriser les transitions CSS avec JavaScript
- Comprendre les propriétés de transition
- Implémenter des animations fluides
- Optimiser les performances d'animation
- Gérer les états d'animation

---

### 🌟 Introduction

Les transitions CSS permettent de créer des animations fluides entre deux états. Combinées avec JavaScript, elles offrent un contrôle précis sur les interactions utilisateur et les changements d'état de l'interface.

### 🎨 Transitions CSS fondamentales

#### **Propriétés de transition**
```css
/* Transition simple */
.element {
    transition: property duration timing-function delay;
}

/* Transition multiple */
.element {
    transition: background-color 0.3s ease, transform 0.5s ease, opacity 0.2s linear;
}

/* Transition toutes propriétés */
.element {
    transition: all 0.3s ease;
}
```

```javascript
// ✅ Déclenchement par JavaScript
element.style.backgroundColor = 'red';        // Déclenche la transition
element.style.transform = 'translateX(100px)'; // Déclenche la transition
element.classList.add('active');              // Déclenche la transition
```

#### **Propriétés de transition**
```javascript
// ✅ Configuration programmatique
element.style.transitionProperty = 'background-color, transform, opacity';
element.style.transitionDuration = '0.3s, 0.5s, 0.2s';
element.style.transitionTimingFunction = 'ease, ease-in-out, linear';
element.style.transitionDelay = '0s, 0.1s, 0s';

// ✅ Transition CSS
element.style.transition = 'background-color 0.3s ease, transform 0.5s ease-in-out';
```

### 💡 Encadré : Propriétés de transition

| Propriété | Valeurs | Description | Exemple |
|-----------|---------|-------------|---------|
| **transition-property** | `all`, `none`, `property` | Propriétés à animer | `background-color, transform` |
| **transition-duration** | `<time>` | Durée de l'animation | `0.3s`, `500ms` |
| **transition-timing-function** | `ease`, `linear`, `cubic-bezier` | Courbe d'animation | `ease-in-out` |
| **transition-delay** | `<time>` | Délai avant animation | `0.1s` |

### 🎭 Fonctions de timing

#### **Fonctions prédéfinies**
```css
/* Fonctions de timing CSS */
.element {
    transition-timing-function: ease;        /* Accélération douce */
    transition-timing-function: linear;      /* Vitesse constante */
    transition-timing-function: ease-in;     /* Accélération au début */
    transition-timing-function: ease-out;    /* Décélération à la fin */
    transition-timing-function: ease-in-out; /* Accélération puis décélération */
}
```

#### **Cubic-bezier personnalisé**
```javascript
// ✅ Cubic-bezier personnalisé
element.style.transitionTimingFunction = 'cubic-bezier(0.4, 0, 0.2, 1)';

// ✅ Fonctions courantes
const timingFunctions = {
    bounce: 'cubic-bezier(0.68, -0.55, 0.265, 1.55)',
    elastic: 'cubic-bezier(0.175, 0.885, 0.32, 1.275)',
    smooth: 'cubic-bezier(0.4, 0, 0.2, 1)',
    sharp: 'cubic-bezier(0.4, 0, 0.6, 1)'
};

// Application
Object.entries(timingFunctions).forEach(([name, bezier]) => {
    element.style.setProperty(`--timing-${name}`, bezier);
});
```

### ⚡ Transitions déclenchées par le DOM

#### **Transitions sur les classes**
```css
/* CSS */
.btn {
    background: #007bff;
    transition: background-color 0.3s ease;
}

.btn:hover {
    background: #0056b3;
}

.btn.active {
    background: #28a745;
    transform: scale(1.1);
}
```

```javascript
// ✅ Transitions par classes
button.classList.add('active');    // Déclenche transition
button.classList.remove('active'); // Déclenche transition
button.classList.toggle('active'); // Bascule avec transition
```

#### **Transitions par style direct**
```javascript
// ✅ Transition par modification de style
element.style.backgroundColor = '#ff0000'; // Déclenche transition

// ✅ Transition avec transformation
element.style.transform = 'translateX(100px)'; // Déclenche transition

// ✅ Transition avec opacité
element.style.opacity = '0.5'; // Déclenche transition
```

#### **Gestion des transitions**
```javascript
// ✅ Détecter la fin d'une transition
element.addEventListener('transitionend', function(e) {
    console.log('Transition terminée:', e.propertyName);
    console.log('Durée:', e.elapsedTime);
});

// ✅ Événements de transition
element.addEventListener('transitionstart', function(e) {
    console.log('Transition démarrée:', e.propertyName);
});

element.addEventListener('transitionrun', function(e) {
    console.log('Transition en cours:', e.propertyName);
});

element.addEventListener('transitioncancel', function(e) {
    console.log('Transition annulée:', e.propertyName);
});
```

### 🎯 Exemple pratique : Interface de notifications

```html
<!DOCTYPE html>
<html>
<head>
    <title>Notifications avec Transitions</title>
    <style>
        .notification-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            max-width: 400px;
        }

        .notification {
            margin-bottom: 10px;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            transform: translateX(100%);
            opacity: 0;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .notification.show {
            transform: translateX(0);
            opacity: 1;
        }

        .notification.hide {
            transform: translateX(100%);
            opacity: 0;
            margin-bottom: 0;
            max-height: 0;
            padding-top: 0;
            padding-bottom: 0;
            overflow: hidden;
        }

        .notification.success {
            background: linear-gradient(135deg, #d4edda, #c3e6cb);
            border-left: 4px solid #28a745;
            color: #155724;
        }

        .notification.error {
            background: linear-gradient(135deg, #f8d7da, #f5c6cb);
            border-left: 4px solid #dc3545;
            color: #721c24;
        }

        .notification.warning {
            background: linear-gradient(135deg, #fff3cd, #ffeaa7);
            border-left: 4px solid #ffc107;
            color: #856404;
        }

        .notification.info {
            background: linear-gradient(135deg, #d1ecf1, #bee5eb);
            border-left: 4px solid #17a2b8;
            color: #0c5460;
        }

        .notification-content {
            display: flex;
            align-items: flex-start;
            gap: 10px;
        }

        .notification-icon {
            font-size: 18px;
            flex-shrink: 0;
        }

        .notification-text {
            flex: 1;
            font-size: 14px;
            line-height: 1.4;
        }

        .notification-title {
            font-weight: bold;
            margin-bottom: 4px;
        }

        .notification-close {
            background: none;
            border: none;
            font-size: 16px;
            cursor: pointer;
            padding: 0;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0.7;
            transition: opacity 0.2s ease;
        }

        .notification-close:hover {
            opacity: 1;
        }

        .notification-progress {
            position: absolute;
            bottom: 0;
            left: 0;
            height: 3px;
            background: rgba(255,255,255,0.3);
            border-radius: 0 0 8px 8px;
            transition: width linear;
        }

        .notification-actions {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }

        .notification-btn {
            padding: 6px 12px;
            border: none;
            border-radius: 4px;
            font-size: 12px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .notification-btn.primary {
            background: rgba(0,123,255,0.2);
            color: #0056b3;
        }

        .notification-btn.danger {
            background: rgba(220,53,69,0.2);
            color: #721c24;
        }

        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        @keyframes slideOut {
            from { transform: translateX(0); opacity: 1; }
            to { transform: translateX(100%); opacity: 0; }
        }

        @keyframes bounceIn {
            0% { transform: translateX(100%) scale(0.3); opacity: 0; }
            50% { transform: translateX(0) scale(1.05); opacity: 0.8; }
            70% { transform: translateX(0) scale(0.9); opacity: 0.9; }
            100% { transform: translateX(0) scale(1); opacity: 1; }
        }
    </style>
</head>
<body>
    <div class="notification-container" id="notifications"></div>

    <div style="max-width: 600px; margin: 50px auto; padding: 20px;">
        <h1>Système de Notifications</h1>
        <p>Testez les différentes transitions et animations de notifications.</p>

        <div style="display: flex; gap: 10px; margin: 20px 0;">
            <button class="btn" onclick="showNotification('success')">Succès</button>
            <button class="btn" onclick="showNotification('error')">Erreur</button>
            <button class="btn" onclick="showNotification('warning')">Avertissement</button>
            <button class="btn" onclick="showNotification('info')">Information</button>
            <button class="btn" onclick="clearAllNotifications()">Effacer tout</button>
        </div>

        <div style="display: flex; gap: 10px; margin: 20px 0;">
            <button class="btn" onclick="showPersistentNotification()">Notification persistante</button>
            <button class="btn" onclick="showNotificationWithActions()">Avec actions</button>
            <button class="btn" onclick="showLongNotification()">Longue durée</button>
        </div>
    </div>

    <script>
        class NotificationSystem {
            constructor(container) {
                this.container = container;
                this.notifications = new Map();
                this.nextId = 1;
                this.maxNotifications = 5;
            }

            show(type, title, message, options = {}) {
                const id = this.nextId++;

                const notification = this.createNotificationElement(id, type, title, message, options);
                this.container.appendChild(notification);

                // Animation d'entrée
                requestAnimationFrame(() => {
                    notification.classList.add('show');
                    notification.style.animation = 'bounceIn 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55)';
                });

                this.notifications.set(id, { element: notification, options, timer: null });

                // Configuration de la durée
                if (options.duration && options.duration > 0) {
                    const timer = setTimeout(() => {
                        this.hide(id);
                    }, options.duration);

                    this.notifications.get(id).timer = timer;
                }

                // Limiter le nombre de notifications
                this.enforceMaxNotifications();

                return id;
            }

            createNotificationElement(id, type, title, message, options) {
                const notification = document.createElement('div');
                notification.className = `notification ${type}`;
                notification.dataset.id = id;

                const icons = {
                    success: '✅',
                    error: '❌',
                    warning: '⚠️',
                    info: 'ℹ️'
                };

                notification.innerHTML = `
                    <div class="notification-content">
                        <div class="notification-icon">${icons[type] || '📢'}</div>
                        <div class="notification-text">
                            ${title ? `<div class="notification-title">${title}</div>` : ''}
                            <div>${message}</div>
                            ${options.actions ? `
                                <div class="notification-actions">
                                    ${options.actions.map(action => `
                                        <button class="notification-btn ${action.style || 'primary'}" onclick="handleNotificationAction(${id}, '${action.label}')">
                                            ${action.label}
                                        </button>
                                    `).join('')}
                                </div>
                            ` : ''}
                        </div>
                        <button class="notification-close" onclick="hideNotification(${id})">×</button>
                    </div>
                    ${options.progress ? '<div class="notification-progress"></div>' : ''}
                `;

                // Configuration des transitions
                notification.style.transition = 'all 0.3s cubic-bezier(0.4, 0, 0.2, 1)';

                // Gestion du clic sur la notification
                notification.addEventListener('click', (e) => {
                    if (e.target === notification) {
                        this.hide(id);
                    }
                });

                return notification;
            }

            hide(id) {
                const notificationData = this.notifications.get(id);
                if (!notificationData) return;

                const notification = notificationData.element;

                // Animation de sortie
                notification.style.animation = 'slideOut 0.3s cubic-bezier(0.4, 0, 0.2, 1)';
                notification.classList.add('hide');

                // Supprimer après l'animation
                setTimeout(() => {
                    if (notification.parentNode) {
                        notification.parentNode.removeChild(notification);
                    }
                    this.notifications.delete(id);

                    // Nettoyer le timer
                    if (notificationData.timer) {
                        clearTimeout(notificationData.timer);
                    }
                }, 300);
            }

            update(id, newOptions) {
                const notificationData = this.notifications.get(id);
                if (!notificationData) return;

                const notification = notificationData.element;

                // Mettre à jour le contenu si nécessaire
                if (newOptions.title || newOptions.message) {
                    const titleElement = notification.querySelector('.notification-title');
                    const messageElement = notification.querySelector('.notification-text > div:last-child');

                    if (newOptions.title && titleElement) {
                        titleElement.textContent = newOptions.title;
                    }
                    if (newOptions.message && messageElement) {
                        messageElement.textContent = newOptions.message;
                    }
                }

                // Redémarrer le timer si la durée change
                if (newOptions.duration) {
                    if (notificationData.timer) {
                        clearTimeout(notificationData.timer);
                    }

                    notificationData.timer = setTimeout(() => {
                        this.hide(id);
                    }, newOptions.duration);
                }
            }

            enforceMaxNotifications() {
                while (this.notifications.size > this.maxNotifications) {
                    const firstId = this.notifications.keys().next().value;
                    this.hide(firstId);
                }
            }

            clearAll() {
                const ids = Array.from(this.notifications.keys());
                ids.forEach(id => this.hide(id));
            }

            // Animation de progression
            startProgress(id, duration) {
                const notificationData = this.notifications.get(id);
                if (!notificationData) return;

                const progressBar = notificationData.element.querySelector('.notification-progress');
                if (progressBar) {
                    progressBar.style.width = '100%';
                    progressBar.style.transition = `width ${duration}ms linear`;

                    requestAnimationFrame(() => {
                        progressBar.style.width = '0%';
                    });
                }
            }
        }

        // Initialisation
        const notificationSystem = new NotificationSystem(document.getElementById('notifications'));

        // Fonctions globales
        function showNotification(type) {
            const messages = {
                success: 'Opération réussie !',
                error: 'Une erreur s\'est produite.',
                warning: 'Attention, action requise.',
                info: 'Information importante.'
            };

            return notificationSystem.show(type, 'Notification', messages[type], {
                duration: 3000
            });
        }

        function showPersistentNotification() {
            return notificationSystem.show('info', 'Notification persistante',
                'Cette notification reste visible jusqu\'à ce que vous la fermiez.', {
                duration: 0 // Permanente
            });
        }

        function showNotificationWithActions() {
            return notificationSystem.show('warning', 'Action requise',
                'Voulez-vous continuer avec cette action ?',
                {
                    duration: 0,
                    actions: [
                        { label: 'Oui', style: 'primary' },
                        { label: 'Non', style: 'danger' }
                    ]
                }
            );
        }

        function showLongNotification() {
            return notificationSystem.show('info', 'Notification longue',
                'Cette notification a une durée plus longue pour vous permettre de lire le message complet en détail.',
                {
                    duration: 8000
                }
            );
        }

        function hideNotification(id) {
            notificationSystem.hide(id);
        }

        function clearAllNotifications() {
            notificationSystem.clearAll();
        }

        function handleNotificationAction(id, actionLabel) {
            console.log(`Action "${actionLabel}" sur notification ${id}`);

            if (actionLabel === 'Oui') {
                notificationSystem.update(id, {
                    type: 'success',
                    title: 'Action confirmée',
                    message: 'L\'action a été exécutée avec succès.'
                });
            } else {
                notificationSystem.hide(id);
            }
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 4.3.1

**Objectif :** Système d'animations

```javascript
// Créer un système d'animations complet
class AnimationSystem {
    constructor() {
        this.animations = new Map();
        this.activeAnimations = new Set();
        this.keyframes = new Map();
        this.timingFunctions = new Map();
    }

    // Enregistrer une animation CSS
    register(name, keyframes, options = {}) {
        this.keyframes.set(name, keyframes);

        const style = document.createElement('style');
        style.textContent = this.generateKeyframes(name, keyframes);
        document.head.appendChild(style);

        this.animations.set(name, { style, options });
        return this;
    }

    generateKeyframes(name, keyframes) {
        const cssKeyframes = Object.entries(keyframes)
            .map(([percentage, styles]) => {
                const cssStyles = Object.entries(styles)
                    .map(([prop, value]) => `${prop.replace(/([A-Z])/g, '-$1').toLowerCase()}: ${value}`)
                    .join('; ');
                return `  ${percentage} { ${cssStyles}; }`;
            })
            .join('\n');

        return `@keyframes ${name} {\n${cssKeyframes}\n}`;
    }

    // Animer un élément
    animate(element, animationName, options = {}) {
        const animation = this.animations.get(animationName);
        if (!animation) return;

        const {
            duration = '1s',
            timing = 'ease',
            delay = '0s',
            iterations = 1,
            direction = 'normal',
            fill = 'forwards'
        } = options;

        // Configuration de l'animation
        element.style.animation = `${animationName} ${duration} ${timing} ${delay} ${iterations} ${direction} ${fill}`;

        // Gestion des événements
        const animationId = Math.random().toString(36).substr(2, 9);

        element.addEventListener('animationstart', (e) => {
            this.activeAnimations.add(animationId);
        });

        element.addEventListener('animationend', (e) => {
            this.activeAnimations.delete(animationId);

            if (options.onComplete) {
                options.onComplete(e);
            }
        });

        element.addEventListener('animationcancel', (e) => {
            this.activeAnimations.delete(animationId);

            if (options.onCancel) {
                options.onCancel(e);
            }
        });

        return animationId;
    }

    // Transition entre deux états
    transition(element, fromStyles, toStyles, options = {}) {
        const {
            duration = '0.3s',
            timing = 'ease',
            delay = '0s'
        } = options;

        // Appliquer les styles de départ
        Object.assign(element.style, fromStyles);

        // Forcer le reflow
        element.offsetHeight;

        // Configuration de la transition
        element.style.transition = `all ${duration} ${timing} ${delay}`;

        // Appliquer les styles d'arrivée
        requestAnimationFrame(() => {
            Object.assign(element.style, toStyles);

            if (options.onComplete) {
                element.addEventListener('transitionend', function completeHandler(e) {
                    options.onComplete(e);
                    element.removeEventListener('transitionend', completeHandler);
                }, { once: true });
            }
        });

        return this;
    }

    // Animation en séquence
    sequence(element, animations, stagger = 0) {
        animations.forEach((animation, index) => {
            setTimeout(() => {
                this.animate(element, animation.name, animation.options);
            }, index * stagger);
        });

        return this;
    }

    // Animation en parallèle
    parallel(elements, animationName, options = {}) {
        elements.forEach((element, index) => {
            setTimeout(() => {
                this.animate(element, animationName, options);
            }, options.stagger ? index * options.stagger : 0);
        });

        return this;
    }

    // Animation basée sur le scroll
    scrollTrigger(element, animationName, options = {}) {
        const { start = 0, end = 1 } = options;

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                const progress = Math.max(0, Math.min(1, entry.intersectionRatio));

                if (progress >= start && progress <= end) {
                    const animationProgress = (progress - start) / (end - start);
                    this.updateAnimationProgress(element, animationName, animationProgress);
                }
            });
        }, { threshold: Array.from({ length: 101 }, (_, i) => i / 100) });

        observer.observe(element);
        return this;
    }

    updateAnimationProgress(element, animationName, progress) {
        const animation = this.animations.get(animationName);
        if (animation) {
            // Mettre à jour les propriétés CSS selon le progrès
            const keyframes = this.keyframes.get(animationName);
            if (keyframes) {
                const currentFrame = this.interpolateKeyframes(keyframes, progress);
                Object.assign(element.style, currentFrame);
            }
        }
    }

    interpolateKeyframes(keyframes, progress) {
        const percentages = Object.keys(keyframes).map(p => parseFloat(p.replace('%', '')) / 100);
        const sortedPercentages = percentages.sort((a, b) => a - b);

        // Trouver les keyframes encadrantes
        let startFrame = sortedPercentages[0];
        let endFrame = sortedPercentages[sortedPercentages.length - 1];

        for (let i = 0; i < sortedPercentages.length - 1; i++) {
            if (progress >= sortedPercentages[i] && progress <= sortedPercentages[i + 1]) {
                startFrame = sortedPercentages[i];
                endFrame = sortedPercentages[i + 1];
                break;
            }
        }

        // Interpolation
        const startStyles = keyframes[`${startFrame * 100}%`];
        const endStyles = keyframes[`${endFrame * 100}%`];

        if (startFrame === endFrame) {
            return startStyles;
        }

        const localProgress = (progress - startFrame) / (endFrame - startFrame);

        return this.interpolateStyles(startStyles, endStyles, localProgress);
    }

    interpolateStyles(from, to, progress) {
        const result = {};

        Object.keys(from).forEach(property => {
            if (to.hasOwnProperty(property)) {
                const fromValue = this.parseValue(from[property]);
                const toValue = this.parseValue(to[property]);

                if (fromValue.unit === toValue.unit) {
                    const interpolated = fromValue.value + (toValue.value - fromValue.value) * progress;
                    result[property] = interpolated + fromValue.unit;
                } else {
                    result[property] = progress < 0.5 ? from[property] : to[property];
                }
            } else {
                result[property] = from[property];
            }
        });

        return result;
    }

    parseValue(value) {
        const match = value.match(/^([\d.-]+)(.*)$/);
        return match ? { value: parseFloat(match[1]), unit: match[2] } : { value: 0, unit: '' };
    }

    // Fonctions de timing personnalisées
    registerTimingFunction(name, bezier) {
        this.timingFunctions.set(name, bezier);
        return this;
    }

    // Utilitaires
    stop(element, animationName = null) {
        if (animationName) {
            element.style.animation = 'none';
        } else {
            element.style.transition = 'none';
            element.style.animation = 'none';
        }

        return this;
    }

    pause(element) {
        element.style.animationPlayState = 'paused';
        return this;
    }

    resume(element) {
        element.style.animationPlayState = 'running';
        return this;
    }

    // Métriques de performance
    getMetrics() {
        return {
            registeredAnimations: this.animations.size,
            activeAnimations: this.activeAnimations.size,
            keyframes: this.keyframes.size,
            timingFunctions: this.timingFunctions.size
        };
    }
}

// Utilisation
const animationSystem = new AnimationSystem();

// Enregistrer des animations
animationSystem
    .register('fadeIn', {
        '0%': { opacity: '0', transform: 'translateY(20px)' },
        '100%': { opacity: '1', transform: 'translateY(0)' }
    })
    .register('slideIn', {
        '0%': { transform: 'translateX(-100%)' },
        '100%': { transform: 'translateX(0)' }
    })
    .register('bounce', {
        '0%': { transform: 'translateY(0)' },
        '25%': { transform: 'translateY(-10px)' },
        '50%': { transform: 'translateY(0)' },
        '75%': { transform: 'translateY(-5px)' },
        '100%': { transform: 'translateY(0)' }
    });

// Transitions
animationSystem.transition(element, {
    opacity: '0',
    transform: 'scale(0.8)'
}, {
    opacity: '1',
    transform: 'scale(1)'
}, {
    duration: '0.5s',
    timing: 'cubic-bezier(0.4, 0, 0.2, 1)'
});

// Animation basée sur le scroll
animationSystem.scrollTrigger(scrollElement, 'fadeIn', {
    start: 0.2,
    end: 0.8
});
```

### 🎯 Exercice pratique 4.3.2

**Objectif :** Système de transitions d'état

```javascript
// Créer un système de transitions d'état
class StateTransitionSystem {
    constructor(element) {
        this.element = element;
        this.states = new Map();
        this.currentState = null;
        this.transitioning = false;
        this.queue = [];
    }

    // Définir un état
    defineState(name, styles, options = {}) {
        this.states.set(name, {
            styles,
            options,
            transitions: new Map()
        });
        return this;
    }

    // Définir une transition entre états
    defineTransition(fromState, toState, transitionOptions = {}) {
        if (this.states.has(fromState) && this.states.has(toState)) {
            this.states.get(fromState).transitions.set(toState, transitionOptions);
            this.states.get(toState).transitions.set(fromState, transitionOptions);
        }
        return this;
    }

    // Transition vers un état
    async transitionTo(stateName, options = {}) {
        if (this.transitioning) {
            // Mettre en queue
            this.queue.push({ stateName, options });
            return;
        }

        const targetState = this.states.get(stateName);
        if (!targetState) return;

        this.transitioning = true;

        try {
            // Transition de sortie de l'état actuel
            if (this.currentState) {
                await this.exitState(this.currentState);
            }

            // Transition d'entrée vers le nouvel état
            await this.enterState(stateName);

            this.currentState = stateName;

        } finally {
            this.transitioning = false;

            // Traiter la queue
            if (this.queue.length > 0) {
                const next = this.queue.shift();
                this.transitionTo(next.stateName, next.options);
            }
        }
    }

    async exitState(stateName) {
        const state = this.states.get(stateName);
        if (!state) return;

        const exitAnimation = state.options.exitAnimation;
        if (exitAnimation) {
            await this.playAnimation(exitAnimation);
        }
    }

    async enterState(stateName) {
        const state = this.states.get(stateName);
        if (!state) return;

        // Appliquer les styles de l'état
        Object.assign(this.element.style, state.styles);

        // Animation d'entrée
        const enterAnimation = state.options.enterAnimation;
        if (enterAnimation) {
            await this.playAnimation(enterAnimation);
        }
    }

    async playAnimation(animation) {
        return new Promise((resolve) => {
            if (typeof animation === 'string') {
                // Animation CSS
                this.element.style.animation = animation;

                const handleAnimationEnd = () => {
                    this.element.removeEventListener('animationend', handleAnimationEnd);
                    resolve();
                };

                this.element.addEventListener('animationend', handleAnimationEnd);

            } else if (typeof animation === 'object') {
                // Animation personnalisée
                const { duration = 300, timing = 'ease' } = animation;

                this.element.style.transition = `all ${duration}ms ${timing}`;

                // Forcer le reflow
                this.element.offsetHeight;

                // Appliquer les styles finaux
                Object.assign(this.element.style, animation.styles);

                setTimeout(resolve, duration);
            }
        });
    }

    // Transition fluide entre deux états
    async smoothTransition(fromState, toState, progress) {
        const from = this.states.get(fromState);
        const to = this.states.get(toState);

        if (!from || !to) return;

        const currentStyles = {};

        Object.keys(from.styles).forEach(property => {
            if (to.styles.hasOwnProperty(property)) {
                const fromValue = this.parseValue(from.styles[property]);
                const toValue = this.parseValue(to.styles[property]);

                if (fromValue.unit === toValue.unit) {
                    const currentValue = fromValue.value + (toValue.value - fromValue.value) * progress;
                    currentStyles[property] = currentValue + fromValue.unit;
                }
            }
        });

        Object.assign(this.element.style, currentStyles);
    }

    parseValue(value) {
        const match = String(value).match(/^([\d.-]+)(.*)$/);
        return match ? { value: parseFloat(match[1]), unit: match[2] || '' } : { value: 0, unit: '' };
    }

    // Obtenir l'état actuel
    getCurrentState() {
        return this.currentState;
    }

    // Vérifier si une transition est en cours
    isTransitioning() {
        return this.transitioning;
    }

    // Annuler les transitions en cours
    cancel() {
        this.queue = [];
        this.transitioning = false;

        // Arrêter les animations
        this.element.style.animation = 'none';
        this.element.style.transition = 'none';

        return this;
    }
}

// Utilisation
const stateSystem = new StateTransitionSystem(document.getElementById('myElement'));

// Définir des états
stateSystem
    .defineState('idle', {
        backgroundColor: '#007bff',
        transform: 'scale(1)',
        opacity: '1'
    })
    .defineState('hover', {
        backgroundColor: '#28a745',
        transform: 'scale(1.1)',
        opacity: '0.9'
    }, {
        enterAnimation: 'bounceIn 0.3s ease'
    })
    .defineState('active', {
        backgroundColor: '#dc3545',
        transform: 'scale(0.9)',
        opacity: '1'
    }, {
        exitAnimation: 'fadeOut 0.2s ease'
    })
    .defineState('disabled', {
        backgroundColor: '#6c757d',
        transform: 'scale(1)',
        opacity: '0.5'
    });

// Définir les transitions
stateSystem
    .defineTransition('idle', 'hover', { duration: 300 })
    .defineTransition('hover', 'active', { duration: 150 })
    .defineTransition('active', 'idle', { duration: 200 });

// Gestion des événements
element.addEventListener('mouseenter', () => stateSystem.transitionTo('hover'));
element.addEventListener('mouseleave', () => stateSystem.transitionTo('idle'));
element.addEventListener('mousedown', () => stateSystem.transitionTo('active'));
element.addEventListener('mouseup', () => stateSystem.transitionTo('idle'));
```

### ✅ Bonnes pratiques de transitions

#### ✓ **Optimisation des transitions**
```javascript
// ✅ Transitions optimisées
element.style.transition = 'transform 0.3s ease, opacity 0.2s ease';

// ✅ Hardware acceleration
element.style.transform = 'translateZ(0)';
element.style.willChange = 'transform, opacity';

// ✅ Éviter les transitions sur les propriétés de layout
element.style.transition = 'transform 0.3s ease'; // ✅
element.style.transition = 'width 0.3s ease'; // ❌ (reflow)
```

#### ✓ **Gestion des événements de transition**
```javascript
// ✅ Gestion complète des événements
element.addEventListener('transitionstart', handleStart);
element.addEventListener('transitionrun', handleRun);
element.addEventListener('transitionend', handleEnd);
element.addEventListener('transitioncancel', handleCancel);

// ✅ Nettoyage des événements
function handleTransitionEnd(e) {
    console.log('Transition terminée:', e.propertyName);
    element.removeEventListener('transitionend', handleTransitionEnd);
}
```

#### ✓ **Transitions conditionnelles**
```javascript
// ✅ Transitions selon l'état
function updateElementState(element, newState) {
    const transitionProperty = shouldAnimate(element, newState) ? 'all 0.3s ease' : 'none';

    element.style.transition = transitionProperty;

    // Forcer le reflow si nécessaire
    if (transitionProperty === 'none') {
        element.offsetHeight;
        element.style.transition = 'all 0.3s ease';
    }

    // Appliquer le nouvel état
    applyStateStyles(element, newState);
}
```

#### ✓ **Animations performantes**
```javascript
// ✅ Utiliser requestAnimationFrame
function animateElement() {
    let progress = 0;

    function animate(currentTime) {
        progress += 0.01;
        element.style.transform = `translateX(${progress * 100}px)`;

        if (progress < 1) {
            requestAnimationFrame(animate);
        }
    }

    requestAnimationFrame(animate);
}

// ✅ Utiliser CSS animations pour les boucles
element.style.animation = 'pulse 2s infinite';
```

### 📊 Performance : Transitions vs Animations

| Technique | Performance | Usage | Complexité |
|-----------|-------------|-------|------------|
| **CSS Transitions** | ⭐⭐⭐⭐⭐ | Changements d'état | ⭐⭐ |
| **CSS Animations** | ⭐⭐⭐⭐⭐ | Boucles, séquences | ⭐⭐⭐ |
| **requestAnimationFrame** | ⭐⭐⭐⭐⭐ | Animations complexes | ⭐⭐⭐⭐ |
| **setTimeout/setInterval** | ⭐⭐ | Animations simples | ⭐⭐ |

### 🔧 Transitions avancées

#### **Transitions 3D**
```css
/* CSS pour les transitions 3D */
.perspective-container {
    perspective: 1000px;
    perspective-origin: 50% 50%;
}

.element-3d {
    transform-style: preserve-3d;
    transition: transform 0.5s ease;
}
```

```javascript
// ✅ Transitions 3D
element.style.transform = 'rotateX(45deg) rotateY(45deg) translateZ(100px)';
element.style.transform = 'rotateY(180deg) translateZ(50px)';

// ✅ Perspective dynamique
container.style.perspective = '2000px';
element.style.transform = 'rotateY(45deg)';
```

#### **Transitions morphing**
```javascript
// ✅ Morphing de formes
class ShapeMorpher {
    constructor(element) {
        this.element = element;
        this.shapes = new Map();
    }

    defineShape(name, styles) {
        this.shapes.set(name, styles);
        return this;
    }

    morphTo(shapeName, duration = '0.5s') {
        const targetStyles = this.shapes.get(shapeName);
        if (!targetStyles) return;

        // Configuration de la transition
        this.element.style.transition = `all ${duration} cubic-bezier(0.4, 0, 0.2, 1)`;

        // Application des styles
        Object.assign(this.element.style, targetStyles);

        return new Promise((resolve) => {
            this.element.addEventListener('transitionend', resolve, { once: true });
        });
    }

    // Morphing en séquence
    async morphSequence(shapes, duration = 500) {
        for (const shape of shapes) {
            await this.morphTo(shape, `${duration}ms`);
        }
    }
}

// Utilisation
const morpher = new ShapeMorpher(element);
morpher
    .defineShape('square', { borderRadius: '0', width: '100px', height: '100px' })
    .defineShape('circle', { borderRadius: '50%', width: '100px', height: '100px' })
    .defineShape('triangle', { clipPath: 'polygon(50% 0%, 0% 100%, 100% 100%)', width: '100px', height: '100px' });

await morpher.morphSequence(['square', 'circle', 'triangle']);
```

### 🎓 Exercice avancé : Animation Framework

```javascript
// Créer un framework d'animation complet
class AnimationFramework {
    constructor() {
        this.animations = new Map();
        this.tweens = new Map();
        this.timelines = new Map();
        this.easings = new Map();
        this.activeAnimations = new Set();
    }

    // Enregistrer une animation CSS
    register(name, keyframes, options = {}) {
        const style = document.createElement('style');
        style.textContent = this.generateKeyframes(name, keyframes);
        document.head.appendChild(style);

        this.animations.set(name, { style, options });
        return this;
    }

    generateKeyframes(name, keyframes) {
        const cssKeyframes = Object.entries(keyframes)
            .map(([percentage, styles]) => {
                const cssStyles = Object.entries(styles)
                    .map(([prop, value]) => `  ${this.camelToKebab(prop)}: ${value}`)
                    .join(';\n');
                return `  ${percentage} { ${cssStyles}; }`;
            })
            .join('\n');

        return `@keyframes ${name} {\n${cssKeyframes}\n}`;
    }

    camelToKebab(str) {
        return str.replace(/([a-z])([A-Z])/g, '$1-$2').toLowerCase();
    }

    // Créer un tween
    tween(element, from, to, options = {}) {
        const {
            duration = 1000,
            easing = 'easeOut',
            delay = 0,
            onComplete = null,
            onUpdate = null
        } = options;

        const tweenId = Math.random().toString(36).substr(2, 9);
        const startTime = performance.now() + delay;

        const tween = {
            id: tweenId,
            element,
            from: { ...from },
            to: { ...to },
            duration,
            easing: this.getEasingFunction(easing),
            startTime,
            onComplete,
            onUpdate,
            completed: false
        };

        this.tweens.set(tweenId, tween);
        this.startTweenEngine();

        return tweenId;
    }

    startTweenEngine() {
        if (this.activeAnimations.size > 0) return;

        const animate = (currentTime) => {
            let hasActiveTweens = false;

            for (const [id, tween] of this.tweens) {
                if (tween.completed) continue;

                hasActiveTweens = true;
                const elapsed = currentTime - tween.startTime;

                if (elapsed >= 0) {
                    const progress = Math.min(elapsed / tween.duration, 1);
                    const easedProgress = tween.easing(progress);

                    // Calculer les valeurs interpolées
                    const currentValues = {};
                    Object.keys(tween.from).forEach(property => {
                        if (tween.to.hasOwnProperty(property)) {
                            const fromValue = this.parseValue(tween.from[property]);
                            const toValue = this.parseValue(tween.to[property]);

                            if (fromValue.unit === toValue.unit) {
                                const currentValue = fromValue.value + (toValue.value - fromValue.value) * easedProgress;
                                currentValues[property] = currentValue + fromValue.unit;
                            }
                        }
                    });

                    // Appliquer les valeurs
                    Object.assign(tween.element.style, currentValues);

                    // Callback de mise à jour
                    if (tween.onUpdate) {
                        tween.onUpdate(progress, currentValues);
                    }

                    // Vérifier la fin
                    if (progress >= 1) {
                        tween.completed = true;

                        if (tween.onComplete) {
                            tween.onComplete();
                        }
                    }
                } else {
                    hasActiveTweens = true;
                }
            }

            if (hasActiveTweens) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
    }

    parseValue(value) {
        const match = String(value).match(/^([\d.-]+)(.*)$/);
        return match ? { value: parseFloat(match[1]), unit: match[2] || '' } : { value: 0, unit: '' };
    }

    getEasingFunction(name) {
        const easings = {
            linear: t => t,
            easeIn: t => t * t,
            easeOut: t => t * (2 - t),
            easeInOut: t => t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t,
            bounce: t => {
                const n1 = 7.5625;
                const d1 = 2.75;
                if (t < 1 / d1) return n1 * t * t;
                if (t < 2 / d1) return n1 * (t -= 1.5 / d1) * t + 0.75;
                if (t < 2.5 / d1) return n1 * (t -= 2.25 / d1) * t + 0.9375;
                return n1 * (t -= 2.625 / d1) * t + 0.984375;
            }
        };

        return easings[name] || easings.easeOut;
    }

    // Timeline d'animations
    timeline() {
        const timelineId = Math.random().toString(36).substr(2, 9);
        const timeline = {
            id: timelineId,
            animations: [],
            currentTime: 0,
            playing: false,
            paused: false
        };

        this.timelines.set(timelineId, timeline);
        return new Timeline(this, timeline);
    }

    // Contrôle des animations
    play(animationId) {
        const animation = this.animations.get(animationId);
        if (animation) {
            animation.element.style.animationPlayState = 'running';
        }
        return this;
    }

    pause(animationId) {
        const animation = this.animations.get(animationId);
        if (animation) {
            animation.element.style.animationPlayState = 'paused';
        }
        return this;
    }

    stop(animationId) {
        const animation = this.animations.get(animationId);
        if (animation) {
            animation.element.style.animation = 'none';
        }
        return this;
    }

    // Métriques
    getMetrics() {
        return {
            animations: this.animations.size,
            activeTweens: Array.from(this.tweens.values()).filter(t => !t.completed).length,
            timelines: this.timelines.size,
            easings: this.easings.size
        };
    }
}

class Timeline {
    constructor(framework, timeline) {
        this.framework = framework;
        this.timeline = timeline;
    }

    // Ajouter une animation à la timeline
    add(animationName, startTime, options = {}) {
        this.timeline.animations.push({
            name: animationName,
            startTime,
            options
        });
        return this;
    }

    // Ajouter un tween
    tween(element, from, to, startTime, options = {}) {
        const tweenId = this.framework.tween(element, from, to, { ...options, delay: startTime });
        this.timeline.animations.push({
            type: 'tween',
            id: tweenId,
            startTime
        });
        return this;
    }

    // Jouer la timeline
    play() {
        this.timeline.playing = true;
        this.timeline.currentTime = 0;

        const animate = (currentTime) => {
            if (!this.timeline.playing) return;

            this.timeline.currentTime = currentTime - this.startTime;

            // Exécuter les animations
            this.timeline.animations.forEach(animation => {
                if (this.timeline.currentTime >= animation.startTime) {
                    // Animation logic
                }
            });

            requestAnimationFrame(animate);
        };

        this.startTime = performance.now();
        requestAnimationFrame(animate);

        return this;
    }

    pause() {
        this.timeline.paused = true;
        return this;
    }

    stop() {
        this.timeline.playing = false;
        this.timeline.paused = false;
        return this;
    }
}

// Utilisation
const animFramework = new AnimationFramework();

// Enregistrer des animations
animFramework
    .register('fadeIn', {
        '0%': { opacity: '0', transform: 'translateY(20px)' },
        '100%': { opacity: '1', transform: 'translateY(0)' }
    })
    .register('slideIn', {
        '0%': { transform: 'translateX(-100%)' },
        '100%': { transform: 'translateX(0)' }
    });

// Timeline complexe
const timeline = animFramework.timeline();
timeline
    .tween(element1, { opacity: 0 }, { opacity: 1 }, 0)
    .add('slideIn', 500)
    .tween(element2, { scale: 0 }, { scale: 1 }, 1000);

timeline.play();
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelles sont les propriétés de transition CSS ?
2. Comment optimiser les transitions pour les performances ?
3. Quand utiliser les animations CSS vs JavaScript ?
4. Comment gérer les transitions entre plusieurs états ?
5. Quelles sont les bonnes pratiques pour les animations responsives ?

**Exercice :** Créez un système de transitions qui s'adapte automatiquement à la préférence utilisateur pour les animations (prefers-reduced-motion).

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Transitions** : transition-property, duration, timing-function, delay
- ✅ **Timing** : ease, linear, cubic-bezier, fonctions personnalisées
- ✅ **Événements** : transitionstart, transitionend, transitioncancel
- ✅ **Performance** : Hardware acceleration, will-change, optimisations
- ✅ **États** : Transitions entre classes, styles directs, systèmes d'état
- ✅ **Animations** : CSS animations, requestAnimationFrame, timelines

**Vocabulaire :**
- **Timing Function** : Fonction de courbe d'animation
- **Cubic-bezier** : Courbe de Bézier personnalisée
- **Hardware Acceleration** : Accélération GPU
- **Reflow** : Recalcul du layout
- **Repaint** : Redessinage des pixels

### 🚀 Prochain chapitre

Le [Chapitre 4](chapitre4-requestAnimationFrame.md) explore l'animation avec requestAnimationFrame et les techniques avancées d'animation JavaScript.

---

**📚 Référence :** [MDN CSS Transitions](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_Transitions)
