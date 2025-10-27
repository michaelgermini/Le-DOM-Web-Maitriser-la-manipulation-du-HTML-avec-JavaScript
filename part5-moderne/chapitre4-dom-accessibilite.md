# 📖 Partie 5 : Le DOM et le Web moderne

## ♿ Chapitre 4 : Le DOM et l'accessibilité (ARIA)

### 🎯 Objectifs du chapitre
- Comprendre les principes d'accessibilité web
- Maîtriser les attributs ARIA
- Implémenter une navigation clavier accessible
- Créer des interfaces inclusives
- Respecter les standards WCAG

---

### 🌟 Introduction

L'accessibilité web (a11y) est essentielle pour permettre à tous les utilisateurs d'accéder au contenu web, y compris ceux qui utilisent des technologies d'assistance. Les attributs ARIA (Accessible Rich Internet Applications) étendent le HTML pour améliorer l'accessibilité des applications dynamiques.

### 🏗️ Principes d'accessibilité web

#### **Standards WCAG**
```javascript
// ✅ Niveaux WCAG
const WCAG_LEVELS = {
    A: 'Minimum',
    AA: 'Standard (recommandé)',
    AAA: 'Maximum'
};

// ✅ Principes POUR
// P - Perceivable (Perceptible)
// O - Operable (Utilisable)
// U - Understandable (Compréhensible)
// R - Robust (Robuste)
```

#### **Technologies d'assistance**
```javascript
// ✅ Détection des technologies d'assistance
function detectAssistiveTechnology() {
    return {
        screenReader: window.navigator.userAgent.includes('NVDA') ||
                     window.navigator.userAgent.includes('JAWS') ||
                     window.speechSynthesis,
        highContrast: window.matchMedia('(prefers-contrast: high)').matches,
        reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches,
        largeText: window.matchMedia('(prefers-reduced-motion: no-preference)').matches
    };
}

// ✅ Adaptation selon les préférences
if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    // Désactiver les animations
    document.documentElement.style.setProperty('--animation-duration', '0s');
}
```

### 🎯 Attributs ARIA fondamentaux

#### **Rôles (Roles)**
```html
<!-- ✅ Rôles ARIA -->
<div role="button" tabindex="0" onclick="handleClick()">Bouton personnalisé</div>
<div role="menu" aria-label="Menu principal">
    <div role="menuitem">Option 1</div>
    <div role="menuitem">Option 2</div>
</div>
<div role="tablist">
    <button role="tab" aria-selected="true">Tab 1</button>
    <button role="tab" aria-selected="false">Tab 2</button>
</div>
```

```javascript
// ✅ Gestion des rôles dynamiques
function updateTabState(activeTab, inactiveTab) {
    activeTab.setAttribute('role', 'tab');
    activeTab.setAttribute('aria-selected', 'true');

    inactiveTab.setAttribute('role', 'tab');
    inactiveTab.setAttribute('aria-selected', 'false');
}
```

#### **Propriétés (Properties)**
```html
<!-- ✅ Propriétés ARIA -->
<button aria-label="Fermer la modal" onclick="closeModal()">✕</button>
<div aria-describedby="help-text" aria-labelledby="title">
    <h2 id="title">Titre de section</h2>
    <p id="help-text">Texte d'aide explicatif</p>
</div>
<input aria-required="true" aria-invalid="false" aria-describedby="error-message">
<div id="error-message" role="alert">Champ obligatoire</div>
```

```javascript
// ✅ Gestion des propriétés dynamiques
function updateFormValidation(input, isValid, errorMessage) {
    input.setAttribute('aria-invalid', isValid ? 'false' : 'true');
    input.setAttribute('aria-describedby', isValid ? '' : 'error-message');

    const errorElement = document.getElementById('error-message');
    if (errorElement) {
        errorElement.textContent = errorMessage;
        errorElement.setAttribute('role', 'alert');
    }
}
```

#### **États (States)**
```html
<!-- ✅ États ARIA -->
<div aria-expanded="false" aria-haspopup="true">Menu</div>
<button aria-pressed="false" onclick="toggleButton(this)">Basculer</button>
<div aria-hidden="true">Contenu masqué</div>
<div aria-disabled="true">Action désactivée</div>
```

```javascript
// ✅ Gestion des états dynamiques
function toggleMenu(button, menu) {
    const isOpen = button.getAttribute('aria-expanded') === 'true';

    button.setAttribute('aria-expanded', (!isOpen).toString());
    menu.setAttribute('aria-hidden', isOpen.toString());

    if (!isOpen) {
        // Focus sur le premier item du menu
        menu.querySelector('[role="menuitem"]')?.focus();
    }
}

function toggleButton(button) {
    const isPressed = button.getAttribute('aria-pressed') === 'true';
    button.setAttribute('aria-pressed', (!isPressed).toString());
    button.textContent = isPressed ? 'Activer' : 'Désactiver';
}
```

### 💡 Encadré : Attributs ARIA essentiels

| Attribut | Type | Usage | Exemple |
|----------|------|-------|---------|
| **role** | String | Rôle sémantique | `role="button"` |
| **aria-label** | String | Label accessible | `aria-label="Fermer"` |
| **aria-labelledby** | ID | Label par élément | `aria-labelledby="title"` |
| **aria-describedby** | ID | Description | `aria-describedby="help"` |
| **aria-expanded** | Boolean | État ouvert/fermé | `aria-expanded="true"` |
| **aria-hidden** | Boolean | Contenu masqué | `aria-hidden="true"` |
| **aria-invalid** | Boolean | Validation | `aria-invalid="true"` |
| **aria-required** | Boolean | Champ obligatoire | `aria-required="true"` |
| **tabindex** | Number | Navigation clavier | `tabindex="0"` |

### 🎯 Navigation clavier accessible

#### **Gestion du focus**
```javascript
// ✅ Gestion du focus accessible
class FocusManager {
    constructor() {
        this.focusableElements = [];
        this.currentIndex = 0;
        this.init();
    }

    init() {
        this.updateFocusableElements();
        document.addEventListener('keydown', this.handleKeydown.bind(this));
        document.addEventListener('focusin', this.updateCurrentIndex.bind(this));
    }

    updateFocusableElements() {
        this.focusableElements = Array.from(document.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
        )).filter(el => {
            return el.offsetWidth > 0 && el.offsetHeight > 0 && !el.hasAttribute('disabled');
        });

        this.currentIndex = this.focusableElements.indexOf(document.activeElement);
    }

    handleKeydown(e) {
        switch (e.key) {
            case 'Tab':
                this.handleTabNavigation(e);
                break;
            case 'ArrowDown':
            case 'ArrowUp':
            case 'ArrowLeft':
            case 'ArrowRight':
                this.handleArrowNavigation(e);
                break;
            case 'Enter':
            case ' ':
                this.handleActivation(e);
                break;
            case 'Escape':
                this.handleEscape(e);
                break;
        }
    }

    handleTabNavigation(e) {
        if (e.shiftKey) {
            // Tab arrière
            this.focusPrevious();
        } else {
            // Tab avant
            this.focusNext();
        }
    }

    handleArrowNavigation(e) {
        e.preventDefault();

        const currentElement = document.activeElement;
        const currentRect = currentElement.getBoundingClientRect();

        // Trouver l'élément le plus proche dans la direction
        let nextElement = null;
        let minDistance = Infinity;

        this.focusableElements.forEach((element, index) => {
            if (element === currentElement) return;

            const rect = element.getBoundingClientRect();
            const distance = this.calculateDistance(currentRect, rect, e.key);

            if (distance < minDistance) {
                minDistance = distance;
                nextElement = element;
            }
        });

        if (nextElement) {
            nextElement.focus();
        }
    }

    calculateDistance(from, to, direction) {
        let distance = 0;

        switch (direction) {
            case 'ArrowDown':
                if (to.top >= from.bottom) {
                    distance = Math.abs(to.top - from.bottom) + Math.abs(to.left - from.left) * 0.1;
                } else {
                    distance = Infinity;
                }
                break;
            case 'ArrowUp':
                if (to.bottom <= from.top) {
                    distance = Math.abs(to.bottom - from.top) + Math.abs(to.left - from.left) * 0.1;
                } else {
                    distance = Infinity;
                }
                break;
            case 'ArrowRight':
                if (to.left >= from.right) {
                    distance = Math.abs(to.left - from.right) + Math.abs(to.top - from.top) * 0.1;
                } else {
                    distance = Infinity;
                }
                break;
            case 'ArrowLeft':
                if (to.right <= from.left) {
                    distance = Math.abs(to.right - from.left) + Math.abs(to.top - from.top) * 0.1;
                } else {
                    distance = Infinity;
                }
                break;
        }

        return distance;
    }

    focusNext() {
        this.currentIndex = (this.currentIndex + 1) % this.focusableElements.length;
        this.focusableElements[this.currentIndex].focus();
    }

    focusPrevious() {
        this.currentIndex = this.currentIndex === 0 ?
            this.focusableElements.length - 1 : this.currentIndex - 1;
        this.focusableElements[this.currentIndex].focus();
    }

    handleActivation(e) {
        if (e.target.matches('button, [role="button"]')) {
            e.target.click();
        }
    }

    handleEscape(e) {
        // Fermer les modals, dropdowns, etc.
        const modal = document.querySelector('[role="dialog"][aria-hidden="false"]');
        if (modal) {
            modal.querySelector('[aria-label="Fermer"]')?.click();
        }
    }
}
```

