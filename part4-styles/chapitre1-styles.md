# 📖 Partie 4 : Styles, classes et animations

## 🎨 Chapitre 1 : Modifier les classes et les styles avec JavaScript

### 🎯 Objectifs du chapitre
- Maîtriser la manipulation des classes CSS
- Comprendre les méthodes de modification du style
- Utiliser getComputedStyle pour lire les styles
- Optimiser les modifications de style
- Gérer les transitions et animations CSS

---

### 🌟 Introduction

La manipulation des styles et des classes est essentielle pour créer des interfaces dynamiques et responsives. JavaScript offre plusieurs méthodes pour modifier l'apparence des éléments, chacune avec ses avantages et ses cas d'usage spécifiques.

### 🏷️ Manipulation des classes CSS

#### **className (propriété directe)**
```javascript
// ✅ Modification complète de la chaîne
element.className = 'class1 class2 class3';

// ✅ Ajout de classes
element.className += ' new-class';

// ✅ Suppression de classes
element.className = element.className.replace('old-class', '');

// ✅ Vérification de classe
if (element.className.includes('active')) {
    // Élément actif
}
```

#### **classList (API moderne recommandée)**
```javascript
// ✅ Ajouter des classes
element.classList.add('active', 'visible', 'highlight');

// ✅ Supprimer des classes
element.classList.remove('hidden', 'disabled');

// ✅ Basculer des classes (toggle)
element.classList.toggle('active'); // Ajoute si absent, supprime si présent
element.classList.toggle('visible', condition); // Conditionnel

// ✅ Remplacer une classe
element.classList.replace('old-class', 'new-class');

// ✅ Vérifier la présence
if (element.classList.contains('important')) {
    // Action spécifique
}

// ✅ Obtenir la longueur
console.log(element.classList.length); // Nombre de classes

// ✅ Itération sur les classes
for (let className of element.classList) {
    console.log(className);
}

// ✅ Convertir en Array
const classes = Array.from(element.classList);
const activeClasses = classes.filter(cls => cls.startsWith('active-'));
```

#### **Comparaison className vs classList**
```javascript
// ❌ className - problèmes potentiels
element.className += ' new-class'; // Peut créer des doublons
element.className = element.className.replace('old-class', ''); // Peut affecter d'autres classes

// ✅ classList - plus sûr et pratique
element.classList.add('new-class'); // Pas de doublons
element.classList.remove('old-class'); // Supprime seulement cette classe
```

### 💡 Encadré : Avantages de classList

| Fonctionnalité | className | classList | Recommandation |
|----------------|-----------|-----------|----------------|
| **Ajout** | `+=` (risque doublons) | `add()` | classList |
| **Suppression** | `replace()` (imprécis) | `remove()` | classList |
| **Toggle** | Manuel | `toggle()` | classList |
| **Vérification** | `includes()` | `contains()` | classList |
| **Itération** | `split()` | `for...of` | classList |

### 🎨 Manipulation du style

#### **Style en ligne**
```javascript
// ✅ Propriétés CSS camelCase
element.style.backgroundColor = '#ff0000';
element.style.fontSize = '18px';
element.style.marginTop = '10px';

// ✅ Style CSS
element.style.cssText = 'background: red; font-size: 18px; margin: 10px;';

// ✅ Style objet
Object.assign(element.style, {
    backgroundColor: '#ff0000',
    fontSize: '18px',
    padding: '10px'
});
```

#### **Unités CSS**
```javascript
// ✅ Unités explicites
element.style.width = '100px';
element.style.height = '50%';
element.style.fontSize = '1.2em';
element.style.margin = '10px 20px';

// ✅ Calculs dynamiques
const size = 100;
element.style.width = size + 'px';
element.style.height = (size * 0.6) + 'px';
```

#### **Styles importants**
```javascript
// ✅ Forcer un style (utiliser avec parcimonie)
element.style.setProperty('display', 'block', 'important');

// ✅ Style personnalisé
element.style.setProperty('--theme-color', '#007bff');
element.style.setProperty('--spacing', '1rem');
```

### 🔍 Lecture des styles calculés

#### **getComputedStyle()**
```javascript
// ✅ Styles calculés (après application de tout le CSS)
const computedStyle = window.getComputedStyle(element);

// ✅ Lecture des propriétés
console.log(computedStyle.backgroundColor); // rgb(255, 0, 0)
console.log(computedStyle.fontSize);        // 18px
console.log(computedStyle.display);         // block
console.log(computedStyle.position);        // absolute

// ✅ Styles personnalisés
console.log(computedStyle.getPropertyValue('--theme-color'));
console.log(computedStyle.getPropertyValue('--spacing'));
```

