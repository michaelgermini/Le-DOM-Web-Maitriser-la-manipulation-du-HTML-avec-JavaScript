# 📖 Partie 4 : Styles, classes et animations

## 🎨 Chapitre 5 : Créer un effet de menu déroulant et de galerie animée

### 🎯 Objectifs du chapitre
- Implémenter un menu déroulant animé
- Créer une galerie photo interactive
- Maîtriser les transitions et animations CSS
- Optimiser les interactions utilisateur
- Gérer les états d'interface complexes

---

### 🌟 Introduction

Les menus déroulants et les galeries animées sont des composants d'interface courants qui nécessitent une gestion précise des transitions, des événements, et des états. Ces exemples pratiques démontrent comment combiner les techniques apprises pour créer des expériences utilisateur fluides.

### 🍔 Menu déroulant animé

#### **Structure HTML**
```html
<div class="dropdown">
    <button class="dropdown-toggle">Menu</button>
    <div class="dropdown-menu">
        <div class="dropdown-item">Option 1</div>
        <div class="dropdown-item">Option 2</div>
        <div class="dropdown-item">Option 3</div>
    </div>
</div>
```

#### **CSS avec transitions**
```css
.dropdown {
    position: relative;
    display: inline-block;
}

.dropdown-toggle {
    background: var(--primary-color);
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.dropdown-toggle:hover {
    background: var(--primary-hover);
    transform: translateY(-2px);
}

.dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    min-width: 200px;
    background: white;
    border: 1px solid #ddd;
    border-radius: 4px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    opacity: 0;
    visibility: hidden;
    transform: translateY(-10px);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    z-index: 1000;
}

.dropdown.show .dropdown-menu {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
}

.dropdown-item {
    padding: 12px 16px;
    cursor: pointer;
    border-bottom: 1px solid #eee;
    transition: background-color 0.2s ease;
}

.dropdown-item:hover {
    background: #f8f9fa;
}

.dropdown-item:last-child {
    border-bottom: none;
}
```

#### **JavaScript avec animations**
```javascript
class DropdownMenu {
    constructor(element) {
        this.dropdown = element;
        this.toggle = element.querySelector('.dropdown-toggle');
        this.menu = element.querySelector('.dropdown-menu');
        this.items = element.querySelectorAll('.dropdown-item');
        this.isOpen = false;

        this.init();
    }

    init() {
        // Événements
        this.toggle.addEventListener('click', this.toggleMenu.bind(this));
        document.addEventListener('click', this.handleOutsideClick.bind(this));
        document.addEventListener('keydown', this.handleKeydown.bind(this));

        // Transitions
        this.setupTransitions();
    }

    setupTransitions() {
        // Transition d'ouverture
        this.menu.addEventListener('transitionstart', () => {
            if (this.isOpen) {
                this.menu.style.display = 'block';
            }
        });

        this.menu.addEventListener('transitionend', () => {
            if (!this.isOpen) {
                this.menu.style.display = 'none';
            }
        });
    }

    toggleMenu(e) {
        e.stopPropagation();

        if (this.isOpen) {
            this.closeMenu();
        } else {
            this.openMenu();
        }
    }

    openMenu() {
        this.isOpen = true;
        this.dropdown.classList.add('show');

        // Animation d'ouverture
        requestAnimationFrame(() => {
            this.menu.style.display = 'block';

            // Stagger animation pour les items
            this.items.forEach((item, index) => {
                item.style.transform = 'translateY(-10px)';
                item.style.opacity = '0';

                setTimeout(() => {
                    item.style.transition = 'all 0.3s ease';
                    item.style.transform = 'translateY(0)';
                    item.style.opacity = '1';
                }, index * 50);
            });
        });

        // Focus management
        this.toggle.setAttribute('aria-expanded', 'true');
        this.items[0]?.focus();
    }

    closeMenu() {
        this.isOpen = false;
        this.dropdown.classList.remove('show');

        // Animation de fermeture
        this.items.forEach((item, index) => {
            setTimeout(() => {
                item.style.transform = 'translateY(-10px)';
                item.style.opacity = '0';
            }, index * 30);
        });

        setTimeout(() => {
            this.menu.style.display = 'none';
        }, 300);

        // Focus management
        this.toggle.setAttribute('aria-expanded', 'false');
        this.toggle.focus();
    }

    handleOutsideClick(e) {
        if (!this.dropdown.contains(e.target)) {
            this.closeMenu();
        }
    }

    handleKeydown(e) {
        if (!this.isOpen) return;

        switch (e.key) {
            case 'Escape':
                this.closeMenu();
                break;
            case 'ArrowDown':
                e.preventDefault();
                this.focusNextItem();
                break;
            case 'ArrowUp':
                e.preventDefault();
                this.focusPreviousItem();
                break;
            case 'Enter':
            case ' ':
                if (e.target.matches('.dropdown-item')) {
                    e.target.click();
                }
                break;
        }
    }

    focusNextItem() {
        const currentIndex = Array.from(this.items).indexOf(document.activeElement);
        const nextIndex = (currentIndex + 1) % this.items.length;
        this.items[nextIndex].focus();
    }

    focusPreviousItem() {
        const currentIndex = Array.from(this.items).indexOf(document.activeElement);
        const prevIndex = currentIndex === 0 ? this.items.length - 1 : currentIndex - 1;
        this.items[prevIndex].focus();
    }

    destroy() {
        this.toggle.removeEventListener('click', this.toggleMenu);
        document.removeEventListener('click', this.handleOutsideClick);
        document.removeEventListener('keydown', this.handleKeydown);
    }
}
```

### 🖼️ Galerie photo interactive

