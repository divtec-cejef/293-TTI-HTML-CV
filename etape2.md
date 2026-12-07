# Etape 2 - Entraînez-vous en mettant en forme votre CV
Pour t'entraîner, réalise cet exercice étape par étape.

Une fois que tu as terminé, tu peux comparer, auto-évaluer, ton travail avec la **Check-list**

## Contexte
Vous cherchez du travail et vous avez créé votre CV en ligne en y ajoutant les informations
de votre parcours professionnel. Cependant, pour que votre CV attire l’œil des recruteurs,
**une mise en forme impeccable est nécessaire**.

Pour cela, vous allez devoir **enrichir votre page HTML avec du CSS**.

> Pour t'aider, tu peux t'inspirer de [cet exemple de CV avec CSS](https://divtec-cejef.github.io/101-SFA-HTML-CV-02/)

## Avant de commencer

Termine les **modules 4 à 6 de Nuxy** : premiers pas en CSS, couleurs, cascade. Le module 7 (texte) peut se faire en parallèle.

## Ta mission

0. Avant de commencer, crée une nouvelle **branche** `mon-cv-css` à partir de `main`, et travaille uniquement dessus pour cette étape.
1. Complète ton fichier `css/main.css` et ajoute les styles CSS suivants :
    * Modifie la couleur d'un texte ;
    * Change la couleur de fond d'un élément ;
    * Change l'alignement d'un texte ;
    * Modifie la taille de 2-3 textes ;
    * Personnalise l'effet de survol des liens de ton menu (couleur, soulignement), le `a:hover` de base ne suffit pas ;
    * Fixe la largeur d'affichage de ta photo avec une **classe** : `class="photo"` en HTML, `.photo { max-width: 200px; }` en CSS. Retire alors l'attribut `width` de l'étape 1.
    * **Bonus** pour les rapides : une bordure, une ombre, une police personnalisée avec `@font-face`, une largeur maximale centrée.
2. Teste ta page avec WAVE et corrige les erreurs.
   * Assure-toi que tous les textes sont lisibles et ont un bon contraste.

## Liste de vérification

- [ ] Ton fichier `main.css` est rangé dans le dossier `css/` et lié dans le `head`.
- [ ] La couleur d'un texte a été modifiée.
- [ ] La couleur de fond d'un élément a été modifiée.
- [ ] L'alignement d'un texte a été modifié.
- [ ] La taille de 2-3 textes a été modifiée.
- [ ] Les liens du menu ont un effet de survol personnalisé.
- [ ] La largeur maximale de la photo est fixée en CSS avec la classe `.photo`.
- [ ] Les textes sont lisibles et bien contrastés (vérifié avec WAVE).

## Rendu

1. Commit et push régulièrement sur ta branche `mon-cv-css`.
1. Quand tu as terminé, crée une **Pull Request** de `mon-cv-css` vers `main`.
1. Rends le lien de ta Pull Request dans le **devoir Teams**.
1. Après la relecture de ton enseignant, fusionne (merge) ta Pull Request : ton site GitHub Pages se met à jour avec ton CSS.