#### **Différence style vs getComputedStyle**
```javascript
// ✅ Style en ligne (direct)
element.style.backgroundColor = 'red';
console.log(element.style.backgroundColor); // "red"

// ✅ Style calculé (résolu)
console.log(getComputedStyle(element).backgroundColor); // "rgb(255, 0, 0)"

// ✅ Héritage CSS
console.log(getComputedStyle(element).fontSize); // Résout l'héritage
```

#### **Détection des styles appliqués**
```javascript
function getAppliedStyles(element) {
    const computed = getComputedStyle(element);
    const styles = {};

    // Propriétés CSS courantes
    const properties = [
        'display', 'position', 'width', 'height', 'margin', 'padding',
        'border', 'background', 'color', 'fontSize', 'fontFamily'
    ];

    properties.forEach(prop => {
        styles[prop] = computed.getPropertyValue(prop);
    });

    return styles;
}
```

### ⚠️ Attention : Performances des modifications de style

#### **Reflow et Repaint**
```javascript
// ✅ Optimiser les modifications groupées
const styles = {
    width: '100px',
    height: '100px',
    backgroundColor: 'red',
    transform: 'translateX(50px)'
};

Object.assign(element.style, styles); // Une seule modification

// ❌ Multiple modifications (plusieurs reflows)
element.style.width = '100px';
element.style.height = '100px';
element.style.backgroundColor = 'red';
```

#### **Hardware acceleration**
```javascript
// ✅ GPU acceleration
element.style.transform = 'translateZ(0)'; // Force hardware acceleration
element.style.willChange = 'transform';    // Optimisation GPU

// ✅ Transitions fluides
element.style.transition = 'transform 0.3s ease';

// ✅ Animations 60fps
element.style.transform = 'translateX(100px)';
```

### 🎯 Exemple pratique : Système de thèmes

