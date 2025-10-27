# 📖 Partie 6 : Projets pratiques

## ✏️ Chapitre 2 : Un mini-éditeur de texte

### 🎯 Objectifs du chapitre
- Créer un éditeur de texte avec formatage
- Implémenter la sauvegarde automatique
- Ajouter des raccourcis clavier
- Gérer l'historique des modifications
- Optimiser l'expérience utilisateur

---

### 🌟 Introduction

Le mini-éditeur de texte est un projet complet qui combine la manipulation du DOM, la gestion des événements, le stockage local, et les raccourcis clavier. Il démontre comment créer une application textuelle interactive avec des fonctionnalités avancées.

### 🎨 Structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <title>Mini-Éditeur de Texte</title>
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
            --transition: all 0.3s ease;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 0;
            background: #f8f9fa;
            height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .editor-header {
            background: white;
            border-bottom: 1px solid #dee2e6;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .editor-title {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .editor-title h1 {
            margin: 0;
            font-size: 18px;
            color: var(--primary-color);
        }

        .editor-actions {
            display: flex;
            gap: 10px;
        }

        .btn {
            padding: 8px 16px;
            border: 1px solid #ddd;
            background: white;
            border-radius: var(--border-radius);
            cursor: pointer;
            font-size: 14px;
            transition: var(--transition);
        }

        .btn:hover {
            background: #f8f9fa;
        }

        .btn.active {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .btn-primary {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .editor-toolbar {
            background: #f8f9fa;
            border-bottom: 1px solid #dee2e6;
            padding: 10px 20px;
            display: flex;
            gap: 5px;
            flex-wrap: wrap;
        }

        .toolbar-group {
            display: flex;
            gap: 2px;
            margin-right: 15px;
        }

        .toolbar-btn {
            padding: 8px 12px;
            border: 1px solid #ddd;
            background: white;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
            transition: var(--transition);
        }

        .toolbar-btn:hover {
            background: #e9ecef;
        }

        .toolbar-btn.active {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .editor-container {
            flex: 1;
            display: flex;
            overflow: hidden;
        }

        .editor-sidebar {
            width: 250px;
            background: white;
            border-right: 1px solid #dee2e6;
            padding: 15px;
            overflow-y: auto;
        }

        .sidebar-section {
            margin-bottom: 20px;
        }

        .sidebar-section h3 {
            margin: 0 0 10px 0;
            font-size: 14px;
            color: #666;
        }

        .document-list {
            list-style: none;
            padding: 0;
        }

        .document-item {
            padding: 8px 12px;
            border: 1px solid #eee;
            border-radius: 4px;
            margin-bottom: 5px;
            cursor: pointer;
            transition: var(--transition);
        }

        .document-item:hover {
            background: #f8f9fa;
        }

        .document-item.active {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .editor-main {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: white;
        }

        .editor-content {
            flex: 1;
            padding: 20px;
            overflow: auto;
        }

        .editor-textarea {
            width: 100%;
            height: 100%;
            border: none;
            outline: none;
            font-family: 'Courier New', monospace;
            font-size: 16px;
            line-height: 1.5;
            resize: none;
            background: transparent;
        }

        .editor-preview {
            flex: 1;
            padding: 20px;
            background: #f8f9fa;
            border-left: 1px solid #dee2e6;
            overflow: auto;
        }

        .preview-content {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
        }

        .preview-content h1,
        .preview-content h2,
        .preview-content h3 {
            margin-top: 0;
        }

        .editor-footer {
            background: white;
            border-top: 1px solid #dee2e6;
            padding: 10px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .status-info {
            display: flex;
            gap: 20px;
            font-size: 12px;
            color: #666;
        }

        .status-item {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .shortcuts-help {
            position: fixed;
            top: 0;
            right: -300px;
            width: 300px;
            height: 100vh;
            background: white;
            border-left: 1px solid #dee2e6;
            padding: 20px;
            overflow-y: auto;
            transition: var(--transition);
            z-index: 1000;
        }

        .shortcuts-help.show {
            right: 0;
        }

        .shortcut-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid #eee;
        }

        .shortcut-key {
            background: #f8f9fa;
            padding: 2px 8px;
            border-radius: 4px;
            font-family: monospace;
            font-size: 12px;
        }

        .modal {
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

        .modal.show {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: var(--border-radius);
            padding: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .modal-title {
            margin: 0;
        }

        .modal-close {
            background: none;
            border: none;
            font-size: 20px;
            cursor: pointer;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        .form-input {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
        }

        .form-textarea {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
            min-height: 100px;
            resize: vertical;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 12px 20px;
            border-radius: var(--border-radius);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            opacity: 0;
            transform: translateX(100%);
            transition: var(--transition);
            z-index: 1000;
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

        .notification.info {
            background: #d1ecf1;
            color: #0c5460;
            border: 1px solid #bee5eb;
        }

        @media (max-width: 768px) {
            .editor-container {
                flex-direction: column;
            }

            .editor-sidebar {
                width: 100%;
                height: 200px;
                border-right: none;
                border-bottom: 1px solid #dee2e6;
            }

            .editor-preview {
                border-left: none;
                border-top: 1px solid #dee2e6;
            }

            .toolbar-group {
                margin-right: 8px;
            }

            .toolbar-btn {
                padding: 6px 8px;
                font-size: 12px;
            }
        }
    </style>
</head>
<body>
    <div class="editor-header">
        <div class="editor-title">
            <h1>✏️ Mini-Éditeur de Texte</h1>
            <span id="documentStatus">Document non sauvegardé</span>
        </div>
        <div class="editor-actions">
            <button class="btn btn-primary" id="newDocument">Nouveau</button>
            <button class="btn" id="openDocument">Ouvrir</button>
            <button class="btn btn-primary" id="saveDocument">Sauvegarder</button>
            <button class="btn" id="exportDocument">Exporter</button>
            <button class="btn" id="togglePreview">Aperçu</button>
            <button class="btn" id="showShortcuts">Raccourcis</button>
        </div>
    </div>

    <div class="editor-toolbar">
        <div class="toolbar-group">
            <button class="toolbar-btn" data-command="bold" title="Gras (Ctrl+B)">B</button>
            <button class="toolbar-btn" data-command="italic" title="Italique (Ctrl+I)">I</button>
            <button class="toolbar-btn" data-command="underline" title="Souligné (Ctrl+U)">U</button>
        </div>

        <div class="toolbar-group">
            <button class="toolbar-btn" data-command="insertUnorderedList" title="Liste (Ctrl+Shift+8)">• Liste</button>
            <button class="toolbar-btn" data-command="insertOrderedList" title="Liste numérotée (Ctrl+Shift+7)">1. Liste</button>
        </div>

        <div class="toolbar-group">
            <button class="toolbar-btn" data-command="justifyLeft" title="Aligner à gauche">⬅️</button>
            <button class="toolbar-btn" data-command="justifyCenter" title="Centrer">⬌</button>
            <button class="toolbar-btn" data-command="justifyRight" title="Aligner à droite">➡️</button>
        </div>

        <div class="toolbar-group">
            <button class="toolbar-btn" data-command="undo" title="Annuler (Ctrl+Z)">↶</button>
            <button class="toolbar-btn" data-command="redo" title="Refaire (Ctrl+Y)">↷</button>
        </div>

        <div class="toolbar-group">
            <button class="toolbar-btn" data-command="createLink" title="Lien (Ctrl+K)">🔗</button>
            <button class="toolbar-btn" data-command="unlink" title="Supprimer lien">🔗✕</button>
        </div>
    </div>

    <div class="editor-container">
        <div class="editor-sidebar">
            <div class="sidebar-section">
                <h3>📁 Documents récents</h3>
                <ul class="document-list" id="recentDocuments"></ul>
            </div>

            <div class="sidebar-section">
                <h3>📊 Statistiques</h3>
                <div id="documentStats">
                    <div class="stat-item">
                        <span>Caractères:</span>
                        <span id="charCount">0</span>
                    </div>
                    <div class="stat-item">
                        <span>Mots:</span>
                        <span id="wordCount">0</span>
                    </div>
                    <div class="stat-item">
                        <span>Lignes:</span>
                        <span id="lineCount">1</span>
                    </div>
                </div>
            </div>

            <div class="sidebar-section">
                <h3>🎨 Thèmes</h3>
                <div id="themeSelector">
                    <button class="theme-btn" data-theme="light">☀️ Clair</button>
                    <button class="theme-btn" data-theme="dark">🌙 Sombre</button>
                    <button class="theme-btn" data-theme="sepia">📜 Sépia</button>
                </div>
            </div>
        </div>

        <div class="editor-main">
            <div class="editor-content">
                <div class="editor-textarea" id="editor" contenteditable="true" spellcheck="true">
                    <p>Bienvenue dans votre mini-éditeur de texte !</p>
                    <p>Commencez à écrire ou utilisez les raccourcis clavier pour formater votre texte.</p>
                    <h2>Fonctionnalités disponibles :</h2>
                    <ul>
                        <li>Formatage du texte (gras, italique, souligné)</li>
                        <li>Insertion de listes</li>
                        <li>Alignement du texte</li>
                        <li>Sauvegarde automatique</li>
                        <li>Historique des documents</li>
                        <li>Aperçu en temps réel</li>
                    </ul>
                </div>
            </div>
        </div>

        <div class="editor-preview" id="preview" style="display: none;">
            <div class="preview-content" id="previewContent"></div>
        </div>
    </div>

    <div class="editor-footer">
        <div class="status-info">
            <div class="status-item">
                <span>📝</span>
                <span id="status">Prêt</span>
            </div>
            <div class="status-item">
                <span>💾</span>
                <span id="autoSave">Sauvegarde automatique</span>
            </div>
            <div class="status-item">
                <span>⌨️</span>
                <span id="wordWrap">Retour à la ligne</span>
            </div>
        </div>

        <div class="status-info">
            <div class="status-item">
                <span>📄</span>
                <span id="documentName">Nouveau document</span>
            </div>
            <div class="status-item">
                <span>⏱️</span>
                <span id="lastSaved">Jamais</span>
            </div>
        </div>
    </div>

    <!-- Modal pour les actions -->
    <div class="modal" id="actionModal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title" id="modalTitle">Action</h3>
                <button class="modal-close" onclick="closeModal()">✕</button>
            </div>
            <div id="modalContent"></div>
        </div>
    </div>

    <!-- Raccourcis clavier -->
    <div class="shortcuts-help" id="shortcutsHelp">
        <h3>⌨️ Raccourcis clavier</h3>

        <div class="shortcut-item">
            <span>Formatage</span>
            <span class="shortcut-key">Ctrl+B</span>
        </div>
        <div class="shortcut-item">
            <span>Italique</span>
            <span class="shortcut-key">Ctrl+I</span>
        </div>
        <div class="shortcut-item">
            <span>Souligné</span>
            <span class="shortcut-key">Ctrl+U</span>
        </div>
        <div class="shortcut-item">
            <span>Liste</span>
            <span class="shortcut-key">Ctrl+Shift+8</span>
        </div>
        <div class="shortcut-item">
            <span>Liste numérotée</span>
            <span class="shortcut-key">Ctrl+Shift+7</span>
        </div>
        <div class="shortcut-item">
            <span>Lien</span>
            <span class="shortcut-key">Ctrl+K</span>
        </div>
        <div class="shortcut-item">
            <span>Annuler</span>
            <span class="shortcut-key">Ctrl+Z</span>
        </div>
        <div class="shortcut-item">
            <span>Refaire</span>
            <span class="shortcut-key">Ctrl+Y</span>
        </div>
        <div class="shortcut-item">
            <span>Sélectionner tout</span>
            <span class="shortcut-key">Ctrl+A</span>
        </div>
        <div class="shortcut-item">
            <span>Aperçu</span>
            <span class="shortcut-key">Ctrl+P</span>
        </div>
        <div class="shortcut-item">
            <span>Sauvegarder</span>
            <span class="shortcut-key">Ctrl+S</span>
        </div>

        <button class="btn" onclick="closeShortcuts()" style="margin-top: 20px;">Fermer</button>
    </div>

    <!-- Notifications -->
    <div id="notifications"></div>

    <script>
        class TextEditor {
            constructor() {
                this.editor = document.getElementById('editor');
                this.preview = document.getElementById('preview');
                this.previewContent = document.getElementById('previewContent');
                this.documentStatus = document.getElementById('documentStatus');
                this.status = document.getElementById('status');
                this.autoSave = document.getElementById('autoSave');
                this.documentName = document.getElementById('documentName');
                this.lastSaved = document.getElementById('lastSaved');

                this.currentDocument = null;
                this.documents = this.loadDocuments();
                this.history = new EditorHistory();
                this.autoSaveInterval = null;

                this.init();
            }

            init() {
                this.setupEventListeners();
                this.setupKeyboardShortcuts();
                this.setupToolbar();
                this.startAutoSave();
                this.updateDocumentList();
                this.updateStats();
                this.applyTheme('light');
            }

            setupEventListeners() {
                // Éditeur
                this.editor.addEventListener('input', this.handleInput.bind(this));
                this.editor.addEventListener('keydown', this.handleKeydown.bind(this));
                this.editor.addEventListener('paste', this.handlePaste.bind(this));
                this.editor.addEventListener('focus', () => this.updateStatus('En cours d\'édition'));
                this.editor.addEventListener('blur', () => this.updateStatus('Prêt'));

                // Boutons d'action
                document.getElementById('newDocument').addEventListener('click', () => this.newDocument());
                document.getElementById('saveDocument').addEventListener('click', () => this.saveDocument());
                document.getElementById('exportDocument').addEventListener('click', () => this.exportDocument());
                document.getElementById('togglePreview').addEventListener('click', () => this.togglePreview());
                document.getElementById('showShortcuts').addEventListener('click', () => this.showShortcuts());

                // Thèmes
                document.querySelectorAll('.theme-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        this.applyTheme(e.target.dataset.theme);
                    });
                });
            }

            setupKeyboardShortcuts() {
                document.addEventListener('keydown', (e) => {
                    // Raccourcis de formatage
                    if (e.ctrlKey || e.metaKey) {
                        switch (e.key) {
                            case 'b':
                                e.preventDefault();
                                this.executeCommand('bold');
                                break;
                            case 'i':
                                e.preventDefault();
                                this.executeCommand('italic');
                                break;
                            case 'u':
                                e.preventDefault();
                                this.executeCommand('underline');
                                break;
                            case 'k':
                                e.preventDefault();
                                this.insertLink();
                                break;
                            case 's':
                                e.preventDefault();
                                this.saveDocument();
                                break;
                            case 'p':
                                e.preventDefault();
                                this.togglePreview();
                                break;
                            case 'a':
                                e.preventDefault();
                                this.selectAll();
                                break;
                            case 'z':
                                if (e.shiftKey) {
                                    e.preventDefault();
                                    this.executeCommand('redo');
                                } else {
                                    e.preventDefault();
                                    this.executeCommand('undo');
                                }
                                break;
                        }
                    }

                    // Listes
                    if (e.ctrlKey && e.shiftKey) {
                        switch (e.key) {
                            case '8':
                                e.preventDefault();
                                this.executeCommand('insertUnorderedList');
                                break;
                            case '7':
                                e.preventDefault();
                                this.executeCommand('insertOrderedList');
                                break;
                        }
                    }
                });
            }

            setupToolbar() {
                document.querySelectorAll('.toolbar-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => {
                        const command = e.target.dataset.command;
                        this.executeCommand(command);
                    });
                });
            }

            handleInput() {
                this.updateStats();
                this.updatePreview();
                this.history.save(this.editor.innerHTML);
                this.markAsUnsaved();
            }

            handleKeydown(e) {
                // Gestion des raccourcis spéciaux
                if (e.key === 'Tab') {
                    e.preventDefault();
                    this.insertTab();
                }

                if (e.key === 'Enter') {
                    this.handleEnterKey(e);
                }
            }

            handlePaste(e) {
                e.preventDefault();

                // Nettoyer le HTML collé
                const text = e.clipboardData.getData('text/plain');
                document.execCommand('insertText', false, text);
            }

            executeCommand(command, value = null) {
                document.execCommand(command, false, value);
                this.editor.focus();

                // Mettre à jour l'état de la toolbar
                this.updateToolbarState();
            }

            updateToolbarState() {
                const commands = ['bold', 'italic', 'underline', 'insertUnorderedList', 'insertOrderedList'];

                commands.forEach(command => {
                    const btn = document.querySelector(`[data-command="${command}"]`);
                    if (btn) {
                        const isActive = document.queryCommandState(command);
                        btn.classList.toggle('active', isActive);
                    }
                });
            }

            insertTab() {
                document.execCommand('insertText', false, '    ');
            }

            handleEnterKey(e) {
                // Liste automatique
                const selection = window.getSelection();
                const range = selection.getRangeAt(0);
                const textBefore = range.startContainer.textContent?.slice(0, range.startOffset) || '';

                if (textBefore.match(/^\d+\.\s*$/)) {
                    // Liste numérotée automatique
                    e.preventDefault();
                    document.execCommand('insertOrderedList');
                } else if (textBefore.match(/^[-*]\s*$/)) {
                    // Liste à puces automatique
                    e.preventDefault();
                    document.execCommand('insertUnorderedList');
                }
            }

            insertLink() {
                const url = prompt('URL du lien:');
                if (url) {
                    const text = prompt('Texte du lien (optionnel):') || url;
                    document.execCommand('createLink', false, url);
                }
            }

            selectAll() {
                const range = document.createRange();
                range.selectNodeContents(this.editor);
                const selection = window.getSelection();
                selection.removeAllRanges();
                selection.addRange(range);
            }

            updateStats() {
                const text = this.editor.textContent || '';
                const charCount = text.length;
                const wordCount = text.trim() ? text.trim().split(/\s+/).length : 0;
                const lineCount = this.editor.innerHTML.split('\n').length;

                document.getElementById('charCount').textContent = charCount;
                document.getElementById('wordCount').textContent = wordCount;
                document.getElementById('lineCount').textContent = lineCount;
            }

            updatePreview() {
                if (this.preview.style.display !== 'none') {
                    // Conversion markdown-like vers HTML
                    let html = this.editor.innerHTML;

                    // Conversion basique
                    html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                    html = html.replace(/\*(.*?)\*/g, '<em>$1</em>');
                    html = html.replace(/__(.*?)__/g, '<u>$1</u>');

                    this.previewContent.innerHTML = html;
                }
            }

            updateStatus(message) {
                this.status.textContent = message;
            }

            markAsUnsaved() {
                if (!this.currentDocument) {
                    this.documentStatus.textContent = 'Document non sauvegardé';
                    this.documentStatus.style.color = 'var(--warning-color)';
                }
            }

            markAsSaved() {
                this.documentStatus.textContent = 'Document sauvegardé';
                this.documentStatus.style.color = 'var(--success-color)';

                const now = new Date().toLocaleTimeString();
                this.lastSaved.textContent = now;
            }

            newDocument() {
                if (this.hasUnsavedChanges()) {
                    if (!confirm('Voulez-vous sauvegarder avant de créer un nouveau document ?')) {
                        return;
                    }
                    this.saveDocument();
                }

                this.editor.innerHTML = '<p>Nouveau document</p>';
                this.currentDocument = null;
                this.history = new EditorHistory();
                this.updateDocumentName('Nouveau document');
                this.markAsUnsaved();
                this.updateStats();
            }

            saveDocument() {
                const content = this.editor.innerHTML;
                const name = this.currentDocument?.name || `Document ${new Date().toLocaleDateString()}`;

                const document = {
                    id: this.currentDocument?.id || Date.now(),
                    name,
                    content,
                    lastModified: new Date().toISOString(),
                    stats: {
                        characters: this.editor.textContent.length,
                        words: this.editor.textContent.trim().split(/\s+/).length,
                        lines: content.split('\n').length
                    }
                };

                this.documents = this.documents.filter(doc => doc.id !== document.id);
                this.documents.unshift(document);

                // Limiter le nombre de documents
                if (this.documents.length > 20) {
                    this.documents = this.documents.slice(0, 20);
                }

                this.currentDocument = document;
                this.saveDocuments();
                this.updateDocumentName(name);
                this.markAsSaved();

                this.showNotification('success', 'Sauvegardé', 'Document sauvegardé avec succès');
            }

            exportDocument() {
                const formats = ['html', 'txt', 'json'];
                const format = prompt(`Format d'export (${formats.join(', ')}):`, 'html');

                if (format && formats.includes(format)) {
                    let content = '';
                    let filename = '';
                    let mimeType = '';

                    switch (format) {
                        case 'html':
                            content = this.editor.innerHTML;
                            filename = 'document.html';
                            mimeType = 'text/html';
                            break;
                        case 'txt':
                            content = this.editor.textContent;
                            filename = 'document.txt';
                            mimeType = 'text/plain';
                            break;
                        case 'json':
                            content = JSON.stringify({
                                title: this.currentDocument?.name || 'Document',
                                content: this.editor.innerHTML,
                                exported: new Date().toISOString()
                            }, null, 2);
                            filename = 'document.json';
                            mimeType = 'application/json';
                            break;
                    }

                    const blob = new Blob([content], { type: mimeType });
                    const url = URL.createObjectURL(blob);

                    const a = document.createElement('a');
                    a.href = url;
                    a.download = filename;
                    a.click();

                    URL.revokeObjectURL(url);

                    this.showNotification('success', 'Exporté', `Document exporté en ${format.toUpperCase()}`);
                }
            }

            togglePreview() {
                const isVisible = this.preview.style.display !== 'none';

                if (isVisible) {
                    this.preview.style.display = 'none';
                    document.getElementById('togglePreview').textContent = 'Aperçu';
                } else {
                    this.preview.style.display = 'block';
                    document.getElementById('togglePreview').textContent = 'Éditeur';
                    this.updatePreview();
                }
            }

            showShortcuts() {
                document.getElementById('shortcutsHelp').classList.add('show');
            }

            applyTheme(themeName) {
                document.body.className = `theme-${themeName}`;

                document.querySelectorAll('.theme-btn').forEach(btn => {
                    btn.classList.remove('active');
                });

                document.querySelector(`[data-theme="${themeName}"]`).classList.add('active');

                localStorage.setItem('editorTheme', themeName);
            }

            startAutoSave() {
                this.autoSaveInterval = setInterval(() => {
                    if (this.hasUnsavedChanges()) {
                        this.saveDocument();
                    }
                }, 30000); // Sauvegarde automatique toutes les 30 secondes
            }

            hasUnsavedChanges() {
                if (!this.currentDocument) return true;

                return this.editor.innerHTML !== this.currentDocument.content;
            }

            updateDocumentName(name) {
                this.documentName.textContent = name;
            }

            updateDocumentList() {
                const container = document.getElementById('recentDocuments');
                container.innerHTML = '';

                this.documents.slice(0, 5).forEach(doc => {
                    const item = document.createElement('div');
                    item.className = 'document-item';
                    item.innerHTML = `
                        <div><strong>${doc.name}</strong></div>
                        <div style="font-size: 12px; color: #666;">
                            ${doc.stats.words} mots • ${new Date(doc.lastModified).toLocaleDateString()}
                        </div>
                    `;

                    item.addEventListener('click', () => this.loadDocument(doc));
                    container.appendChild(item);
                });
            }

            loadDocument(doc) {
                if (this.hasUnsavedChanges()) {
                    if (!confirm('Voulez-vous sauvegarder avant d\'ouvrir ce document ?')) {
                        return;
                    }
                    this.saveDocument();
                }

                this.editor.innerHTML = doc.content;
                this.currentDocument = doc;
                this.history = new EditorHistory();
                this.updateDocumentName(doc.name);
                this.markAsSaved();
                this.updateStats();

                this.showNotification('info', 'Document ouvert', `Document "${doc.name}" chargé`);
            }

            saveDocuments() {
                localStorage.setItem('editorDocuments', JSON.stringify(this.documents));
            }

            loadDocuments() {
                const saved = localStorage.getItem('editorDocuments');
                return saved ? JSON.parse(saved) : [];
            }

            showNotification(type, title, message) {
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
                                aria-label="Fermer">✕</button>
                    </div>
                `;

                document.getElementById('notifications').appendChild(notification);

                requestAnimationFrame(() => {
                    notification.classList.add('show');
                });

                setTimeout(() => {
                    notification.classList.remove('show');
                    setTimeout(() => {
                        if (notification.parentNode) {
                            notification.parentNode.removeChild(notification);
                        }
                    }, 300);
                }, 4000);
            }

            destroy() {
                if (this.autoSaveInterval) {
                    clearInterval(this.autoSaveInterval);
                }
            }
        }

        class EditorHistory {
            constructor(maxSize = 50) {
                this.history = [];
                this.currentIndex = -1;
                this.maxSize = maxSize;
            }

            save(content) {
                // Supprimer les états après l'index actuel
                this.history = this.history.slice(0, this.currentIndex + 1);

                // Ajouter le nouvel état
                this.history.push(content);
                this.currentIndex++;

                // Limiter la taille
                if (this.history.length > this.maxSize) {
                    this.history.shift();
                    this.currentIndex--;
                }
            }

            undo() {
                if (this.currentIndex > 0) {
                    this.currentIndex--;
                    return this.history[this.currentIndex];
                }
                return null;
            }

            redo() {
                if (this.currentIndex < this.history.length - 1) {
                    this.currentIndex++;
                    return this.history[this.currentIndex];
                }
                return null;
            }

            canUndo() {
                return this.currentIndex > 0;
            }

            canRedo() {
                return this.currentIndex < this.history.length - 1;
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            window.editor = new TextEditor();
        });

        // Fonctions globales
        function closeModal() {
            document.getElementById('actionModal').classList.remove('show');
        }

        function closeShortcuts() {
            document.getElementById('shortcutsHelp').classList.remove('show');
        }
    </script>
</body>
</html>