#### **Structure HTML**
```html
<div class="gallery">
    <div class="gallery-main">
        <img src="image1.jpg" alt="Image 1" class="gallery-image">
        <div class="gallery-overlay">
            <div class="gallery-info">
                <h3>Titre de l'image</h3>
                <p>Description de l'image</p>
            </div>
            <div class="gallery-controls">
                <button class="gallery-prev">❮</button>
                <button class="gallery-next">❯</button>
                <button class="gallery-close">✕</button>
            </div>
        </div>
    </div>
    <div class="gallery-thumbnails">
        <img src="thumb1.jpg" alt="Thumbnail 1" class="gallery-thumb active">
        <img src="thumb2.jpg" alt="Thumbnail 2" class="gallery-thumb">
        <img src="thumb3.jpg" alt="Thumbnail 3" class="gallery-thumb">
    </div>
</div>
```

#### **CSS avec animations**
```css
.gallery {
    max-width: 800px;
    margin: 0 auto;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 8px 24px rgba(0,0,0,0.15);
}

.gallery-main {
    position: relative;
    height: 500px;
    overflow: hidden;
}

.gallery-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

.gallery-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,0.1) 100%);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 20px;
    opacity: 0;
    transition: opacity 0.3s ease;
}

.gallery:hover .gallery-overlay {
    opacity: 1;
}

.gallery-info {
    color: white;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}

.gallery-info h3 {
    margin: 0 0 10px 0;
    font-size: 24px;
}

.gallery-info p {
    margin: 0;
    font-size: 16px;
}

.gallery-controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.gallery-prev,
.gallery-next,
.gallery-close {
    background: rgba(255,255,255,0.9);
    border: none;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 18px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
}

.gallery-prev:hover,
.gallery-next:hover,
.gallery-close:hover {
    background: white;
    transform: scale(1.1);
}

.gallery-thumbnails {
    display: flex;
    background: #f8f9fa;
    padding: 10px;
    gap: 10px;
}

.gallery-thumb {
    width: 80px;
    height: 60px;
    object-fit: cover;
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.3s ease;
    border: 3px solid transparent;
}

.gallery-thumb.active {
    border-color: var(--primary-color);
    transform: scale(1.05);
}

.gallery-thumb:hover {
    transform: scale(1.1);
    border-color: var(--primary-color);
}

/* Animations de transition */
.gallery-image.fade-out {
    opacity: 0;
}

.gallery-image.fade-in {
    opacity: 1;
}

.gallery-image.slide-left {
    transform: translateX(-100%);
}

.gallery-image.slide-right {
    transform: translateX(100%);
}

.gallery-image.slide-in-left {
    transform: translateX(0);
}

.gallery-image.slide-in-right {
    transform: translateX(0);
}
```

#### **JavaScript avec animations avancées**
```javascript
class PhotoGallery {
    constructor(element) {
        this.gallery = element;
        this.mainImage = element.querySelector('.gallery-image');
        this.overlay = element.querySelector('.gallery-overlay');
        this.thumbnails = element.querySelectorAll('.gallery-thumb');
        this.prevBtn = element.querySelector('.gallery-prev');
        this.nextBtn = element.querySelector('.gallery-next');
        this.closeBtn = element.querySelector('.gallery-close');
        this.info = element.querySelector('.gallery-info');

        this.images = [
            {
                src: 'https://picsum.photos/800/500?random=1',
                thumb: 'https://picsum.photos/80/60?random=1',
                title: 'Paysage 1',
                description: 'Un magnifique paysage de montagne'
            },
            {
                src: 'https://picsum.photos/800/500?random=2',
                thumb: 'https://picsum.photos/80/60?random=2',
                title: 'Paysage 2',
                description: 'Vue sur l\'océan au coucher du soleil'
            },
            {
                src: 'https://picsum.photos/800/500?random=3',
                thumb: 'https://picsum.photos/80/60?random=3',
                title: 'Paysage 3',
                description: 'Forêt dense avec rivière'
            }
        ];

        this.currentIndex = 0;
        this.isTransitioning = false;
        this.autoplayInterval = null;

        this.init();
    }

    init() {
        this.setupEventListeners();
        this.setupKeyboardNavigation();
        this.setupAutoplay();
        this.preloadImages();
        this.updateGallery();
    }

    setupEventListeners() {
        // Navigation par thumbnails
        this.thumbnails.forEach((thumb, index) => {
            thumb.addEventListener('click', () => this.goToSlide(index));
        });

        // Navigation par boutons
        this.prevBtn?.addEventListener('click', () => this.previousSlide());
        this.nextBtn?.addEventListener('click', () => this.nextSlide());
        this.closeBtn?.addEventListener('click', () => this.closeGallery());

        // Navigation au survol
        this.gallery.addEventListener('mouseenter', () => this.pauseAutoplay());
        this.gallery.addEventListener('mouseleave', () => this.resumeAutoplay());
    }

    setupKeyboardNavigation() {
        document.addEventListener('keydown', (e) => {
            if (e.target.closest('.gallery')) {
                switch (e.key) {
                    case 'ArrowLeft':
                        e.preventDefault();
                        this.previousSlide();
                        break;
                    case 'ArrowRight':
                        e.preventDefault();
                        this.nextSlide();
                        break;
                    case 'Escape':
                        this.closeGallery();
                        break;
                    case ' ':
                        e.preventDefault();
                        this.toggleAutoplay();
                        break;
                }
            }
        });
    }

    setupAutoplay() {
        this.autoplayInterval = setInterval(() => {
            this.nextSlide();
        }, 3000);
    }

    pauseAutoplay() {
        clearInterval(this.autoplayInterval);
    }

    resumeAutoplay() {
        this.setupAutoplay();
    }

    toggleAutoplay() {
        if (this.autoplayInterval) {
            this.pauseAutoplay();
            this.autoplayInterval = null;
        } else {
            this.resumeAutoplay();
        }
    }

    goToSlide(index) {
        if (this.isTransitioning || index === this.currentIndex) return;

        this.isTransitioning = true;
        const direction = index > this.currentIndex ? 'next' : 'prev';

        this.transitionSlide(direction, () => {
            this.currentIndex = index;
            this.updateGallery();
            this.isTransitioning = false;
        });
    }

    previousSlide() {
        const prevIndex = this.currentIndex === 0 ? this.images.length - 1 : this.currentIndex - 1;
        this.goToSlide(prevIndex);
    }

    nextSlide() {
        const nextIndex = (this.currentIndex + 1) % this.images.length;
        this.goToSlide(nextIndex);
    }

    transitionSlide(direction, callback) {
        const currentImage = this.mainImage;
        const newImage = currentImage.cloneNode();

        // Configuration de la nouvelle image
        newImage.src = this.images[this.currentIndex].src;
        newImage.className = 'gallery-image';

        if (direction === 'next') {
            newImage.classList.add('slide-in-right');
            currentImage.classList.add('slide-left');
        } else {
            newImage.classList.add('slide-in-left');
            currentImage.classList.add('slide-right');
        }

        // Ajouter la nouvelle image
        currentImage.parentNode.appendChild(newImage);

        // Animation
        requestAnimationFrame(() => {
            newImage.classList.add('fade-in');

            setTimeout(() => {
                currentImage.remove();
                this.mainImage = newImage;
                callback();
            }, 500);
        });
    }

    updateGallery() {
        const currentImage = this.images[this.currentIndex];

        // Mettre à jour l'image principale
        this.mainImage.src = currentImage.src;
        this.mainImage.alt = currentImage.title;

        // Mettre à jour les informations
        this.info.innerHTML = `
            <h3>${currentImage.title}</h3>
            <p>${currentImage.description}</p>
        `;

        // Mettre à jour les thumbnails
        this.thumbnails.forEach((thumb, index) => {
            thumb.classList.toggle('active', index === this.currentIndex);
            thumb.src = this.images[index].thumb;
        });

        // Animation d'entrée des infos
        this.info.style.opacity = '0';
        this.info.style.transform = 'translateY(20px)';

        requestAnimationFrame(() => {
            this.info.style.transition = 'all 0.5s ease';
            this.info.style.opacity = '1';
            this.info.style.transform = 'translateY(0)';
        });
    }

    preloadImages() {
        this.images.forEach(image => {
            const img = new Image();
            img.src = image.src;
            img.onload = () => {
                console.log(`Image préchargée: ${image.title}`);
            };
        });
    }

    closeGallery() {
        this.pauseAutoplay();
        // Fermer la galerie (modal, etc.)
    }

    destroy() {
        this.pauseAutoplay();
        // Nettoyer les événements
    }
}
```