```html
<!DOCTYPE html>
<html>
<head>
    <title>Système de Thèmes - Styles Dynamiques</title>
    <style>
        :root {
            --primary-color: #007bff;
            --secondary-color: #6c757d;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
            --dark-color: #343a40;
            --light-color: #f8f9fa;
            --border-radius: 0.375rem;
            --spacing: 1rem;
            --transition: all 0.3s ease;
        }

        .theme-dark {
            --primary-color: #0d6efd;
            --secondary-color: #6c757d;
            --background-color: #212529;
            --text-color: #f8f9fa;
            --border-color: #495057;
        }

        .theme-light {
            --primary-color: #007bff;
            --secondary-color: #6c757d;
            --background-color: #ffffff;
            --text-color: #212529;
            --border-color: #dee2e6;
        }

        .theme-high-contrast {
            --primary-color: #0000ff;
            --secondary-color: #ff0000;
            --background-color: #ffffff;
            --text-color: #000000;
            --border-color: #000000;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--background-color);
            color: var(--text-color);
            transition: var(--transition);
        }

        .theme-selector {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
        }

        .theme-buttons {
            display: flex;
            gap: 10px;
            padding: 10px;
            background: var(--background-color);
            border: 1px solid var(--border-color);
            border-radius: var(--border-radius);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .theme-btn {
            padding: 8px 12px;
            border: 1px solid var(--border-color);
            background: var(--background-color);
            color: var(--text-color);
            border-radius: var(--border-radius);
            cursor: pointer;
            transition: var(--transition);
        }

        .theme-btn:hover {
            background: var(--primary-color);
            color: white;
        }

        .theme-btn.active {
            background: var(--primary-color);
            color: white;
        }

        .card {
            background: var(--background-color);
            border: 1px solid var(--border-color);
            border-radius: var(--border-radius);
            padding: var(--spacing);
            margin: var(--spacing) 0;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            transition: var(--transition);
        }

        .btn {
            padding: 10px 20px;
            border: 1px solid var(--primary-color);
            background: var(--background-color);
            color: var(--primary-color);
            border-radius: var(--border-radius);
            cursor: pointer;
            transition: var(--transition);
        }

        .btn:hover {
            background: var(--primary-color);
            color: white;
        }

        .btn-primary { background: var(--primary-color); color: white; }
        .btn-primary:hover { background: var(--secondary-color); }

        .btn-success { background: var(--success-color); color: white; }
        .btn-danger { background: var(--danger-color); color: white; }
        .btn-warning { background: var(--warning-color); color: var(--dark-color); }
        .btn-info { background: var(--info-color); color: white; }

        .form-input {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            background: var(--background-color);
            color: var(--text-color);
            border-radius: var(--border-radius);
            margin-bottom: 10px;
        }

        .form-input:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 2px rgba(0,123,255,0.25);
        }

        .alert {
            padding: var(--spacing);
            border-radius: var(--border-radius);
            margin-bottom: var(--spacing);
        }

        .alert-success { background: rgba(40, 167, 69, 0.1); color: var(--success-color); border: 1px solid var(--success-color); }
        .alert-danger { background: rgba(220, 53, 69, 0.1); color: var(--danger-color); border: 1px solid var(--danger-color); }
        .alert-warning { background: rgba(255, 193, 7, 0.1); color: var(--warning-color); border: 1px solid var(--warning-color); }
        .alert-info { background: rgba(23, 162, 184, 0.1); color: var(--info-color); border: 1px solid var(--info-color); }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid var(--border-color);
            border-radius: 50%;
            border-top-color: var(--primary-color);
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="theme-selector">
        <div class="theme-buttons">
            <button class="theme-btn active" data-theme="light">☀️ Clair</button>
            <button class="theme-btn" data-theme="dark">🌙 Sombre</button>
            <button class="theme-btn" data-theme="high-contrast">⚫ Contraste</button>
        </div>
    </div>

    <div class="container" style="max-width: 800px; margin: 0 auto; padding: 20px;">
        <h1>Application avec Thèmes Dynamiques</h1>

        <div class="card">
            <h2>Manipulation des Styles</h2>
            <p>Cette application démontre comment modifier les classes et les styles avec JavaScript pour créer des interfaces dynamiques.</p>

            <div style="margin: 20px 0;">
                <input type="text" class="form-input" placeholder="Tapez quelque chose..." id="testInput">
                <div id="styleInfo"></div>
            </div>
        </div>

        <div class="card">
            <h2>Classes CSS Dynamiques</h2>
            <p>Les classes permettent de modifier l'apparence et le comportement des éléments.</p>

            <div style="display: flex; gap: 10px; margin: 20px 0;">
                <button class="btn" onclick="toggleClass('highlight')">Highlight</button>
                <button class="btn" onclick="toggleClass('animate')">Animation</button>
                <button class="btn" onclick="toggleClass('loading')">Loading</button>
                <button class="btn" onclick="addRandomClass()">Classe Aléatoire</button>
            </div>

            <div id="dynamicElement" class="demo-element" style="padding: 20px; border: 2px solid var(--border-color); border-radius: var(--border-radius); transition: var(--transition);">
                Élément de démonstration - Cliquez sur les boutons pour voir les changements
            </div>
        </div>

        <div class="card">
            <h2>Styles Dynamiques</h2>
            <p>Modification directe des propriétés CSS pour des effets personnalisés.</p>

            <div style="display: flex; gap: 10px; margin: 20px 0;">
                <button class="btn" onclick="changeStyle('color')">Couleur</button>
                <button class="btn" onclick="changeStyle('size')">Taille</button>
                <button class="btn" onclick="changeStyle('position')">Position</button>
                <button class="btn" onclick="changeStyle('transform')">Transform</button>
                <button class="btn" onclick="resetStyle()">Reset</button>
            </div>

            <div id="styleElement" class="demo-box" style="width: 100px; height: 100px; background: var(--primary-color); border-radius: var(--border-radius); transition: var(--transition); margin: 20px auto;">
                Box de style
            </div>
        </div>

        <div class="card">
            <h2>Transitions et Animations</h2>
            <p>Utilisation des transitions CSS et des animations JavaScript.</p>

            <div style="display: flex; gap: 10px; margin: 20px 0;">
                <button class="btn btn-primary" onclick="animateElement()">Animer</button>
                <button class="btn btn-success" onclick="transitionElement()">Transition</button>
                <button class="btn btn-warning" onclick="bounceElement()">Rebond</button>
                <button class="btn btn-danger" onclick="shakeElement()">Secouer</button>
            </div>

            <div id="animationElement" class="demo-animation" style="width: 150px; height: 50px; background: linear-gradient(45deg, var(--primary-color), var(--secondary-color)); border-radius: var(--border-radius); margin: 20px auto; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold;">
                Animation
            </div>
        </div>

        <div class="card">
            <h2>Informations sur les Styles</h2>
            <div id="styleAnalysis"></div>
        </div>
    </div>

    <script>
        class ThemeManager {
            constructor() {
                this.currentTheme = 'light';
                this.themes = {
                    light: 'theme-light',
                    dark: 'theme-dark',
                    'high-contrast': 'theme-high-contrast'
                };

                this.init();
            }

            init() {
                // Configuration des boutons de thème
                document.querySelectorAll('.theme-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        this.setTheme(e.target.dataset.theme);
                    });
                });

                // Thème initial
                this.setTheme('light');
            }

            setTheme(themeName) {
                if (this.themes[themeName]) {
                    // Supprimer l'ancien thème
                    document.body.classList.remove(...Object.values(this.themes));

                    // Appliquer le nouveau thème
                    document.body.classList.add(this.themes[themeName]);
                    this.currentTheme = themeName;

                    // Mettre à jour les boutons
                    document.querySelectorAll('.theme-btn').forEach(btn => {
                        btn.classList.toggle('active', btn.dataset.theme === themeName);
                    });

                    // Animer la transition
                    document.body.style.transition = 'background-color 0.3s ease, color 0.3s ease';

                    // Émettre un événement personnalisé
                    document.dispatchEvent(new CustomEvent('themeChanged', {
                        detail: { theme: themeName }
                    }));
                }
            }

            getCurrentTheme() {
                return this.currentTheme;
            }
        }

        class StyleManager {
            constructor() {
                this.demoElement = document.getElementById('dynamicElement');
                this.styleElement = document.getElementById('styleElement');
                this.animationElement = document.getElementById('animationElement');
                this.testInput = document.getElementById('testInput');
                this.styleInfo = document.getElementById('styleInfo');
                this.styleAnalysis = document.getElementById('styleAnalysis');

                this.currentClasses = new Set();
                this.originalStyle = {
                    width: '100px',
                    height: '100px',
                    backgroundColor: 'var(--primary-color)',
                    borderRadius: 'var(--border-radius)',
                    transition: 'var(--transition)'
                };

                this.init();
            }

            init() {
                this.setupEventListeners();
                this.updateStyleAnalysis();
                this.updateInputInfo();
            }

            setupEventListeners() {
                // Input analysis
                this.testInput.addEventListener('input', this.updateInputInfo.bind(this));
                this.testInput.addEventListener('focus', this.updateInputInfo.bind(this));
                this.testInput.addEventListener('blur', this.updateInputInfo.bind(this));

                // Style analysis updates
                document.addEventListener('themeChanged', this.updateStyleAnalysis.bind(this));
            }

            updateInputInfo() {
                const computed = getComputedStyle(this.testInput);
                const info = `
                    <strong>Input Analysis:</strong><br>
                    Width: ${computed.width}<br>
                    Height: ${computed.height}<br>
                    Font Size: ${computed.fontSize}<br>
                    Color: ${computed.color}<br>
                    Background: ${computed.backgroundColor}<br>
                    Border: ${computed.border}<br>
                    Value: "${this.testInput.value}"
                `;

                this.styleInfo.innerHTML = info;
            }

            updateStyleAnalysis() {
                const bodyComputed = getComputedStyle(document.body);
                const primaryBtn = document.querySelector('.btn-primary');

                const analysis = `
                    <strong>Style Analysis:</strong><br>
                    Theme: ${window.themeManager.getCurrentTheme()}<br>
                    Body Background: ${bodyComputed.backgroundColor}<br>
                    Body Color: ${bodyComputed.color}<br>
                    Primary Color: ${getComputedStyle(document.documentElement).getPropertyValue('--primary-color')}<br>
                    Computed Primary: ${getComputedStyle(primaryBtn).backgroundColor}<br>
                    CSS Variables: ${this.getCSSVariables()}
                `;

                this.styleAnalysis.innerHTML = analysis;
            }

            getCSSVariables() {
                const computed = getComputedStyle(document.documentElement);
                const variables = [];

                for (let i = 0; i < computed.length; i++) {
                    const prop = computed[i];
                    if (prop.startsWith('--')) {
                        variables.push(`${prop}: ${computed.getPropertyValue(prop)}`);
                    }
                }

                return variables.slice(0, 5).join(', ') + '...';
            }

            // Manipulation des classes
            toggleClass(className) {
                this.demoElement.classList.toggle(className);
                this.updateCurrentClasses();
            }

            addRandomClass() {
                const randomClasses = ['highlight', 'animate', 'pulse', 'bounce', 'shake', 'glow'];
                const randomClass = randomClasses[Math.floor(Math.random() * randomClasses.length)];
                this.demoElement.classList.add(randomClass);
                this.updateCurrentClasses();
            }

            updateCurrentClasses() {
                this.currentClasses.clear();
                for (let cls of this.demoElement.classList) {
                    this.currentClasses.add(cls);
                }
            }

            // Manipulation des styles
            changeStyle(type) {
                const styles = {
                    color: {
                        backgroundColor: `hsl(${Math.random() * 360}, 70%, 60%)`,
                        borderColor: `hsl(${Math.random() * 360}, 70%, 40%)`
                    },
                    size: {
                        width: `${Math.random() * 200 + 50}px`,
                        height: `${Math.random() * 100 + 50}px`,
                        fontSize: `${Math.random() * 20 + 12}px`
                    },
                    position: {
                        position: 'absolute',
                        left: `${Math.random() * 300}px`,
                        top: `${Math.random() * 200}px`
                    },
                    transform: {
                        transform: `rotate(${Math.random() * 360}deg) scale(${Math.random() * 1.5 + 0.5})`
                    }
                };

                Object.assign(this.styleElement.style, styles[type]);
            }

            resetStyle() {
                Object.assign(this.styleElement.style, this.originalStyle);
            }

            // Animations
            animateElement() {
                this.animationElement.style.animation = 'none';

                setTimeout(() => {
                    this.animationElement.style.animation = `
                        slideIn 0.5s ease-out,
                        bounce 1s ease-in-out 0.5s,
                        fadeOut 0.5s ease-in 2s
                    `;
                }, 10);
            }

            transitionElement() {
                this.animationElement.style.transform = 'translateX(200px) rotate(180deg)';
                this.animationElement.style.background = 'linear-gradient(45deg, var(--success-color), var(--info-color))';
            }

            bounceElement() {
                this.animationElement.style.animation = 'bounce 1s ease-in-out';
            }

            shakeElement() {
                this.animationElement.style.animation = 'shake 0.5s ease-in-out';
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.themeManager = new ThemeManager();
            window.styleManager = new StyleManager();
        });

        // Fonctions globales
        function toggleClass(className) {
            window.styleManager.toggleClass(className);
        }

        function addRandomClass() {
            window.styleManager.addRandomClass();
        }

        function changeStyle(type) {
            window.styleManager.changeStyle(type);
        }

        function resetStyle() {
            window.styleManager.resetStyle();
        }

        function animateElement() {
            window.styleManager.animateElement();
        }

        function transitionElement() {
            window.styleManager.transitionElement();
        }

        function bounceElement() {
            window.styleManager.bounceElement();
        }

        function shakeElement() {
            window.styleManager.shakeElement();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 4.1.1

**Objectif :** Système de classes utilitaires

```javascript
// Créer un système de classes utilitaires
class ClassUtils {
    constructor() {
        this.element = null;
        this.classHistory = [];
        this.maxHistory = 50;
    }

