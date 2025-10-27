# 📖 Partie 4 : Styles, classes et animations

## 🎨 Chapitre 2 : Gestion dynamique du CSS

### 🎯 Objectifs du chapitre
- Maîtriser les CSS variables et propriétés personnalisées
- Gérer les feuilles de style dynamiquement
- Comprendre le CSS Object Model (CSSOM)
- Implémenter des systèmes de thèmes avancés
- Optimiser les performances CSS

---

### 🌟 Introduction

La gestion dynamique du CSS permet de créer des interfaces adaptatives et personnalisables. JavaScript offre un contrôle complet sur les feuilles de style, les propriétés CSS, et les variables personnalisées, permettant des expériences utilisateur riches et responsives.

### 🌈 CSS Variables (Propriétés personnalisées)

#### **Déclaration et utilisation**
```css
/* CSS */
:root {
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --spacing: 1rem;
    --border-radius: 0.375rem;
    --transition: all 0.3s ease;
}

.theme-dark {
    --primary-color: #0d6efd;
    --background-color: #212529;
    --text-color: #f8f9fa;
}
```

```javascript
// ✅ Manipulation des CSS variables
document.documentElement.style.setProperty('--primary-color', '#ff0000');
document.documentElement.style.setProperty('--spacing', '2rem');

// ✅ Lecture des variables
const primaryColor = getComputedStyle(document.documentElement)
    .getPropertyValue('--primary-color');

const spacing = getComputedStyle(document.documentElement)
    .getPropertyValue('--spacing');
```

#### **Variables dynamiques**
```javascript
// ✅ Système de variables intelligent
class CSSVariableManager {
    constructor() {
        this.variables = new Map();
        this.observers = new Set();
    }

    set(name, value, element = document.documentElement) {
        element.style.setProperty(name, value);
        this.variables.set(name, value);

        // Notifier les observateurs
        this.observers.forEach(callback => callback(name, value));

        return this;
    }

    get(name, element = document.documentElement) {
        return getComputedStyle(element).getPropertyValue(name).trim();
    }

    // Variables calculées
    compute(name, expression) {
        // Expression simple : calc(var(--a) + var(--b))
        const computedValue = expression.replace(/var\(([^)]+)\)/g, (match, varName) => {
            return this.get(varName);
        });

        this.set(name, computedValue);
        return this;
    }

    // Variables conditionnelles
    conditional(name, condition, trueValue, falseValue) {
        this.set(name, condition ? trueValue : falseValue);
        return this;
    }

    // Interpolation de couleurs
    interpolate(name, fromColor, toColor, progress) {
        const from = this.parseColor(fromColor);
        const to = this.parseColor(toColor);

        const interpolated = {
            r: Math.round(from.r + (to.r - from.r) * progress),
            g: Math.round(from.g + (to.g - from.g) * progress),
            b: Math.round(from.b + (to.b - from.b) * progress),
            a: from.a + (to.a - from.a) * progress
        };

        this.set(name, `rgba(${interpolated.r}, ${interpolated.g}, ${interpolated.b}, ${interpolated.a})`);
        return this;
    }

    parseColor(color) {
        const canvas = document.createElement('canvas');
        const ctx = canvas.getContext('2d');
        ctx.fillStyle = color;
        ctx.fillRect(0, 0, 1, 1);

        const [r, g, b, a] = ctx.getImageData(0, 0, 1, 1).data;
        return { r, g, b, a: a / 255 };
    }

    // Animation des variables
    animate(name, from, to, duration = 1000, easing = 'ease') {
        const start = performance.now();

        const animate = (currentTime) => {
            const elapsed = currentTime - start;
            const progress = Math.min(elapsed / duration, 1);

            const easedProgress = this.easeInOut(progress);
            const value = from + (to - from) * easedProgress;

            this.set(name, value);

            if (progress < 1) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
        return this;
    }

    easeInOut(t) {
        return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
    }

    // Observer les changements
    observe(callback) {
        this.observers.add(callback);
        return () => this.observers.delete(callback);
    }
}

// Utilisation
const cssVars = new CSSVariableManager();
cssVars
    .set('--primary-color', '#007bff')
    .set('--spacing', '1rem')
    .animate('--primary-color', '#007bff', '#ff0000', 2000)
    .interpolate('--gradient', '#007bff', '#28a745', 0.5);
```

### 📄 Manipulation des feuilles de style

#### **CSS Object Model (CSSOM)**
```javascript
// ✅ Accès aux feuilles de style
const stylesheets = document.styleSheets;
console.log('Feuilles de style:', stylesheets.length);

// ✅ Accès à une feuille spécifique
const firstSheet = stylesheets[0];
console.log('Règles CSS:', firstSheet.cssRules.length);

// ✅ Parcourir les règles
for (let rule of firstSheet.cssRules) {
    console.log('Sélecteur:', rule.selectorText);
    console.log('Styles:', rule.style.cssText);
}
```

#### **Création dynamique de CSS**
```javascript
// ✅ Créer une feuille de style
function createStylesheet() {
    const style = document.createElement('style');
    style.textContent = `
        .dynamic-class {
            background: var(--dynamic-bg);
            color: var(--dynamic-color);
            transition: var(--dynamic-transition);
        }

        .dynamic-class:hover {
            transform: scale(1.05);
            background: var(--dynamic-hover-bg);
        }
    `;

    document.head.appendChild(style);
    return style;
}

// ✅ Insertion de règles CSS
function insertCSSRule(selector, styles, index = 0) {
    const stylesheet = document.styleSheets[0];

    if (stylesheet.insertRule) {
        stylesheet.insertRule(`${selector} { ${styles} }`, index);
    } else if (stylesheet.addRule) {
        stylesheet.addRule(selector, styles, index);
    }
}

// Utilisation
insertCSSRule('.dynamic-button', 'background: #007bff; color: white; padding: 10px 20px;');
```