### 🎯 Exemple complet : Menu et galerie

```html
<!DOCTYPE html>
<html>
<head>
    <title>Menu Déroulant et Galerie Animée</title>
    <style>
        :root {
            --primary-color: #007bff;
            --primary-hover: #0056b3;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --warning-color: #ffc107;
            --info-color: #17a2b8;
            --dark-color: #343a40;
            --light-color: #f8f9fa;
            --border-radius: 8px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
            color: var(--dark-color);
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
        }

        .header h1 {
            color: white;
            font-size: 3rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header p {
            color: rgba(255,255,255,0.9);
            font-size: 1.2rem;
        }

        /* Menu déroulant */
        .dropdown {
            position: relative;
            display: inline-block;
            margin: 20px;
        }

        .dropdown-toggle {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: var(--border-radius);
            cursor: pointer;
            font-size: 16px;
            transition: var(--transition);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .dropdown-toggle:hover {
            background: var(--primary-hover);
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(0,0,0,0.2);
        }

        .dropdown-menu {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 250px;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: 0 8px 24px rgba(0,0,0,0.15);
            opacity: 0;
            visibility: hidden;
            transform: translateY(-10px) scale(0.95);
            transition: var(--transition);
            z-index: 1000;
            overflow: hidden;
        }

        .dropdown.show .dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0) scale(1);
        }

        .dropdown-item {
            padding: 12px 16px;
            cursor: pointer;
            border-bottom: 1px solid #eee;
            transition: all 0.2s ease;
            position: relative;
            overflow: hidden;
        }

        .dropdown-item::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            width: 0;
            height: 100%;
            background: var(--primary-color);
            transition: width 0.3s ease;
            z-index: -1;
        }

        .dropdown-item:hover {
            color: white;
            padding-left: 24px;
        }

        .dropdown-item:hover::before {
            width: 100%;
        }

        .dropdown-item:last-child {
            border-bottom: none;
        }

        /* Badge pour les items */
        .dropdown-item.has-badge {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .badge {
            background: var(--danger-color);
            color: white;
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
        }

        /* Galerie */
        .gallery-section {
            margin-top: 60px;
        }

        .gallery-section h2 {
            color: white;
            text-align: center;
            margin-bottom: 30px;
            font-size: 2.5rem;
        }

        .gallery {
            max-width: 900px;
            margin: 0 auto;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 12px 32px rgba(0,0,0,0.2);
            background: white;
        }

        .gallery-main {
            position: relative;
            height: 500px;
            overflow: hidden;
        }

        .gallery-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,0.1) 50%, rgba(0,0,0,0.3) 100%);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 30px;
            opacity: 0;
            transition: opacity 0.3s ease;
            pointer-events: none;
        }

        .gallery:hover .gallery-overlay {
            opacity: 1;
            pointer-events: auto;
        }

        .gallery-info {
            color: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .gallery-info h3 {
            margin: 0 0 10px 0;
            font-size: 28px;
            transform: translateY(20px);
            transition: transform 0.3s ease;
        }

        .gallery:hover .gallery-info h3 {
            transform: translateY(0);
        }

        .gallery-info p {
            margin: 0;
            font-size: 16px;
            opacity: 0.9;
            transform: translateY(20px);
            transition: all 0.3s ease 0.1s;
        }

        .gallery:hover .gallery-info p {
            transform: translateY(0);
            opacity: 1;
        }

        .gallery-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .gallery-prev,
        .gallery-next,
        .gallery-close {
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
            transition: var(--transition);
            transform: scale(0.8);
        }

        .gallery:hover .gallery-prev,
        .gallery:hover .gallery-next,
        .gallery:hover .gallery-close {
            transform: scale(1);
        }

        .gallery-prev:hover,
        .gallery-next:hover,
        .gallery-close:hover {
            background: white;
            transform: scale(1.1);
        }

        .gallery-thumbnails {
            display: flex;
            background: #f8f9fa;
            padding: 15px;
            gap: 15px;
            justify-content: center;
        }

        .gallery-thumb {
            width: 100px;
            height: 75px;
            object-fit: cover;
            border-radius: var(--border-radius);
            cursor: pointer;
            transition: var(--transition);
            border: 4px solid transparent;
            opacity: 0.7;
        }

        .gallery-thumb.active {
            border-color: var(--primary-color);
            transform: scale(1.1);
            opacity: 1;
        }

        .gallery-thumb:hover {
            transform: scale(1.05);
            opacity: 1;
        }

        /* Animations */
        @keyframes slideInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInScale {
            from {
                opacity: 0;
                transform: scale(0.9);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .animate-in {
            animation: slideInUp 0.6s ease-out;
        }

        .animate-out {
            animation: slideInDown 0.4s ease-in;
        }

        /* Indicateurs */
        .loading-spinner {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }

            .gallery-main {
                height: 300px;
            }

            .gallery-thumbnails {
                flex-wrap: wrap;
            }

            .gallery-thumb {
                width: 80px;
                height: 60px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎨 Interface Interactive</h1>
            <p>Découvrez les menus déroulants et galeries animés</p>
        </div>

        <!-- Menu déroulant -->
        <div class="dropdown" id="mainMenu">
            <button class="dropdown-toggle">📋 Menu Principal</button>
            <div class="dropdown-menu">
                <div class="dropdown-item">🏠 Accueil</div>
                <div class="dropdown-item">📊 Dashboard</div>
                <div class="dropdown-item has-badge">
                    Messages
                    <span class="badge">3</span>
                </div>
                <div class="dropdown-item">⚙️ Paramètres</div>
                <div class="dropdown-item" style="color: var(--danger-color);">🚪 Déconnexion</div>
            </div>
        </div>

        <!-- Menu secondaire -->
        <div class="dropdown" id="actionMenu">
            <button class="dropdown-toggle">⚡ Actions</button>
            <div class="dropdown-menu">
                <div class="dropdown-item">📝 Nouveau document</div>
                <div class="dropdown-item">📁 Ouvrir fichier</div>
                <div class="dropdown-item">💾 Sauvegarder</div>
                <div class="dropdown-item">🔄 Synchroniser</div>
            </div>
        </div>

        <div class="gallery-section">
            <h2>🖼️ Galerie Photo Interactive</h2>

            <div class="gallery" id="photoGallery">
                <div class="gallery-main">
                    <img src="https://picsum.photos/900/500?random=1" alt="Gallery Image" class="gallery-image">
                    <div class="gallery-overlay">
                        <div class="gallery-info">
                            <h3>Loading...</h3>
                            <p>Chargement de l'image...</p>
                        </div>
                        <div class="gallery-controls">
                            <button class="gallery-prev">❮</button>
                            <div class="loading-spinner" id="loadingSpinner" style="display: none;"></div>
                            <button class="gallery-next">❯</button>
                        </div>
                    </div>
                </div>
                <div class="gallery-thumbnails" id="thumbnails"></div>
            </div>
        </div>

        <div style="text-align: center; margin-top: 40px; color: white;">
            <p>Utilisez les flèches du clavier pour naviguer dans la galerie</p>
            <p>Cliquez sur les menus pour voir les animations</p>
        </div>
    </div>

    <script>
        class InteractiveInterface {
            constructor() {
                this.dropdowns = [];
                this.gallery = null;
                this.init();
            }

            init() {
                this.setupDropdowns();
                this.setupGallery();
                this.setupGlobalEvents();
            }

            setupDropdowns() {
                // Configuration des menus déroulants
                document.querySelectorAll('.dropdown').forEach(dropdown => {
                    const dropdownInstance = new AnimatedDropdown(dropdown);
                    this.dropdowns.push(dropdownInstance);
                });
            }

            setupGallery() {
                const galleryElement = document.getElementById('photoGallery');
                this.gallery = new AnimatedGallery(galleryElement);
            }

            setupGlobalEvents() {
                // Fermer les dropdowns en cliquant dehors
                document.addEventListener('click', (e) => {
                    if (!e.target.closest('.dropdown')) {
                        this.dropdowns.forEach(dropdown => dropdown.close());
                    }
                });

                // Navigation clavier
                document.addEventListener('keydown', (e) => {
                    if (e.key === 'Escape') {
                        this.dropdowns.forEach(dropdown => dropdown.close());
                    }
                });
            }
        }

        class AnimatedDropdown {
            constructor(element) {
                this.dropdown = element;
                this.toggle = element.querySelector('.dropdown-toggle');
                this.menu = element.querySelector('.dropdown-menu');
                this.items = element.querySelectorAll('.dropdown-item');
                this.isOpen = false;
                this.animationQueue = [];

                this.init();
            }

            init() {
                this.toggle.addEventListener('click', this.toggleMenu.bind(this));
                this.setupItemAnimations();
                this.setupAccessibility();
            }

            toggleMenu(e) {
                e.stopPropagation();

                if (this.isOpen) {
                    this.closeMenu();
                } else {
                    // Fermer les autres dropdowns
                    document.querySelectorAll('.dropdown.show').forEach(dropdown => {
                        if (dropdown !== this.dropdown) {
                            dropdown.classList.remove('show');
                        }
                    });

                    this.openMenu();
                }
            }

            openMenu() {
                this.isOpen = true;
                this.dropdown.classList.add('show');

                // Animation d'ouverture
                this.animateOpen();

                // Focus management
                this.toggle.setAttribute('aria-expanded', 'true');
                setTimeout(() => this.items[0]?.focus(), 150);
            }

            closeMenu() {
                this.isOpen = false;
                this.dropdown.classList.remove('show');

                // Animation de fermeture
                this.animateClose();

                // Focus management
                this.toggle.setAttribute('aria-expanded', 'false');
                this.toggle.focus();
            }

            animateOpen() {
                // Animation du menu
                this.menu.style.display = 'block';
                this.menu.style.animation = 'fadeInScale 0.3s ease-out';

                // Animation des items avec stagger
                this.items.forEach((item, index) => {
                    item.style.opacity = '0';
                    item.style.transform = 'translateY(-10px)';

                    setTimeout(() => {
                        item.style.transition = 'all 0.3s cubic-bezier(0.4, 0, 0.2, 1)';
                        item.style.opacity = '1';
                        item.style.transform = 'translateY(0)';
                    }, 50 + (index * 30));
                });
            }

            animateClose() {
                // Animation des items en sens inverse
                this.items.forEach((item, index) => {
                    setTimeout(() => {
                        item.style.opacity = '0';
                        item.style.transform = 'translateY(-10px)';
                    }, index * 20);
                });

                // Masquer le menu après l'animation
                setTimeout(() => {
                    if (!this.isOpen) {
                        this.menu.style.display = 'none';
                    }
                }, 300);
            }

            setupItemAnimations() {
                this.items.forEach(item => {
                    item.addEventListener('mouseenter', () => {
                        item.style.transform = 'translateX(10px)';
                        item.style.backgroundColor = 'rgba(0,123,255,0.1)';
                    });

                    item.addEventListener('mouseleave', () => {
                        item.style.transform = 'translateX(0)';
                        item.style.backgroundColor = 'transparent';
                    });

                    item.addEventListener('click', () => {
                        this.closeMenu();
                        this.handleItemAction(item);
                    });
                });
            }

            handleItemAction(item) {
                const text = item.textContent.trim();
                console.log('Item sélectionné:', text);

                // Animation de feedback
                item.style.transform = 'scale(0.95)';
                setTimeout(() => {
                    item.style.transform = 'scale(1)';
                }, 150);
            }

            setupAccessibility() {
                this.toggle.setAttribute('aria-haspopup', 'true');
                this.toggle.setAttribute('aria-expanded', 'false');
                this.menu.setAttribute('role', 'menu');
                this.items.forEach(item => {
                    item.setAttribute('role', 'menuitem');
                });
            }
        }

        class AnimatedGallery {
            constructor(element) {
                this.gallery = element;
                this.mainImage = element.querySelector('.gallery-image');
                this.overlay = element.querySelector('.gallery-overlay');
                this.info = element.querySelector('.gallery-info');
                this.thumbnailsContainer = element.querySelector('.gallery-thumbnails');
                this.prevBtn = element.querySelector('.gallery-prev');
                this.nextBtn = element.querySelector('.gallery-next');

                this.images = [
                    {
                        src: 'https://picsum.photos/900/500?random=1',
                        title: 'Montagnes majestueuses',
                        description: 'Vue panoramique sur les Alpes au lever du soleil'
                    },
                    {
                        src: 'https://picsum.photos/900/500?random=2',
                        title: 'Océan infini',
                        description: 'Coucher de soleil sur l\'océan Pacifique'
                    },
                    {
                        src: 'https://picsum.photos/900/500?random=3',
                        title: 'Forêt mystérieuse',
                        description: 'Lumière filtrant à travers les arbres centenaires'
                    },
                    {
                        src: 'https://picsum.photos/900/500?random=4',
                        title: 'Ville nocturne',
                        description: 'Lumières de la ville après la pluie'
                    },
                    {
                        src: 'https://picsum.photos/900/500?random=5',
                        title: 'Désert doré',
                        description: 'Dunes de sable au coucher du soleil'
                    }
                ];

                this.currentIndex = 0;
                this.isTransitioning = false;
                this.autoplayInterval = null;

                this.init();
            }

            init() {
                this.createThumbnails();
                this.setupEventListeners();
                this.setupKeyboard();
                this.setupAutoplay();
                this.preloadImages();
                this.updateGallery();
            }

            createThumbnails() {
                this.thumbnailsContainer.innerHTML = '';

                this.images.forEach((image, index) => {
                    const thumb = document.createElement('img');
                    thumb.className = 'gallery-thumb';
                    thumb.src = image.src.replace('900/500', '100/75');
                    thumb.alt = image.title;
                    thumb.dataset.index = index;

                    thumb.addEventListener('click', () => this.goToSlide(index));

                    this.thumbnailsContainer.appendChild(thumb);
                });

                this.thumbnails = this.thumbnailsContainer.querySelectorAll('.gallery-thumb');
            }

            setupEventListeners() {
                this.prevBtn?.addEventListener('click', () => this.previousSlide());
                this.nextBtn?.addEventListener('click', () => this.nextSlide());

                // Navigation au survol
                this.gallery.addEventListener('mouseenter', () => this.pauseAutoplay());
                this.gallery.addEventListener('mouseleave', () => this.resumeAutoplay());

                // Touch/swipe support
                this.setupTouchEvents();
            }

            setupTouchEvents() {
                let startX = 0;
                let startY = 0;

                this.gallery.addEventListener('touchstart', (e) => {
                    startX = e.touches[0].clientX;
                    startY = e.touches[0].clientY;
                }, { passive: true });

                this.gallery.addEventListener('touchend', (e) => {
                    const endX = e.changedTouches[0].clientX;
                    const endY = e.changedTouches[0].clientY;
                    const deltaX = startX - endX;
                    const deltaY = startY - endY;

                    // Swipe horizontal
                    if (Math.abs(deltaX) > Math.abs(deltaY) && Math.abs(deltaX) > 50) {
                        if (deltaX > 0) {
                            this.nextSlide();
                        } else {
                            this.previousSlide();
                        }
                    }
                }, { passive: true });
            }

            setupKeyboard() {
                document.addEventListener('keydown', (e) => {
                    if (e.target.closest('.gallery')) {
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
                                this.goToSlide(this.images.length - 1);
                                break;
                        }
                    }
                });
            }

            setupAutoplay() {
                this.autoplayInterval = setInterval(() => {
                    this.nextSlide();
                }, 4000);
            }

            pauseAutoplay() {
                clearInterval(this.autoplayInterval);
            }

            resumeAutoplay() {
                this.setupAutoplay();
            }

            goToSlide(index) {
                if (this.isTransitioning || index === this.currentIndex) return;

                this.isTransitioning = true;

                // Afficher le spinner de chargement
                const spinner = document.getElementById('loadingSpinner');
                spinner.style.display = 'block';

                // Précharger l'image
                const img = new Image();
                img.onload = () => {
                    spinner.style.display = 'none';
                    this.transitionToSlide(index);
                };
                img.src = this.images[index].src;
            }

            transitionToSlide(newIndex) {
                const direction = newIndex > this.currentIndex ? 'next' : 'prev';
                const currentImage = this.mainImage;

                // Créer la nouvelle image
                const newImage = document.createElement('img');
                newImage.className = 'gallery-image';
                newImage.src = this.images[newIndex].src;
                newImage.alt = this.images[newIndex].title;

                if (direction === 'next') {
                    newImage.style.transform = 'translateX(100%)';
                } else {
                    newImage.style.transform = 'translateX(-100%)';
                }

                // Ajouter au DOM
                currentImage.parentNode.appendChild(newImage);

                // Animation
                requestAnimationFrame(() => {
                    newImage.style.transition = 'transform 0.5s cubic-bezier(0.4, 0, 0.2, 1)';

                    if (direction === 'next') {
                        newImage.style.transform = 'translateX(0)';
                        currentImage.style.transform = 'translateX(-100%)';
                    } else {
                        newImage.style.transform = 'translateX(0)';
                        currentImage.style.transform = 'translateX(100%)';
                    }

                    setTimeout(() => {
                        currentImage.remove();
                        this.mainImage = newImage;
                        this.currentIndex = newIndex;
                        this.updateGallery();
                        this.isTransitioning = false;
                    }, 500);
                });
            }

            previousSlide() {
                const prevIndex = this.currentIndex === 0 ? this.images.length - 1 : this.currentIndex - 1;
                this.goToSlide(prevIndex);
            }

            nextSlide() {
                const nextIndex = (this.currentIndex + 1) % this.images.length;
                this.goToSlide(nextIndex);
            }

            updateGallery() {
                const currentImage = this.images[this.currentIndex];

                // Mettre à jour les informations avec animation
                this.info.style.opacity = '0';

                setTimeout(() => {
                    this.info.innerHTML = `
                        <h3>${currentImage.title}</h3>
                        <p>${currentImage.description}</p>
                    `;

                    this.info.style.opacity = '1';
                }, 250);

                // Mettre à jour les thumbnails
                this.thumbnails.forEach((thumb, index) => {
                    thumb.classList.toggle('active', index === this.currentIndex);
                });
            }

            preloadImages() {
                this.images.forEach(image => {
                    const img = new Image();
                    img.src = image.src;
                });
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.interface = new InteractiveInterface();
        });
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques d'effets visuels

#### ✓ **Optimisation des animations**
```javascript
// ✅ Utiliser transform et opacity pour les animations fluides
element.style.transform = 'translateX(100px) scale(1.1)';
element.style.opacity = '0.8';

