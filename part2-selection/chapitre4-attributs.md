# 📖 Partie 2 : Sélection et navigation dans le DOM

## 🏷️ Chapitre 4 : Les attributs et le contenu

### 🎯 Objectifs du chapitre
- Maîtriser la manipulation des attributs HTML
- Comprendre la différence entre attributs et propriétés
- Gérer le contenu textuel et HTML
- Utiliser les attributs data-*
- Optimiser les modifications de contenu

---

### 🌟 Introduction

Les attributs et le contenu sont les éléments essentiels qui donnent vie aux éléments DOM. Savoir les manipuler efficacement est crucial pour créer des interfaces dynamiques et maintenir les données de l'application.

### 📝 Manipulation du contenu

#### **Contenu textuel (sécurisé)**
```javascript
// ✅ Texte brut - recommandé pour la sécurité
const element = document.querySelector('p');
element.textContent = 'Nouveau <strong>contenu</strong> textuel';
element.textContent = 'Ligne 1\nLigne 2'; // Conserve les sauts de ligne

// ✅ Lecture du contenu textuel
const text = element.textContent; // "Nouveau <strong>contenu</strong> textuel"
```

#### **Contenu HTML (interprété)**
```javascript
// ✅ HTML interprété - attention à la sécurité !
element.innerHTML = '<strong>HTML</strong> <em>formaté</em>';
element.innerHTML = `
    <h3>Titre</h3>
    <p>Paragraphe avec <a href="#">lien</a></p>
`;

// ✅ Lecture du HTML
const html = element.innerHTML; // HTML complet avec balises
```

#### **Contenu externe (outerHTML)**
```javascript
// ✅ Remplacer l'élément complet
const div = document.querySelector('div');
div.outerHTML = '<p>Nouvel élément à la place</p>';

// ✅ Lecture de l'élément complet
const fullHTML = div.outerHTML; // Inclut les balises de l'élément lui-même
```

### 💡 Encadré : Sécurité - textContent vs innerHTML

| Méthode | Sécurité | Performance | Usage |
|---------|----------|-------------|-------|
| **textContent** | ✅ Sécurisé | ⭐⭐⭐⭐⭐ | Texte statique |
| **innerHTML** | ❌ XSS possible | ⭐⭐⭐⭐ | HTML dynamique |
| **outerHTML** | ❌ XSS possible | ⭐⭐⭐ | Remplacement complet |

```javascript
// ❌ DANGEREUX - Injection XSS possible
element.innerHTML = userInput; // userInput peut contenir <script>

// ✅ SÉCURISÉ
element.textContent = userInput; // Le HTML est échappé
```

### 🏷️ Manipulation des attributs

#### **Attributs standard**
```javascript
// ✅ Méthodes génériques
element.setAttribute('class', 'nouvelle-classe');
element.setAttribute('id', 'monId');
element.setAttribute('data-value', '123');
element.setAttribute('title', 'Info-bulle');

// ✅ Lecture d'attributs
const className = element.getAttribute('class');
const dataValue = element.getAttribute('data-value');
const hasTitle = element.hasAttribute('title');

// ✅ Suppression d'attributs
element.removeAttribute('title');
element.removeAttribute('data-old');
```

#### **Propriétés directes (quand possible)**
```javascript
// ✅ Propriétés JavaScript natives
element.id = 'nouveauId';
element.className = 'classe1 classe2';
element.value = 'nouvelle valeur';
element.checked = true;
element.selected = true;

// ✅ Lecture des propriétés
const currentId = element.id;
const currentClass = element.className;
const currentValue = element.value;
```

#### **Attributs booléens**
```javascript
// ✅ Attributs qui n'ont pas de valeur
element.setAttribute('disabled', ''); // Désactiver
element.setAttribute('hidden', '');    // Masquer
element.setAttribute('checked', '');  // Cocher

// ✅ Suppression = réactivation
element.removeAttribute('disabled');
element.removeAttribute('hidden');
```

### 🎨 Gestion des classes CSS

#### **className (chaîne)**
```javascript
// ✅ Modification complète
element.className = 'classe1 classe2 classe3';

// ✅ Ajout/Suppression
element.className += ' nouvelle-classe';
element.className = element.className.replace('ancienne-classe', '');
```