    setElement(element) {
        this.element = element;
        this.classHistory = [];
        return this;
    }

    // Ajouter des classes avec sauvegarde
    add(...classNames) {
        if (!this.element) return this;

        this.saveState();
        this.element.classList.add(...classNames);
        return this;
    }

    // Supprimer des classes avec sauvegarde
    remove(...classNames) {
        if (!this.element) return this;

        this.saveState();
        this.element.classList.remove(...classNames);
        return this;
    }

    // Basculer des classes
    toggle(className, condition = null) {
        if (!this.element) return this;

        this.saveState();

        if (condition === null) {
            this.element.classList.toggle(className);
        } else {
            this.element.classList.toggle(className, condition);
        }

        return this;
    }

    // Remplacer des classes
    replace(oldClass, newClass) {
        if (!this.element) return this;

        this.saveState();
        this.element.classList.replace(oldClass, newClass);
        return this;
    }

    // Vérifier les classes
    has(className) {
        return this.element ? this.element.classList.contains(className) : false;
    }

    // Obtenir toutes les classes
    getAll() {
        return this.element ? Array.from(this.element.classList) : [];
    }

    // Sauvegarder l'état
    saveState() {
        if (!this.element) return;

        const currentClasses = this.getAll();
        this.classHistory.push(currentClasses);

        if (this.classHistory.length > this.maxHistory) {
            this.classHistory.shift();
        }
    }