// ✅ Éviter les animations sur les propriétés de layout
element.style.width = '200px'; // ❌ Reflow
element.style.transform = 'scaleX(2)'; // ✅ GPU accelerated
```

#### ✓ **Gestion des états d'animation**
```javascript
// ✅ Système d'états pour les animations complexes
class AnimationStateManager {
    constructor(element) {
        this.element = element;
        this.states = new Map();
        this.currentState = null;
        this.isTransitioning = false;
    }

    addState(name, styles, options = {}) {
        this.states.set(name, { styles, options });
        return this;
    }

    async transitionTo(stateName) {
        if (this.isTransitioning) return;

        const targetState = this.states.get(stateName);
        if (!targetState) return;

        this.isTransitioning = true;

        // Animation de sortie
        if (this.currentState) {
            await this.animateOut(this.currentState);
        }

        // Animation d'entrée
        await this.animateIn(stateName);

        this.currentState = stateName;
        this.isTransitioning = false;
    }

    async animateIn(stateName) {
        const state = this.states.get(stateName);
        Object.assign(this.element.style, state.styles);

        if (state.options.enterAnimation) {
            return this.playAnimation(state.options.enterAnimation);
        }
    }

    async animateOut(stateName) {
        const state = this.states.get(stateName);
        if (state.options.exitAnimation) {
            return this.playAnimation(state.options.exitAnimation);
        }
    }
}
```

#### ✓ **Animations responsives**
```javascript
// ✅ Adapter les animations selon le device
function getOptimizedAnimation(element, animationType) {
    const isMobile = window.innerWidth < 768;
    const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    if (prefersReducedMotion) {
        return { duration: 0, easing: 'linear' };
    }

    if (isMobile) {
        return {
            duration: '0.2s',
            easing: 'ease-out',
            transform: 'translateZ(0)' // Force hardware acceleration
        };
    }

    return {
        duration: '0.3s',
        easing: 'cubic-bezier(0.4, 0, 0.2, 1)',
        transform: 'translateZ(0)'
    };
}
```

#### ✓ **Performance monitoring**
```javascript
// ✅ Surveiller les performances d'animation
class AnimationPerformanceMonitor {
    constructor() {
        this.metrics = {
            frameDrops: 0,
            avgFrameTime: 0,
            animationCount: 0
        };
        this.lastFrameTime = performance.now();
    }