#### **Trappe de focus**
```javascript
// ✅ Trappe de focus pour les modals
class FocusTrap {
    constructor(element) {
        this.element = element;
        this.focusableElements = [];
        this.firstElement = null;
        this.lastElement = null;
        this.init();
    }

    init() {
        this.updateFocusableElements();
        this.setupEventListeners();
    }

    updateFocusableElements() {
        this.focusableElements = Array.from(this.element.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
        )).filter(el => {
            return !el.hasAttribute('disabled') &&
                   el.offsetWidth > 0 &&
                   el.offsetHeight > 0;
        });

        this.firstElement = this.focusableElements[0];
        this.lastElement = this.focusableElements[this.focusableElements.length - 1];
    }

    setupEventListeners() {
        this.element.addEventListener('keydown', this.handleKeydown.bind(this));
    }

    handleKeydown(e) {
        if (e.key === 'Tab') {
            if (e.shiftKey) {
                // Tab arrière
                if (document.activeElement === this.firstElement) {
                    e.preventDefault();
                    this.lastElement.focus();
                }
            } else {
                // Tab avant
                if (document.activeElement === this.lastElement) {
                    e.preventDefault();
                    this.firstElement.focus();
                }
            }
        }
    }

    activate() {
        this.updateFocusableElements();
        this.firstElement?.focus();
    }

    deactivate() {
        // Restaurer le focus à l'élément qui a ouvert la trappe
        this.triggerElement?.focus();
    }
}
```

### 🎯 Exemple pratique : Interface accessible

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Interface Accessible - ARIA</title>
    <style>
        :root {
            --primary-color: #007bff;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
            --dark-color: #343a40;
            --light-color: #f8f9fa;
            --spacing: 1rem;
            --border-radius: 8px;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 20px;
            background: #f8f9fa;
            line-height: 1.6;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
        }

        .component-section {
            background: white;
            border-radius: var(--border-radius);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .component-section h3 {
            margin-top: 0;
            color: var(--primary-color);
        }

        /* Modal accessible */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .modal-overlay.show {
            display: flex;
        }

        .modal {
            background: white;
            border-radius: var(--border-radius);
            padding: 20px;
            max-width: 500px;
            width: 90%;
            box-shadow: 0 8px 24px rgba(0,0,0,0.2);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .modal-title {
            margin: 0;
            font-size: 18px;
        }

        .modal-close {
            background: none;
            border: none;
            font-size: 20px;
            cursor: pointer;
            padding: 4px 8px;
            border-radius: 4px;
        }

        .modal-close:hover {
            background: #f8f9fa;
        }

        /* Navigation accessible */
        .tabs {
            border-bottom: 1px solid #dee2e6;
            margin-bottom: 20px;
        }

        .tab-list {
            display: flex;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .tab-button {
            padding: 12px 16px;
            border: none;
            background: none;
            cursor: pointer;
            border-bottom: 2px solid transparent;
            transition: all 0.3s ease;
        }

        .tab-button:hover {
            background: #f8f9fa;
        }

        .tab-button[aria-selected="true"] {
            border-bottom-color: var(--primary-color);
            background: white;
        }

        .tab-panel {
            display: none;
            padding: 20px 0;
        }

        .tab-panel[aria-hidden="false"] {
            display: block;
        }

        /* Formulaire accessible */
        .form-group {
            margin-bottom: 20px;
        }

        .form-label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }

        .form-input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }

        .form-input[aria-invalid="true"] {
            border-color: var(--danger-color);
        }

        .form-input[aria-invalid="false"] {
            border-color: var(--success-color);
        }

        .form-error {
            color: var(--danger-color);
            font-size: 14px;
            margin-top: 4px;
            display: none;
        }

        .form-error.show {
            display: block;
        }

        /* Boutons accessibles */
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: var(--border-radius);
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s ease;
            margin: 5px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .btn:focus {
            outline: 2px solid var(--primary-color);
            outline-offset: 2px;
        }

        .btn-primary {
            background: var(--primary-color);
            color: white;
        }

        .btn-success {
            background: var(--success-color);
            color: white;
        }

        .btn-danger {
            background: var(--danger-color);
            color: white;
        }

        /* Notifications accessibles */
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px;
            border-radius: var(--border-radius);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            max-width: 300px;
            z-index: 1000;
            opacity: 0;
            transform: translateX(100%);
            transition: all 0.3s ease;
        }

        .notification.show {
            opacity: 1;
            transform: translateX(0);
        }

        .notification.success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .notification.error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        /* Skip links */
        .skip-links {
            position: absolute;
            top: -40px;
            left: 6px;
            background: var(--primary-color);
            color: white;
            padding: 8px;
            border-radius: 4px;
            text-decoration: none;
            z-index: 1000;
        }

        .skip-links:focus {
            top: 6px;
        }
    </style>