    // Annuler la dernière modification
    undo() {
        if (this.classHistory.length < 2) return this;

        const previousClasses = this.classHistory.pop();
        this.element.className = previousClasses.join(' ');

        return this;
    }

    // Refaire une modification
    redo() {
        // Pour simplifier, on ne fait que ré-appliquer la dernière classe ajoutée
        return this;
    }

    // Modifier plusieurs classes en une fois
    batch(modifier) {
        this.saveState();
        modifier(this.element.classList);
        return this;
    }

    // Classes conditionnelles
    conditional(conditions) {
        this.saveState();

        Object.entries(conditions).forEach(([className, condition]) => {
            this.element.classList.toggle(className, condition);
        });

        return this;
    }
}

// Utilisation
const classUtils = new ClassUtils().setElement(document.getElementById('myElement'));

// Ajout progressif
classUtils
    .add('card', 'shadow')
    .add('featured')
    .toggle('active', true)
    .conditional({
        'loading': isLoading,
        'error': hasError,
        'success': isSuccess
    });

// Manipulation par lot
classUtils.batch(classList => {
    classList.add('animate', 'fade-in');
    classList.remove('hidden');
});

// Historique
classUtils.undo(); // Annuler la dernière modification
```

### 🎯 Exercice pratique 4.1.2

**Objectif :** Style builder

```javascript
// Créer un constructeur de styles
class StyleBuilder {
    constructor(element) {
        this.element = element;
        this.styles = {};
        this.computedCache = new Map();
        this.cacheTimeout = 1000; // 1 seconde
    }

    // Ajouter un style
    set(property, value, unit = '') {
        const cssProperty = property.replace(/([A-Z])/g, '-$1').toLowerCase();
        this.styles[cssProperty] = value + unit;

        // Appliquer immédiatement si l'élément existe
        if (this.element) {
            this.element.style[cssProperty] = value + unit;
        }

        return this;
    }

