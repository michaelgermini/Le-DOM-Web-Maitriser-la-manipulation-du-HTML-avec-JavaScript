# 📖 Partie 1 : Introduction au DOM

## 🏠 Chapitre 1 : Qu'est-ce que le DOM ?

### 🎯 Objectifs du chapitre
- Comprendre la définition et le rôle du DOM
- Distinguer le HTML statique du DOM dynamique
- Identifier les acteurs principaux du DOM
- Explorer la relation entre HTML, CSS et JavaScript

---

### 🌟 Introduction

Imaginez que vous ayez un document HTML statique, comme une page web figée. Maintenant, imaginez que ce document prenne vie, que ses éléments puissent être modifiés, déplacés, ajoutés ou supprimés dynamiquement. C'est exactement ce que permet le **DOM** (Document Object Model).

Le DOM est l'interface qui permet aux langages de programmation comme JavaScript d'accéder et de manipuler le contenu, la structure et le style d'un document HTML.

### 📚 Définition formelle

**Le DOM est une représentation orientée objet de la page web, qui peut être modifiée par un langage de script comme JavaScript.**

```
HTML Statique → Navigateur → DOM → JavaScript peut manipuler
```

### 🔍 Analogie : Le DOM comme une maison

```
🏠 Maison (DOM)
├── 🏗️  Fondations (document)
├── 🏰 Structure (HTML elements)
├── 🎨 Décoration (CSS styles)
├── 🚪 Portes (événements)
└── 🔧 Outils (JavaScript methods)
```

### 🏗️ Les composants du DOM

#### 1. **Document**
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Mon Site</title>
</head>
<body>
    <h1>Titre Principal</h1>
    <p>Paragraphe de texte</p>
</body>
</html>
```

**Dans le DOM :**
```javascript
// Le document complet
document

// L'élément HTML racine
document.documentElement

// L'en-tête
document.head

// Le corps du document
document.body
```

#### 2. **Éléments (Elements)**
```javascript
// Tous les éléments du DOM
document.getElementsByTagName('*')

// Éléments spécifiques
document.getElementsByTagName('h1')
document.getElementsByTagName('p')
```

#### 3. **Nœuds (Nodes)**
```
📦 Document Node (document)
├── 📄 Element Node (<html>)
├── 📝 Text Node ("contenu texte")
├── 💬 Comment Node (<!-- commentaire -->)
└── 🏷️  Attribute Node (class="ma-classe")
```

### 💡 Encadré : Types de nœuds

| Type | Exemple | Description |
|------|---------|-------------|
| **Document** | `document` | Nœud racine |
| **Element** | `<div>`, `<p>` | Éléments HTML |
| **Text** | `"Hello World"` | Contenu textuel |
| **Comment** | `<!-- commentaire -->` | Commentaires |
| **Attribute** | `id="monId"` | Attributs |

### ⚠️ Attention : DOM vs HTML

**HTML statique :**
```html
<div class="container">
    <h1>Titre</h1>
    <p>Paragraphe</p>
</div>
```

**DOM dynamique :**
```javascript
// JavaScript peut modifier le DOM
const div = document.querySelector('.container');
div.innerHTML = '<h2>Nouveau Titre</h2><p>Nouveau texte</p>';
```

### 🔬 Premier exemple pratique

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Premier exemple DOM</title>
</head>
<body>
    <h1 id="titre">Hello DOM !</h1>
    <button onclick="changerTitre()">Changer le titre</button>

    <script>
        function changerTitre() {
            // Accès au DOM
            const titre = document.getElementById('titre');

            // Manipulation du DOM
            titre.textContent = 'DOM modifié avec JavaScript !';
            titre.style.color = 'blue';
        }
    </script>
</body>
</html>
```

### 🎯 Explications du code

1. **`document.getElementById('titre')`** : Sélectionne l'élément
2. **`titre.textContent`** : Modifie le contenu textuel
3. **`titre.style.color`** : Change la couleur CSS

