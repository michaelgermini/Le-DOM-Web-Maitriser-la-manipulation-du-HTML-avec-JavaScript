# 📖 Partie 3 : Les événements

## 📝 Chapitre 3 : Gestion des formulaires et validation

### 🎯 Objectifs du chapitre
- Maîtriser les événements de formulaire
- Implémenter la validation en temps réel
- Gérer la soumission et l'empêchement par défaut
- Créer des interfaces de validation utilisateur
- Optimiser l'expérience utilisateur des formulaires

---

### 🌟 Introduction

Les formulaires sont l'un des éléments les plus interactifs du DOM. Les événements de formulaire permettent de créer des expériences utilisateur fluides avec validation en temps réel, feedback visuel, et gestion avancée des données.

### 📋 Événements de formulaire

#### **Événements de soumission**
```javascript
// ✅ Soumission du formulaire
form.addEventListener('submit', function(e) {
    e.preventDefault(); // Empêcher la soumission par défaut

    // Validation et traitement
    if (validateForm()) {
        submitForm();
    }
});

// ✅ Événements de réinitialisation
form.addEventListener('reset', function(e) {
    // Nettoyer les erreurs, réinitialiser l'état
    clearValidation();
});
```

#### **Événements de modification**
```javascript
// ✅ Modification de valeur
input.addEventListener('input', function(e) {
    // Validation en temps réel
    validateField(e.target);
});

// ✅ Perte de focus
input.addEventListener('blur', function(e) {
    // Validation complète au blur
    validateField(e.target, true);
});

// ✅ Gain de focus
input.addEventListener('focus', function(e) {
    // Afficher l'aide, masquer les erreurs
    showFieldHelp(e.target);
});
```

#### **Événements de sélection**
```javascript
// ✅ Changement de sélection
select.addEventListener('change', function(e) {
    // Mettre à jour les options dépendantes
    updateDependentFields(e.target);
});

// ✅ Checkbox/Radio
checkbox.addEventListener('change', function(e) {
    // Mettre à jour l'état
    updateState(e.target.checked);
});
```

### 🔍 Validation en temps réel

#### **Architecture de validation**
```javascript
class FormValidator {
    constructor(form) {
        this.form = form;
        this.rules = new Map();
        this.errors = new Map();
        this.touched = new Set();

        this.init();
    }

    init() {
        // Événements de validation
        this.form.addEventListener('input', this.handleInput.bind(this));
        this.form.addEventListener('blur', this.handleBlur.bind(this));
        this.form.addEventListener('submit', this.handleSubmit.bind(this));

        // Validation initiale
        this.validateAll();
    }

    // Ajouter une règle de validation
    addRule(fieldName, rules) {
        this.rules.set(fieldName, rules);
        return this;
    }

    // Validation d'un champ
    validateField(field, showErrors = false) {
        const fieldName = field.name;
        const rules = this.rules.get(fieldName);

        if (!rules) return true;

        const value = field.value;
        const errors = [];

        // Appliquer chaque règle
        for (const rule of rules) {
            const result = rule.validate(value, field);
            if (result !== true) {
                errors.push(result);
            }
        }

        // Mettre à jour les erreurs
        if (errors.length > 0) {
            this.errors.set(fieldName, errors);
            if (showErrors || this.touched.has(fieldName)) {
                this.displayErrors(field, errors);
            }
            return false;
        } else {
            this.errors.delete(fieldName);
            this.displaySuccess(field);
            return true;
        }
    }

    handleInput(e) {
        // Validation en temps réel (non intrusive)
        this.validateField(e.target, false);
    }

    handleBlur(e) {
        // Validation complète au blur
        this.touched.add(e.target.name);
        this.validateField(e.target, true);
    }

    handleSubmit(e) {
        e.preventDefault();

        // Validation de tous les champs
        const isValid = this.validateAll();

        if (isValid) {
            this.submitForm();
        }
    }

    validateAll() {
        let isValid = true;

        for (const field of this.form.elements) {
            if (field.name && this.rules.has(field.name)) {
                if (!this.validateField(field, true)) {
                    isValid = false;
                }
            }
        }

        return isValid;
    }

    displayErrors(field, errors) {
        // Supprimer les succès précédents
        field.classList.remove('valid');
        field.classList.add('invalid');

        // Créer ou mettre à jour le message d'erreur
        let errorElement = field.parentNode.querySelector('.error-message');
        if (!errorElement) {
            errorElement = document.createElement('div');
            errorElement.className = 'error-message';
            field.parentNode.appendChild(errorElement);
        }

        errorElement.textContent = errors[0]; // Premier erreur seulement
        errorElement.style.display = 'block';
    }

    displaySuccess(field) {
        field.classList.remove('invalid');
        field.classList.add('valid');

        const errorElement = field.parentNode.querySelector('.error-message');
        if (errorElement) {
            errorElement.style.display = 'none';
        }
    }

    submitForm() {
        // Collecter les données
        const formData = new FormData(this.form);

        // Simulation de soumission
        console.log('Formulaire valide, soumission...');
        this.form.dispatchEvent(new CustomEvent('formValid', {
            detail: { formData }
        }));
    }
}
```