#### **Modification des règles existantes**
```javascript
// ✅ Modifier une règle CSS existante
function updateCSSRule(selector, property, value) {
    for (let sheet of document.styleSheets) {
        for (let rule of sheet.cssRules) {
            if (rule.selectorText === selector) {
                rule.style[property] = value;
                return;
            }
        }
    }
}

// ✅ Ajouter une propriété à une règle
function addCSSProperty(selector, property, value) {
    for (let sheet of document.styleSheets) {
        for (let rule of sheet.cssRules) {
            if (rule.selectorText === selector) {
                rule.style.setProperty(property, value);
                return;
            }
        }
    }
}

// Utilisation
updateCSSRule('.btn', 'backgroundColor', '#28a745');
addCSSProperty('.card', '--shadow', '0 4px 8px rgba(0,0,0,0.1)');
```

### 💡 Encadré : CSSOM vs DOM

| Aspect | CSSOM | DOM |
|--------|-------|-----|
| **Objet** | CSSStyleSheet, CSSRule | Element, Node |
| **Accès** | document.styleSheets | document |
| **Modification** | insertRule, deleteRule | innerHTML, setAttribute |
| **Performance** | Insertion directe CSS | Reflow/Repaint |
| **Usage** | Styles globaux | Styles d'éléments |

### 🎯 Exemple pratique : Système de thèmes avancés