    // Ajouter plusieurs styles
    setMultiple(styles) {
        Object.entries(styles).forEach(([property, value]) => {
            this.set(property, value);
        });
        return this;
    }

    // Styles de transformation
    transform(type, ...values) {
        const transforms = {
            translate: (x, y) => `translate(${x}, ${y})`,
            translateX: (x) => `translateX(${x})`,
            translateY: (y) => `translateY(${y})`,
            rotate: (deg) => `rotate(${deg}deg)`,
            scale: (x, y = x) => `scale(${x}, ${y})`,
            skew: (x, y = x) => `skew(${x}deg, ${y}deg)`
        };

        if (transforms[type]) {
            this.set('transform', transforms[type](...values));
        }

        return this;
    }

    // Transitions
    transition(properties, duration = '0.3s', timing = 'ease') {
        const transitionValue = Array.isArray(properties)
            ? properties.join(', ')
            : properties;

        this.set('transition', `${transitionValue} ${duration} ${timing}`);
        return this;
    }

    // Animations CSS
    animation(name, duration = '1s', timing = 'ease', iteration = 1) {
        this.setMultiple({
            animationName: name,
            animationDuration: duration,
            animationTimingFunction: timing,
            animationIterationCount: iteration
        });
        return this;
    }

    // Positionnement
    position(type, values) {
        this.set('position', type);

        if (values) {
            Object.entries(values).forEach(([prop, value]) => {
                this.set(prop, value, 'px');
            });
        }

        return this;
    }

    // Dimensions
    size(width, height = width) {
        this.set('width', width, 'px');
        this.set('height', height, 'px');
        return this;
    }

    // Marges et padding
    spacing(type, values) {
        if (typeof values === 'number') {
            this.set(type, values, 'px');
        } else if (typeof values === 'object') {
            Object.entries(values).forEach(([prop, value]) => {
                this.set(`${type}-${prop}`, value, 'px');
            });
        }
        return this;
    }

    // Couleurs
    color(type, value) {
        const colors = {
            background: value,
            border: value,
            text: value,
            primary: value,
            secondary: value
        };

        if (colors[type]) {
            switch (type) {
                case 'background':
                    this.set('backgroundColor', value);
                    break;
                case 'text':
                    this.set('color', value);
                    break;
                case 'primary':
                    this.set('borderColor', value);
                    this.set('backgroundColor', value);
                    break;
                default:
                    this.set('borderColor', value);
            }
        }

        return this;
    }

    // Lire les styles calculés (avec cache)
    getComputed(property) {
        if (!this.element) return null;

        const cacheKey = `${property}_${Date.now()}`;
        const cached = this.computedCache.get(property);

        if (cached && Date.now() - cached.timestamp < this.cacheTimeout) {
            return cached.value;
        }

        const computed = getComputedStyle(this.element);
        const value = computed.getPropertyValue(property);

        this.computedCache.set(property, {
            value,
            timestamp: Date.now()
        });

        return value;
    }

    // Copier les styles d'un autre élément
    copyFrom(otherElement) {
        const computed = getComputedStyle(otherElement);
        const properties = [
            'width', 'height', 'margin', 'padding', 'border',
            'backgroundColor', 'color', 'fontSize', 'fontFamily'
        ];

        properties.forEach(prop => {
            this.set(prop, computed.getPropertyValue(prop));
        });

        return this;
    }

    // Appliquer tous les styles accumulés
    apply() {
        if (this.element) {
            Object.assign(this.element.style, this.styles);
        }
        return this;
    }

    // Reset des styles
    reset() {
        this.styles = {};
        if (this.element) {
            this.element.style.cssText = '';
        }
        return this;
    }

    // Clone pour un autre élément
    clone(element) {
        const newBuilder = new StyleBuilder(element);
        newBuilder.styles = { ...this.styles };
        newBuilder.apply();
        return newBuilder;
    }
}

// Utilisation
const builder = new StyleBuilder(document.getElementById('myElement'));

// Construction progressive
builder
    .setMultiple({
        width: 200,
        height: 100,
        backgroundColor: '#007bff',
        borderRadius: 8
    })
    .transition(['backgroundColor', 'transform'], '0.3s')
    .transform('translate', 50, 0)
    .color('text', 'white');

// Animation
setTimeout(() => {
    builder
        .transform('rotate', 45)
        .color('background', '#28a745');
}, 1000);
```

### ✅ Bonnes pratiques de styles

#### ✓ **Préférer les classes aux styles en ligne**
```javascript
// ✅ Classes CSS (recommandé)
element.classList.add('highlight', 'active');

// ✅ Style pour les modifications dynamiques
element.style.transform = 'translateX(100px)';