    startMonitoring() {
        const monitor = () => {
            const currentTime = performance.now();
            const frameTime = currentTime - this.lastFrameTime;

            if (frameTime > 20) { // Plus de 20ms = frame drop probable
                this.metrics.frameDrops++;
            }

            this.metrics.avgFrameTime = (this.metrics.avgFrameTime + frameTime) / 2;
            this.lastFrameTime = currentTime;

            requestAnimationFrame(monitor);
        };

        requestAnimationFrame(monitor);
    }

    getReport() {
        return {
            ...this.metrics,
            performanceScore: Math.max(0, 100 - (this.metrics.frameDrops * 10))
        };
    }
}
```

### 📊 Performance : Effets visuels

| Technique | Performance | Usage | Complexité |
|-----------|-------------|-------|------------|
| **CSS Transitions** | ⭐⭐⭐⭐⭐ | Changements d'état | ⭐⭐ |
| **CSS Animations** | ⭐⭐⭐⭐⭐ | Boucles complexes | ⭐⭐⭐ |
| **requestAnimationFrame** | ⭐⭐⭐⭐⭐ | Contrôle précis | ⭐⭐⭐⭐ |
| **Transform/Opacity** | ⭐⭐⭐⭐⭐ | Animations fluides | ⭐⭐ |
| **Layout properties** | ⭐⭐ | Animations de layout | ⭐⭐⭐ |

### 🔧 Effets avancés

#### **Parallax scrolling**
```javascript
// ✅ Effet parallax
class ParallaxController {
    constructor() {
        this.layers = [];
        this.scrollY = 0;
        this.init();
    }