```html
<!DOCTYPE html>
<html>
<head>
    <title>Système de Thèmes Avancés</title>
    <style id="themeStyles">
        /* Styles de base */
        :root {
            --color-primary: #007bff;
            --color-secondary: #6c757d;
            --color-success: #28a745;
            --color-danger: #dc3545;
            --color-warning: #ffc107;
            --color-info: #17a2b8;

            --spacing-xs: 0.25rem;
            --spacing-sm: 0.5rem;
            --spacing-md: 1rem;
            --spacing-lg: 1.5rem;
            --spacing-xl: 3rem;

            --border-radius-sm: 0.25rem;
            --border-radius-md: 0.375rem;
            --border-radius-lg: 0.5rem;

            --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
            --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);

            --transition-fast: 0.15s ease;
            --transition-normal: 0.3s ease;
            --transition-slow: 0.5s ease;
        }

        /* Thèmes */
        .theme-light {
            --bg-primary: #ffffff;
            --bg-secondary: #f8f9fa;
            --text-primary: #212529;
            --text-secondary: #6c757d;
            --border-color: #dee2e6;
        }

        .theme-dark {
            --bg-primary: #212529;
            --bg-secondary: #343a40;
            --text-primary: #f8f9fa;
            --text-secondary: #adb5bd;
            --border-color: #495057;
        }

        .theme-high-contrast {
            --bg-primary: #000000;
            --bg-secondary: #333333;
            --text-primary: #ffffff;
            --text-secondary: #cccccc;
            --border-color: #ffffff;
        }

        /* Composants */
        .theme-container {
            background: var(--bg-primary);
            color: var(--text-primary);
            transition: var(--transition-normal);
        }

        .theme-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--border-radius-md);
            padding: var(--spacing-md);
            box-shadow: var(--shadow-sm);
            transition: var(--transition-normal);
        }

        .theme-button {
            background: var(--color-primary);
            color: white;
            border: none;
            border-radius: var(--border-radius-md);
            padding: var(--spacing-sm) var(--spacing-md);
            cursor: pointer;
            transition: var(--transition-fast);
        }

        .theme-button:hover {
            transform: translateY(-1px);
            box-shadow: var(--shadow-md);
        }

        .theme-input {
            background: var(--bg-primary);
            color: var(--text-primary);
            border: 1px solid var(--border-color);
            border-radius: var(--border-radius-md);
            padding: var(--spacing-sm);
            transition: var(--transition-fast);
        }

        .theme-input:focus {
            outline: none;
            border-color: var(--color-primary);
            box-shadow: 0 0 0 2px rgba(0,123,255,0.25);
        }
    </style>
</head>
<body class="theme-container">
    <div class="theme-selector">
        <h3>Choisir un thème</h3>
        <button class="theme-button" onclick="setTheme('light')">☀️ Clair</button>
        <button class="theme-button" onclick="setTheme('dark')">🌙 Sombre</button>
        <button class="theme-button" onclick="setTheme('high-contrast')">⚫ Contraste</button>
        <button class="theme-button" onclick="customizeTheme()">🎨 Personnaliser</button>
    </div>

    <div class="theme-card">
        <h1>Application à Thèmes</h1>
        <p>Cette application utilise un système de thèmes CSS variables pour une personnalisation complète de l'apparence.</p>

        <div style="margin: 20px 0;">
            <input type="text" class="theme-input" placeholder="Champ de saisie..." style="width: 100%; margin-bottom: 10px;">
            <button class="theme-button">Action</button>
            <button class="theme-button" style="background: var(--color-success);">Succès</button>
            <button class="theme-button" style="background: var(--color-danger);">Danger</button>
        </div>

        <div class="customization-panel" id="customPanel" style="display: none;">
            <h3>Personnalisation</h3>
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;">
                <div>
                    <label>Couleur primaire:</label>
                    <input type="color" id="primaryColor" value="#007bff">
                </div>
                <div>
                    <label>Couleur secondaire:</label>
                    <input type="color" id="secondaryColor" value="#6c757d">
                </div>
                <div>
                    <label>Espacement:</label>
                    <input type="range" id="spacing" min="0.5" max="2" step="0.1" value="1">
                </div>
                <div>
                    <label>Arrondi des coins:</label>
                    <input type="range" id="borderRadius" min="0" max="1" step="0.1" value="0.375">
                </div>
            </div>
            <div style="margin-top: 15px;">
                <button class="theme-button" onclick="applyCustomization()">Appliquer</button>
                <button class="theme-button" onclick="resetCustomization()">Reset</button>
            </div>
        </div>
    </div>

    <div class="theme-card">
        <h2>Variables CSS Actuelles</h2>
        <div id="cssVariables"></div>
    </div>

    <script>
        class AdvancedThemeManager {
            constructor() {
                this.currentTheme = 'light';
                this.customizations = new Map();
                this.themes = {
                    light: {
                        primaryColor: '#007bff',
                        secondaryColor: '#6c757d',
                        backgroundColor: '#ffffff',
                        textColor: '#212529',
                        borderColor: '#dee2e6'
                    },
                    dark: {
                        primaryColor: '#0d6efd',
                        secondaryColor: '#6c757d',
                        backgroundColor: '#212529',
                        textColor: '#f8f9fa',
                        borderColor: '#495057'
                    },
                    'high-contrast': {
                        primaryColor: '#0000ff',
                        secondaryColor: '#ff0000',
                        backgroundColor: '#000000',
                        textColor: '#ffffff',
                        borderColor: '#ffffff'
                    }
                };

                this.init();
            }

            init() {
                this.setupCustomizationPanel();
                this.updateVariablesDisplay();
                this.setTheme('light');
            }

            setTheme(themeName) {
                if (this.themes[themeName]) {
                    this.currentTheme = themeName;
                    const theme = this.themes[themeName];

                    // Appliquer le thème
                    Object.entries(theme).forEach(([property, value]) => {
                        document.documentElement.style.setProperty(`--${property.replace(/([A-Z])/g, '-$1').toLowerCase()}`, value);
                    });

                    // Ajouter la classe de thème
                    document.body.className = `theme-container theme-${themeName}`;

                    this.updateVariablesDisplay();

                    // Émettre un événement
                    document.dispatchEvent(new CustomEvent('themeChanged', {
                        detail: { theme: themeName, properties: theme }
                    }));
                }
            }

            setupCustomizationPanel() {
                const panel = document.getElementById('customPanel');
                const inputs = panel.querySelectorAll('input');

                inputs.forEach(input => {
                    input.addEventListener('input', (e) => {
                        this.previewCustomization(e.target);
                    });
                });
            }

            previewCustomization(input) {
                const property = input.id.replace(/([A-Z])/g, '-$1').toLowerCase();
                let value = input.value;

                // Conversion des unités
                if (input.type === 'range') {
                    if (input.id === 'spacing') {
                        value = value + 'rem';
                    } else if (input.id === 'borderRadius') {
                        value = value + 'rem';
                    }
                }

                // Appliquer la prévisualisation
                document.documentElement.style.setProperty(`--${property}`, value);

                // Sauvegarder temporairement
                this.customizations.set(property, value);
            }

            applyCustomization() {
                // Appliquer définitivement les personnalisations
                this.customizations.forEach((value, property) => {
                    document.documentElement.style.setProperty(`--${property}`, value);
                });

                this.updateVariablesDisplay();

                // Masquer le panneau
                document.getElementById('customPanel').style.display = 'none';

                // Sauvegarder les préférences
                localStorage.setItem('customTheme', JSON.stringify({
                    theme: this.currentTheme,
                    customizations: Object.fromEntries(this.customizations)
                }));
            }

            resetCustomization() {
                // Reset des personnalisations
                this.customizations.clear();

                // Ré-appliquer le thème actuel
                this.setTheme(this.currentTheme);

                // Reset des inputs
                document.getElementById('primaryColor').value = '#007bff';
                document.getElementById('secondaryColor').value = '#6c757d';
                document.getElementById('spacing').value = '1';
                document.getElementById('borderRadius').value = '0.375';
            }

            updateVariablesDisplay() {
                const container = document.getElementById('cssVariables');
                const computed = getComputedStyle(document.documentElement);

                const variables = [];
                for (let i = 0; i < computed.length; i++) {
                    const property = computed[i];
                    if (property.startsWith('--')) {
                        const value = computed.getPropertyValue(property);
                        variables.push(`<code>${property}: ${value}</code>`);
                    }
                }

                container.innerHTML = variables.join('<br>');
            }

            loadCustomTheme() {
                const saved = localStorage.getItem('customTheme');
                if (saved) {
                    const { theme, customizations } = JSON.parse(saved);
                    this.setTheme(theme);
                    Object.entries(customizations).forEach(([property, value]) => {
                        document.documentElement.style.setProperty(`--${property}`, value);
                        this.customizations.set(property, value);
                    });
                }
            }

            // Animation de transition entre thèmes
            transitionToTheme(themeName, duration = 300) {
                const startTheme = this.themes[this.currentTheme];
                const endTheme = this.themes[themeName];

                if (!startTheme || !endTheme) return;

                // Animation des couleurs
                Object.keys(startTheme).forEach(property => {
                    if (property.includes('Color')) {
                        const startColor = startTheme[property];
                        const endColor = endTheme[property];

                        // Interpolation de couleur
                        this.animateColor(property, startColor, endColor, duration);
                    }
                });

                // Changer le thème après l'animation
                setTimeout(() => {
                    this.setTheme(themeName);
                }, duration);
            }

            animateColor(property, fromColor, toColor, duration) {
                const steps = 60; // 60fps
                const stepDuration = duration / steps;

                for (let i = 0; i <= steps; i++) {
                    setTimeout(() => {
                        const progress = i / steps;
                        const interpolatedColor = this.interpolateColor(fromColor, toColor, progress);
                        document.documentElement.style.setProperty(`--${property.replace(/([A-Z])/g, '-$1').toLowerCase()}`, interpolatedColor);
                    }, i * stepDuration);
                }
            }

            interpolateColor(from, to, progress) {
                const fromRgb = this.hexToRgb(from);
                const toRgb = this.hexToRgb(to);

                const r = Math.round(fromRgb.r + (toRgb.r - fromRgb.r) * progress);
                const g = Math.round(fromRgb.g + (toRgb.g - fromRgb.g) * progress);
                const b = Math.round(fromRgb.b + (toRgb.b - fromRgb.b) * progress);

                return `rgb(${r}, ${g}, ${b})`;
            }

            hexToRgb(hex) {
                const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
                return result ? {
                    r: parseInt(result[1], 16),
                    g: parseInt(result[2], 16),
                    b: parseInt(result[3], 16)
                } : null;
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.themeManager = new AdvancedThemeManager();
            window.themeManager.loadCustomTheme();
        });

        // Fonctions globales
        function setTheme(themeName) {
            window.themeManager.setTheme(themeName);
        }

        function customizeTheme() {
            const panel = document.getElementById('customPanel');
            panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
        }

        function applyCustomization() {
            window.themeManager.applyCustomization();
        }

        function resetCustomization() {
            window.themeManager.resetCustomization();
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 4.2.1

**Objectif :** Système de styles responsives

```javascript
// Créer un système de styles adaptatifs
class ResponsiveStyleManager {
    constructor() {
        this.breakpoints = new Map();
        this.mediaQueries = new Map();
        this.currentBreakpoint = null;
        this.observers = new Set();

        this.init();
    }