### 🌐 Navigateurs et DOM

#### Moteurs de rendu populaires :
- **Chrome/Edge** : Blink
- **Firefox** : Gecko
- **Safari** : WebKit

```javascript
// Vérifier le type de document
console.log(document.doctype); // <!DOCTYPE html>

// Informations sur le navigateur
console.log(navigator.userAgent);
```

### ✅ Bonnes pratiques

#### ✓ **Attendre le DOM**
```javascript
// ❌ Mauvais : exécuter avant le chargement du DOM
// document.getElementById('monElement');

// ✅ Bien : attendre le DOM ready
document.addEventListener('DOMContentLoaded', function() {
    const element = document.getElementById('monElement');
});
```

#### ✓ **Utiliser des sélecteurs modernes**
```javascript
// ✅ Recommandé
document.querySelector('#monId');
document.querySelectorAll('.maClasse');

// ❌ Déprécié (mais fonctionne)
document.getElementById('monId');
document.getElementsByClassName('maClasse');
```

### 🔍 Outils de développement

#### **Console du navigateur**
```javascript
// Explorer le DOM dans la console
console.log(document);
console.dir(document.body);
console.log(document.body.children);
```

#### **Inspecteur DOM**
- **Chrome DevTools** : F12 → Elements
- **Firefox DevTools** : F12 → Inspecteur
- **Safari DevTools** : Cmd + Option + I

### 📊 Représentation visuelle du DOM

```
document
└── html
    ├── head
    │   ├── meta (charset)
    │   ├── meta (viewport)
    │   └── title
    └── body
        ├── header
        ├── main
        │   ├── h1
        │   ├── p
        │   └── div (class="container")
        └── footer
```

### 🎓 Exercice pratique 1.1

**Objectif :** Explorer le DOM de la page actuelle

1. Ouvrez la console de votre navigateur (F12)
2. Tapez `document` et explorez l'objet
3. Essayez ces commandes :
   ```javascript
   document.title
   document.URL
   document.body.children
   document.querySelector('h1')
   ```

### 🎓 Exercice pratique 1.2

**Objectif :** Créer une page HTML et la manipuler

1. Créez un fichier `index.html`
2. Ajoutez une structure HTML basique
3. Utilisez JavaScript pour modifier le DOM

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Exercice DOM</title>
</head>
<body>
    <h1>Mon titre</h1>
    <p class="description">Description initiale</p>

    <script>
        // Votre code ici
    </script>
</body>
</html>
```

### 🔄 Résumé du chapitre

**Points clés à retenir :**
- ✅ Le DOM est une interface de programmation pour HTML
- ✅ JavaScript utilise le DOM pour manipuler les pages web
- ✅ Le DOM représente la structure vivante du document
- ✅ Chaque élément HTML devient un objet JavaScript
- ✅ Le navigateur construit le DOM à partir du HTML

**Vocabulaire important :**
- **DOM** : Document Object Model
- **Nœud** : Élément de l'arborescence DOM
- **Document** : Objet racine du DOM
- **Élément** : Nœud HTML (div, p, h1, etc.)
- **Attribut** : Propriété d'un élément (id, class, etc.)

### 📝 Évaluation du chapitre

**Question 1 :** Qu'est-ce que le DOM ?
**Question 2 :** Quelle est la différence entre HTML et DOM ?
**Question 3 :** Comment JavaScript accède-t-il au DOM ?
**Question 4 :** Nommez 3 types de nœuds DOM
**Question 5 :** Pourquoi attendre `DOMContentLoaded` ?

### 🚀 Prochain chapitre

Dans le [Chapitre 2](chapitre2-arborescence.md), nous explorerons l'arborescence du DOM et comment naviguer dans sa structure hiérarchique.

---

**📚 Référence :** [MDN DOM Documentation](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model)