### 💡 Encadré : Règles de validation courantes

| Règle | Fonction | Usage |
|-------|----------|-------|
| **required** | `value.length > 0` | Champ obligatoire |
| **email** | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` | Email valide |
| **minLength** | `value.length >= n` | Longueur minimale |
| **maxLength** | `value.length <= n` | Longueur maximale |
| **pattern** | `regex.test(value)` | Expression régulière |
| **custom** | `function(value)` | Validation personnalisée |

### 🎯 Exemple complet : Formulaire de contact

```html
<!DOCTYPE html>
<html>
<head>
    <title>Formulaire de Contact - Validation</title>
    <style>
        .form-container { max-width: 500px; margin: 20px auto; padding: 20px; }
        .form-group { margin-bottom: 20px; }
        .form-label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; font-size: 14px; }
        .form-input.invalid { border-color: #dc3545; }
        .form-input.valid { border-color: #28a745; }
        .form-textarea { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; font-size: 14px; min-height: 100px; resize: vertical; }
        .form-select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; font-size: 14px; }
        .form-checkbox { margin-right: 8px; }
        .form-help { font-size: 12px; color: #6c757d; margin-top: 5px; }
        .error-message { color: #dc3545; font-size: 12px; margin-top: 5px; }
        .success-message { color: #28a745; font-size: 12px; margin-top: 5px; }
        .submit-btn { padding: 12px 24px; background: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
        .submit-btn:hover:not(:disabled) { background: #0056b3; }
        .submit-btn:disabled { background: #6c757d; cursor: not-allowed; }
        .form-summary { margin-top: 20px; padding: 15px; background: #f8f9fa; border-radius: 4px; }
        .char-count { font-size: 12px; color: #6c757d; text-align: right; }
        .progress-bar { width: 100%; height: 4px; background: #e9ecef; border-radius: 2px; margin-top: 5px; }
        .progress-fill { height: 100%; background: #28a745; border-radius: 2px; transition: width 0.3s; }
    </style>
</head>
<body>
    <div class="form-container">
        <h1>Formulaire de Contact</h1>

        <form id="contactForm">
            <div class="form-group">
                <label class="form-label" for="name">Nom complet *</label>
                <input type="text" class="form-input" id="name" name="name" required>
                <div class="error-message"></div>
            </div>

            <div class="form-group">
                <label class="form-label" for="email">Email *</label>
                <input type="email" class="form-input" id="email" name="email" required>
                <div class="error-message"></div>
            </div>

            <div class="form-group">
                <label class="form-label" for="subject">Sujet</label>
                <select class="form-select" id="subject" name="subject">
                    <option value="">Choisir un sujet</option>
                    <option value="support">Support technique</option>
                    <option value="sales">Ventes</option>
                    <option value="billing">Facturation</option>
                    <option value="other">Autre</option>
                </select>
            </div>

            <div class="form-group">
                <label class="form-label" for="priority">Priorité</label>
                <div>
                    <label><input type="radio" class="form-checkbox" name="priority" value="low"> Faible</label>
                    <label><input type="radio" class="form-checkbox" name="priority" value="normal" checked> Normal</label>
                    <label><input type="radio" class="form-checkbox" name="priority" value="high"> Élevé</label>
                </div>
            </div>

            <div class="form-group">
                <label class="form-label" for="message">Message *</label>
                <textarea class="form-textarea" id="message" name="message" required maxlength="500"></textarea>
                <div class="char-count">0/500 caractères</div>
                <div class="progress-bar"><div class="progress-fill" id="messageProgress"></div></div>
                <div class="error-message"></div>
            </div>

            <div class="form-group">
                <label>
                    <input type="checkbox" class="form-checkbox" id="newsletter" name="newsletter">
                    S'abonner à la newsletter
                </label>
            </div>

            <div class="form-group">
                <label>
                    <input type="checkbox" class="form-checkbox" id="terms" name="terms" required>
                    J'accepte les <a href="#" target="_blank">conditions d'utilisation</a> *
                </label>
                <div class="error-message"></div>
            </div>

            <button type="submit" class="submit-btn" id="submitBtn">Envoyer le message</button>
        </form>

        <div class="form-summary" id="formSummary" style="display: none;">
            <h3>Résumé du formulaire</h3>
            <div id="summaryContent"></div>
        </div>
    </div>

    <script>
        class ContactForm {
            constructor() {
                this.form = document.getElementById('contactForm');
                this.validator = new FormValidator(this.form);
                this.charCount = document.querySelector('.char-count');
                this.progressFill = document.getElementById('messageProgress');
                this.submitBtn = document.getElementById('submitBtn');
                this.summary = document.getElementById('formSummary');
                this.summaryContent = document.getElementById('summaryContent');

                this.setupValidation();
                this.setupEvents();
            }

            setupValidation() {
                // Règles de validation
                this.validator
                    .addRule('name', [
                        { validate: (value) => value.length >= 2 || 'Le nom doit contenir au moins 2 caractères' },
                        { validate: (value) => /^[a-zA-Z\s]+$/.test(value) || 'Le nom ne peut contenir que des lettres et des espaces' }
                    ])
                    .addRule('email', [
                        { validate: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) || 'Veuillez entrer un email valide' }
                    ])
                    .addRule('message', [
                        { validate: (value) => value.length >= 10 || 'Le message doit contenir au moins 10 caractères' },
                        { validate: (value) => value.length <= 500 || 'Le message ne peut pas dépasser 500 caractères' }
                    ])
                    .addRule('terms', [
                        { validate: (value, field) => field.checked || 'Vous devez accepter les conditions d\'utilisation' }
                    ]);
            }

            setupEvents() {
                // Compteur de caractères
                document.getElementById('message').addEventListener('input', (e) => {
                    const length = e.target.value.length;
                    const percentage = (length / 500) * 100;

                    this.charCount.textContent = `${length}/500 caractères`;
                    this.progressFill.style.width = `${percentage}%`;

                    // Validation en temps réel
                    this.validator.validateField(e.target, false);
                });

                // Soumission du formulaire
                this.form.addEventListener('formValid', (e) => {
                    this.showSummary(e.detail.formData);
                });

                // Changement de sujet
                document.getElementById('subject').addEventListener('change', (e) => {
                    this.updateSubjectHelp(e.target.value);
                });
            }

            updateSubjectHelp(subject) {
                const helpTexts = {
                    support: 'Questions techniques, bugs, problèmes d\'utilisation',
                    sales: 'Demande de devis, informations commerciales',
                    billing: 'Factures, paiements, abonnements',
                    other: 'Questions diverses'
                };

                const helpElement = document.querySelector('#subject + .form-help');
                if (helpElement) {
                    helpElement.textContent = helpTexts[subject] || '';
                }
            }

            showSummary(formData) {
                const data = Object.fromEntries(formData);

                this.summaryContent.innerHTML = `
                    <p><strong>Nom:</strong> ${data.name}</p>
                    <p><strong>Email:</strong> ${data.email}</p>
                    <p><strong>Sujet:</strong> ${data.subject || 'Non spécifié'}</p>
                    <p><strong>Priorité:</strong> ${data.priority || 'Normal'}</p>
                    <p><strong>Message:</strong> ${data.message}</p>
                    <p><strong>Newsletter:</strong> ${data.newsletter ? 'Oui' : 'Non'}</p>
                `;

                this.summary.style.display = 'block';
                this.summary.scrollIntoView({ behavior: 'smooth' });

                // Simulation d'envoi
                setTimeout(() => {
                    alert('Message envoyé avec succès !');
                    this.form.reset();
                    this.summary.style.display = 'none';
                }, 2000);
            }
        }

        // Classe de validation réutilisable
        class FormValidator {
            constructor(form) {
                this.form = form;
                this.rules = new Map();
                this.errors = new Map();
                this.touched = new Set();

                this.init();
            }

            init() {
                this.form.addEventListener('input', this.handleInput.bind(this));
                this.form.addEventListener('blur', this.handleBlur.bind(this));
                this.form.addEventListener('submit', this.handleSubmit.bind(this));
            }

            addRule(fieldName, rules) {
                this.rules.set(fieldName, rules);
                return this;
            }

            handleInput(e) {
                if (e.target.name && this.rules.has(e.target.name)) {
                    this.validateField(e.target, false);
                }
            }

            handleBlur(e) {
                if (e.target.name && this.rules.has(e.target.name)) {
                    this.touched.add(e.target.name);
                    this.validateField(e.target, true);
                }
            }

            handleSubmit(e) {
                e.preventDefault();

                const isValid = this.validateAll();
                if (isValid) {
                    const formData = new FormData(this.form);
                    this.form.dispatchEvent(new CustomEvent('formValid', {
                        detail: { formData }
                    }));
                }
            }

            validateField(field, showErrors = false) {
                const fieldName = field.name;
                const rules = this.rules.get(fieldName);

                if (!rules) return true;

                const value = field.value;
                const errors = [];

                for (const rule of rules) {
                    const result = rule.validate(value, field);
                    if (result !== true) {
                        errors.push(result);
                    }
                }

                if (errors.length > 0) {
                    this.errors.set(fieldName, errors);
                    if (showErrors || this.touched.has(fieldName)) {
                        this.displayErrors(field, errors);
                    }
                    field.classList.remove('valid');
                    field.classList.add('invalid');
                    return false;
                } else {
                    this.errors.delete(fieldName);
                    this.displaySuccess(field);
                    field.classList.remove('invalid');
                    field.classList.add('valid');
                    return true;
                }
            }

            validateAll() {
                let isValid = true;

                for (const field of this.form.elements) {
                    if (field.name && this.rules.has(field.name)) {
                        if (!this.validateField(field, true)) {
                            isValid = false;
                        }
                    }
                }

                return isValid;
            }

            displayErrors(field, errors) {
                let errorElement = field.parentNode.querySelector('.error-message');
                if (!errorElement) {
                    errorElement = document.createElement('div');
                    errorElement.className = 'error-message';
                    field.parentNode.appendChild(errorElement);
                }

                errorElement.textContent = errors[0];
                errorElement.style.display = 'block';
            }

            displaySuccess(field) {
                const errorElement = field.parentNode.querySelector('.error-message');
                if (errorElement) {
                    errorElement.style.display = 'none';
                }
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            new ContactForm();
        });
    </script>
</body>
</html>
```

### 🎯 Exercice pratique 3.3.1

**Objectif :** Formulaire d'inscription avec validation avancée

```html
<!DOCTYPE html>
<html>
<head>
    <title>Formulaire d'Inscription</title>
    <style>
        .signup-form { max-width: 400px; margin: 20px auto; padding: 20px; }
        .form-step { display: none; }
        .form-step.active { display: block; }
        .form-group { margin-bottom: 15px; }
        .form-label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-input { width: 100%; padding: 8px; border: 1px solid #ccc; border-radius: 4px; }
        .form-input.invalid { border-color: #dc3545; }
        .form-input.valid { border-color: #28a745; }
        .error-message { color: #dc3545; font-size: 12px; margin-top: 5px; }
        .success-message { color: #28a745; font-size: 12px; margin-top: 5px; }
        .password-strength { margin-top: 5px; }
        .strength-bar { width: 100%; height: 4px; background: #e9ecef; border-radius: 2px; }
        .strength-fill { height: 100%; border-radius: 2px; transition: all 0.3s; }
        .strength-weak { background: #dc3545; width: 33%; }
        .strength-medium { background: #ffc107; width: 66%; }
        .strength-strong { background: #28a745; width: 100%; }
        .step-indicator { display: flex; margin-bottom: 20px; }
        .step { flex: 1; padding: 10px; text-align: center; background: #e9ecef; margin: 0 5px; border-radius: 4px; }
        .step.active { background: #007bff; color: white; }
        .step.completed { background: #28a745; color: white; }
        .form-navigation { display: flex; justify-content: space-between; margin-top: 20px; }
        .btn { padding: 10px 20px; border: none; border-radius: 4px; cursor: pointer; }
        .btn-primary { background: #007bff; color: white; }
        .btn-secondary { background: #6c757d; color: white; }
    </style>
</head>
<body>
    <div class="signup-form">
        <h1>Inscription</h1>

        <div class="step-indicator">
            <div class="step active" data-step="1">Informations</div>
            <div class="step" data-step="2">Sécurité</div>
            <div class="step" data-step="3">Préférences</div>
        </div>

        <form id="signupForm">
            <!-- Étape 1: Informations de base -->
            <div class="form-step active" id="step1">
                <div class="form-group">
                    <label class="form-label" for="username">Nom d'utilisateur *</label>
                    <input type="text" class="form-input" id="username" name="username" required>
                    <div class="error-message"></div>
                    <div class="form-help">3-20 caractères, lettres et chiffres uniquement</div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="email">Email *</label>
                    <input type="email" class="form-input" id="email" name="email" required>
                    <div class="error-message"></div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="confirmEmail">Confirmer l'email *</label>
                    <input type="email" class="form-input" id="confirmEmail" name="confirmEmail" required>
                    <div class="error-message"></div>
                </div>
            </div>

            <!-- Étape 2: Sécurité -->
            <div class="form-step" id="step2">
                <div class="form-group">
                    <label class="form-label" for="password">Mot de passe *</label>
                    <input type="password" class="form-input" id="password" name="password" required>
                    <div class="password-strength">
                        <div class="strength-bar">
                            <div class="strength-fill" id="strengthFill"></div>
                        </div>
                        <div class="form-help" id="strengthText">Force du mot de passe</div>
                    </div>
                    <div class="error-message"></div>
                </div>

                <div class="form-group">
                    <label class="form-label" for="confirmPassword">Confirmer le mot de passe *</label>
                    <input type="password" class="form-input" id="confirmPassword" name="confirmPassword" required>
                    <div class="error-message"></div>
                </div>

                <div class="form-group">
                    <label class="form-label">Questions de sécurité</label>
                    <select class="form-input" id="securityQuestion" name="securityQuestion" required>
                        <option value="">Choisir une question</option>
                        <option value="pet">Nom de votre premier animal</option>
                        <option value="city">Ville de naissance</option>
                        <option value="school">Nom de votre école primaire</option>
                    </select>
                    <input type="text" class="form-input" id="securityAnswer" name="securityAnswer" placeholder="Réponse" required>
                    <div class="error-message"></div>
                </div>
            </div>

            <!-- Étape 3: Préférences -->
            <div class="form-step" id="step3">
                <div class="form-group">
                    <label class="form-label">Notifications</label>
                    <label><input type="checkbox" name="emailNotifications" checked> Notifications par email</label>
                    <label><input type="checkbox" name="smsNotifications"> Notifications SMS</label>
                </div>

                <div class="form-group">
                    <label class="form-label">Langue</label>
                    <select class="form-input" name="language">
                        <option value="fr">Français</option>
                        <option value="en">English</option>
                        <option value="es">Español</option>
                    </select>
                </div>

                <div class="form-group">
                    <label class="form-label">Fuseau horaire</label>
                    <select class="form-input" name="timezone">
                        <option value="Europe/Paris">Europe/Paris (UTC+1)</option>
                        <option value="America/New_York">America/New_York (UTC-5)</option>
                        <option value="Asia/Tokyo">Asia/Tokyo (UTC+9)</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>
                        <input type="checkbox" name="terms" required>
                        J'accepte les <a href="#" target="_blank">conditions d'utilisation</a> et la <a href="#" target="_blank">politique de confidentialité</a> *
                    </label>
                    <div class="error-message"></div>
                </div>
            </div>

            <div class="form-navigation">
                <button type="button" class="btn btn-secondary" id="prevBtn" style="display: none;">Précédent</button>
                <div></div>
                <button type="button" class="btn btn-primary" id="nextBtn">Suivant</button>
            </div>
        </form>
    </div>

    <script>
        class SignupForm {
            constructor() {
                this.form = document.getElementById('signupForm');
                this.steps = ['step1', 'step2', 'step3'];
                this.currentStep = 0;
                this.validator = new FormValidator(this.form);

                this.prevBtn = document.getElementById('prevBtn');
                this.nextBtn = document.getElementById('nextBtn');

                this.setupValidation();
                this.setupNavigation();
            }

            setupValidation() {
                // Règles de validation par étape
                this.validator
                    .addRule('username', [
                        { validate: (value) => value.length >= 3 || 'Au moins 3 caractères' },
                        { validate: (value) => value.length <= 20 || 'Maximum 20 caractères' },
                        { validate: (value) => /^[a-zA-Z0-9_]+$/.test(value) || 'Lettres, chiffres et _ uniquement' }
                    ])
                    .addRule('email', [
                        { validate: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) || 'Email invalide' }
                    ])
                    .addRule('confirmEmail', [
                        { validate: (value, field) => {
                            const email = document.getElementById('email').value;
                            return value === email || 'Les emails ne correspondent pas';
                        }}
                    ])
                    .addRule('password', [
                        { validate: (value) => this.checkPasswordStrength(value) >= 2 || 'Mot de passe trop faible' }
                    ])
                    .addRule('confirmPassword', [
                        { validate: (value, field) => {
                            const password = document.getElementById('password').value;
                            return value === password || 'Les mots de passe ne correspondent pas';
                        }}
                    ])
                    .addRule('securityAnswer', [
                        { validate: (value) => value.length >= 2 || 'Réponse trop courte' }
                    ])
                    .addRule('terms', [
                        { validate: (value, field) => field.checked || 'Vous devez accepter les conditions' }
                    ]);

                // Validation du mot de passe en temps réel
                document.getElementById('password').addEventListener('input', (e) => {
                    this.updatePasswordStrength(e.target.value);
                });
            }

            setupNavigation() {
                this.prevBtn.addEventListener('click', () => this.previousStep());
                this.nextBtn.addEventListener('click', () => this.nextStep());

                // Validation lors du changement d'étape
                this.form.addEventListener('formValid', (e) => {
                    if (this.currentStep < this.steps.length - 1) {
                        this.nextStep();
                    } else {
                        this.submitForm();
                    }
                });
            }

            nextStep() {
                if (this.validateCurrentStep()) {
                    this.currentStep++;
                    this.updateUI();
                }
            }

            previousStep() {
                this.currentStep--;
                this.updateUI();
            }

            validateCurrentStep() {
                const currentStepElement = document.getElementById(this.steps[this.currentStep]);
                const fields = currentStepElement.querySelectorAll('[name]');

                let isValid = true;
                for (const field of fields) {
                    if (field.name && this.validator.rules.has(field.name)) {
                        if (!this.validator.validateField(field, true)) {
                            isValid = false;
                        }
                    }
                }

                return isValid;
            }

            updateUI() {
                // Mettre à jour les étapes
                this.steps.forEach((stepId, index) => {
                    const stepElement = document.getElementById(stepId);
                    const stepIndicator = document.querySelector(`[data-step="${index + 1}"]`);

                    stepElement.classList.toggle('active', index === this.currentStep);

                    stepIndicator.classList.toggle('active', index === this.currentStep);
                    stepIndicator.classList.toggle('completed', index < this.currentStep);
                });

                // Mettre à jour les boutons
                this.prevBtn.style.display = this.currentStep > 0 ? 'block' : 'none';
                this.nextBtn.textContent = this.currentStep === this.steps.length - 1 ? 'S\'inscrire' : 'Suivant';

                // Scroll vers le haut du formulaire
                this.form.scrollIntoView({ behavior: 'smooth' });
            }

            checkPasswordStrength(password) {
                let score = 0;

                if (password.length >= 8) score++;
                if (/[a-z]/.test(password)) score++;
                if (/[A-Z]/.test(password)) score++;
                if (/[0-9]/.test(password)) score++;
                if (/[^A-Za-z0-9]/.test(password)) score++;

                return score;
            }

            updatePasswordStrength(password) {
                const strength = this.checkPasswordStrength(password);
                const strengthFill = document.getElementById('strengthFill');
                const strengthText = document.getElementById('strengthText');

                const strengths = ['', 'Faible', 'Moyen', 'Fort', 'Très fort'];
                const colors = ['', '#dc3545', '#ffc107', '#28a745', '#007bff'];

                strengthFill.className = 'strength-fill';
                if (strength >= 2) {
                    strengthFill.classList.add(`strength-${strength >= 5 ? 'strong' : strength >= 3 ? 'medium' : 'weak'}`);
                    strengthFill.style.width = `${(strength / 5) * 100}%`;
                }

                strengthText.textContent = strengths[strength] || 'Force du mot de passe';
                strengthText.style.color = colors[strength] || '#6c757d';
            }

            submitForm() {
                const formData = new FormData(this.form);
                console.log('Inscription:', Object.fromEntries(formData));

                alert('Inscription réussie ! Bienvenue !');
                this.form.reset();
                this.currentStep = 0;
                this.updateUI();
            }
        }

        // Classe de validation
        class FormValidator {
            constructor(form) {
                this.form = form;
                this.rules = new Map();
                this.errors = new Map();
                this.touched = new Set();

                this.form.addEventListener('input', this.handleInput.bind(this));
                this.form.addEventListener('blur', this.handleBlur.bind(this));
                this.form.addEventListener('submit', this.handleSubmit.bind(this));
            }

            addRule(fieldName, rules) {
                this.rules.set(fieldName, rules);
                return this;
            }

            handleInput(e) {
                if (this.rules.has(e.target.name)) {
                    this.validateField(e.target, false);
                }
            }

            handleBlur(e) {
                if (this.rules.has(e.target.name)) {
                    this.touched.add(e.target.name);
                    this.validateField(e.target, true);
                }
            }

            handleSubmit(e) {
                e.preventDefault();

                let isValid = true;
                for (const field of this.form.elements) {
                    if (field.name && this.rules.has(field.name)) {
                        if (!this.validateField(field, true)) {
                            isValid = false;
                        }
                    }
                }

                if (isValid) {
                    this.form.dispatchEvent(new CustomEvent('formValid'));
                }
            }

            validateField(field, showErrors = false) {
                const fieldName = field.name;
                const rules = this.rules.get(fieldName);

                if (!rules) return true;

                const value = field.value;
                const errors = [];

                for (const rule of rules) {
                    const result = rule.validate(value, field);
                    if (result !== true) {
                        errors.push(result);
                    }
                }

                if (errors.length > 0) {
                    this.errors.set(fieldName, errors);
                    if (showErrors || this.touched.has(fieldName)) {
                        this.displayErrors(field, errors);
                    }
                    return false;
                } else {
                    this.errors.delete(fieldName);
                    this.displaySuccess(field);
                    return true;
                }
            }

            displayErrors(field, errors) {
                field.classList.remove('valid');
                field.classList.add('invalid');

                let errorElement = field.parentNode.querySelector('.error-message');
                if (!errorElement) {
                    errorElement = document.createElement('div');
                    errorElement.className = 'error-message';
                    field.parentNode.appendChild(errorElement);
                }

                errorElement.textContent = errors[0];
            }

            displaySuccess(field) {
                field.classList.remove('invalid');
                field.classList.add('valid');

                const errorElement = field.parentNode.querySelector('.error-message');
                if (errorElement) {
                    errorElement.textContent = '';
                }
            }
        }

        // Initialisation
        document.addEventListener('DOMContentLoaded', () => {
            new SignupForm();
        });
    </script>
</body>
</html>
```

### ✅ Bonnes pratiques de formulaires

#### ✓ **Validation progressive**
```javascript
// ✅ Validation en temps réel
input.addEventListener('input', debounce(() => {
    validateField(input);
}, 300));

// ✅ Validation au blur
input.addEventListener('blur', () => {
    validateField(input, true); // Validation complète
});
```

#### ✓ **Feedback visuel**
```javascript
// ✅ États visuels
function updateFieldState(field, isValid) {
    field.classList.toggle('valid', isValid);
    field.classList.toggle('invalid', !isValid);

    // Message d'aide
    const helpElement = field.parentNode.querySelector('.help-message');
    if (helpElement) {
        helpElement.textContent = isValid ? 'Champ valide' : 'Champ invalide';
    }
}
```

#### ✓ **Accessibilité des formulaires**
```javascript
// ✅ Attributs ARIA
input.setAttribute('aria-invalid', isValid ? 'false' : 'true');
input.setAttribute('aria-describedby', 'error-message');

// ✅ Messages d'erreur associés
errorElement.id = 'error-message';
input.setAttribute('aria-describedby', errorElement.id);
```

#### ✓ **Gestion des types d'input**
```javascript
// ✅ Validation par type
function validateByType(input) {
    switch (input.type) {
        case 'email':
            return validateEmail(input.value);
        case 'url':
            return validateUrl(input.value);
        case 'number':
            return validateNumber(input.value, input.min, input.max);
        case 'tel':
            return validatePhone(input.value);
        default:
            return validateText(input.value);
    }
}
```

### 📊 Types d'input et validation

| Type d'input | Validation | Exemple d'usage |
|--------------|------------|-----------------|
| **text** | Longueur, pattern | Noms, prénoms |
| **email** | Format email | Adresses email |
| **password** | Complexité | Mots de passe |
| **number** | Min/Max, step | Âges, quantités |
| **tel** | Format téléphone | Numéros de téléphone |
| **url** | Format URL | Liens web |
| **date** | Format date | Dates |
| **file** | Taille, type | Fichiers |

### 🔧 Gestion avancée des formulaires

#### **FormData et soumission**
```javascript
// ✅ Collecte des données
function collectFormData(form) {
    const formData = new FormData(form);

    // Ajouter des données calculées
    formData.append('timestamp', Date.now());
    formData.append('userAgent', navigator.userAgent);

    // Convertir en objet
    const data = Object.fromEntries(formData);
    return data;
}

// ✅ Soumission AJAX
async function submitForm(form) {
    const data = collectFormData(form);

    try {
        const response = await fetch('/api/submit', {
            method: 'POST',
            body: JSON.stringify(data),
            headers: {
                'Content-Type': 'application/json'
            }
        });

        if (response.ok) {
            showSuccess('Formulaire envoyé avec succès');
        } else {
            showError('Erreur lors de l\'envoi');
        }
    } catch (error) {
        showError('Erreur de connexion');
    }
}
```

#### **Upload de fichiers**
```javascript
// ✅ Gestion des fichiers
input.addEventListener('change', function(e) {
    const file = e.target.files[0];

    if (file) {
        // Validation de taille
        if (file.size > 5 * 1024 * 1024) { // 5MB
            showError('Fichier trop volumineux (max 5MB)');
            return;
        }

        // Validation de type
        const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
        if (!allowedTypes.includes(file.type)) {
            showError('Type de fichier non autorisé');
            return;
        }

        // Aperçu
        const reader = new FileReader();
        reader.onload = function(e) {
            preview.src = e.target.result;
        };
        reader.readAsDataURL(file);
    }
});
```

### 🎓 Exercice avancé : Form Builder

```javascript
// Créer un constructeur de formulaires
class FormBuilder {
    constructor(container) {
        this.container = container;
        this.fields = [];
        this.validator = new FormValidator();
    }

    // Ajouter un champ
    addField(type, name, options = {}) {
        const field = {
            type,
            name,
            label: options.label || name,
            required: options.required || false,
            placeholder: options.placeholder || '',
            validation: options.validation || [],
            ...options
        };

        this.fields.push(field);
        this.validator.addRule(name, options.validation);

        return this;
    }

    // Générer le formulaire
    build() {
        const form = document.createElement('form');
        form.id = 'dynamicForm';

        this.fields.forEach(field => {
            const fieldElement = this.createFieldElement(field);
            form.appendChild(fieldElement);
        });

        // Bouton de soumission
        const submitBtn = document.createElement('button');
        submitBtn.type = 'submit';
        submitBtn.textContent = 'Envoyer';
        form.appendChild(submitBtn);

        this.container.appendChild(form);

        // Configurer la validation
        this.validator = new FormValidator(form);
        this.fields.forEach(field => {
            if (field.validation.length > 0) {
                this.validator.addRule(field.name, field.validation);
            }
        });

        return form;
    }

    createFieldElement(field) {
        const fieldGroup = document.createElement('div');
        fieldGroup.className = 'form-group';

        const label = document.createElement('label');
        label.textContent = field.label;
        if (field.required) {
            label.innerHTML += ' *';
        }

        let input;
        switch (field.type) {
            case 'text':
            case 'email':
            case 'password':
                input = document.createElement('input');
                input.type = field.type;
                break;

            case 'textarea':
                input = document.createElement('textarea');
                break;

            case 'select':
                input = document.createElement('select');
                if (field.options) {
                    field.options.forEach(option => {
                        const optionElement = document.createElement('option');
                        optionElement.value = option.value;
                        optionElement.textContent = option.label;
                        input.appendChild(optionElement);
                    });
                }
                break;

            case 'checkbox':
                input = document.createElement('input');
                input.type = 'checkbox';
                label.textContent = field.label; // Le label contient le texte
                break;

            case 'radio':
                // Créer un groupe de radios
                input = document.createElement('div');
                if (field.options) {
                    field.options.forEach(option => {
                        const radioContainer = document.createElement('label');
                        const radio = document.createElement('input');
                        radio.type = 'radio';
                        radio.name = field.name;
                        radio.value = option.value;

                        radioContainer.appendChild(radio);
                        radioContainer.appendChild(document.createTextNode(option.label));
                        input.appendChild(radioContainer);
                    });
                }
                break;
        }

        if (input && input.tagName !== 'DIV') {
            input.name = field.name;
            input.required = field.required;
            input.placeholder = field.placeholder;

            fieldGroup.appendChild(label);
            fieldGroup.appendChild(input);

            if (field.help) {
                const help = document.createElement('div');
                help.className = 'form-help';
                help.textContent = field.help;
                fieldGroup.appendChild(help);
            }

            const errorDiv = document.createElement('div');
            errorDiv.className = 'error-message';
            fieldGroup.appendChild(errorDiv);
        } else {
            fieldGroup.appendChild(label);
            fieldGroup.appendChild(input);
        }

        return fieldGroup;
    }
}

// Utilisation
const builder = new FormBuilder(document.getElementById('formContainer'));

builder
    .addField('text', 'username', {
        label: 'Nom d\'utilisateur',
        required: true,
        placeholder: 'Votre nom d\'utilisateur',
        validation: [
            { validate: (value) => value.length >= 3 || 'Au moins 3 caractères' }
        ]
    })
    .addField('email', 'email', {
        label: 'Email',
        required: true,
        validation: [
            { validate: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) || 'Email invalide' }
        ]
    })
    .addField('select', 'country', {
        label: 'Pays',
        options: [
            { value: 'fr', label: 'France' },
            { value: 'us', label: 'États-Unis' },
            { value: 'ca', label: 'Canada' }
        ]
    })
    .addField('checkbox', 'newsletter', {
        label: 'S\'abonner à la newsletter'
    });

const form = builder.build();
```

### 📝 Évaluation du chapitre

**Questions :**
1. Quels sont les principaux événements de formulaire ?
2. Comment implémenter la validation en temps réel ?
3. Quelle est la différence entre `input` et `change` ?
4. Comment gérer l'accessibilité des formulaires ?
5. Quelles sont les bonnes pratiques de validation ?

**Exercice :** Créez un système de validation qui s'adapte au type d'input automatiquement.

### 🔄 Résumé du chapitre

**Points clés :**
- ✅ **Événements** : submit, input, change, focus, blur
- ✅ **Validation** : En temps réel, au blur, à la soumission
- ✅ **Feedback** : Visuel, messages d'erreur, états CSS
- ✅ **Accessibilité** : ARIA, navigation clavier, messages associés
- ✅ **Performance** : Debouncing, validation progressive
- ✅ **Sécurité** : Échappement, validation côté client

**Vocabulaire :**
- **Validation** : Vérification des données utilisateur
- **Feedback** : Retour visuel sur la validité
- **ARIA** : Accessible Rich Internet Applications
- **FormData** : Interface pour collecter les données de formulaire
- **Debouncing** : Technique pour limiter les exécutions

### 🚀 Prochain chapitre

Le [Chapitre 4](chapitre4-evenements-personnalises.md) explore les événements clavier, souris et personnalisés.

---

**📚 Référence :** [MDN Form Validation](https://developer.mozilla.org/fr/docs/Learn/HTML/Forms/Form_validation)