</head>
<body>
    <!-- Skip links pour l'accessibilité -->
    <a href="#main-content" class="skip-links">Aller au contenu principal</a>

    <div class="container">
        <div class="header">
            <h1>♿ Interface Accessible</h1>
            <p>Démonstration des bonnes pratiques d'accessibilité avec ARIA</p>
        </div>

        <!-- Navigation par onglets accessible -->
        <div class="component-section">
            <h3>📑 Navigation par onglets</h3>
            <div class="tabs">
                <ul class="tab-list" role="tablist" aria-label="Sections principales">
                    <li><button class="tab-button" role="tab" aria-selected="true" aria-controls="tab1" id="tab1-button">Accueil</button></li>
                    <li><button class="tab-button" role="tab" aria-selected="false" aria-controls="tab2" id="tab2-button">À propos</button></li>
                    <li><button class="tab-button" role="tab" aria-selected="false" aria-controls="tab3" id="tab3-button">Contact</button></li>
                </ul>
            </div>

            <div class="tab-panel" role="tabpanel" aria-labelledby="tab1-button" id="tab1" aria-hidden="false">
                <h4>Contenu de l'onglet Accueil</h4>
                <p>Bienvenue sur notre site accessible. Utilisez les touches de direction pour naviguer entre les onglets.</p>
                <button class="btn btn-primary" onclick="showNotification('info', 'Action exécutée depuis l\'onglet Accueil')">Action Accueil</button>
            </div>

            <div class="tab-panel" role="tabpanel" aria-labelledby="tab2-button" id="tab2" aria-hidden="true">
                <h4>Contenu de l'onglet À propos</h4>
                <p>Cette interface démontre les bonnes pratiques d'accessibilité web avec ARIA et navigation clavier.</p>
                <button class="btn btn-success" onclick="showNotification('success', 'Action exécutée depuis l\'onglet À propos')">Action À propos</button>
            </div>

            <div class="tab-panel" role="tabpanel" aria-labelledby="tab3-button" id="tab3" aria-hidden="true">
                <h4>Contenu de l'onglet Contact</h4>
                <p>Contactez-nous pour plus d'informations sur l'accessibilité web.</p>
                <button class="btn btn-primary" onclick="openModal()">Ouvrir le formulaire</button>
            </div>
        </div>

        <!-- Formulaire accessible -->
        <div class="component-section">
            <h3>📝 Formulaire accessible</h3>

            <form id="contactForm" novalidate>
                <div class="form-group">
                    <label class="form-label" for="name">Nom complet *</label>
                    <input type="text"
                           class="form-input"
                           id="name"
                           name="name"
                           aria-required="true"
                           aria-describedby="name-error"
                           required>
                    <div class="form-error" id="name-error" role="alert"></div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="email">Email *</label>
                    <input type="email"
                           class="form-input"
                           id="email"
                           name="email"
                           aria-required="true"
                           aria-describedby="email-error"
                           required>
                    <div class="form-error" id="email-error" role="alert"></div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="message">Message</label>
                    <textarea class="form-input"
                              id="message"
                              name="message"
                              rows="4"
                              aria-describedby="message-help">Tapez votre message ici...</textarea>
                    <div class="form-help" id="message-help">Message d'aide pour le champ</div>
                </div>

                <div class="form-group">
                    <label>
                        <input type="checkbox"
                               id="newsletter"
                               name="newsletter"
                               aria-describedby="newsletter-description">
                        S'abonner à la newsletter
                    </label>
                    <div class="form-help" id="newsletter-description">
                        Recevoir les actualités par email
                    </div>
                </div>

                <button type="submit" class="btn btn-primary">Envoyer</button>
                <button type="reset" class="btn">Réinitialiser</button>
            </form>
        </div>

        <!-- Menu accessible -->
        <div class="component-section">
            <h3>🍔 Menu déroulant accessible</h3>

            <div class="dropdown">
                <button class="btn btn-primary dropdown-toggle"
                        aria-haspopup="true"
                        aria-expanded="false"
                        aria-label="Ouvrir le menu"
                        id="dropdownButton">
                    Menu
                </button>
                <ul class="dropdown-menu"
                    role="menu"
                    aria-labelledby="dropdownButton"
                    aria-hidden="true">
                    <li><button class="dropdown-item" role="menuitem">Option 1</button></li>
                    <li><button class="dropdown-item" role="menuitem">Option 2</button></li>
                    <li><button class="dropdown-item" role="menuitem">Option 3</button></li>
                </ul>
            </div>
        </div>

        <!-- Modal accessible -->
        <div class="component-section">
            <h3>📱 Modal accessible</h3>
            <button class="btn btn-primary" onclick="openModal()">Ouvrir la modal</button>
        </div>

        <!-- Notifications accessibles -->
        <div id="notifications" aria-live="polite" aria-atomic="true"></div>
    </div>

    <!-- Modal -->
    <div class="modal-overlay" id="modalOverlay" role="dialog" aria-modal="true" aria-labelledby="modalTitle" aria-hidden="true">
        <div class="modal">
            <div class="modal-header">
                <h2 class="modal-title" id="modalTitle">Modal Accessible</h2>
                <button class="modal-close"
                        aria-label="Fermer la modal"
                        onclick="closeModal()">✕</button>
            </div>
            <div class="modal-content">
                <p>Cette modal est entièrement accessible avec navigation clavier et gestion du focus.</p>
                <form>
                    <div class="form-group">
                        <label for="modalInput">Champ de la modal:</label>
                        <input type="text" id="modalInput" class="form-input">
                    </div>
                </form>
            </div>
            <div class="modal-footer">
                <button class="btn" onclick="closeModal()">Annuler</button>
                <button class="btn btn-primary" onclick="confirmModal()">Confirmer</button>
            </div>
        </div>
    </div>

    <script>
        class AccessibleInterface {
            constructor() {
                this.tabs = new TabNavigation();
                this.dropdown = new AccessibleDropdown();
                this.modal = new AccessibleModal();
                this.form = new AccessibleForm();
                this.notifications = new NotificationSystem();

                this.init();
            }

            init() {
                this.setupTabNavigation();
                this.setupFormValidation();
                this.setupGlobalEvents();
                this.setupKeyboardShortcuts();
            }

            setupTabNavigation() {
                const tabList = document.querySelector('[role="tablist"]');
                const tabButtons = document.querySelectorAll('[role="tab"]');
                const tabPanels = document.querySelectorAll('[role="tabpanel"]');

                tabButtons.forEach((button, index) => {
                    button.addEventListener('click', () => {
                        this.tabs.activateTab(button, tabButtons, tabPanels);
                    });

                    button.addEventListener('keydown', (e) => {
                        this.tabs.handleTabKeydown(e, tabButtons, tabPanels);
                    });
                });
            }

            setupFormValidation() {
                const form = document.getElementById('contactForm');
                form.addEventListener('submit', (e) => {
                    e.preventDefault();
                    this.form.validateForm();
                });

                // Validation en temps réel
                form.querySelectorAll('input, textarea').forEach(input => {
                    input.addEventListener('blur', () => {
                        this.form.validateField(input);
                    });

                    input.addEventListener('input', () => {
                        if (input.hasAttribute('aria-invalid')) {
                            this.form.validateField(input);
                        }
                    });
                });
            }

            setupGlobalEvents() {
                // Annonce des changements d'état
                document.addEventListener('focusin', (e) => {
                    this.announceElement(e.target);
                });
            }

            setupKeyboardShortcuts() {
                document.addEventListener('keydown', (e) => {
                    // Raccourcis d'accessibilité
                    if (e.altKey && e.key === '1') {
                        e.preventDefault();
                        document.querySelector('[role="tab"]').focus();
                    }

                    if (e.altKey && e.key === '2') {
                        e.preventDefault();
                        document.querySelector('form input').focus();
                    }

                    if (e.key === 'Escape') {
                        this.modal.close();
                        this.dropdown.close();
                    }
                });
            }

            announceElement(element) {
                // Annonce pour les technologies d'assistance
                if (element.hasAttribute('aria-label')) {
                    this.announce(element.getAttribute('aria-label'));
                } else if (element.hasAttribute('aria-labelledby')) {
                    const labelElement = document.getElementById(element.getAttribute('aria-labelledby'));
                    if (labelElement) {
                        this.announce(labelElement.textContent);
                    }
                }
            }

            announce(message) {
                const announcement = document.createElement('div');
                announcement.setAttribute('aria-live', 'polite');
                announcement.setAttribute('aria-atomic', 'true');
                announcement.style.position = 'absolute';
                announcement.style.left = '-10000px';
                announcement.textContent = message;

                document.body.appendChild(announcement);

                setTimeout(() => {
                    document.body.removeChild(announcement);
                }, 1000);
            }
        }

        class TabNavigation {
            constructor() {
                this.activeTab = null;
                this.activePanel = null;
            }

            activateTab(clickedTab, allTabs, allPanels) {
                // Désactiver l'onglet actif
                if (this.activeTab) {
                    this.activeTab.setAttribute('aria-selected', 'false');
                    this.activeTab.classList.remove('active');
                }

                if (this.activePanel) {
                    this.activePanel.setAttribute('aria-hidden', 'true');
                }

                // Activer le nouvel onglet
                this.activeTab = clickedTab;
                this.activeTab.setAttribute('aria-selected', 'true');
                this.activeTab.classList.add('active');

                // Activer le panel correspondant
                const panelId = clickedTab.getAttribute('aria-controls');
                this.activePanel = document.getElementById(panelId);
                this.activePanel.setAttribute('aria-hidden', 'false');

                // Annonce pour les technologies d'assistance
                const tabText = clickedTab.textContent;
                window.interface.announce(`Onglet ${tabText} activé`);
            }

            handleTabKeydown(e, allTabs, allPanels) {
                const currentIndex = Array.from(allTabs).indexOf(e.target);
                let nextIndex = currentIndex;

                switch (e.key) {
                    case 'ArrowLeft':
                        e.preventDefault();
                        nextIndex = currentIndex === 0 ? allTabs.length - 1 : currentIndex - 1;
                        break;
                    case 'ArrowRight':
                        e.preventDefault();
                        nextIndex = (currentIndex + 1) % allTabs.length;
                        break;
                    case 'Home':
                        e.preventDefault();
                        nextIndex = 0;
                        break;
                    case 'End':
                        e.preventDefault();
                        nextIndex = allTabs.length - 1;
                        break;
                }

                if (nextIndex !== currentIndex) {
                    allTabs[nextIndex].focus();
                    this.activateTab(allTabs[nextIndex], allTabs, allPanels);
                }
            }
        }

        class AccessibleForm {
            constructor() {
                this.errors = new Map();
            }

            validateForm() {
                const form = document.getElementById('contactForm');
                const fields = form.querySelectorAll('input, textarea, select');
                let isValid = true;

                fields.forEach(field => {
                    if (!this.validateField(field)) {
                        isValid = false;
                    }
                });

                if (isValid) {
                    this.submitForm();
                } else {
                    // Focus sur le premier champ invalide
                    const firstError = form.querySelector('[aria-invalid="true"]');
                    if (firstError) {
                        firstError.focus();
                    }
                }

                return isValid;
            }

            validateField(field) {
                const value = field.value.trim();
                const isRequired = field.hasAttribute('required');
                let isValid = true;
                let errorMessage = '';

                // Validation de base
                if (isRequired && !value) {
                    isValid = false;
                    errorMessage = 'Ce champ est obligatoire';
                } else if (field.type === 'email' && value && !this.isValidEmail(value)) {
                    isValid = false;
                    errorMessage = 'Veuillez entrer un email valide';
                } else if (field.name === 'name' && value && value.length < 2) {
                    isValid = false;
                    errorMessage = 'Le nom doit contenir au moins 2 caractères';
                }

                // Mettre à jour l'état ARIA
                field.setAttribute('aria-invalid', isValid ? 'false' : 'true');

                // Mettre à jour le message d'erreur
                const errorElement = document.getElementById(`${field.id}-error`);
                if (errorElement) {
                    if (isValid) {
                        errorElement.textContent = '';
                        errorElement.classList.remove('show');
                    } else {
                        errorElement.textContent = errorMessage;
                        errorElement.classList.add('show');
                    }
                }

                return isValid;
            }

            isValidEmail(email) {
                return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
            }

            submitForm() {
                const form = document.getElementById('contactForm');
                const formData = new FormData(form);

                window.interface.notifications.show('success',
                    'Formulaire envoyé',
                    'Votre message a été envoyé avec succès !',
                    { duration: 5000 }
                );

                form.reset();

                // Réinitialiser les états de validation
                form.querySelectorAll('input, textarea, select').forEach(field => {
                    field.setAttribute('aria-invalid', 'false');
                    const errorElement = document.getElementById(`${field.id}-error`);
                    if (errorElement) {
                        errorElement.classList.remove('show');
                    }
                });
            }
        }

        class AccessibleDropdown {
            constructor() {
                this.dropdown = document.querySelector('.dropdown');
                this.toggle = document.querySelector('.dropdown-toggle');
                this.menu = document.querySelector('.dropdown-menu');
                this.items = document.querySelectorAll('.dropdown-item');
                this.isOpen = false;

                this.init();
            }

            init() {
                this.toggle.addEventListener('click', this.toggleMenu.bind(this));
                this.toggle.addEventListener('keydown', this.handleToggleKeydown.bind(this));

                this.items.forEach((item, index) => {
                    item.addEventListener('click', this.selectItem.bind(this));
                    item.addEventListener('keydown', (e) => this.handleItemKeydown(e, index));
                });

                // Fermer en cliquant dehors
                document.addEventListener('click', (e) => {
                    if (!this.dropdown.contains(e.target)) {
                        this.closeMenu();
                    }
                });
            }

            toggleMenu() {
                if (this.isOpen) {
                    this.closeMenu();
                } else {
                    this.openMenu();
                }
            }

            openMenu() {
                this.isOpen = true;
                this.toggle.setAttribute('aria-expanded', 'true');
                this.menu.setAttribute('aria-hidden', 'false');

                // Focus sur le premier item
                this.items[0]?.focus();

                window.interface.announce('Menu ouvert');
            }

            closeMenu() {
                this.isOpen = false;
                this.toggle.setAttribute('aria-expanded', 'false');
                this.menu.setAttribute('aria-hidden', 'true');

                this.toggle.focus();
                window.interface.announce('Menu fermé');
            }

            selectItem(e) {
                const item = e.target;
                const itemText = item.textContent;

                this.closeMenu();
                window.interface.announce(`Item sélectionné: ${itemText}`);

                // Action spécifique selon l'item
                this.performItemAction(itemText);
            }

            performItemAction(itemText) {
                switch (itemText) {
                    case 'Option 1':
                        window.interface.notifications.show('info', 'Action 1', 'Option 1 sélectionnée');
                        break;
                    case 'Option 2':
                        window.interface.notifications.show('info', 'Action 2', 'Option 2 sélectionnée');
                        break;
                    case 'Option 3':
                        window.interface.notifications.show('info', 'Action 3', 'Option 3 sélectionnée');
                        break;
                }
            }

            handleToggleKeydown(e) {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    this.toggleMenu();
                } else if (e.key === 'ArrowDown') {
                    e.preventDefault();
                    this.openMenu();
                }
            }

            handleItemKeydown(e, currentIndex) {
                switch (e.key) {
                    case 'ArrowDown':
                        e.preventDefault();
                        const nextIndex = (currentIndex + 1) % this.items.length;
                        this.items[nextIndex].focus();
                        break;
                    case 'ArrowUp':
                        e.preventDefault();
                        const prevIndex = currentIndex === 0 ? this.items.length - 1 : currentIndex - 1;
                        this.items[prevIndex].focus();
                        break;
                    case 'Enter':
                    case ' ':
                        e.preventDefault();
                        this.selectItem(e);
                        break;
                    case 'Escape':
                        this.closeMenu();
                        break;
                }
            }
        }

        class AccessibleModal {
            constructor() {
                this.overlay = document.getElementById('modalOverlay');
                this.modal = this.overlay.querySelector('.modal');
                this.closeBtn = this.overlay.querySelector('.modal-close');
                this.focusableElements = [];
                this.triggerElement = null;
                this.focusTrap = new FocusTrap(this.modal);

                this.init();
            }

            init() {
                this.closeBtn.addEventListener('click', this.close.bind(this));
                this.overlay.addEventListener('click', (e) => {
                    if (e.target === this.overlay) {
                        this.close();
                    }
                });

                document.addEventListener('keydown', (e) => {
                    if (e.key === 'Escape' && this.isOpen) {
                        this.close();
                    }
                });
            }

            open(triggerElement = null) {
                this.triggerElement = triggerElement;
                this.isOpen = true;

                this.overlay.setAttribute('aria-hidden', 'false');
                this.overlay.classList.add('show');

                // Focus management
                this.updateFocusableElements();
                this.focusTrap.activate();

                // Annonce
                window.interface.announce('Modal ouverte');

                // Focus sur le titre
                this.modal.querySelector('.modal-title')?.focus();
            }

            close() {
                this.isOpen = false;

                this.overlay.setAttribute('aria-hidden', 'true');
                this.overlay.classList.remove('show');

                // Restaurer le focus
                this.focusTrap.deactivate();

                // Annonce
                window.interface.announce('Modal fermée');
            }

            updateFocusableElements() {
                this.focusableElements = Array.from(this.modal.querySelectorAll(
                    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
                )).filter(el => !el.hasAttribute('disabled'));
            }
        }

        class FocusTrap {
            constructor(element) {
                this.element = element;
                this.focusableElements = [];
                this.firstElement = null;
                this.lastElement = null;
            }

            activate() {
                this.updateFocusableElements();

                if (this.focusableElements.length > 0) {
                    this.firstElement = this.focusableElements[0];
                    this.lastElement = this.focusableElements[this.focusableElements.length - 1];

                    this.element.addEventListener('keydown', this.handleKeydown.bind(this));
                    this.firstElement.focus();
                }
            }

            deactivate() {
                this.element.removeEventListener('keydown', this.handleKeydown);
            }

            updateFocusableElements() {
                this.focusableElements = Array.from(this.element.querySelectorAll(
                    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
                )).filter(el => {
                    return !el.hasAttribute('disabled') &&
                           el.offsetWidth > 0 &&
                           el.offsetHeight > 0;
                });
            }

            handleKeydown(e) {
                if (e.key === 'Tab') {
                    if (e.shiftKey) {
                        // Tab arrière
                        if (document.activeElement === this.firstElement) {
                            e.preventDefault();
                            this.lastElement.focus();
                        }
                    } else {
                        // Tab avant
                        if (document.activeElement === this.lastElement) {
                            e.preventDefault();
                            this.firstElement.focus();
                        }
                    }
                }
            }
        }

        class NotificationSystem {
            constructor() {
                this.container = document.getElementById('notifications');
                this.notifications = [];
            }

            show(type, title, message, options = {}) {
                const notification = document.createElement('div');
                notification.className = `notification ${type}`;
                notification.setAttribute('role', 'alert');
                notification.setAttribute('aria-live', 'assertive');

                const icons = {
                    success: '✅',
                    error: '❌',
                    warning: '⚠️',
                    info: 'ℹ️'
                };

                notification.innerHTML = `
                    <div style="display: flex; align-items: flex-start; gap: 10px;">
                        <span>${icons[type] || '📢'}</span>
                        <div>
                            <strong>${title}</strong>
                            <div>${message}</div>
                        </div>
                        <button onclick="this.parentElement.parentElement.remove()"
                                style="background: none; border: none; cursor: pointer; margin-left: auto;"
                                aria-label="Fermer la notification">✕</button>
                    </div>
                `;

                this.container.appendChild(notification);
                this.notifications.push(notification);

                // Animation d'entrée
                requestAnimationFrame(() => {
                    notification.classList.add('show');
                });

                // Durée automatique
                if (options.duration && options.duration > 0) {
                    setTimeout(() => {
                        this.remove(notification);
                    }, options.duration);
                }

                // Limiter le nombre de notifications
                if (this.notifications.length > 3) {
                    this.remove(this.notifications[0]);
                }

                return notification;
            }

            remove(notification) {
                notification.classList.remove('show');

                setTimeout(() => {
                    if (notification.parentNode) {
                        notification.parentNode.removeChild(notification);
                    }
                    this.notifications = this.notifications.filter(n => n !== notification);
                }, 300);
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.interface = new AccessibleInterface();
        });

        // Fonctions globales
        function openModal() {
            window.interface.modal.open();
        }

        function closeModal() {
            window.interface.modal.close();
        }

        function confirmModal() {
            window.interface.notifications.show('success', 'Confirmé', 'Action confirmée avec succès !');
            closeModal();
        }

        function showNotification(type, message) {
            window.interface.notifications.show(type, 'Notification', message);
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 5.4.1

**Objectif :** Composant de carousel accessible

```javascript
// Implémenter un carousel accessible avec ARIA
class AccessibleCarousel extends HTMLElement {
    constructor() {
        super();

        this.shadow = this.attachShadow({ mode: 'open' });
        this.currentIndex = 0;
        this.slides = [];
        this.autoplayInterval = null;
        this.isPlaying = false;
        this.paused = false;

        this.setupSlides();
        this.render();
        this.setupEvents();
    }

    setupSlides() {
        // Récupérer les slides du contenu
        this.slides = Array.from(this.children).map((slide, index) => ({
            element: slide,
            index,
            id: `slide-${index}`
        }));

        // Masquer les slides originales
        this.slides.forEach(slide => {
            slide.style.display = 'none';
        });
    }

    render() {
        this.shadow.innerHTML = `
            <style>
                :host {
                    display: block;
                    width: 100%;
                    position: relative;
                }

                .carousel-container {
                    position: relative;
                    width: 100%;
                    height: 400px;
                    overflow: hidden;
                    border-radius: 8px;
                }

                .carousel-slide {
                    position: absolute;
                    top: 0;
                    left: 0;
                    width: 100%;
                    height: 100%;
                    opacity: 0;
                    transform: translateX(100%);
                    transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
                }

                .carousel-slide.active {
                    opacity: 1;
                    transform: translateX(0);
                }

                .carousel-slide.prev {
                    transform: translateX(-100%);
                }

                .carousel-slide.next {
                    transform: translateX(100%);
                }

                .carousel-slide img {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }

                .carousel-slide .slide-content {
                    position: absolute;
                    bottom: 0;
                    left: 0;
                    right: 0;
                    background: linear-gradient(transparent, rgba(0,0,0,0.7));
                    color: white;
                    padding: 30px 20px 20px;
                }

                .carousel-slide .slide-title {
                    font-size: 24px;
                    font-weight: bold;
                    margin-bottom: 8px;
                }

                .carousel-slide .slide-description {
                    font-size: 16px;
                    opacity: 0.9;
                }

                .carousel-controls {
                    position: absolute;
                    top: 50%;
                    width: 100%;
                    display: flex;
                    justify-content: space-between;
                    padding: 0 20px;
                    transform: translateY(-50%);
                }

                .carousel-btn {
                    background: rgba(255,255,255,0.9);
                    border: none;
                    width: 50px;
                    height: 50px;
                    border-radius: 50%;
                    cursor: pointer;
                    font-size: 20px;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    transition: all 0.3s ease;
                }

                .carousel-btn:hover {
                    background: white;
                    transform: scale(1.1);
                }

                .carousel-btn:focus {
                    outline: 2px solid #007bff;
                    outline-offset: 2px;
                }

                .carousel-indicators {
                    position: absolute;
                    bottom: 20px;
                    left: 50%;
                    transform: translateX(-50%);
                    display: flex;
                    gap: 8px;
                }

                .indicator {
                    width: 12px;
                    height: 12px;
                    border-radius: 50%;
                    border: 2px solid rgba(255,255,255,0.5);
                    cursor: pointer;
                    transition: all 0.3s ease;
                }

                .indicator.active {
                    background: white;
                    border-color: white;
                }

                .indicator:focus {
                    outline: 2px solid #007bff;
                    outline-offset: 2px;
                }

                .carousel-autoplay {
                    position: absolute;
                    top: 20px;
                    right: 20px;
                    background: rgba(0,0,0,0.5);
                    color: white;
                    border: none;
                    padding: 8px 12px;
                    border-radius: 20px;
                    cursor: pointer;
                    font-size: 12px;
                }

                .carousel-autoplay:focus {
                    outline: 2px solid #007bff;
                    outline-offset: 2px;
                }
            </style>

            <div class="carousel-container" role="region" aria-label="Carousel d'images">
                ${this.slides.map((slide, index) => `
                    <div class="carousel-slide ${index === 0 ? 'active' : ''}"
                         role="group"
                         aria-label="Slide ${index + 1} sur ${this.slides.length}"
                         aria-hidden="${index === 0 ? 'false' : 'true'}">
                        ${slide.element.innerHTML}
                    </div>
                `).join('')}

                <div class="carousel-controls" role="group" aria-label="Contrôles du carousel">
                    <button class="carousel-btn"
                            aria-label="Image précédente"
                            onclick="this.getRootNode().host.previousSlide()">❮</button>
                    <button class="carousel-btn"
                            aria-label="Image suivante"
                            onclick="this.getRootNode().host.nextSlide()">❯</button>
                </div>

                <div class="carousel-indicators" role="tablist" aria-label="Navigation par indicateurs">
                    ${this.slides.map((_, index) => `
                        <button class="indicator ${index === 0 ? 'active' : ''}"
                                role="tab"
                                aria-selected="${index === 0 ? 'true' : 'false'}"
                                aria-controls="slide-${index}"
                                aria-label="Aller à l'image ${index + 1}"
                                onclick="this.getRootNode().host.goToSlide(${index})"></button>
                    `).join('')}
                </div>

                <button class="carousel-autoplay" onclick="this.getRootNode().host.toggleAutoplay()">
                    ▶️ Lecture auto
                </button>
            </div>
        `;

        this.slideElements = this.shadow.querySelectorAll('.carousel-slide');
        this.indicators = this.shadow.querySelectorAll('.indicator');
        this.autoplayBtn = this.shadow.querySelector('.carousel-autoplay');
    }

    setupEvents() {
        // Navigation clavier
        this.addEventListener('keydown', this.handleKeydown.bind(this));

        // Pause au survol
        this.addEventListener('mouseenter', () => this.pauseAutoplay());
        this.addEventListener('mouseleave', () => this.resumeAutoplay());

        // Pause au focus
        this.addEventListener('focusin', () => this.pauseAutoplay());
        this.addEventListener('focusout', () => this.resumeAutoplay());
    }

    goToSlide(index) {
        if (this.isTransitioning || index === this.currentIndex) return;

        this.isTransitioning = true;
        this.pauseAutoplay();

        // Annonce pour les technologies d'assistance
        this.announceSlideChange(index);

        // Mettre à jour les slides
        this.slideElements[this.currentIndex].classList.remove('active');
        this.slideElements[this.currentIndex].setAttribute('aria-hidden', 'true');

        this.indicators[this.currentIndex].classList.remove('active');
        this.indicators[this.currentIndex].setAttribute('aria-selected', 'false');

        this.currentIndex = index;

        this.slideElements[this.currentIndex].classList.add('active');
        this.slideElements[this.currentIndex].setAttribute('aria-hidden', 'false');

        this.indicators[this.currentIndex].classList.add('active');
        this.indicators[this.currentIndex].setAttribute('aria-selected', 'true');

        // Animation
        this.animateSlideTransition();

        setTimeout(() => {
            this.isTransitioning = false;
            this.resumeAutoplay();
        }, 500);
    }

    animateSlideTransition() {
        // Animation basée sur la direction
        this.slideElements.forEach((slide, index) => {
            slide.classList.remove('prev', 'next');

            if (index < this.currentIndex) {
                slide.classList.add('prev');
            } else if (index > this.currentIndex) {
                slide.classList.add('next');
            }
        });
    }

    previousSlide() {
        const prevIndex = this.currentIndex === 0 ? this.slides.length - 1 : this.currentIndex - 1;
        this.goToSlide(prevIndex);
    }

    nextSlide() {
        const nextIndex = (this.currentIndex + 1) % this.slides.length;
        this.goToSlide(nextIndex);
    }

    toggleAutoplay() {
        if (this.isPlaying) {
            this.pauseAutoplay();
        } else {
            this.startAutoplay();
        }
    }

    startAutoplay() {
        this.isPlaying = true;
        this.autoplayInterval = setInterval(() => {
            if (!this.paused) {
                this.nextSlide();
            }
        }, 4000);

        this.autoplayBtn.textContent = '⏸️ Pause';
        this.autoplayBtn.style.background = 'rgba(220,53,69,0.8)';
    }

    pauseAutoplay() {
        this.paused = true;
    }

    resumeAutoplay() {
        this.paused = false;
    }

    handleKeydown(e) {
        switch (e.key) {
            case 'ArrowLeft':
                e.preventDefault();
                this.previousSlide();
                break;
            case 'ArrowRight':
                e.preventDefault();
                this.nextSlide();
                break;
            case 'Home':
                e.preventDefault();
                this.goToSlide(0);
                break;
            case 'End':
                e.preventDefault();
                this.goToSlide(this.slides.length - 1);
                break;
            case ' ':
                e.preventDefault();
                this.toggleAutoplay();
                break;
        }
    }

    announceSlideChange(index) {
        const slide = this.slides[index];
        const title = slide.element.querySelector('h3, .slide-title')?.textContent ||
                     slide.element.querySelector('img')?.alt ||
                     `Slide ${index + 1}`;

        // Créer une annonce pour les technologies d'assistance
        const announcement = document.createElement('div');
        announcement.setAttribute('aria-live', 'polite');
        announcement.setAttribute('aria-atomic', 'true');
        announcement.style.position = 'absolute';
        announcement.style.left = '-10000px';
        announcement.textContent = `Slide ${index + 1} sur ${this.slides.length}: ${title}`;

        document.body.appendChild(announcement);

        setTimeout(() => {
            document.body.removeChild(announcement);
        }, 1000);
    }

    // Cycle de vie
    connectedCallback() {
        this.setAttribute('role', 'region');
        this.setAttribute('aria-label', 'Carousel d\'images');
        this.setAttribute('tabindex', '0');
    }

    disconnectedCallback() {
        if (this.autoplayInterval) {
            clearInterval(this.autoplayInterval);
        }
    }
}

// Enregistrement du composant
customElements.define('accessible-carousel', AccessibleCarousel);

// Utilisation
const carousel = document.createElement('accessible-carousel');
carousel.innerHTML = `
    <div>
        <img src="https://picsum.photos/800/400?random=1" alt="Paysage 1">
        <div class="slide-content">
            <div class="slide-title">Montagnes</div>
            <div class="slide-description">Vue panoramique sur les Alpes</div>
        </div>
    </div>
    <div>
        <img src="https://picsum.photos/800/400?random=2" alt="Océan">
        <div class="slide-content">
            <div class="slide-title">Océan</div>
            <div class="slide-description">Coucher de soleil sur l'océan</div>
        </div>
    </div>
    <div>
        <img src="https://picsum.photos/800/400?random=3" alt="Forêt">
        <div class="slide-content">
            <div class="slide-title">Forêt</div>
            <div class="slide-description">Lumière à travers les arbres</div>
        </div>
    </div>
`;

document.body.appendChild(carousel);
```

### ✅ Bonnes pratiques d'accessibilité

#### ✓ **Navigation clavier complète**
```javascript
// ✅ Gestion complète de la navigation clavier
class KeyboardNavigationManager {
    constructor() {
        this.focusableElements = [];
        this.currentIndex = 0;
        this.init();
    }

    init() {
        this.updateFocusableElements();
        document.addEventListener('keydown', this.handleKeydown.bind(this));
        document.addEventListener('focusin', this.updateCurrentIndex.bind(this));

        // Mise à jour lors des changements DOM
        const observer = new MutationObserver(() => {
            this.updateFocusableElements();
        });

        observer.observe(document.body, { childList: true, subtree: true });
    }

    updateFocusableElements() {
        this.focusableElements = Array.from(document.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"]), [role="button"], [role="tab"], [role="menuitem"]'
        )).filter(el => {
            return el.offsetWidth > 0 &&
                   el.offsetHeight > 0 &&
                   !el.hasAttribute('disabled') &&
                   !el.getAttribute('aria-hidden');
        });
    }

    handleKeydown(e) {
        switch (e.key) {
            case 'Tab':
                this.handleTabNavigation(e);
                break;
            case 'Enter':
            case ' ':
                this.handleActivation(e);
                break;
            case 'Escape':
                this.handleEscape(e);
                break;
            case 'ArrowDown':
            case 'ArrowUp':
            case 'ArrowLeft':
            case 'ArrowRight':
                this.handleArrowNavigation(e);
                break;
        }
    }

    handleTabNavigation(e) {
        // Tab navigation standard gérée par le navigateur
        // Mais on peut ajouter des améliorations
        this.announceCurrentElement();
    }

    handleActivation(e) {
        const target = e.target;

        if (target.matches('button, [role="button"]')) {
            e.preventDefault();
            target.click();
        }
    }

    handleEscape(e) {
        // Fermer les modals, dropdowns, etc.
        const modal = document.querySelector('[role="dialog"][aria-hidden="false"]');
        if (modal) {
            modal.querySelector('[aria-label="Fermer"]')?.click();
        }
    }

    handleArrowNavigation(e) {
        const currentElement = e.target;

        if (currentElement.matches('[role="tab"]')) {
            this.handleTabNavigation(e);
        } else if (currentElement.matches('[role="menuitem"]')) {
            this.handleMenuNavigation(e);
        } else if (currentElement.matches('[role="option"]')) {
            this.handleOptionNavigation(e);
        }
    }

    announceCurrentElement() {
        const current = document.activeElement;
        let announcement = '';

        if (current.hasAttribute('aria-label')) {
            announcement = current.getAttribute('aria-label');
        } else if (current.hasAttribute('aria-labelledby')) {
            const labelId = current.getAttribute('aria-labelledby');
            const labelElement = document.getElementById(labelId);
            announcement = labelElement?.textContent || '';
        } else {
            announcement = current.textContent || current.getAttribute('alt') || '';
        }

        if (announcement) {
            this.announceToScreenReader(announcement);
        }
    }

    announceToScreenReader(message) {
        const announcement = document.createElement('div');
        announcement.setAttribute('aria-live', 'polite');
        announcement.setAttribute('aria-atomic', 'true');
        announcement.style.position = 'absolute';
        announcement.style.left = '-10000px';
        announcement.textContent = message;

        document.body.appendChild(announcement);

        setTimeout(() => {
            document.body.removeChild(announcement);
        }, 1000);
    }
}
```

#### ✓ **Gestion des états dynamiques**
```javascript
// ✅ États ARIA dynamiques
function updateElementState(element, state) {
    const stateMap = {
        loading: { 'aria-busy': 'true', 'aria-label': 'Chargement en cours...' },
        error: { 'aria-invalid': 'true', 'aria-describedby': 'error-message' },
        success: { 'aria-invalid': 'false', 'aria-describedby': '' },
        expanded: { 'aria-expanded': 'true' },
        collapsed: { 'aria-expanded': 'false' },
        disabled: { 'aria-disabled': 'true' },
        enabled: { 'aria-disabled': 'false' }
    };

    if (stateMap[state]) {
        Object.entries(stateMap[state]).forEach(([attr, value]) => {
            element.setAttribute(attr, value);
        });
    }
}
```

#### ✓ **Validation accessible**
```javascript
// ✅ Validation avec feedback accessible
function validateFormField(input) {
    const isValid = validateInput(input);
    const errorMessage = getErrorMessage(input);

    // État ARIA
    input.setAttribute('aria-invalid', isValid ? 'false' : 'true');
    input.setAttribute('aria-describedby', isValid ? '' : `${input.id}-error`);

    // Message d'erreur
    let errorElement = document.getElementById(`${input.id}-error`);
    if (!isValid) {
        if (!errorElement) {
            errorElement = document.createElement('div');
            errorElement.id = `${input.id}-error`;
            errorElement.className = 'error-message';
            errorElement.setAttribute('role', 'alert');
            input.parentNode.appendChild(errorElement);
        }

        errorElement.textContent = errorMessage;
        errorElement.style.display = 'block';

        // Focus sur l'erreur
        input.focus();
    } else if (errorElement) {
        errorElement.style.display = 'none';
    }

    // Annonce pour les technologies d'assistance
    if (!isValid) {
        announceToScreenReader(`Erreur: ${errorMessage}`);
    }
}
```

#### ✓ **Animations respectueuses**
```javascript
// ✅ Animations respectueuses des préférences utilisateur
function setupAccessibleAnimations() {
    const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');

    function handleMotionPreference(e) {
        if (e.matches) {
            // Désactiver les animations
            document.documentElement.style.setProperty('--animation-duration', '0.01ms');
            document.documentElement.style.setProperty('--transition-duration', '0.01ms');
        } else {
            // Réactiver les animations
            document.documentElement.style.setProperty('--animation-duration', '0.3s');
            document.documentElement.style.setProperty('--transition-duration', '0.3s');
        }
    }

    prefersReducedMotion.addListener(handleMotionPreference);
    handleMotionPreference(prefersReducedMotion);
}
```

### 📊 Standards d'accessibilité

#### **WCAG 2.1 Compliance**
```javascript
// ✅ Vérification de conformité WCAG
class WCAGChecker {
    constructor() {
        this.issues = [];
    }

    checkPage() {
        this.checkImages();
        this.checkForms();
        this.checkNavigation();
        this.checkColorContrast();
        this.checkAnimations();

        return this.issues;
    }

    checkImages() {
        document.querySelectorAll('img').forEach(img => {
            if (!img.hasAttribute('alt')) {
                this.issues.push({
                    type: 'error',
                    element: img,
                    message: 'Image sans attribut alt',
                    wcag: '1.1.1'
                });
            }
        });
    }

    checkForms() {
        document.querySelectorAll('form').forEach(form => {
            form.querySelectorAll('input, select, textarea').forEach(field => {
                if (field.hasAttribute('required') && !field.hasAttribute('aria-required')) {
                    this.issues.push({
                        type: 'warning',
                        element: field,
                        message: 'Champ obligatoire sans aria-required',
                        wcag: '3.3.2'
                    });
                }
            });
        });
    }

    checkNavigation() {
        const skipLinks = document.querySelectorAll('.skip-links');
        if (skipLinks.length === 0) {
            this.issues.push({
                type: 'warning',
                message: 'Aucun lien de navigation rapide trouvé',
                wcag: '2.4.1'
            });
        }
    }

    checkColorContrast() {
        // Vérification simplifiée du contraste
        document.querySelectorAll('*').forEach(element => {
            const styles = getComputedStyle(element);
            if (styles.color && styles.backgroundColor) {
                // Logique de vérification du contraste
            }
        });
    }

    checkAnimations() {
        const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');

        if (!prefersReducedMotion.matches) {
            // Vérifier que les animations peuvent être désactivées
            this.issues.push({
                type: 'info',
                message: 'Vérifier la préférence prefers-reduced-motion',
                wcag: '2.3.1'
            });
        }
    }

    generateReport() {
        return {
            score: this.calculateScore(),
            issues: this.issues,
            recommendations: this.generateRecommendations()
        };
    }
}
```

### 🔧 Outils d'accessibilité

#### **Audit automatisé**
```javascript
// ✅ Audit d'accessibilité automatique
class AccessibilityAuditor {
    constructor() {
        this.violations = [];
        this.warnings = [];
        this.passed = [];
    }

    audit() {
        this.checkSemanticHTML();
        this.checkARIA();
        this.checkKeyboardNavigation();
        this.checkColorContrast();
        this.checkFormAccessibility();
        this.checkImageAccessibility();
        this.checkHeadingStructure();

        return this.generateReport();
    }

    checkSemanticHTML() {
        // Vérifier l'utilisation d'éléments sémantiques
        const semanticElements = ['header', 'nav', 'main', 'section', 'article', 'aside', 'footer'];
        const foundElements = new Set();

        document.querySelectorAll('*').forEach(element => {
            if (semanticElements.includes(element.tagName.toLowerCase())) {
                foundElements.add(element.tagName.toLowerCase());
            }
        });

        semanticElements.forEach(element => {
            if (!foundElements.has(element)) {
                this.warnings.push(`Élément sémantique ${element} non trouvé`);
            }
        });
    }

    checkARIA() {
        // Vérifier les attributs ARIA
        document.querySelectorAll('[aria-label], [aria-labelledby], [aria-describedby]').forEach(element => {
            if (element.hasAttribute('aria-labelledby')) {
                const labelId = element.getAttribute('aria-labelledby');
                if (!document.getElementById(labelId)) {
                    this.violations.push(`aria-labelledby référence un élément inexistant: ${labelId}`);
                }
            }
        });
    }

    checkKeyboardNavigation() {
        // Vérifier la navigation clavier
        const interactiveElements = document.querySelectorAll('button, a, input, select, textarea, [tabindex]');

        interactiveElements.forEach(element => {
            if (element.hasAttribute('tabindex') && element.getAttribute('tabindex') === '-1') {
                // Éléments exclus de la navigation - OK si justifié
                return;
            }

            if (!element.hasAttribute('tabindex') && element.tagName !== 'BUTTON' && element.tagName !== 'A') {
                this.warnings.push(`Élément interactif sans tabindex: ${element.tagName}`);
            }
        });
    }

    checkFormAccessibility() {
        document.querySelectorAll('form').forEach(form => {
            form.querySelectorAll('input, select, textarea').forEach(field => {
                if (field.hasAttribute('required') && !field.hasAttribute('aria-required')) {
                    this.violations.push('Champ obligatoire sans aria-required');
                }

                if (field.hasAttribute('aria-invalid') && field.getAttribute('aria-invalid') === 'true') {
                    const errorElement = document.getElementById(`${field.id}-error`);
                    if (!errorElement) {
                        this.violations.push('Champ invalide sans message d\'erreur');
                    }
                }
            });
        });
    }

    checkImageAccessibility() {
        document.querySelectorAll('img').forEach(img => {
            if (!img.hasAttribute('alt')) {
                this.violations.push('Image sans attribut alt');
            } else if (img.getAttribute('alt') === '' && !img.hasAttribute('aria-hidden')) {
                this.warnings.push('Image avec alt vide sans aria-hidden');
            }
        });
    }

    checkHeadingStructure() {
        const headings = document.querySelectorAll('h1, h2, h3, h4, h5, h6');
        let previousLevel = 0;

        headings.forEach((heading, index) => {
            const level = parseInt(heading.tagName.charAt(1));

            if (index === 0 && level !== 1) {
                this.warnings.push('Premier heading n\'est pas h1');
            }

            if (level > previousLevel + 1) {
                this.warnings.push(`Heading level sauté: h${previousLevel} vers h${level}`);
            }

            previousLevel = level;
        });
    }

    generateReport() {
        return {
            violations: this.violations,
            warnings: this.warnings,
            passed: this.passed,
            score: this.calculateScore(),
            recommendations: this.generateRecommendations()
        };
    }

    calculateScore() {
        const totalIssues = this.violations.length + this.warnings.length;
        return Math.max(0, 100 - (totalIssues * 10));
    }

    generateRecommendations() {
        const recommendations = [];

        if (this.violations.length > 0) {
            recommendations.push('Corriger les violations d\'accessibilité en priorité');
        }

        if (this.warnings.length > 0) {
            recommendations.push('Résoudre les avertissements pour améliorer l\'accessibilité');
        }

        return recommendations;
    }
}

// Utilisation
const auditor = new AccessibilityAuditor();
const report = auditor.audit();

console.log('Rapport d\'accessibilité:', report);
```

### 🎓 Exercice avancé : Interface adaptative

```javascript
// Créer une interface qui s'adapte aux besoins des utilisateurs
class AdaptiveInterface {
    constructor() {
        this.preferences = this.loadUserPreferences();
        this.assistiveTech = this.detectAssistiveTechnology();
        this.applyPreferences();
        this.setupPreferenceListeners();
    }

    loadUserPreferences() {
        const saved = localStorage.getItem('accessibilityPreferences');
        return saved ? JSON.parse(saved) : {
            reducedMotion: false,
            highContrast: false,
            largeText: false,
            screenReader: false
        };
    }

    detectAssistiveTechnology() {
        return {
            screenReader: window.navigator.userAgent.includes('NVDA') ||
                         window.navigator.userAgent.includes('JAWS') ||
                         window.speechSynthesis,
            highContrast: window.matchMedia('(prefers-contrast: high)').matches,
            reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches,
            largeText: window.matchMedia('(prefers-reduced-motion: no-preference)').matches
        };
    }

    applyPreferences() {
        const root = document.documentElement;

        // Motion réduite
        if (this.preferences.reducedMotion || this.assistiveTech.reducedMotion) {
            root.style.setProperty('--animation-duration', '0.01ms');
            root.style.setProperty('--transition-duration', '0.01ms');
            document.body.classList.add('reduce-motion');
        }

        // Contraste élevé
        if (this.preferences.highContrast || this.assistiveTech.highContrast) {
            document.body.classList.add('high-contrast');
        }

        // Texte agrandi
        if (this.preferences.largeText) {
            root.style.setProperty('--font-size-base', '1.2em');
            document.body.classList.add('large-text');
        }

        // Mode screen reader
        if (this.assistiveTech.screenReader) {
            document.body.classList.add('screen-reader');
            this.enhanceScreenReaderSupport();
        }
    }

    enhanceScreenReaderSupport() {
        // Ajouter des descriptions supplémentaires
        document.querySelectorAll('button').forEach(button => {
            if (!button.hasAttribute('aria-label') && !button.hasAttribute('aria-labelledby')) {
                const text = button.textContent.trim();
                if (text) {
                    button.setAttribute('aria-label', text);
                }
            }
        });

        // Améliorer les landmarks
        const main = document.querySelector('main');
        if (main && !main.hasAttribute('role')) {
            main.setAttribute('role', 'main');
        }

        const nav = document.querySelector('nav');
        if (nav && !nav.hasAttribute('role')) {
            nav.setAttribute('role', 'navigation');
        }
    }

    setupPreferenceListeners() {
        // Écouter les changements de préférences système
        const mediaQueries = {
            reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)'),
            highContrast: window.matchMedia('(prefers-contrast: high)'),
            largeText: window.matchMedia('(prefers-reduced-motion: no-preference)')
        };

        Object.entries(mediaQueries).forEach(([preference, query]) => {
            query.addListener((e) => {
                this.assistiveTech[preference] = e.matches;
                this.applyPreferences();
                this.savePreferences();
            });
        });
    }

    savePreferences() {
        localStorage.setItem('accessibilityPreferences', JSON.stringify(this.preferences));
    }

    // API pour les composants
    getPreference(preference) {
        return this.preferences[preference] || this.assistiveTech[preference];
    }

    setPreference(preference, value) {
        this.preferences[preference] = value;
        this.applyPreferences();
        this.savePreferences();
    }

    // Utilitaires pour les composants
    announce(message, priority = 'polite') {
        if (this.assistiveTech.screenReader) {
            const announcement = document.createElement('div');
            announcement.setAttribute('aria-live', priority);
            announcement.setAttribute('aria-atomic', 'true');
            announcement.style.position = 'absolute';
            announcement.style.left = '-10000px';
            announcement.textContent = message;

            document.body.appendChild(announcement);

            setTimeout(() => {
                document.body.removeChild(announcement);
            }, 1000);
        }
    }

    createAccessibleButton(text, action, options = {}) {
        const button = document.createElement('button');
        button.textContent = text;
        button.className = options.className || '';
        button.setAttribute('aria-label', options.label || text);

        if (options.description) {
            button.setAttribute('aria-describedby', options.descriptionId);
        }

        if (options.disabled) {
            button.setAttribute('aria-disabled', 'true');
            button.disabled = true;
        }

        button.addEventListener('click', action);

        // Amélioration pour les screen readers
        button.addEventListener('focus', () => {
            this.announce(`Bouton ${text} sélectionné`);
        });

        return button;
    }

    createAccessibleModal(title, content, actions = []) {
        const modal = document.createElement('div');
        modal.setAttribute('role', 'dialog');
        modal.setAttribute('aria-modal', 'true');
        modal.setAttribute('aria-labelledby', 'modal-title');
        modal.setAttribute('aria-hidden', 'true');

        modal.innerHTML = `
            <div class="modal-backdrop"></div>
            <div class="modal-container">
                <div class="modal-header">
                    <h2 id="modal-title">${title}</h2>
                    <button class="modal-close" aria-label="Fermer la modal">✕</button>
                </div>
                <div class="modal-content">
                    ${content}
                </div>
                <div class="modal-footer">
                    ${actions.map(action => `
                        <button class="btn ${action.className || ''}"
                                onclick="${action.handler}">
                            ${action.text}
                        </button>
                    `).join('')}
                </div>
            </div>
        `;

        // Focus trap
        modal.addEventListener('keydown', (e) => {
            if (e.key === 'Tab') {
                this.handleModalTabNavigation(e, modal);
            } else if (e.key === 'Escape') {
                this.closeModal(modal);
            }
        });

        return modal;
    }

    handleModalTabNavigation(e, modal) {
        const focusableElements = modal.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
        );

        const firstElement = focusableElements[0];
        const lastElement = focusableElements[focusableElements.length - 1];

        if (e.shiftKey) {
            if (document.activeElement === firstElement) {
                e.preventDefault();
                lastElement.focus();
            }
        } else {
            if (document.activeElement === lastElement) {
                e.preventDefault();
                firstElement.focus();
            }
        }
    }

    openModal(modal) {
        modal.setAttribute('aria-hidden', 'false');
        modal.style.display = 'flex';

        // Focus sur le premier élément focusable
        setTimeout(() => {
            modal.querySelector('button, input')?.focus();
        }, 100);

        this.announce(`Modal ${modal.querySelector('h2')?.textContent} ouverte`);
    }

    closeModal(modal) {
        modal.setAttribute('aria-hidden', 'true');
        modal.style.display = 'none';

        // Restaurer le focus au trigger
        const trigger = document.querySelector('[aria-controls="' + modal.id + '"]');
        if (trigger) {
            trigger.focus();
        }

        this.announce('Modal fermée');
    }
}

// Utilisation
const adaptiveInterface = new AdaptiveInterface();

// Panneau de préférences d'accessibilité
const preferencesPanel = document.createElement('div');
preferencesPanel.innerHTML = `
    <div style="position: fixed; top: 20px; left: 20px; z-index: 1000;">
        <button onclick="toggleAccessibilityPanel()">♿ Accessibilité</button>
        <div id="accessibilityPanel" style="display: none; position: absolute; top: 100%; left: 0; background: white; border: 1px solid #ccc; padding: 15px; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);">
            <h4>Préférences d'accessibilité</h4>
            <label>
                <input type="checkbox" ${adaptiveInterface.getPreference('reducedMotion') ? 'checked' : ''} onchange="adaptiveInterface.setPreference('reducedMotion', this.checked)">
                Réduire les animations
            </label><br>
            <label>
                <input type="checkbox" ${adaptiveInterface.getPreference('highContrast') ? 'checked' : ''} onchange="adaptiveInterface.setPreference('highContrast', this.checked)">
                Contraste élevé
            </label><br>
            <label>
                <input type="checkbox" ${adaptiveInterface.getPreference('largeText') ? 'checked' : ''} onchange="adaptiveInterface.setPreference('largeText', this.checked)">
                Texte agrandi
            </label>
        </div>
    </div>
`;

document.body.appendChild(preferencesPanel);

function toggleAccessibilityPanel() {
    const panel = document.getElementById('accessibilityPanel');
    panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
}
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les principes fondamentaux de l'accessibilité web ?
2. Comment implémenter la navigation clavier accessible ?
3. Quand utiliser les différents attributs ARIA ?
4. Comment gérer les préférences utilisateur pour l'accessibilité ?
5. Quelles sont les bonnes pratiques pour les animations accessibles ?

**Exercice :** Créez un système d'audit d'accessibilité qui vérifie automatiquement la conformité WCAG d'une page.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **ARIA** : Rôles, propriétés, états pour l'accessibilité
- ✅ **Navigation clavier** : Tab, flèches, activation, escape
- ✅ **Focus management** : Focus trap, restauration, annonce
- ✅ **Validation accessible** : Messages d'erreur, états ARIA
- ✅ **Préférences utilisateur** : Motion, contrast, text size
- ✅ **Standards** : WCAG 2.1, technologies d'assistance

**Vocabulaire :**
- **WCAG** : Web Content Accessibility Guidelines
- **ARIA** : Accessible Rich Internet Applications
- **Screen reader** : Lecteur d'écran
- **Focus trap** : Confinement du focus
- **Landmarks** : Points de repère sémantiques

### 🚀 Prochain chapitre

Le [Chapitre 5](chapitre5-frameworks.md) explore l'utilisation du DOM avec les frameworks modernes (Vue, Angular, etc.).

---

**📚 Référence :** [MDN Accessibility](https://developer.mozilla.org/fr/docs/Web/Accessibility)