#### **classList (moderne et recommandé)**
```javascript
// ✅ Ajouter des classes
element.classList.add('active', 'visible', 'highlight');

// ✅ Supprimer des classes
element.classList.remove('hidden', 'disabled');

// ✅ Basculer des classes
element.classList.toggle('active'); // Ajoute si absent, supprime si présent

// ✅ Remplacer une classe
element.classList.replace('old-class', 'new-class');

// ✅ Vérifier la présence
if (element.classList.contains('important')) {
    // Action spécifique
}

// ✅ Obtenir toutes les classes
const classes = element.classList;
for (let className of classes) {
    console.log(className);
}
```

### 📊 Attributs data-*

#### **Stockage de données personnalisées**
```javascript
// ✅ Attributs data-*
element.setAttribute('data-user-id', '123');
element.setAttribute('data-product-name', 'Ordinateur');
element.setAttribute('data-price', '999.99');

// ✅ Accès via dataset (recommandé)
element.dataset.userId = '123';
element.dataset.productName = 'Ordinateur';
element.dataset.price = '999.99';

// ✅ Lecture des données
const userId = element.dataset.userId;
const productName = element.dataset.productName;
const price = parseFloat(element.dataset.price);
```

#### **Avantages des data-* attributes**
```javascript
// ✅ Stockage de l'état de l'interface
const button = document.createElement('button');
button.textContent = 'Suivre';
button.dataset.following = 'false';

button.addEventListener('click', function() {
    const isFollowing = this.dataset.following === 'true';
    if (isFollowing) {
        this.textContent = 'Suivre';
        this.dataset.following = 'false';
    } else {
        this.textContent = 'Suivi ✓';
        this.dataset.following = 'true';
    }
});
```

### ⚠️ Attention : Attributs vs Propriétés

#### **Différences importantes**
```html
<input type="text" value="défaut" id="monInput">
```

```javascript
const input = document.getElementById('monInput');

// ✅ Attribut HTML (valeur initiale)
console.log(input.getAttribute('value')); // "défaut"

// ✅ Propriété JavaScript (valeur actuelle)
console.log(input.value); // "défaut" ou valeur modifiée

// ✅ Modification de l'attribut
input.setAttribute('value', 'nouveau défaut');

// ✅ Modification de la propriété
input.value = 'valeur actuelle';
```

#### **Cas où les deux divergent**
```javascript
// ✅ Synchronisation
input.value = 'nouvelle valeur';
input.setAttribute('value', 'nouvelle valeur');

// ❌ Divergence
input.value = 'valeur actuelle';
input.setAttribute('value', 'valeur par défaut');
```

### 🔬 Exemple complet : Système de formulaires