    init() {
        window.addEventListener('scroll', this.handleScroll.bind(this), { passive: true });
        this.updateLayers();
    }

    addLayer(element, speed = 0.5) {
        this.layers.push({ element, speed });
        return this;
    }

    handleScroll() {
        this.scrollY = window.pageYOffset;
        this.updateLayers();
    }

    updateLayers() {
        this.layers.forEach(({ element, speed }) => {
            const yPos = -(this.scrollY * speed);
            element.style.transform = `translateY(${yPos}px)`;
        });
    }
}

// Utilisation
const parallax = new ParallaxController();
parallax
    .addLayer(document.querySelector('.background'), 0.3)
    .addLayer(document.querySelector('.content'), 0.1);
```

#### **Morphing SVG**
```javascript
// ✅ Animation morphing SVG
class SVGMorphing {
    constructor(pathElement) {
        this.path = pathElement;
        this.originalPath = pathElement.getAttribute('d');
    }

    morphTo(newPath, duration = 1000) {
        const startPath = this.path.getAttribute('d');
        const startTime = performance.now();

        const animate = (currentTime) => {
            const elapsed = currentTime - startTime;
            const progress = Math.min(elapsed / duration, 1);

            const morphedPath = this.interpolatePath(startPath, newPath, progress);
            this.path.setAttribute('d', morphedPath);

            if (progress < 1) {
                requestAnimationFrame(animate);
            }
        };

        requestAnimationFrame(animate);
    }

