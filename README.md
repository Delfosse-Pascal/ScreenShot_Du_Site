# ScreenShot_Du_Site

Galerie interactive des pages du site de Pascal Delfosse : une capture d'écran par tiroir, avec un lien vers la page en ligne.

## Présentation

Le site de Pascal Delfosse regroupe plusieurs centaines de tiroirs (collections d'images, polices, musiques, outils, etc.) hébergés sur filedn.eu. Ce projet en donne une vue d'ensemble dans une seule page, `galerie.html`, sur le thème « Réacteur » : les miniatures tournent en hélice 3D autour d'un plasma animé, puis se retrouvent dans un mur d'images.

La galerie compte **691 pages** : l'accueil du site et 690 tiroirs.

## Objectif

Retrouver un tiroir d'un coup d'œil, agrandir sa capture et ouvrir la page réelle en un clic.

## Fonctionnalités

- Hélice 3D à faire tourner à la souris ou au clavier (flèches pour tourner, Entrée pour ouvrir).
- Mur de toutes les pages.
- Clic sur une image : capture agrandie, avec boutons Précédente, Suivante et Agrandir.
- Lien « Voir le site » sous chaque miniature : ouverture de la page en ligne dans un nouvel onglet.
- Recherche par nom de tiroir, tri par nom ou par couleur, choix au hasard.
- Mode jour ou nuit, bouton Pause, prise en compte du réglage système « réduire les animations ».
- Menu principal et menu des réseaux sociaux du site.

## Technologies

- HTML, CSS et JavaScript, sans framework ni bibliothèque externe.
- WebGL 2 pour le plasma, avec un rendu CSS de secours.
- Transformations 3D CSS, animations liées au défilement et View Transitions.

## Organisation

```text
ScreenShot_Du_Site/
├── galerie.html              Galerie complète (page à ouvrir)
├── tiroirs_sans_page.txt     Adresses de 18 tiroirs dont la page est dans un sous-dossier
├── README.md
├── .gitignore
├── menus/
│   ├── menus.css             Style des deux menus
│   ├── menu.js               Menu principal
│   └── menu_social.js        Menu des réseaux sociaux
└── sauvegarde/
    └── Bannieres_index_ORIGINAL.html   Copie d'origine de la page « Bannieres »
```

Deux dossiers existent seulement sur l'ordinateur local et **ne sont pas dans ce dépôt**, car il n'accepte aucune image :

| Dossier | Contenu |
|---|---|
| `captures/` | 691 captures JPG de 3106 × 3616 pixels |
| `miniatures/` | 691 miniatures JPG de 480 × 559 pixels |

## Utilisation

1. Télécharger ou cloner le dépôt.
2. Copier les dossiers `captures/` et `miniatures/` à côté de `galerie.html`.
3. Ouvrir `galerie.html` dans Chrome ou Edge récent.

Sans ces deux dossiers, la page s'ouvre et les liens « Voir le site » fonctionnent, mais les images ne s'affichent pas.

## Configuration

Aucune installation ni serveur n'est nécessaire. Une connexion Internet sert uniquement à ouvrir les liens vers le site.

## Informations complémentaires

- Galerie vérifiée dans Chrome. Elle n'a pas été testée dans Firefox ni sur un téléphone réel.
- Les captures datent du 24 décembre 2026 et ne suivent pas les modifications ultérieures du site.
- Site : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html>