// ❌ Style en ligne pour tout
element.style.color = 'blue';
element.style.fontSize = '18px';
```

#### ✓ **Regrouper les modifications**
```javascript
// ✅ Regrouper pour éviter les reflows multiples
const styles = {
    width: '100px',
    height: '100px',
    backgroundColor: 'red',
    transform: 'translateX(50px)'
};
Object.assign(element.style, styles);

// ❌ Modifications individuelles
element.style.width = '100px';
element.style.height = '100px'; // Reflow séparé
```

#### ✓ **Utiliser CSS variables**
```javascript
// ✅ Variables CSS dynamiques
document.documentElement.style.setProperty('--theme-color', '#007bff');
document.documentElement.style.setProperty('--spacing', '1rem');

// ✅ Lecture des variables
const themeColor = getComputedStyle(document.documentElement)
    .getPropertyValue('--theme-color');
```

#### ✓ **Optimiser les transitions**
```javascript
// ✅ Transitions optimisées
element.style.transition = 'transform 0.3s ease, opacity 0.2s ease';

// ✅ Hardware acceleration
element.style.transform = 'translateZ(0)';
element.style.willChange = 'transform';

// ✅ Éviter les transitions sur les propriétés de layout
element.style.transition = 'transform 0.3s ease'; // ✅
element.style.transition = 'width 0.3s ease'; // ❌ (reflow)
```

### 📊 Performance : Classes vs Styles

| Méthode | Performance | Flexibilité | Maintenance | Recommandation |
|---------|-------------|-------------|-------------|----------------|
| **classList** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Styles statiques |
| **style direct** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Modifications dynamiques |
| **cssText** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Styles multiples |
| **CSS Variables** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Thèmes dynamiques |

### 🔧 Manipulation avancée des styles

#### **Détection des styles supportés**
```javascript
// ✅ Vérifier le support des propriétés CSS
function isStyleSupported(property, value) {
    const element = document.createElement('div');
    element.style[property] = value;
    return element.style[property] === value;
}

// Utilisation
if (isStyleSupported('display', 'flex')) {
    element.style.display = 'flex';
} else {
    element.style.display = 'block';
}
```

#### **Gestion des préfixes vendor**
```javascript
// ✅ Gestion automatique des préfixes
function setStyleWithPrefix(element, property, value) {
    const prefixes = ['', 'webkit', 'moz', 'ms', 'o'];
    const camelProperty = property.replace(/-([a-z])/g, (g) => g[1].toUpperCase());

    prefixes.forEach(prefix => {
        const prefixedProperty = prefix ? prefix + camelProperty.charAt(0).toUpperCase() + camelProperty.slice(1) : camelProperty;
        element.style[prefixedProperty] = value;
    });
}

// Utilisation
setStyleWithPrefix(element, 'transform', 'translateX(100px)');
setStyleWithPrefix(element, 'transition', 'transform 0.3s ease');
```

#### **Animation basée sur les styles**
```javascript
// ✅ Animation fluide avec requestAnimationFrame
class StyleAnimator {
    constructor(element) {
        this.element = element;
        this.animations = new Map();
        this.isAnimating = false;
    }

    animate(property, from, to, duration = 1000, easing = 'ease') {
        const start = performance.now();
        const delta = to - from;

        const animate = (currentTime) => {
            const elapsed = currentTime - start;
            const progress = Math.min(elapsed / duration, 1);

            // Fonction d'easing
            const easedProgress = this.easeInOut(progress);
            const value = from + (delta * easedProgress);

            this.element.style[property] = value + (property.includes('opacity') ? '' : 'px');

            if (progress < 1) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
    }

    easeInOut(t) {
        return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
    }

    // Animation multiple
    animateMultiple(properties, duration = 1000) {
        properties.forEach(({ property, from, to }) => {
            this.animate(property, from, to, duration);
        });
    }
}

// Utilisation
const animator = new StyleAnimator(element);
animator.animateMultiple([
    { property: 'left', from: 0, to: 200 },
    { property: 'top', from: 0, to: 100 },
    { property: 'opacity', from: 0, to: 1 }
], 1000);
```

### 🎓 Exercice avancé : Style System

```javascript
// Créer un système de styles complet
class StyleSystem {
    constructor() {
        this.elements = new Map();
        this.themes = new Map();
        this.animations = new Map();
        this.breakpoints = new Map();
        this.customProperties = new Map();
    }

    // Enregistrer un élément
    register(element, name) {
        this.elements.set(name, element);
        return new StyleBuilder(element);
    }

    // Système de thèmes
    registerTheme(name, properties) {
        this.themes.set(name, properties);

        // Appliquer au document
        Object.entries(properties).forEach(([property, value]) => {
            document.documentElement.style.setProperty(`--theme-${property}`, value);
        });

        return this;
    }

