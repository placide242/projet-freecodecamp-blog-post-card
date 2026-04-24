# Blog Post Card

Un projet de composant de carte de blog post réalisé dans le cadre du bootcamp Free Code Camp.

## Description

Ce projet présente une **carte de blog post** élégante et responsive, conçue avec HTML et CSS. La carte affiche un article de blog avec une image de couverture, un titre, un extrait et un bouton d'action.

## Fonctionnalités

- 🎨 **Design moderne** : Carte avec coins arrondis et palette de couleurs moderne (violet, blanc et noir)
- 🖼️ **Image de couverture** : Affichage d'une image liée via URL
- 📝 **Contenu dynamique** : Titre, extrait de texte et bouton "Read More"
- ✨ **Effet hover** : Le bouton "Read More" change de couleur au passage de la souris
- 📱 **Centré** : La carte est centrée sur la page

## Structure du Projet

```
Blog-Post-Card/
├── index.html       # Structure HTML de la carte
├── styles.css       # Styles et mise en page
└── README.md        # Ce fichier
```

## Fichiers

### index.html
Contient la structure HTML de base :
- Une div conteneur `.blog-post-card`
- Une image `.post-img`
- Un contenu `.post-content` avec titre, extrait et lien

### styles.css
Définit les styles CSS :
- Arrière-plan pourpre pour la page
- Carte blanche avec bordures arrondies
- Texte centré
- Bouton "Read More" avec effet hover

## Technologies Utilisées

- **HTML5** : Structure du document
- **CSS3** : Mise en page et stylisation

## Utilisation

1. Ouvrez `index.html` dans un navigateur web
2. La carte de blog s'affichera centrée sur la page avec un fond pourpre
3. Survolez le bouton "Read More" pour voir l'effet interactif

## Personnalisation

Pour personnaliser la carte, modifiez :

- **Titre et texte** : Éditez les valeurs dans `index.html`
- **Image** : Remplacez l'URL `src` de l'image `<img>`
- **Couleurs** : Modifiez les propriétés `color` et `background` dans `styles.css`
- **Dimensions** : Ajustez `width`, `padding`, `border-radius` selon vos besoins

## Exemple de Personnalisation

```css
/* Changer les couleurs principales */
body {
  background: #your-color;
}

.blog-post-card {
  background: #your-color;
}

.post-title, .post-excerpt {
  color: #your-color;
}
```

## Auteur

Créé dans le cadre du bootcamp Full Stack Free Code Camp

---

**Bon apprentissage!** 🚀