    init() {
        // Breakpoints par défaut
        this.registerBreakpoint('mobile', 0, 767, {
            fontSize: '14px',
            padding: '10px',
            gridColumns: 1
        });

        this.registerBreakpoint('tablet', 768, 1023, {
            fontSize: '16px',
            padding: '15px',
            gridColumns: 2
        });

        this.registerBreakpoint('desktop', 1024, 9999, {
            fontSize: '18px',
            padding: '20px',
            gridColumns: 3
        });

        // Écouter les changements de taille
        window.addEventListener('resize', this.handleResize.bind(this));
        this.handleResize(); // Initial
    }

    registerBreakpoint(name, minWidth, maxWidth, styles) {
        this.breakpoints.set(name, { minWidth, maxWidth, styles });

        const mediaQuery = window.matchMedia(`(min-width: ${minWidth}px) and (max-width: ${maxWidth}px)`);

        mediaQuery.addListener((e) => {
            if (e.matches) {
                this.applyBreakpoint(name);
            }
        });

        this.mediaQueries.set(name, mediaQuery);

        // Vérifier si le breakpoint actuel correspond
        if (window.innerWidth >= minWidth && window.innerWidth <= maxWidth) {
            this.applyBreakpoint(name);
        }

        return this;
    }

    applyBreakpoint(breakpointName) {
        if (this.currentBreakpoint === breakpointName) return;

        this.currentBreakpoint = breakpointName;
        const breakpoint = this.breakpoints.get(breakpointName);

        if (breakpoint) {
            // Appliquer les styles
            Object.entries(breakpoint.styles).forEach(([property, value]) => {
                document.documentElement.style.setProperty(`--responsive-${property}`, value);
            });

            // Notifier les observateurs
            this.observers.forEach(callback => callback(breakpointName, breakpoint.styles));
        }
    }

    handleResize() {
        // Trouver le breakpoint actuel
        let currentBreakpoint = null;

        for (const [name, breakpoint] of this.breakpoints) {
            if (window.innerWidth >= breakpoint.minWidth && window.innerWidth <= breakpoint.maxWidth) {
                currentBreakpoint = name;
                break;
            }
        }

        if (currentBreakpoint) {
            this.applyBreakpoint(currentBreakpoint);
        }
    }

    // Styles conditionnels
    applyConditionalStyles(element, styles) {
        const breakpoint = this.breakpoints.get(this.currentBreakpoint);
        if (breakpoint) {
            Object.assign(element.style, styles[breakpoint.name] || styles.default || {});
        }
    }

    // Observer les changements
    observe(callback) {
        this.observers.add(callback);
        return () => this.observers.delete(callback);
    }

    // Utilitaires
    isMobile() {
        return this.currentBreakpoint === 'mobile';
    }

    isTablet() {
        return this.currentBreakpoint === 'tablet';
    }

    isDesktop() {
        return this.currentBreakpoint === 'desktop';
    }

    getCurrentBreakpoint() {
        return this.currentBreakpoint;
    }

    // Classes responsives
    updateResponsiveClasses(element) {
        // Supprimer les anciennes classes
        element.className = element.className.replace(/responsive-\w+/g, '');

        // Ajouter la nouvelle classe
        element.classList.add(`responsive-${this.currentBreakpoint}`);

        return this;
    }
}

// Utilisation
const responsiveManager = new ResponsiveStyleManager();