    interpolatePath(from, to, progress) {
        // Interpolation simplifiée de path SVG
        // En production, utiliser une bibliothèque comme Flubber
        return from; // Implémentation complète nécessaire
    }
}
```

### 🎓 Exercice avancé : Interface Builder

```javascript
// Créer un constructeur d'interfaces animées
class InterfaceBuilder {
    constructor(container) {
        this.container = container;
        this.components = new Map();
        this.animations = new Map();
        this.state = new Map();
    }

    // Ajouter un composant
    addComponent(name, componentClass, options = {}) {
        const component = new componentClass(options);
        this.components.set(name, component);
        this.container.appendChild(component.element);
        return this;
    }

    // Système d'états globaux
    setState(stateName, stateData) {
        this.state.set(stateName, stateData);

        // Notifier tous les composants
        this.components.forEach(component => {
            if (component.onStateChange) {
                component.onStateChange(stateName, stateData);
            }
        });

        return this;
    }

    // Animations de transition d'état
    animateStateTransition(fromState, toState, duration = 300) {
        // Animation de sortie
        this.components.forEach(component => {
            if (component.animateOut) {
                component.animateOut();
            }
        });

        // Transition
        setTimeout(() => {
            this.setState(toState);

            // Animation d'entrée
            this.components.forEach(component => {
                if (component.animateIn) {
                    component.animateIn();
                }
            });
        }, duration / 2);

        return this;
    }

    // Layout responsif
    setupResponsiveLayout() {
        const resizeHandler = () => {
            const width = window.innerWidth;

            if (width < 768) {
                this.applyMobileLayout();
            } else if (width < 1024) {
                this.applyTabletLayout();
            } else {
                this.applyDesktopLayout();
            }
        };

        window.addEventListener('resize', resizeHandler);
        resizeHandler(); // Initial

        return this;
    }

    applyMobileLayout() {
        this.components.forEach(component => {
            if (component.setMobileLayout) {
                component.setMobileLayout();
            }
        });
    }

    applyTabletLayout() {
        this.components.forEach(component => {
            if (component.setTabletLayout) {
                component.setTabletLayout();
            }
        });
    }

    applyDesktopLayout() {
        this.components.forEach(component => {
            if (component.setDesktopLayout) {
                component.setDesktopLayout();
            }
        });
    }

