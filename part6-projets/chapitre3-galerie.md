# 📖 Partie 6 : Projets pratiques

## 🖼️ Chapitre 3 : Une galerie photo interactive

### 🎯 Objectifs du chapitre
- Créer une galerie d'images interactive
- Implémenter des animations de transition
- Gérer la navigation et les filtres
- Ajouter des effets de zoom et de lightbox
- Optimiser les performances d'affichage

---

### 🌟 Introduction

La galerie photo interactive combine la manipulation DOM, les animations CSS, la gestion des événements, et l'optimisation des performances. Ce projet démontre comment créer une expérience utilisateur fluide et engageante avec des images.

### 🎨 Structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Galerie Photo Interactive</title>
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
            --border-radius: 12px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .gallery-app {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            overflow: hidden;
        }

        .gallery-header {
            background: linear-gradient(135deg, var(--primary-color), var(--info-color));
            color: white;
            padding: 30px;
            text-align: center;
        }

        .gallery-title {
            margin: 0 0 10px 0;
            font-size: 2.5rem;
        }

        .gallery-subtitle {
            margin: 0;
            opacity: 0.9;
            font-size: 1.1rem;
        }

        .gallery-controls {
            background: #f8f9fa;
            padding: 20px;
            border-bottom: 1px solid #dee2e6;
        }

        .controls-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 20px;
        }

        .control-group {
            text-align: center;
        }

        .control-label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #666;
        }

        .filter-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 8px 16px;
            border: 1px solid var(--primary-color);
            background: white;
            color: var(--primary-color);
            border-radius: 25px;
            cursor: pointer;
            font-size: 14px;
            transition: var(--transition);
        }

        .filter-btn:hover {
            background: var(--primary-color);
            color: white;
        }

        .filter-btn.active {
            background: var(--primary-color);
            color: white;
        }

        .view-controls {
            display: flex;
            gap: 10px;
            justify-content: center;
        }

        .view-btn {
            padding: 8px 12px;
            border: 1px solid #ddd;
            background: white;
            border-radius: 6px;
            cursor: pointer;
            transition: var(--transition);
        }

        .view-btn:hover {
            background: #f8f9fa;
        }

        .view-btn.active {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .gallery-container {
            padding: 20px;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }

        .gallery-masonry {
            column-count: 4;
            column-gap: 20px;
        }

        .gallery-list {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .gallery-item {
            position: relative;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            cursor: pointer;
            transition: var(--transition);
        }

        .gallery-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 24px rgba(0,0,0,0.2);
        }

        .gallery-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            transition: var(--transition);
        }

        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,0.7) 100%);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 20px;
            opacity: 0;
            transition: var(--transition);
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        .gallery-info {
            color: white;
        }

        .gallery-title {
            margin: 0 0 8px 0;
            font-size: 16px;
            font-weight: bold;
        }

        .gallery-description {
            margin: 0;
            font-size: 14px;
            opacity: 0.9;
        }

        .gallery-tags {
            position: absolute;
            top: 10px;
            left: 10px;
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }

        .tag {
            background: rgba(255,255,255,0.9);
            color: var(--dark-color);
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: bold;
        }

        .gallery-actions {
            position: absolute;
            top: 10px;
            right: 10px;
            display: flex;
            gap: 8px;
        }

        .action-btn {
            width: 32px;
            height: 32px;
            border: none;
            border-radius: 50%;
            background: rgba(255,255,255,0.9);
            color: var(--dark-color);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            transition: var(--transition);
        }

        .action-btn:hover {
            background: white;
            transform: scale(1.1);
        }

        .lightbox {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .lightbox.show {
            display: flex;
            opacity: 1;
        }

        .lightbox-content {
            position: relative;
            max-width: 90vw;
            max-height: 90vh;
        }

        .lightbox-image {
            max-width: 100%;
            max-height: 90vh;
            object-fit: contain;
            border-radius: var(--border-radius);
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
        }

        .lightbox-info {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.8));
            color: white;
            padding: 30px 20px 20px;
            border-radius: 0 0 var(--border-radius) var(--border-radius);
        }

        .lightbox-title {
            margin: 0 0 8px 0;
            font-size: 20px;
        }

        .lightbox-description {
            margin: 0;
            font-size: 16px;
            opacity: 0.9;
        }

        .lightbox-close {
            position: absolute;
            top: 15px;
            right: 15px;
            background: rgba(255,255,255,0.2);
            color: white;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .lightbox-close:hover {
            background: rgba(255,255,255,0.3);
        }

        .lightbox-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(255,255,255,0.2);
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .lightbox-nav:hover {
            background: rgba(255,255,255,0.3);
        }

        .lightbox-prev {
            left: 20px;
        }

        .lightbox-next {
            right: 20px;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: #666;
        }

        .loading-spinner {
            display: inline-block;
            width: 40px;
            height: 40px;
            border: 4px solid #f3f3f3;
            border-top: 4px solid var(--primary-color);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .stats {
            background: #f8f9fa;
            padding: 20px;
            border-top: 1px solid #dee2e6;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
        }

        .stat {
            text-align: center;
        }

        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
        }

        .stat-label {
            font-size: 12px;
            color: #666;
        }

        @media (max-width: 768px) {
            .gallery-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }

            .gallery-masonry {
                column-count: 2;
            }

            .controls-grid {
                grid-template-columns: 1fr;
            }

            .lightbox-nav {
                width: 40px;
                height: 40px;
                font-size: 20px;
            }

            .lightbox-prev {
                left: 10px;
            }

            .lightbox-next {
                right: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="gallery-app">
        <div class="gallery-header">
            <h1 class="gallery-title">🖼️ Galerie Photo Interactive</h1>
            <p class="gallery-subtitle">Explorez, filtrez et admirez votre collection d'images</p>
        </div>

        <div class="gallery-controls">
            <div class="controls-grid">
                <div class="control-group">
                    <div class="control-label">Filtres</div>
                    <div class="filter-buttons">
                        <button class="filter-btn active" data-filter="all">Toutes</button>
                        <button class="filter-btn" data-filter="nature">Nature</button>
                        <button class="filter-btn" data-filter="urban">Urbain</button>
                        <button class="filter-btn" data-filter="portrait">Portrait</button>
                        <button class="filter-btn" data-filter="abstract">Abstrait</button>
                    </div>
                </div>

                <div class="control-group">
                    <div class="control-label">Vue</div>
                    <div class="view-controls">
                        <button class="view-btn active" data-view="grid">Grille</button>
                        <button class="view-btn" data-view="masonry">Mosaïque</button>
                        <button class="view-btn" data-view="list">Liste</button>
                    </div>
                </div>

                <div class="control-group">
                    <div class="control-label">Tri</div>
                    <select id="sortSelect">
                        <option value="date">Date</option>
                        <option value="title">Titre</option>
                        <option value="size">Taille</option>
                        <option value="random">Aléatoire</option>
                    </select>
                </div>
            </div>
        </div>

        <div class="gallery-container">
            <div id="loading" class="loading">
                <div class="loading-spinner"></div>
                <p>Chargement des images...</p>
            </div>

            <div id="gallery" class="gallery-grid">
                <!-- Les images seront ajoutées dynamiquement -->
            </div>
        </div>

        <div class="stats">
            <div class="stats-grid">
                <div class="stat">
                    <div class="stat-value" id="totalImages">0</div>
                    <div class="stat-label">Images total</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="filteredImages">0</div>
                    <div class="stat-label">Images affichées</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="currentFilter">Toutes</div>
                    <div class="stat-label">Filtre actif</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="currentView">Grille</div>
                    <div class="stat-label">Vue active</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Lightbox -->
    <div class="lightbox" id="lightbox">
        <button class="lightbox-close" onclick="closeLightbox()">✕</button>
        <button class="lightbox-nav lightbox-prev" onclick="previousImage()">❮</button>
        <button class="lightbox-nav lightbox-next" onclick="nextImage()">❯</button>

        <div class="lightbox-content">
            <img id="lightboxImage" class="lightbox-image" src="" alt="">
            <div class="lightbox-info">
                <h3 id="lightboxTitle" class="lightbox-title"></h3>
                <p id="lightboxDescription" class="lightbox-description"></p>
            </div>
        </div>
    </div>

    <script>
        class PhotoGallery {
            constructor() {
                this.images = [
                    {
                        id: 1,
                        src: 'https://picsum.photos/400/300?random=1',
                        title: 'Montagnes majestueuses',
                        description: 'Vue panoramique sur les Alpes au lever du soleil',
                        tags: ['nature', 'montagne', 'paysage'],
                        date: '2024-01-15',
                        size: '1920x1080'
                    },
                    {
                        id: 2,
                        src: 'https://picsum.photos/400/300?random=2',
                        title: 'Rue animée',
                        description: 'Ambiance urbaine dans le centre-ville',
                        tags: ['urban', 'rue', 'ville'],
                        date: '2024-01-14',
                        size: '1920x1080'
                    },
                    {
                        id: 3,
                        src: 'https://picsum.photos/400/300?random=3',
                        title: 'Portrait artistique',
                        description: 'Portrait en noir et blanc avec éclairage dramatique',
                        tags: ['portrait', 'noir-blanc', 'art'],
                        date: '2024-01-13',
                        size: '1080x1350'
                    },
                    {
                        id: 4,
                        src: 'https://picsum.photos/400/300?random=4',
                        title: 'Abstraction colorée',
                        description: 'Composition abstraite avec des couleurs vives',
                        tags: ['abstract', 'couleur', 'art'],
                        date: '2024-01-12',
                        size: '1600x1200'
                    },
                    {
                        id: 5,
                        src: 'https://picsum.photos/400/300?random=5',
                        title: 'Forêt mystérieuse',
                        description: 'Lumière filtrant à travers les arbres centenaires',
                        tags: ['nature', 'forêt', 'mystère'],
                        date: '2024-01-11',
                        size: '2048x1536'
                    },
                    {
                        id: 6,
                        src: 'https://picsum.photos/400/300?random=6',
                        title: 'Architecture moderne',
                        description: 'Bâtiment futuriste avec des lignes épurées',
                        tags: ['urban', 'architecture', 'moderne'],
                        date: '2024-01-10',
                        size: '1800x1200'
                    },
                    {
                        id: 7,
                        src: 'https://picsum.photos/400/300?random=7',
                        title: 'Coucher de soleil',
                        description: 'Soleil couchant sur l\'horizon marin',
                        tags: ['nature', 'mer', 'soleil'],
                        date: '2024-01-09',
                        size: '2560x1440'
                    },
                    {
                        id: 8,
                        src: 'https://picsum.photos/400/300?random=8',
                        title: 'Art abstrait',
                        description: 'Composition géométrique avec des formes colorées',
                        tags: ['abstract', 'géométrie', 'couleur'],
                        date: '2024-01-08',
                        size: '1400x1000'
                    }
                ];

                this.filteredImages = [...this.images];
                this.currentView = 'grid';
                this.currentFilter = 'all';
                this.currentIndex = 0;
                this.lightboxOpen = false;

                this.init();
            }

            init() {
                this.bindElements();
                this.setupEventListeners();
                this.setupKeyboardNavigation();
                this.loadImages();
                this.updateStats();
            }

            bindElements() {
                this.gallery = document.getElementById('gallery');
                this.loading = document.getElementById('loading');
                this.lightbox = document.getElementById('lightbox');
                this.lightboxImage = document.getElementById('lightboxImage');
                this.lightboxTitle = document.getElementById('lightboxTitle');
                this.lightboxDescription = document.getElementById('lightboxDescription');
                this.sortSelect = document.getElementById('sortSelect');

                this.stats = {
                    totalImages: document.getElementById('totalImages'),
                    filteredImages: document.getElementById('filteredImages'),
                    currentFilter: document.getElementById('currentFilter'),
                    currentView: document.getElementById('currentView')
                };
            }

            setupEventListeners() {
                // Filtres
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        const filter = e.target.dataset.filter;
                        this.applyFilter(filter);
                    });
                });

                // Vues
                document.querySelectorAll('.view-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        const view = e.target.dataset.view;
                        this.changeView(view);
                    });
                });

                // Tri
                this.sortSelect.addEventListener('change', (e) => {
                    this.sortImages(e.target.value);
                });

                // Navigation lightbox
                this.lightbox.addEventListener('click', (e) => {
                    if (e.target === this.lightbox) {
                        this.closeLightbox();
                    }
                });
            }

            setupKeyboardNavigation() {
                document.addEventListener('keydown', (e) => {
                    if (this.lightboxOpen) {
                        switch (e.key) {
                            case 'Escape':
                                this.closeLightbox();
                                break;
                            case 'ArrowLeft':
                                e.preventDefault();
                                this.previousImage();
                                break;
                            case 'ArrowRight':
                                e.preventDefault();
                                this.nextImage();
                                break;
                        }
                    } else {
                        switch (e.key) {
                            case '1':
                                this.applyFilter('all');
                                break;
                            case '2':
                                this.applyFilter('nature');
                                break;
                            case '3':
                                this.applyFilter('urban');
                                break;
                            case '4':
                                this.applyFilter('portrait');
                                break;
                            case '5':
                                this.applyFilter('abstract');
                                break;
                            case 'g':
                                this.changeView('grid');
                                break;
                            case 'm':
                                this.changeView('masonry');
                                break;
                            case 'l':
                                this.changeView('list');
                                break;
                        }
                    }
                });
            }

            loadImages() {
                this.loading.style.display = 'block';

                // Simulation de chargement asynchrone
                setTimeout(() => {
                    this.renderGallery();
                    this.loading.style.display = 'none';
                }, 1000);
            }

            renderGallery() {
                this.gallery.className = `gallery-${this.currentView}`;
                this.gallery.innerHTML = '';

                const fragment = document.createDocumentFragment();

                this.filteredImages.forEach((image, index) => {
                    const item = this.createGalleryItem(image, index);
                    fragment.appendChild(item);
                });

                this.gallery.appendChild(fragment);
                this.updateStats();
            }

            createGalleryItem(image, index) {
                const item = document.createElement('div');
                item.className = 'gallery-item';
                item.dataset.id = image.id;
                item.dataset.tags = image.tags.join(',');

                const img = document.createElement('img');
                img.className = 'gallery-image';
                img.src = image.src;
                img.alt = image.title;
                img.loading = 'lazy';

                const overlay = document.createElement('div');
                overlay.className = 'gallery-overlay';

                const info = document.createElement('div');
                info.className = 'gallery-info';
                info.innerHTML = `
                    <h4 class="gallery-title">${image.title}</h4>
                    <p class="gallery-description">${image.description}</p>
                `;

                const tags = document.createElement('div');
                tags.className = 'gallery-tags';
                image.tags.forEach(tag => {
                    const tagElement = document.createElement('span');
                    tagElement.className = 'tag';
                    tagElement.textContent = tag;
                    tags.appendChild(tagElement);
                });

                const actions = document.createElement('div');
                actions.className = 'gallery-actions';

                const favoriteBtn = document.createElement('button');
                favoriteBtn.className = 'action-btn';
                favoriteBtn.innerHTML = '♡';
                favoriteBtn.title = 'Ajouter aux favoris';
                favoriteBtn.onclick = (e) => {
                    e.stopPropagation();
                    this.toggleFavorite(image.id);
                };

                const shareBtn = document.createElement('button');
                shareBtn.className = 'action-btn';
                shareBtn.innerHTML = '📤';
                shareBtn.title = 'Partager';
                shareBtn.onclick = (e) => {
                    e.stopPropagation();
                    this.shareImage(image);
                };

                actions.appendChild(favoriteBtn);
                actions.appendChild(shareBtn);

                overlay.appendChild(info);
                overlay.appendChild(tags);
                overlay.appendChild(actions);

                item.appendChild(img);
                item.appendChild(overlay);

                // Gestionnaire de clic pour ouvrir la lightbox
                item.addEventListener('click', () => {
                    this.openLightbox(index);
                });

                return item;
            }

            applyFilter(filter) {
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.classList.remove('active');
                });

                document.querySelector(`[data-filter="${filter}"]`).classList.add('active');

                this.currentFilter = filter;

                if (filter === 'all') {
                    this.filteredImages = [...this.images];
                } else {
                    this.filteredImages = this.images.filter(image =>
                        image.tags.includes(filter)
                    );
                }

                this.renderGallery();
            }

            changeView(view) {
                document.querySelectorAll('.view-btn').forEach(btn => {
                    btn.classList.remove('active');
                });

                document.querySelector(`[data-view="${view}"]`).classList.add('active');

                this.currentView = view;
                this.renderGallery();
            }

            sortImages(sortBy) {
                const sorted = [...this.filteredImages];

                switch (sortBy) {
                    case 'title':
                        sorted.sort((a, b) => a.title.localeCompare(b.title));
                        break;
                    case 'date':
                        sorted.sort((a, b) => new Date(b.date) - new Date(a.date));
                        break;
                    case 'size':
                        sorted.sort((a, b) => {
                            const sizeA = parseInt(a.size.split('x')[0]) * parseInt(a.size.split('x')[1]);
                            const sizeB = parseInt(b.size.split('x')[0]) * parseInt(b.size.split('x')[1]);
                            return sizeB - sizeA;
                        });
                        break;
                    case 'random':
                        sorted.sort(() => Math.random() - 0.5);
                        break;
                }

                this.filteredImages = sorted;
                this.renderGallery();
            }

            openLightbox(index) {
                this.currentIndex = index;
                const image = this.filteredImages[index];

                this.lightboxImage.src = image.src;
                this.lightboxImage.alt = image.title;
                this.lightboxTitle.textContent = image.title;
                this.lightboxDescription.textContent = image.description;

                this.lightbox.classList.add('show');
                this.lightboxOpen = true;

                // Focus management
                this.lightbox.focus();

                // Précharger les images adjacentes
                this.preloadAdjacentImages();
            }

            closeLightbox() {
                this.lightbox.classList.remove('show');
                this.lightboxOpen = false;
            }

            nextImage() {
                this.currentIndex = (this.currentIndex + 1) % this.filteredImages.length;
                this.updateLightboxImage();
            }

            previousImage() {
                this.currentIndex = this.currentIndex === 0 ?
                    this.filteredImages.length - 1 : this.currentIndex - 1;
                this.updateLightboxImage();
            }

            updateLightboxImage() {
                const image = this.filteredImages[this.currentIndex];

                // Animation de transition
                this.lightboxImage.style.opacity = '0';

                setTimeout(() => {
                    this.lightboxImage.src = image.src;
                    this.lightboxImage.alt = image.title;
                    this.lightboxTitle.textContent = image.title;
                    this.lightboxDescription.textContent = image.description;

                    this.lightboxImage.style.opacity = '1';
                }, 150);

                this.preloadAdjacentImages();
            }

            preloadAdjacentImages() {
                const prevIndex = this.currentIndex === 0 ?
                    this.filteredImages.length - 1 : this.currentIndex - 1;
                const nextIndex = (this.currentIndex + 1) % this.filteredImages.length;

                // Précharger les images adjacentes
                [prevIndex, nextIndex].forEach(index => {
                    const img = new Image();
                    img.src = this.filteredImages[index].src;
                });
            }

            toggleFavorite(imageId) {
                const image = this.images.find(img => img.id === imageId);
                if (image) {
                    image.favorite = !image.favorite;

                    // Animation de feedback
                    const item = document.querySelector(`[data-id="${imageId}"]`);
                    if (item) {
                        item.style.transform = 'scale(0.95)';
                        setTimeout(() => {
                            item.style.transform = 'scale(1)';
                        }, 200);
                    }
                }
            }

            shareImage(image) {
                if (navigator.share) {
                    navigator.share({
                        title: image.title,
                        text: image.description,
                        url: window.location.href
                    });
                } else {
                    // Fallback pour les navigateurs non compatibles
                    const text = `${image.title} - ${image.description}`;
                    navigator.clipboard.writeText(text).then(() => {
                        this.showNotification('info', 'Copié', 'Lien copié dans le presse-papiers');
                    });
                }
            }

            updateStats() {
                this.stats.totalImages.textContent = this.images.length;
                this.stats.filteredImages.textContent = this.filteredImages.length;
                this.stats.currentFilter.textContent = this.currentFilter === 'all' ? 'Toutes' : this.currentFilter;
                this.stats.currentView.textContent = this.currentView === 'grid' ? 'Grille' : this.currentView === 'masonry' ? 'Mosaïque' : 'Liste';
            }

            showNotification(type, title, message) {
                const notification = document.createElement('div');
                notification.className = `notification ${type}`;
                notification.innerHTML = `
                    <div style="display: flex; align-items: center; gap: 10px;">
                        <strong>${title}</strong>
                        <span>${message}</span>
                        <button onclick="this.parentElement.parentElement.remove()"
                                style="background: none; border: none; cursor: pointer; margin-left: auto;">✕</button>
                    </div>
                `;

                // Positionner la notification
                notification.style.cssText = `
                    position: fixed;
                    top: 20px;
                    right: 20px;
                    background: ${type === 'success' ? '#d4edda' : type === 'error' ? '#f8d7da' : '#d1ecf1'};
                    color: ${type === 'success' ? '#155724' : type === 'error' ? '#721c24' : '#0c5460'};
                    padding: 12px 16px;
                    border-radius: 8px;
                    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
                    z-index: 1000;
                    opacity: 0;
                    transform: translateX(100%);
                    transition: all 0.3s ease;
                `;

                document.body.appendChild(notification);

                requestAnimationFrame(() => {
                    notification.style.opacity = '1';
                    notification.style.transform = 'translateX(0)';
                });

                setTimeout(() => {
                    notification.style.opacity = '0';
                    notification.style.transform = 'translateX(100%)';
                    setTimeout(() => {
                        if (notification.parentNode) {
                            notification.parentNode.removeChild(notification);
                        }
                    }, 300);
                }, 3000);
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.gallery = new PhotoGallery();
        });

        // Fonctions globales
        function closeLightbox() {
            window.gallery.closeLightbox();
        }

        function nextImage() {
            window.gallery.nextImage();
        }

        function previousImage() {
            window.gallery.previousImage();
        }
    </script>
</body>
</html>