// Styles conditionnels
responsiveManager.breakpoints.forEach((breakpoint, name) => {
    responsiveManager.registerBreakpoint(name, breakpoint.minWidth, breakpoint.maxWidth, {
        container: {
            maxWidth: name === 'mobile' ? '100%' : name === 'tablet' ? '768px' : '1024px',
            padding: breakpoint.styles.padding
        },
        grid: {
            gridTemplateColumns: `repeat(${breakpoint.styles.gridColumns}, 1fr)`
        }
    });
});

// Observer les changements
responsiveManager.observe((breakpoint, styles) => {
    console.log('Breakpoint changed to:', breakpoint);

    // Mettre à jour les éléments responsives
    document.querySelectorAll('[data-responsive]').forEach(element => {
        responsiveManager.updateResponsiveClasses(element);
    });
});
```

### 🎯 Exercice pratique 4.2.2

**Objectif :** Générateur de CSS dynamique

```javascript
// Créer un générateur de CSS intelligent
class CSSGenerator {
    constructor() {
        this.rules = new Map();
        this.stylesheets = new Map();
        this.cache = new Map();
        this.performanceMetrics = {
            generationTime: 0,
            rulesCount: 0,
            cacheHits: 0
        };
    }

    // Générer une classe CSS
    generateClass(name, styles, options = {}) {
        const cacheKey = `${name}_${JSON.stringify(styles)}`;

        if (this.cache.has(cacheKey) && !options.force) {
            this.performanceMetrics.cacheHits++;
            return this.cache.get(cacheKey);
        }

        const selector = options.selector || `.${name}`;
        const rule = this.createRule(selector, styles);

        // Ajouter à une feuille de style
        const stylesheet = this.getOrCreateStylesheet(options.media || 'all');
        stylesheet.insertRule(rule, stylesheet.cssRules.length);

        // Mettre en cache
        this.cache.set(cacheKey, name);
        this.performanceMetrics.rulesCount++;

        return name;
    }

    // Créer une règle CSS
    createRule(selector, styles) {
        const cssStyles = Object.entries(styles)
            .map(([property, value]) => {
                const cssProperty = property.replace(/([A-Z])/g, '-$1').toLowerCase();
                return `  ${cssProperty}: ${value}`;
            })
            .join(';\n');

        return `${selector} {\n${cssStyles};\n}`;
    }

    // Obtenir ou créer une feuille de style
    getOrCreateStylesheet(media = 'all') {
        if (this.stylesheets.has(media)) {
            return this.stylesheets.get(media);
        }

        const style = document.createElement('style');
        style.media = media;
        document.head.appendChild(style);

        this.stylesheets.set(media, style.sheet);
        return style.sheet;
    }

    // Générer des utilitaires
    generateUtilities(baseName, variations) {
        const utilities = {};

        Object.entries(variations).forEach(([suffix, styles]) => {
            const className = `${baseName}-${suffix}`;
            utilities[className] = this.generateClass(className, styles);
        });

        return utilities;
    }

    // Générer une grille CSS
    generateGrid(columns = 12, gap = '1rem') {
        const gridStyles = {};

        // Container
        this.generateClass('grid-container', {
            display: 'grid',
            gridTemplateColumns: `repeat(${columns}, 1fr)`,
            gap: gap
        });

        // Colonnes
        for (let i = 1; i <= columns; i++) {
            this.generateClass(`col-${i}`, {
                gridColumn: `span ${i}`
            });
        }

        // Utilitaires
        this.generateUtilities('gap', {
            none: { gap: '0' },
            xs: { gap: '0.25rem' },
            sm: { gap: '0.5rem' },
            md: { gap: '1rem' },
            lg: { gap: '1.5rem' },
            xl: { gap: '3rem' }
        });

        return this;
    }

    // Générer des couleurs
    generateColorPalette(baseColors) {
        const colorUtilities = {};

        Object.entries(baseColors).forEach(([name, color]) => {
            // Variations de teinte
            for (let i = 50; i <= 900; i += 50) {
                const variation = this.generateColorVariation(color, i === 50 ? 0.9 : (950 - i) / 900);
                this.generateClass(`${name}-${i}`, { backgroundColor: variation });
                colorUtilities[`${name}-${i}`] = variation;
            }

            // Variations d'opacité
            for (let opacity = 10; opacity <= 100; opacity += 10) {
                const alphaColor = this.addAlpha(color, opacity / 100);
                this.generateClass(`${name}-alpha-${opacity}`, { backgroundColor: alphaColor });
            }
        });

        return colorUtilities;
    }

    generateColorVariation(baseColor, factor) {
        const rgb = this.hexToRgb(baseColor);
        const hsl = this.rgbToHsl(rgb.r, rgb.g, rgb.b);

        // Ajuster la luminosité
        hsl.l = Math.max(0, Math.min(1, hsl.l * factor));

        return this.hslToRgb(hsl.h, hsl.l, hsl.s);
    }

    // Conversion des couleurs
    hexToRgb(hex) {
        const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
        return result ? {
            r: parseInt(result[1], 16),
            g: parseInt(result[2], 16),
            b: parseInt(result[3], 16)
        } : null;
    }

    rgbToHsl(r, g, b) {
        r /= 255; g /= 255; b /= 255;
        const max = Math.max(r, g, b);
        const min = Math.min(r, g, b);
        let h, s, l = (max + min) / 2;

        if (max === min) {
            h = s = 0; // achromatique
        } else {
            const d = max - min;
            s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
            switch (max) {
                case r: h = (g - b) / d + (g < b ? 6 : 0); break;
                case g: h = (b - r) / d + 2; break;
                case b: h = (r - g) / d + 4; break;
            }
            h /= 6;
        }

        return { h, s, l };
    }