    applyTheme(themeName) {
        const theme = this.themes.get(themeName);
        if (theme) {
            Object.entries(theme).forEach(([property, value]) => {
                document.documentElement.style.setProperty(`--theme-${property}`, value);
            });

            document.body.className = `theme-${themeName}`;
        }

        return this;
    }

    // Breakpoints responsives
    registerBreakpoint(name, minWidth, styles) {
        this.breakpoints.set(name, { minWidth, styles });

        const mediaQuery = window.matchMedia(`(min-width: ${minWidth}px)`);
        mediaQuery.addListener((e) => {
            if (e.matches) {
                this.applyBreakpointStyles(name);
            }
        });

        return this;
    }

    applyBreakpointStyles(breakpointName) {
        const breakpoint = this.breakpoints.get(breakpointName);
        if (breakpoint) {
            this.elements.forEach((element, name) => {
                Object.assign(element.style, breakpoint.styles);
            });
        }
    }

    // Propriétés personnalisées
    setCustomProperty(name, value) {
        this.customProperties.set(name, value);
        document.documentElement.style.setProperty(name, value);
        return this;
    }

    getCustomProperty(name) {
        return this.customProperties.get(name) ||
               getComputedStyle(document.documentElement).getPropertyValue(name);
    }

    // Animations
    createAnimation(name, keyframes) {
        const style = document.createElement('style');
        style.textContent = `
            @keyframes ${name} {
                ${Object.entries(keyframes).map(([percentage, styles]) =>
                    `${percentage} { ${Object.entries(styles).map(([prop, value]) => `${prop}: ${value}`).join('; ')} }`
                ).join('\n')}
            }
        `;

        document.head.appendChild(style);
        this.animations.set(name, style);

        return this;
    }

    animate(name, duration = '1s', timing = 'ease') {
        this.elements.forEach(element => {
            element.style.animation = `${name} ${duration} ${timing}`;
        });

        return this;
    }

    // Utilitaires
    reset() {
        this.elements.forEach(element => {
            element.style.cssText = '';
        });

        document.body.className = '';
        return this;
    }

    getMetrics() {
        return {
            elements: this.elements.size,
            themes: this.themes.size,
            breakpoints: this.breakpoints.size,
            animations: this.animations.size,
            customProperties: this.customProperties.size
        };
    }

    destroy() {
        // Nettoyer les animations
        this.animations.forEach(style => {
            document.head.removeChild(style);
        });

        this.elements.clear();
        this.themes.clear();
        this.breakpoints.clear();
        this.animations.clear();
        this.customProperties.clear();
    }
}

// Utilisation
const styleSystem = new StyleSystem();

// Enregistrer des thèmes
styleSystem
    .registerTheme('light', {
        primaryColor: '#007bff',
        backgroundColor: '#ffffff',
        textColor: '#212529'
    })
    .registerTheme('dark', {
        primaryColor: '#0d6efd',
        backgroundColor: '#212529',
        textColor: '#f8f9fa'
    });

// Enregistrer des éléments
const header = styleSystem.register(document.querySelector('header'), 'header');
const sidebar = styleSystem.register(document.querySelector('sidebar'), 'sidebar');

// Créer des animations
styleSystem.createAnimation('fadeIn', {
    '0%': { opacity: '0', transform: 'translateY(20px)' },
    '100%': { opacity: '1', transform: 'translateY(0)' }
});

// Appliquer un thème
styleSystem.applyTheme('dark');

// Animer les éléments
styleSystem.animate('fadeIn', '0.5s');
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelle est la différence entre className et classList ?
2. Quand utiliser getComputedStyle() ?
3. Comment optimiser les modifications de style ?
4. Quelles sont les bonnes pratiques pour les animations CSS ?
5. Comment gérer les CSS variables dynamiquement ?

**Exercice :** Créez un système qui applique des styles selon les préférences utilisateur (motion, contrast, etc.).

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Classes** : classList (recommandé), className (chaîne)
- ✅ **Styles** : style en ligne, cssText, setProperty
- ✅ **Calculés** : getComputedStyle(), CSS variables
- ✅ **Performance** : Regrouper modifications, hardware acceleration
- ✅ **Thèmes** : CSS variables, transitions, animations
- ✅ **Responsive** : Breakpoints, media queries

**Vocabulaire :**
- **classList** : Interface moderne pour les classes CSS
- **getComputedStyle** : Lecture des styles appliqués
- **CSS Variables** : Propriétés personnalisées (--variable)
- **Hardware acceleration** : Accélération GPU
- **Reflow** : Recalcul du layout

### 🚀 Prochain chapitre

Le [Chapitre 2](chapitre2-gestion-css.md) explore la gestion dynamique du CSS et les techniques avancées de style.

---

**📚 Référence :** [MDN CSS Object Model](https://developer.mozilla.org/fr/docs/Web/API/CSS_Object_Model)
