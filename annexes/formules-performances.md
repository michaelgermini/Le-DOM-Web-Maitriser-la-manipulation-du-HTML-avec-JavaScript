# 📊 Annexes : Formules et Calculs de Performance

## 🎯 Métriques de performance

### Temps de rendu
```
Temps Total = T_JavaScript + T_Layout + T_Paint + T_Composition
```

Où :
- **T_JavaScript** : Temps d'exécution JavaScript
- **T_Layout** : Temps de calcul du layout (reflow)
- **T_Paint** : Temps de peinture (repaint)
- **T_Composition** : Temps de composition

### Complexité algorithmique des sélecteurs

#### Sélection par ID
```
Complexité : O(1) - Accès direct par hash
Performance : Excellente
```
```javascript
document.getElementById('monId'); // O(1)
```

#### Sélection par classe
```
Complexité : O(n) - Parcours linéaire des éléments
Performance : Très bonne pour les petites collections
```
```javascript
document.getElementsByClassName('maClasse'); // O(n)
```

#### Sélection par sélecteur CSS
```
Complexité : O(n) - Parcours avec matching CSS
Performance : Variable selon la spécificité
```
```javascript
document.querySelector('.container .item'); // O(n)
```

## 📈 Formules de performance des animations

### Frame Rate
```
FPS = 1000ms / Frame_Time
Frame_Time_Idéal = 16.67ms (60fps)
```

### Fluidité d'animation
```
Fluidité = (Frames_Réelles / Frames_Théoriques) × 100%
```

### Temps d'exécution moyen
```
T_Moyen = Σ(Ti) / n
Où Ti est le temps de la i-ème frame
```

## 🧮 Calculs de performance DOM

### Nombre d'opérations DOM
```
Opérations = N_Sélections + N_Modifications + N_Insertions + N_Suppressions
```

### Coût des manipulations DOM
```
Coût_Reflow = 50ms × N_Layout_Affected
Coût_Repaint = 10ms × N_Visual_Affected
Coût_JavaScript = 5ms × N_Operations
```

### Efficacité des selectors
```
Efficacité = 1 - (Temps_Sélection / Temps_Total)
```

## 🎨 Formules CSS et animations

### Transitions CSS
```
Transition_Time = Duration + Delay
Easing_Function = cubic-bezier(P1x, P1y, P2x, P2y)
```

### Cubic-bezier standard
```
ease = cubic-bezier(0.25, 0.1, 0.25, 1)
ease-in = cubic-bezier(0.42, 0, 1, 1)
ease-out = cubic-bezier(0, 0, 0.58, 1)
ease-in-out = cubic-bezier(0.42, 0, 0.58, 1)
```

### Performance d'animation
```
Performance_Animation = (FPS_Réel / 60) × 100%
Coût_Animation = Frames × (Temps_Layout + Temps_Paint)
```

## 📊 Métriques Lighthouse

### Performance Score
```
Performance_Score = 100 - (FCP × 0.1 + LCP × 0.25 + FID × 0.1 + CLS × 0.25 + TTI × 0.3)
```

Où :
- **FCP** (First Contentful Paint) : Premier contenu visible
- **LCP** (Largest Contentful Paint) : Plus grand élément visible
- **FID** (First Input Delay) : Délai première interaction
- **CLS** (Cumulative Layout Shift) : Décalage cumulatif du layout
- **TTI** (Time to Interactive) : Temps interface interactive

### Core Web Vitals
```
Core_Web_Vitals = {
    LCP: < 2.5s (Good), < 4s (Needs Improvement), > 4s (Poor)
    FID: < 100ms (Good), < 300ms (Needs Improvement), > 300ms (Poor)
    CLS: < 0.1 (Good), < 0.25 (Needs Improvement), > 0.25 (Poor)
}
```

## 💾 Formules de stockage

### Efficacité du cache
```
Efficacité_Cache = (Hits / (Hits + Misses)) × 100%
Temps_Moyen_Recherche = (Temps_Cache × Hits + Temps_Calcul × Misses) / Total
```

### Taille du stockage local
```
Taille_Totale = Σ(Taille_Item_i)
Taille_Compressée = Taille_Totale × (1 - Taux_Compression)
```

## 🔍 Formules de recherche et filtrage

### Complexité de recherche
```
Recherche_Linéaire = O(n)
Recherche_Binaire = O(log n)
Recherche_Hash = O(1)
```

### Efficacité de filtrage
```
Efficacité_Filtre = (Éléments_Filtrés / Éléments_Totaux) × 100%
Performance_Filtre = 1 - (Temps_Filtrage / Temps_Affichage)
```

## 📱 Formules responsives

### Breakpoints optimaux
```
Breakpoint_Mobile = 320px - 768px
Breakpoint_Tablet = 769px - 1024px
Breakpoint_Desktop = 1025px+
```

### Densité de pixels
```
Densité = (Résolution_Physique / Résolution_Logique)
Pixels_Physiques = Pixels_Logiques × Densité
```

## ⚡ Optimisation JavaScript

### Complexité des algorithmes
```
Tri_Rapide = O(n log n)
Tri_Bulle = O(n²)
Recherche_Dichotomique = O(log n)
```

### Efficacité des boucles
```
Optimisation_Boucle = 1 - (Itérations_Évitables / Itérations_Totales)
```

### Gestion mémoire
```
Mémoire_Utilisée = Σ(Taille_Objet_i)
Mémoire_Libérée = Taille_Garbage_Collected
Efficacité_Mémoire = (Mémoire_Libérée / Mémoire_Allocée) × 100%
```

## 🌐 Formules réseau

### Temps de chargement
```
Temps_Chargement = T_DNS + T_Connexion + T_TLS + T_Requête + T_Réponse
Temps_Attente = T_Requête + T_Réponse
```