    hslToRgb(h, s, l) {
        let r, g, b;

        if (s === 0) {
            r = g = b = l; // achromatique
        } else {
            const hue2rgb = (p, q, t) => {
                if (t < 0) t += 1;
                if (t > 1) t -= 1;
                if (t < 1/6) return p + (q - p) * 6 * t;
                if (t < 1/2) return q;
                if (t < 2/3) return p + (q - p) * (2/3 - t) * 6;
                return p;
            };

            const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
            const p = 2 * l - q;
            r = hue2rgb(p, q, h + 1/3);
            g = hue2rgb(p, q, h);
            b = hue2rgb(p, q, h - 1/3);
        }

        return `rgb(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)})`;
    }

    addAlpha(color, alpha) {
        const rgb = this.hexToRgb(color);
        return `rgba(${rgb.r}, ${rgb.g}, ${rgb.b}, ${alpha})`;
    }

    // Générer des animations
    generateAnimation(name, keyframes, duration = '1s', timing = 'ease') {
        const style = document.createElement('style');
        const keyframesCSS = Object.entries(keyframes)
            .map(([percentage, styles]) => {
                const stylesCSS = Object.entries(styles)
                    .map(([prop, value]) => `${prop}: ${value}`)
                    .join('; ');
                return `  ${percentage} { ${stylesCSS}; }`;
            })
            .join('\n');

        style.textContent = `
            @keyframes ${name} {
            ${keyframesCSS}
            }
        `;

        document.head.appendChild(style);

        this.generateClass(`animate-${name}`, {
            animation: `${name} ${duration} ${timing} infinite`
        });

        return name;
    }

    // Optimisation et nettoyage
    optimize() {
        // Supprimer les règles inutilisées
        this.stylesheets.forEach((stylesheet, media) => {
            const rulesToRemove = [];

            for (let i = 0; i < stylesheet.cssRules.length; i++) {
                const rule = stylesheet.cssRules[i];
                if (rule.selectorText && !document.querySelector(rule.selectorText)) {
                    rulesToRemove.push(i);
                }
            }

            // Supprimer en ordre inverse pour ne pas décaler les indices
            rulesToRemove.reverse().forEach(index => {
                stylesheet.deleteRule(index);
            });
        });

        return this;
    }

    getMetrics() {
        return {
            ...this.performanceMetrics,
            stylesheets: this.stylesheets.size,
            cachedRules: this.cache.size,
            totalRules: this.performanceMetrics.rulesCount
        };
    }

    clearCache() {
        this.cache.clear();
        this.performanceMetrics.cacheHits = 0;
        return this;
    }
}

// Utilisation
const cssGen = new CSSGenerator();

// Générer une palette de couleurs
const colors = cssGen.generateColorPalette({
    primary: '#007bff',
    secondary: '#6c757d',
    success: '#28a745',
    danger: '#dc3545'
});

// Générer une grille
cssGen.generateGrid(12, '1rem');

// Générer des animations
cssGen.generateAnimation('pulse', {
    '0%': { transform: 'scale(1)', opacity: '1' },
    '50%': { transform: 'scale(1.05)', opacity: '0.8' },
    '100%': { transform: 'scale(1)', opacity: '1' }
});

// Utilitaires de spacing
cssGen.generateUtilities('p', {
    0: { padding: '0' },
    1: { padding: '0.25rem' },
    2: { padding: '0.5rem' },
    3: { padding: '1rem' },
    4: { padding: '1.5rem' },
    5: { padding: '3rem' }
});

cssGen.generateUtilities('m', {
    0: { margin: '0' },
    1: { margin: '0.25rem' },
    2: { margin: '0.5rem' },
    3: { margin: '1rem' },
    4: { margin: '1.5rem' },
    5: { margin: '3rem' }
});

// Appliquer des classes générées
document.body.classList.add('grid-container', 'p-3');
```

### ✅ Bonnes pratiques de CSS dynamique

#### ✓ **CSS Variables pour les thèmes**
```javascript
// ✅ Variables centralisées
document.documentElement.style.setProperty('--theme-color', '#007bff');
document.documentElement.style.setProperty('--theme-spacing', '1rem');

// ✅ Thèmes dynamiques
const themes = {
    light: { primary: '#007bff', background: '#ffffff' },
    dark: { primary: '#0d6efd', background: '#212529' }
};

function applyTheme(themeName) {
    const theme = themes[themeName];
    Object.entries(theme).forEach(([property, value]) => {
        document.documentElement.style.setProperty(`--theme-${property}`, value);
    });
}
```

#### ✓ **Optimisation des modifications CSS**
```javascript
// ✅ Regrouper les modifications
const styles = {
    width: '200px',
    height: '100px',
    backgroundColor: '#007bff',
    transform: 'translateX(50px)'
};
Object.assign(element.style, styles);

// ✅ Utiliser CSS variables pour les animations
element.style.setProperty('--x', '100px');
element.style.transform = 'translateX(var(--x))';
```

#### ✓ **Gestion des feuilles de style**
```javascript
// ✅ Insertion optimisée
function insertRuleEfficiently(selector, styles) {
    // Trouver la feuille de style appropriée
    const stylesheet = document.styleSheets[0];

    // Insérer en fin pour éviter les décalages
    const index = stylesheet.cssRules.length;
    stylesheet.insertRule(`${selector} { ${styles} }`, index);
}

