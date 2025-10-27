# 📖 Le DOM Web – Maîtriser la manipulation du HTML avec JavaScript

## 🌟 Bienvenue

Ce livre complet vous guide à travers l'apprentissage de la manipulation du Document Object Model (DOM) avec JavaScript, de la théorie aux projets pratiques avancés.

## 📚 Structure du livre

### Partie 1 : Introduction au DOM
1. **[Qu'est-ce que le DOM ?](part1-introduction/chapitre1-dom.md)** - Concepts fondamentaux et architecture
2. **[L'arborescence d'un document HTML](part1-introduction/chapitre2-arborescence.md)** - Structure hiérarchique du DOM
3. **[Les nœuds, éléments et attributs](part1-introduction/chapitre3-noeuds.md)** - Types de nœuds et manipulation
4. **[Le rôle du navigateur et du moteur de rendu](part1-introduction/chapitre4-moteur-rendu.md)** - Pipeline de rendu
5. **[Comment JavaScript interagit avec le DOM](part1-introduction/chapitre5-js-dom.md)** - API DOM et méthodes principales

### Partie 2 : Sélection et navigation dans le DOM
1. **[getElementById, getElementsByClassName, querySelector](part2-selection/chapitre1-getelement.md)** - Méthodes de sélection
2. **[Parcourir les enfants, parents et frères](part2-selection/chapitre2-navigation.md)** - Navigation dans l'arborescence
3. **[Créer, insérer et supprimer des éléments](part2-selection/chapitre3-creation.md)** - Manipulation de la structure
4. **[Les attributs et le contenu](part2-selection/chapitre4-attributs.md)** - Manipulation du contenu et des attributs
5. **[Bonnes pratiques de manipulation du DOM](part2-selection/chapitre5-bonnes-pratiques.md)** - Optimisation et performance

### Partie 3 : Les événements
1. **[Le modèle d'événement du navigateur](part3-evenements/chapitre1-evenements.md)** - Système d'événements
2. **[addEventListener et le bubbling/capturing](part3-evenements/chapitre2-addEventListener.md)** - Gestion avancée des événements
3. **[Gestion des formulaires et validation](part3-evenements/chapitre3-formulaires.md)** - Événements de formulaire
4. **[Événements clavier, souris, et personnalisés](part3-evenements/chapitre4-evenements-personnalises.md)** - Types d'événements interactifs
5. **[Délégation d'événements et performance](part3-evenements/chapitre5-delegation.md)** - Optimisation des événements

### Partie 4 : Styles, classes et animations
1. **[Modifier les classes et les styles avec JavaScript](part4-styles/chapitre1-styles.md)** - Manipulation CSS et classes
2. **[Gestion dynamique du CSS](part4-styles/chapitre2-gestion-css.md)** - CSSOM et CSS variables
3. **[Transitions CSS déclenchées par le DOM](part4-styles/chapitre3-transitions.md)** - Transitions et animations CSS
4. **[Animation avec requestAnimationFrame](part4-styles/chapitre4-requestAnimationFrame.md)** - Animations JavaScript fluides
5. **[Créer un effet de menu déroulant et de galerie animée](part4-styles/chapitre5-effets.md)** - Projets pratiques d'animation

### Partie 5 : Le DOM et le Web moderne
1. **[Le DOM virtuel et React](part5-moderne/chapitre1-dom-virtuel.md)** - DOM virtuel et réconciliation
2. **[Le Shadow DOM et les Web Components](part5-moderne/chapitre2-shadow-dom.md)** - Composants encapsulés
3. **[L'API MutationObserver](part5-moderne/chapitre3-mutation-observer.md)** - Surveillance des changements DOM
4. **[Le DOM et l'accessibilité (ARIA)](part5-moderne/chapitre4-dom-accessibilite.md)** - Interfaces inclusives
5. **[Manipuler le DOM avec des frameworks](part5-moderne/chapitre5-frameworks.md)** - Intégration avec React, Vue, Angular

### Partie 6 : Projets pratiques
1. **[Créer un compteur dynamique](part6-projets/chapitre1-compteur.md)** - Application interactive avec animations
2. **[Un mini-éditeur de texte](part6-projets/chapitre2-editeur.md)** - Éditeur avec formatage et sauvegarde
3. **[Une galerie photo interactive](part6-projets/chapitre3-galerie.md)** - Galerie avec lightbox et filtres
4. **[Une Todo List avec stockage local](part6-projets/chapitre4-todo.md)** - Liste de tâches avec persistance
5. **[Un jeu "DOM Invaders" en JavaScript pur](part6-projets/chapitre5-jeu.md)** - Jeu complet avec animations

## 📋 Annexes et ressources

### Références
- **[Références et ressources](annexes/references.md)** - Liens utiles, outils et documentation

### Documentation technique
- **[Glossaire](annexes/glossaire.md)** - Définitions des termes techniques
- **[Formules et calculs de performance](annexes/formules-performances.md)** - Métriques et optimisations

## 🎯 Comment utiliser ce livre

### Pour les débutants
1. Commencez par la **Partie 1** pour comprendre les concepts de base
2. Pratiquez avec les exemples de code
3. Implémentez les projets de la **Partie 6**
4. Consultez les annexes pour approfondir

### Pour les développeurs expérimentés
1. Consultez directement les sections qui vous intéressent
2. Étudiez les bonnes pratiques et optimisations
3. Expérimentez avec les projets avancés
4. Contribuez aux améliorations

## 💡 Fonctionnalités du livre

- **Exemples de code** : Fonctionnels et commentés
- **Exercices pratiques** : Applications concrètes des concepts
- **Encadrés spéciaux** : ⚠️ Attention, 💡 Conseil, ✅ Bonnes pratiques
- **Synthèses visuelles** : Diagrammes et schémas explicatifs
- **Références** : Liens vers la documentation officielle
- **Projets complets** : Applications prêtes à l'emploi

## 🚀 Démarrage rapide

### Prérequis
- Connaissance de base de HTML et CSS
- JavaScript fondamental (variables, fonctions, boucles)
- Un navigateur web moderne
- Un éditeur de code (VS Code recommandé)

### Premier exemple
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mon premier DOM</title>
</head>
<body>
    <h1 id="titre">Hello DOM !</h1>
    <button onclick="changerTitre()">Changer</button>

    <script>
        function changerTitre() {
            const titre = document.getElementById('titre');
            titre.textContent = 'DOM modifié !';
            titre.style.color = 'blue';
        }
    </script>
</body>
</html>
```

## 🤝 Contribution

Ce livre est conçu pour être évolutif. N'hésitez pas à :
- Tester les exemples de code
- Signaler les erreurs ou imprécisions
- Proposer des améliorations
- Partager vos propres exemples

## 📄 Licence

Ce livre est distribué sous licence Creative Commons BY-NC-SA 4.0.

---

**📚 Commencez votre apprentissage :** [Partie 1 - Introduction au DOM](part1-introduction/chapitre1-dom.md)

*Dernière mise à jour : Octobre 2025*