### Latence réseau
```
Latence = (Temps_Aller_Retour / 2)
Débit = (Taille_Données / Temps_Transfert)
```

## 📊 Statistiques d'utilisation

### Taux d'engagement
```
Taux_Clics = (Clics / Impressions) × 100%
Taux_Conversion = (Conversions / Visiteurs) × 100%
Temps_Session_Moyen = Σ(Temps_Session_i) / n
```

### Performance utilisateur
```
Satisfaction = (Utilisateurs_Satisfaits / Utilisateurs_Totaux) × 100%
Taux_Rebond = (Sessions_1_page / Sessions_Totales) × 100%
Taux_Rétention = (Utilisateurs_Retournés / Utilisateurs_Totaux) × 100%
```

## 🔧 Formules de test

### Couverture de test
```
Couverture_Lignes = (Lignes_Testées / Lignes_Totales) × 100%
Couverture_Fonctions = (Fonctions_Testées / Fonctions_Totales) × 100%
Couverture_Branches = (Branches_Testées / Branches_Totales) × 100%
```

### Qualité du code
```
Complexité_Cyclomatique = Nombre_Décisions + 1
Densité_Défauts = Défauts / Lignes_de_Code
Dette_Technique = (Temps_Remediation / Temps_Développement) × 100%
```

## 📈 Métriques de bundle

### Taille du bundle
```
Taille_Gzip = Taille_Originale × (1 - Taux_Compression_Gzip)
Taille_Brotli = Taille_Originale × (1 - Taux_Compression_Brotli)
Taille_Optimisée = Taille_Gzip + Taille_Assets
```

### Performance de chargement
```
Temps_Chargement_Initial = T_HTML + T_CSS + T_JS_Critique
Temps_Chargement_Complet = T_Initial + T_JS_Non_Critique + T_Images + T_Frontières
```

## 🎯 Formules d'accessibilité

### Score d'accessibilité
```
Score_Accessibilité = 100 - Σ(Pénalités_Critères)
Pénalité_Critère = Poids_Critère × Sévérité_Violation
```

### Contraste des couleurs
```
Contraste = (Luminosité_Claire + 0.05) / (Luminosité_Foncée + 0.05)
Contraste_Minimum = 4.5 (AA), 7 (AAA)
```

### Navigation clavier
```
Efficacité_Navigation = (Actions_Réussies / Actions_Totales) × 100%
Temps_Navigation = Σ(Temps_Action_i) / n
```

## 📱 Formules mobile

### Performance mobile
```
Performance_Mobile = Performance_Desktop × Facteur_Mobile
Facteur_Mobile = 0.7 (3G), 0.9 (4G), 1.0 (5G)
```

### Taille d'écran
```
Pixels_Totaux = Largeur × Hauteur × Densité²
Bande_Passante = Pixels_Totaux × Couleur_Profondeur / Temps_Affichage
```

## 🔒 Formules de sécurité

### Entropie du mot de passe
```
Entropie = log2(Longueur_Alphabet ^ Longueur_Mot_de_Passe)
Force = Entropie / Temps_Attaque_Estimation
```

### Sécurité XSS
```
Risque_XSS = Probabilité_Injection × Impact_Dommages
Protection = 1 - (Vulnérabilités_Non_Patchées / Total_Vulnérabilités)
```

## 🌍 Formules d'internationalisation

### Complexité de traduction
```
Complexité = Nombre_Chaînes × Nombre_Langues × Difficulté_Contexte
Coût_Traduction = Complexité × Prix_Unité
```

### Performance i18n
```
Performance_i18n = Performance_Base / Facteur_Localisation
Facteur_Localisation = 1 + (Taille_Bundle_i18n / Taille_Bundle_Base)
```

## 📊 Métriques de qualité

### Code quality
```
Qualité_Code = (Tests_Réussis / Tests_Totaux) × 100%
Maintenabilité = 100 - Complexité_Cyclomatique_Moyenne
```

### Performance globale
```
Performance_Globale = (Performance_JavaScript × 0.4) + (Performance_CSS × 0.3) + (Performance_HTML × 0.2) + (Performance_Assets × 0.1)
```

## 🎨 Formules design

### Règle des tiers
```
Position_Élément = (Largeur_Container × 1/3, Hauteur_Container × 1/3)
```

### Espacement harmonieux
```
Espacement = Base × (1.5 ^ Niveau)
Où Base = 16px et Niveau = 0, 1, 2, 3...
```

### Palette de couleurs
```
Couleur_Primaire = HSL(Teinte_Base, Saturation, Luminosité)
Couleur_Secondaire = HSL(Teinte_Base + 30°, Saturation, Luminosité)
```

## 📋 Checklist d'optimisation

### Performance
- [ ] Temps de chargement < 3s
- [ ] Première peinture < 1.5s
- [ ] Interface interactive < 3.5s
- [ ] Pas de décalage de layout (CLS < 0.1)
- [ ] 60fps pour les animations

### Accessibilité
- [ ] Contraste > 4.5:1
- [ ] Navigation clavier complète
- [ ] Attributs ARIA appropriés
- [ ] Lecteurs d'écran supportés
- [ ] Préférences utilisateur respectées

### SEO
- [ ] Balises meta complètes
- [ ] Structure de heading logique
- [ ] Données structurées
- [ ] Temps de chargement optimisé
- [ ] Mobile-friendly

### Sécurité
- [ ] Pas de vulnérabilités XSS
- [ ] HTTPS activé
- [ ] Headers de sécurité
- [ ] Données sensibles protégées
- [ ] Dépendances à jour

---

*Dernière mise à jour : Octobre 2025*