// ✅ Suppression sécurisée
function removeRuleSafely(selector) {
    for (let sheet of document.styleSheets) {
        for (let i = sheet.cssRules.length - 1; i >= 0; i--) {
            const rule = sheet.cssRules[i];
            if (rule.selectorText === selector) {
                sheet.deleteRule(i);
                break;
            }
        }
    }
}
```

#### ✓ **Performance CSSOM**
```javascript
// ✅ Cache des styles calculés
const styleCache = new Map();

function getCachedStyle(element, property) {
    const cacheKey = `${element.className}_${property}`;

    if (styleCache.has(cacheKey)) {
        return styleCache.get(cacheKey);
    }

    const value = getComputedStyle(element).getPropertyValue(property);
    styleCache.set(cacheKey, value);

    return value;
}
```

### 📊 Performance : CSS Dynamique

| Technique | Performance | Usage | Complexité |
|-----------|-------------|-------|------------|
| **CSS Variables** | ⭐⭐⭐⭐⭐ | Thèmes, valeurs dynamiques | ⭐⭐ |
| **style.setProperty** | ⭐⭐⭐⭐⭐ | Variables personnalisées | ⭐⭐ |
| **insertRule** | ⭐⭐⭐⭐ | Règles CSS dynamiques | ⭐⭐⭐ |
| **classList** | ⭐⭐⭐⭐⭐ | Classes dynamiques | ⭐⭐ |
| **getComputedStyle** | ⭐⭐⭐ | Lecture styles | ⭐⭐⭐ |

### 🔧 Manipulation avancée du CSSOM

#### **Gestion des media queries**
```javascript
// ✅ Création de media queries dynamiques
function createMediaQuery(query, styles) {
    const mediaRule = `@media ${query} { ${styles} }`;

    const style = document.createElement('style');
    style.textContent = mediaRule;
    document.head.appendChild(style);

    return style;
}

// ✅ Écoute des changements de media query
function watchMediaQuery(query, callback) {
    const mediaQuery = window.matchMedia(query);

    mediaQuery.addListener(callback);

    // Exécuter immédiatement
    callback(mediaQuery);

    return () => mediaQuery.removeListener(callback);
}

// Utilisation
watchMediaQuery('(max-width: 768px)', (e) => {
    if (e.matches) {
        document.body.classList.add('mobile');
    } else {
        document.body.classList.remove('mobile');
    }
});
```

#### **CSS Modules dynamiques**
```javascript
// ✅ Simulation de CSS Modules
class CSSModule {
    constructor() {
        this.classes = new Map();
        this.counter = 0;
    }

    createModule(styles) {
        const moduleName = `module_${++this.counter}`;
        const classNames = {};

        Object.entries(styles).forEach(([className, cssStyles]) => {
            const generatedClass = `${moduleName}_${className}`;
            this.generateClass(generatedClass, cssStyles);
            classNames[className] = generatedClass;
        });

        return classNames;
    }

    generateClass(className, styles) {
        const stylesheet = document.styleSheets[0];
        const cssText = Object.entries(styles)
            .map(([prop, value]) => `${prop.replace(/([A-Z])/g, '-$1').toLowerCase()}: ${value}`)
            .join('; ');

        stylesheet.insertRule(`.${className} { ${cssText}; }`, stylesheet.cssRules.length);
    }
}

// Utilisation
const cssModule = new CSSModule();
const buttonStyles = cssModule.createModule({
    button: {
        backgroundColor: '#007bff',
        color: 'white',
        padding: '10px 20px',
        borderRadius: '4px'
    },
    buttonHover: {
        backgroundColor: '#0056b3',
        transform: 'translateY(-1px)'
    }
});

element.className = buttonStyles.button;
```

### 🎓 Exercice avancé : CSS Framework Builder

```javascript
// Créer un constructeur de framework CSS
class CSSFrameworkBuilder {
    constructor() {
        this.modules = new Map();
        this.utilities = new Map();
        this.components = new Map();
        this.themes = new Map();
        this.breakpoints = new Map();
    }

    // Module de base
    addModule(name, styles) {
        this.modules.set(name, styles);

        const style = document.createElement('style');
        style.dataset.module = name;
        style.textContent = this.generateCSS(name, styles);
        document.head.appendChild(style);

        return this;
    }

    // Utilitaires
    addUtilities(name, variations) {
        const utilities = {};

        Object.entries(variations).forEach(([suffix, styles]) => {
            const className = `${name}-${suffix}`;
            utilities[suffix] = className;

            this.addModule(className, {
                [`.${className}`]: styles
            });
        });

        this.utilities.set(name, utilities);
        return this;
    }

    // Composants
    addComponent(name, styles, variants = {}) {
        const componentStyles = {
            [`.${name}`]: styles
        };

        // Ajouter les variantes
        Object.entries(variants).forEach(([variantName, variantStyles]) => {
            componentStyles[`.${name}--${variantName}`] = variantStyles;
        });

        this.components.set(name, componentStyles);
        this.addModule(name, componentStyles);

        return this;
    }

    // Thèmes
    addTheme(name, variables) {
        this.themes.set(name, variables);

        const themeStyles = {};
        Object.entries(variables).forEach(([property, value]) => {
            themeStyles[`:root.theme-${name}`] = {
                [`--${property.replace(/([A-Z])/g, '-$1').toLowerCase()}`]: value
            };
        });

        this.addModule(`theme-${name}`, themeStyles);
        return this;
    }