```html
<!DOCTYPE html>
<html>
<head>
    <title>Système de Formulaires DOM</title>
    <style>
        .form-container { max-width: 500px; margin: 20px auto; padding: 20px; }
        .form-group { margin-bottom: 15px; }
        .form-label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-input { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; }
        .form-input.error { border-color: #dc3545; }
        .form-input.success { border-color: #28a745; }
        .error-message { color: #dc3545; font-size: 12px; margin-top: 5px; }
        .success-message { color: #28a745; font-size: 12px; margin-top: 5px; }
        .btn { padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; }
        .btn:hover { background: #0056b3; }
        .preview { margin-top: 20px; padding: 15px; background: #f8f9fa; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="form-container">
        <h1>Formulaire Dynamique</h1>

        <form id="userForm">
            <div class="form-group">
                <label class="form-label">Nom d'utilisateur</label>
                <input type="text" class="form-input" id="username" required>
                <div class="error-message" id="usernameError"></div>
            </div>

            <div class="form-group">
                <label class="form-label">Email</label>
                <input type="email" class="form-input" id="email" required>
                <div class="error-message" id="emailError"></div>
            </div>

            <div class="form-group">
                <label class="form-label">Type d'utilisateur</label>
                <select class="form-input" id="userType">
                    <option value="">Choisir...</option>
                    <option value="admin">Administrateur</option>
                    <option value="user">Utilisateur</option>
                    <option value="guest">Invité</option>
                </select>
            </div>

            <div class="form-group">
                <label class="form-label">
                    <input type="checkbox" id="newsletter"> S'abonner à la newsletter
                </label>
            </div>

            <button type="button" class="btn" onclick="validateForm()">Valider</button>
            <button type="button" class="btn" onclick="resetForm()">Réinitialiser</button>
        </form>

        <div class="preview" id="preview" style="display: none;">
            <h3>Aperçu des données</h3>
            <div id="previewContent"></div>
        </div>
    </div>

    <script>
        const formData = {};

        // Validation en temps réel
        document.getElementById('username').addEventListener('input', validateUsername);
        document.getElementById('email').addEventListener('input', validateEmail);
        document.getElementById('userType').addEventListener('change', updatePreview);

        function validateUsername() {
            const username = document.getElementById('username');
            const error = document.getElementById('usernameError');

            if (username.value.length < 3) {
                showError(username, error, 'Le nom d\'utilisateur doit contenir au moins 3 caractères');
            } else if (username.value.length > 20) {
                showError(username, error, 'Le nom d\'utilisateur ne peut pas dépasser 20 caractères');
            } else if (!/^[a-zA-Z0-9_]+$/.test(username.value)) {
                showError(username, error, 'Le nom d\'utilisateur ne peut contenir que des lettres, chiffres et underscores');
            } else {
                showSuccess(username, error, 'Nom d\'utilisateur valide');
            }
        }

        function validateEmail() {
            const email = document.getElementById('email');
            const error = document.getElementById('emailError');
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

            if (!emailRegex.test(email.value)) {
                showError(email, error, 'Veuillez entrer une adresse email valide');
            } else {
                showSuccess(email, error, 'Email valide');
            }
        }

        function showError(input, errorElement, message) {
            input.classList.remove('success');
            input.classList.add('error');
            errorElement.textContent = message;
            errorElement.classList.add('error-message');
            errorElement.classList.remove('success-message');
        }

        function showSuccess(input, errorElement, message) {
            input.classList.remove('error');
            input.classList.add('success');
            errorElement.textContent = message;
            errorElement.classList.add('success-message');
            errorElement.classList.remove('error-message');
        }

        function updatePreview() {
            const preview = document.getElementById('preview');
            const previewContent = document.getElementById('previewContent');

            // Collecter les données
            formData.username = document.getElementById('username').value;
            formData.email = document.getElementById('email').value;
            formData.userType = document.getElementById('userType').value;
            formData.newsletter = document.getElementById('newsletter').checked;

            // Générer l'aperçu
            previewContent.innerHTML = `
                <p><strong>Nom d'utilisateur:</strong> ${formData.username || 'Non défini'}</p>
                <p><strong>Email:</strong> ${formData.email || 'Non défini'}</p>
                <p><strong>Type:</strong> ${formData.userType || 'Non défini'}</p>
                <p><strong>Newsletter:</strong> ${formData.newsletter ? 'Oui' : 'Non'}</p>
            `;

            preview.style.display = 'block';
        }

        function validateForm() {
            // Validation complète
            validateUsername();
            validateEmail();

            const username = document.getElementById('username');
            const email = document.getElementById('email');

            if (username.classList.contains('error') || email.classList.contains('error')) {
                alert('Veuillez corriger les erreurs avant de soumettre');
                return;
            }

            if (!username.value || !email.value) {
                alert('Veuillez remplir tous les champs obligatoires');
                return;
            }

            // Soumission
            updatePreview();
            alert('Formulaire validé avec succès !');
        }

        function resetForm() {
            const form = document.getElementById('userForm');
            form.reset();

            // Réinitialiser les styles
            document.querySelectorAll('.form-input').forEach(input => {
                input.classList.remove('error', 'success');
            });

            document.querySelectorAll('.error-message, .success-message').forEach(el => {
                el.textContent = '';
            });

            document.getElementById('preview').style.display = 'none';
        }
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.4.1

**Objectif :** Créer un éditeur de texte riche

```html
<!DOCTYPE html>
<html>
<head>
    <title>Éditeur de Texte DOM</title>
    <style>
        .editor-container { max-width: 800px; margin: 20px auto; padding: 20px; }
        .toolbar { margin-bottom: 10px; padding: 10px; background: #f8f9fa; border: 1px solid #dee2e6; }
        .toolbar button { margin-right: 5px; padding: 5px 10px; border: 1px solid #ccc; background: white; cursor: pointer; }
        .toolbar button:hover { background: #e9ecef; }
        .toolbar button.active { background: #007bff; color: white; }
        .editor { min-height: 300px; padding: 10px; border: 1px solid #ccc; outline: none; }
        .preview { margin-top: 20px; padding: 15px; background: #f8f9fa; border: 1px solid #dee2e6; }
    </style>
</head>
<body>
    <div class="editor-container">
        <h1>Éditeur de Texte Riche</h1>

        <div class="toolbar">
            <button onclick="formatText('bold')">Gras</button>
            <button onclick="formatText('italic')">Italique</button>
            <button onclick="formatText('underline')">Souligné</button>
            <button onclick="formatText('insertUnorderedList')">Liste</button>
            <button onclick="formatText('insertOrderedList')">Liste numérotée</button>
            <button onclick="insertLink()">Lien</button>
            <button onclick="showPreview()">Aperçu</button>
            <button onclick="clearEditor()">Effacer</button>
        </div>

        <div class="editor" id="editor" contenteditable="true" spellcheck="true">
            <p>Commencez à écrire votre texte ici...</p>
        </div>

        <div class="preview" id="preview" style="display: none;">
            <h3>Aperçu</h3>
            <div id="previewContent"></div>
        </div>
    </div>

    <script>
        const editor = document.getElementById('editor');

        function formatText(command, value = null) {
            document.execCommand(command, false, value);
            editor.focus();

            // Mettre à jour l'état des boutons
            updateToolbar();
        }

        function updateToolbar() {
            const toolbar = document.querySelector('.toolbar');

            // Boutons de formatage
            const formatButtons = {
                bold: document.queryCommandState('bold'),
                italic: document.queryCommandState('italic'),
                underline: document.queryCommandState('underline'),
                insertUnorderedList: document.queryCommandState('insertUnorderedList'),
                insertOrderedList: document.queryCommandState('insertOrderedList')
            };

            Object.entries(formatButtons).forEach(([command, active]) => {
                const button = toolbar.querySelector(`[onclick*="${command}"]`);
                if (button) {
                    button.classList.toggle('active', active);
                }
            });
        }

        function insertLink() {
            const url = prompt('URL du lien:');
            if (url) {
                formatText('createLink', url);
            }
        }

        function showPreview() {
            const preview = document.getElementById('preview');
            const previewContent = document.getElementById('previewContent');

            // Copier le contenu HTML
            previewContent.innerHTML = editor.innerHTML;
            preview.style.display = preview.style.display === 'none' ? 'block' : 'none';
        }

        function clearEditor() {
            if (confirm('Êtes-vous sûr de vouloir effacer tout le contenu ?')) {
                editor.innerHTML = '<p></p>';
                editor.focus();
            }
        }

        // Mettre à jour la toolbar lors de la sélection
        editor.addEventListener('keyup', updateToolbar);
        editor.addEventListener('mouseup', updateToolbar);

        // Sauvegarde automatique
        setInterval(() => {
            const content = editor.innerHTML;
            localStorage.setItem('editorContent', content);
        }, 5000);

        // Restauration au chargement
        document.addEventListener('DOMContentLoaded', () => {
            const savedContent = localStorage.getItem('editorContent');
            if (savedContent) {
                editor.innerHTML = savedContent;
            }
            updateToolbar();
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 2.4.2

**Objectif :** Système de templates

```javascript
// Créer un système de templates
class TemplateEngine {
    constructor() {
        this.templates = new Map();
    }

    // Enregistrer un template
    register(name, template) {
        this.templates.set(name, template);
        return this;
    }

    // Rendu d'un template
    render(templateName, data = {}) {
        const template = this.templates.get(templateName);
        if (!template) {
            throw new Error(`Template "${templateName}" non trouvé`);
        }

        let html = template;

        // Remplacement des variables {{variable}}
        Object.entries(data).forEach(([key, value]) => {
            const regex = new RegExp(`{{${key}}}`, 'g');
            html = html.replace(regex, value);
        });

        // Remplacement des conditions {{#if condition}}...{{/if}}
        html = html.replace(/{{#if (\w+)}}([\s\S]*?){{\/if}}/g, (match, condition, content) => {
            return data[condition] ? content : '';
        });

        // Remplacement des boucles {{#each array}}...{{/each}}
        html = html.replace(/{{#each (\w+)}}([\s\S]*?){{\/each}}/g, (match, arrayName, content) => {
            const array = data[arrayName] || [];
            return array.map(item => {
                let itemContent = content;
                Object.entries(item).forEach(([key, value]) => {
                    const regex = new RegExp(`{{${key}}}`, 'g');
                    itemContent = itemContent.replace(regex, value);
                });
                return itemContent;
            }).join('');
        });

        return html;
    }

    // Rendu dans un élément
    renderTo(templateName, element, data = {}) {
        const html = this.render(templateName, data);
        element.innerHTML = html;
        return element;
    }
}

// Utilisation
const engine = new TemplateEngine();

// Enregistrer des templates
engine.register('card', `
    <div class="card {{className}}">
        <h3>{{title}}</h3>
        <p>{{description}}</p>
        {{#if featured}}
        <span class="badge">En vedette</span>
        {{/if}}
        <button onclick="{{action}}">{{buttonText}}</button>
    </div>
`);

engine.register('list', `
    <ul class="item-list">
        {{#each items}}
        <li class="item {{className}}">
            <strong>{{title}}</strong>
            <p>{{description}}</p>
        </li>
        {{/each}}
    </ul>
`);

// Rendu
const cardData = {
    className: 'featured',
    title: 'Mon Titre',
    description: 'Ma description',
    featured: true,
    action: 'alert("click")',
    buttonText: 'Cliquez-moi'
};

const listData = {
    items: [
        { title: 'Item 1', description: 'Description 1' },
        { title: 'Item 2', description: 'Description 2' },
        { title: 'Item 3', description: 'Description 3' }
    ]
};

document.body.innerHTML = engine.render('card', cardData);
document.body.innerHTML += engine.render('list', listData);
```

### ✅ Bonnes pratiques de contenu et attributs

#### ✓ **Sécurité avant tout**
```javascript
// ✅ Sécurisé
element.textContent = userInput; // Échappe le HTML

// ❌ Dangereux
element.innerHTML = userInput; // Peut exécuter du code
```

#### ✓ **Utiliser classList plutôt que className**
```javascript
// ✅ Moderne et pratique
element.classList.add('active', 'visible');
element.classList.remove('hidden');
element.classList.toggle('selected');

// ❌ Moins pratique
element.className = element.className.replace('hidden', '');
element.className += ' active visible';
```

#### ✓ **Préférer dataset pour les données personnalisées**
```javascript
// ✅ Données structurées
element.dataset.userId = '123';
element.dataset.productInfo = JSON.stringify({name: 'Ordinateur', price: 999});

// ✅ Lecture typée
const userId = parseInt(element.dataset.userId);
const productInfo = JSON.parse(element.dataset.productInfo);
```

#### ✓ **Optimiser les modifications multiples**
```javascript
// ✅ Regrouper les modifications
const config = {
    attributes: { id: 'newId', 'data-value': '123' },
    properties: { className: 'active' },
    style: { color: 'blue', fontSize: '16px' }
};

// Appliquer en une fois
Object.entries(config.attributes).forEach(([key, value]) => {
    element.setAttribute(key, value);
});
Object.entries(config.properties).forEach(([key, value]) => {
    element[key] = value;
});
Object.assign(element.style, config.style);
```

### 📊 Performance : Méthodes de contenu

| Méthode | Performance | Sécurité | Usage recommandé |
|---------|-------------|----------|------------------|
| **textContent** | ⭐⭐⭐⭐⭐ | ✅ | Texte statique |
| **innerHTML** | ⭐⭐⭐⭐ | ❌ | HTML simple |
| **outerHTML** | ⭐⭐⭐ | ❌ | Remplacement complet |
| **insertAdjacentHTML** | ⭐⭐⭐⭐⭐ | ❌ | Insertion optimisée |
| **createTextNode** | ⭐⭐⭐⭐ | ✅ | Construction programmatique |

### 🔧 Manipulation avancée des attributs

#### **Attributs dynamiques**
```javascript
// ✅ Génération d'ID unique
element.id = `item-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;

// ✅ Attributs conditionnels
function setConditionalAttributes(element, conditions) {
    Object.entries(conditions).forEach(([attribute, condition]) => {
        if (condition) {
            element.setAttribute(attribute, '');
        } else {
            element.removeAttribute(attribute);
        }
    });
}

// Utilisation
setConditionalAttributes(button, {
    disabled: !isValid,
    hidden: !isVisible,
    'aria-expanded': isOpen
});
```

#### **Synchronisation attributs-propriétés**
```javascript
// ✅ Synchronisation automatique pour les inputs
function syncInputAttributes(input) {
    // L'attribut value et la propriété value sont liés
    input.addEventListener('input', () => {
        // Les deux sont synchronisés automatiquement
        console.log('Attribut:', input.getAttribute('value'));
        console.log('Propriété:', input.value);
    });
}
```

### 🎓 Exercice avancé : DOM Data Binder

```javascript
// Créer un système de liaison de données
class DataBinder {
    constructor(data = {}) {
        this.data = data;
        this.bindings = new Map();
        this.observers = new Set();
    }

    // Lier une propriété à un élément
    bind(selector, property, attribute = 'textContent') {
        const element = document.querySelector(selector);
        if (!element) return;

        const binding = { element, property: attribute };
        this.bindings.set(selector, binding);

        // Appliquer la valeur initiale
        this.updateElement(element, attribute, this.data[property]);

        return this;
    }

    // Mettre à jour une propriété
    set(property, value) {
        this.data[property] = value;
        this.notify(property, value);
        return this;
    }

    // Notifier les observateurs
    notify(property, value) {
        this.observers.forEach(callback => callback(property, value, this.data));
    }

    // S'abonner aux changements
    subscribe(callback) {
        this.observers.add(callback);
        return () => this.observers.delete(callback); // Unsubscribe
    }

    // Mettre à jour un élément
    updateElement(element, attribute, value) {
        if (attribute === 'textContent') {
            element.textContent = value;
        } else if (attribute === 'innerHTML') {
            element.innerHTML = value;
        } else if (attribute.startsWith('data-')) {
            element.setAttribute(attribute, value);
        } else {
            element.setAttribute(attribute, value);
        }
    }

    // Actualiser toutes les liaisons
    refresh() {
        this.bindings.forEach((binding, selector) => {
            const value = this.data[binding.property];
            this.updateElement(binding.element, binding.attribute, value);
        });
        return this;
    }
}

// Utilisation
const binder = new DataBinder({
    title: 'Mon Application',
    count: 0,
    items: ['Item 1', 'Item 2']
});

binder.bind('#title', 'title')
      .bind('#counter', 'count')
      .bind('#list', 'items', 'innerHTML');

// Modifier les données
setInterval(() => {
    binder.set('count', binder.data.count + 1);
}, 1000);

binder.set('title', 'Application Mise à Jour');
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quelle est la différence entre `textContent` et `innerHTML` ?
2. Quand utiliser `classList` plutôt que `className` ?
3. Comment stocker des données personnalisées dans le DOM ?
4. Quelles sont les considérations de sécurité pour le contenu ?
5. Comment optimiser les modifications multiples d'attributs ?

**Exercice :** Créez une fonction qui échappe le HTML pour l'insérer en sécurité.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Contenu** : `textContent` (sécurisé), `innerHTML` (HTML), `outerHTML` (remplacement)
- ✅ **Attributs** : `setAttribute()`, `getAttribute()`, `removeAttribute()`
- ✅ **Classes** : `classList` (recommandé), `className` (chaîne)
- ✅ **Data** : `dataset` pour les données personnalisées
- ✅ **Sécurité** : Échapper le contenu utilisateur
- ✅ **Performance** : Regrouper les modifications

**Vocabulaire :**
- **Attribut** : Propriété HTML d'un élément
- **Propriété** : Interface JavaScript de l'attribut
- **XSS** : Cross-Site Scripting (injection malveillante)
- **dataset** : Collection des attributs data-*
- **classList** : Interface moderne pour les classes

### 🚀 Prochain chapitre

Le [Chapitre 5](chapitre5-bonnes-pratiques.md) présente les bonnes pratiques de manipulation du DOM.

---

**📚 Référence :** [MDN Attributes](https://developer.mozilla.org/fr/docs/Web/HTML/Attributes)