    // Animations orchestrées
    orchestrateAnimation(animationName, options = {}) {
        const sequences = {
            pageLoad: [
                { component: 'header', animation: 'slideDown', delay: 0 },
                { component: 'sidebar', animation: 'slideInLeft', delay: 200 },
                { component: 'content', animation: 'fadeIn', delay: 400 },
                { component: 'footer', animation: 'slideUp', delay: 600 }
            ],
            navigation: [
                { component: 'content', animation: 'slideOut', delay: 0 },
                { component: 'content', animation: 'slideIn', delay: 300 }
            ]
        };

        const sequence = sequences[animationName];
        if (sequence) {
            sequence.forEach(({ component, animation, delay }) => {
                setTimeout(() => {
                    const componentInstance = this.components.get(component);
                    if (componentInstance && componentInstance[animation]) {
                        componentInstance[animation]();
                    }
                }, delay);
            });
        }

        return this;
    }

    // Métriques de performance
    getMetrics() {
        return {
            components: this.components.size,
            activeAnimations: this.animations.size,
            states: this.state.size,
            memoryUsage: this.estimateMemoryUsage()
        };
    }

    estimateMemoryUsage() {
        let usage = 0;
        this.components.forEach(component => {
            usage += component.getMemoryUsage ? component.getMemoryUsage() : 50;
        });
        return usage;
    }

    destroy() {
        this.components.forEach(component => {
            if (component.destroy) {
                component.destroy();
            }
        });
        this.components.clear();
        this.animations.clear();
        this.state.clear();
    }
}

// Composants réutilisables
class AnimatedCard {
    constructor(options = {}) {
        this.options = options;
        this.element = this.createElement();
        this.state = 'idle';
    }

    createElement() {
        const card = document.createElement('div');
        card.className = 'animated-card';
        card.innerHTML = `
            <div class="card-header">
                <h3>${this.options.title || 'Card Title'}</h3>
            </div>
            <div class="card-content">
                <p>${this.options.content || 'Card content'}</p>
            </div>
            <div class="card-actions">
                <button class="btn">Action</button>
            </div>
        `;

        this.setupStyles(card);
        this.setupEvents(card);

        return card;
    }

    setupStyles(card) {
        card.style.cssText = `
            background: white;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            padding: 20px;
            margin: 10px;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            transform: translateY(0);
            opacity: 1;
        `;
    }

    setupEvents(card) {
        card.addEventListener('mouseenter', () => this.hover());
        card.addEventListener('mouseleave', () => this.unhover());
        card.addEventListener('click', () => this.click());
    }

    hover() {
        this.element.style.transform = 'translateY(-5px) scale(1.02)';
        this.element.style.boxShadow = '0 8px 24px rgba(0,0,0,0.2)';
    }

    unhover() {
        this.element.style.transform = 'translateY(0) scale(1)';
        this.element.style.boxShadow = '0 4px 12px rgba(0,0,0,0.15)';
    }

    click() {
        this.element.style.transform = 'scale(0.95)';
        setTimeout(() => {
            this.element.style.transform = 'scale(1)';
        }, 150);
    }

    animateIn() {
        this.element.style.opacity = '0';
        this.element.style.transform = 'translateY(30px)';

        requestAnimationFrame(() => {
            this.element.style.transition = 'all 0.5s cubic-bezier(0.4, 0, 0.2, 1)';
            this.element.style.opacity = '1';
            this.element.style.transform = 'translateY(0)';
        });
    }

    animateOut() {
        this.element.style.transition = 'all 0.3s ease';
        this.element.style.opacity = '0';
        this.element.style.transform = 'translateY(-30px)';
    }

    onStateChange(state, data) {
        // Réagir aux changements d'état globaux
        if (state === 'theme' && data.theme === 'dark') {
            this.element.style.background = '#2d3748';
            this.element.style.color = '#e2e8f0';
        }
    }

    getMemoryUsage() {
        return 100; // Estimation
    }

    destroy() {
        if (this.element.parentNode) {
            this.element.parentNode.removeChild(this.element);
        }
    }
}

// Utilisation
const builder = new InterfaceBuilder(document.getElementById('app'));

builder
    .addComponent('header', AnimatedCard, {
        title: 'Menu Animé',
        content: 'Navigation avec transitions fluides'
    })
    .addComponent('content', AnimatedCard, {
        title: 'Galerie Interactive',
        content: 'Images avec animations avancées'
    })
    .addComponent('sidebar', AnimatedCard, {
        title: 'Panneau Latéral',
        content: 'Interface contextuelle'
    });

builder
    .setState('loading', true)
    .orchestrateAnimation('pageLoad')
    .setState('loading', false)
    .setState('theme', { theme: 'light' });

// Layout responsif
builder.setupResponsiveLayout();
```

### 📝 Évaluation du chapitre

**Questions :**
1. Comment créer un menu déroulant accessible ?
2. Quelles sont les techniques d'animation de galerie ?
3. Comment optimiser les performances des transitions ?
4. Quand utiliser les animations CSS vs JavaScript ?
5. Comment gérer les interactions tactiles dans les interfaces ?

**Exercice :** Créez une interface complète avec menu, galerie et transitions qui s'adapte aux préférences utilisateur (motion, contrast).

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Menus déroulants** : Transitions, accessibilité, animations stagger
- ✅ **Galeries** : Transitions d'images, navigation, autoplay, touch
- ✅ **Performance** : Hardware acceleration, optimisations, métriques
- ✅ **Accessibilité** : Navigation clavier, ARIA, focus management
- ✅ **Responsive** : Media queries, breakpoints, touch events
- ✅ **États** : Gestion des états d'interface, transitions fluides

**Vocabulaire :**
- **Stagger animation** : Animation décalée des éléments
- **Hardware acceleration** : Accélération GPU des animations
- **Focus management** : Gestion du focus pour l'accessibilité
- **Touch events** : Événements tactiles pour mobile
- **Autoplay** : Lecture automatique des animations

### 🚀 Prochain chapitre

La [Partie 5](part5-moderne/chapitre1-dom-virtuel.md) explore le DOM moderne avec les concepts avancés comme le DOM virtuel et les Web Components.

---

**📚 Référence :** [MDN CSS Animations](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_Animations)