    // Breakpoints
    addBreakpoint(name, minWidth, styles) {
        this.breakpoints.set(name, { minWidth, styles });

        const mediaQuery = `@media (min-width: ${minWidth}px)`;
        const breakpointStyles = {};

        Object.entries(styles).forEach(([selector, cssStyles]) => {
            breakpointStyles[`${mediaQuery} .${selector}`] = cssStyles;
        });

        this.addModule(`breakpoint-${name}`, breakpointStyles);
        return this;
    }

    // Générer le CSS
    generateCSS(name, styles) {
        return Object.entries(styles)
            .map(([selector, cssStyles]) => {
                if (typeof cssStyles === 'object') {
                    const cssText = Object.entries(cssStyles)
                        .map(([prop, value]) => `  ${prop.replace(/([A-Z])/g, '-$1').toLowerCase()}: ${value}`)
                        .join(';\n');

                    return `${selector} {\n${cssText};\n}`;
                }
                return `${selector} { ${cssStyles}; }`;
            })
            .join('\n\n');
    }

    // Application
    apply(moduleName) {
        document.body.classList.add(moduleName);
        return this;
    }

    // Thème
    setTheme(themeName) {
        // Supprimer les thèmes précédents
        this.themes.forEach((_, name) => {
            document.body.classList.remove(`theme-${name}`);
        });

        // Appliquer le nouveau thème
        document.body.classList.add(`theme-${themeName}`);
        return this;
    }

    // Build complet
    build() {
        // Combiner tous les modules
        const combinedStyles = {};

        this.modules.forEach((styles, name) => {
            Object.assign(combinedStyles, styles);
        });

        const style = document.createElement('style');
        style.dataset.framework = 'combined';
        style.textContent = this.generateCSS('framework', combinedStyles);
        document.head.appendChild(style);

        return this;
    }

    // Optimisation
    optimize() {
        // Supprimer les modules non utilisés
        document.querySelectorAll('style[data-module]').forEach(style => {
            const moduleName = style.dataset.module;
            if (!document.querySelector(`.${moduleName}`)) {
                style.remove();
                this.modules.delete(moduleName);
            }
        });

        return this;
    }

    // Métriques
    getMetrics() {
        return {
            modules: this.modules.size,
            utilities: this.utilities.size,
            components: this.components.size,
            themes: this.themes.size,
            breakpoints: this.breakpoints.size
        };
    }
}

// Utilisation
const framework = new CSSFrameworkBuilder();

// Utilitaires de base
framework
    .addUtilities('p', {
        0: { padding: '0' },
        1: { padding: '0.25rem' },
        2: { padding: '0.5rem' },
        3: { padding: '1rem' },
        4: { padding: '1.5rem' },
        5: { padding: '3rem' }
    })
    .addUtilities('m', {
        0: { margin: '0' },
        1: { margin: '0.25rem' },
        2: { margin: '0.5rem' },
        3: { margin: '1rem' },
        4: { margin: '1.5rem' },
        5: { margin: '3rem' }
    });

// Composants
framework
    .addComponent('button', {
        display: 'inline-block',
        padding: '0.5rem 1rem',
        backgroundColor: 'var(--primary-color)',
        color: 'white',
        border: 'none',
        borderRadius: '0.25rem',
        cursor: 'pointer',
        transition: 'all 0.3s ease'
    }, {
        primary: { backgroundColor: 'var(--primary-color)' },
        secondary: { backgroundColor: 'var(--secondary-color)' },
        success: { backgroundColor: 'var(--success-color)' },
        danger: { backgroundColor: 'var(--danger-color)' }
    })
    .addComponent('card', {
        backgroundColor: 'var(--card-background)',
        border: '1px solid var(--border-color)',
        borderRadius: 'var(--border-radius)',
        padding: 'var(--spacing)',
        boxShadow: 'var(--shadow)'
    });

// Thèmes
framework
    .addTheme('light', {
        primaryColor: '#007bff',
        secondaryColor: '#6c757d',
        backgroundColor: '#ffffff',
        textColor: '#212529',
        borderColor: '#dee2e6'
    })
    .addTheme('dark', {
        primaryColor: '#0d6efd',
        secondaryColor: '#6c757d',
        backgroundColor: '#212529',
        textColor: '#f8f9fa',
        borderColor: '#495057'
    });

// Build et application
framework.build().setTheme('light');
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les avantages des CSS variables ?
2. Comment modifier une règle CSS existante ?
3. Quand utiliser insertRule vs setProperty ?
4. Comment optimiser les performances CSS dynamiques ?
5. Quelles sont les différences entre CSSOM et DOM ?

**Exercice :** Créez un système qui génère automatiquement des classes CSS à partir d'un objet de configuration.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **CSS Variables** : --variable pour les valeurs dynamiques
- ✅ **CSSOM** : Manipulation des feuilles de style
- ✅ **insertRule** : Ajout de règles CSS dynamiques
- ✅ **Thèmes** : Systèmes de personnalisation complets
- ✅ **Performance** : Optimisation des modifications CSS
- ✅ **Responsive** : Media queries et breakpoints dynamiques

**Vocabulaire :**
- **CSSOM** : CSS Object Model
- **CSS Variables** : Propriétés personnalisées (--variable)
- **insertRule** : Méthode d'ajout de règles CSS
- **Media Query** : Condition de responsive design
- **Computed Style** : Style calculé après application

### 🚀 Prochain chapitre

Le [Chapitre 3](chapitre3-transitions.md) explore les transitions CSS déclenchées par le DOM et les animations JavaScript.

---

**📚 Référence :** [MDN CSS Object Model](https://developer.mozilla.org/fr/docs/Web/API/CSS_Object_Model)
