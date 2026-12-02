# Blueprint de la landing page

## Avant de coder

Définis brièvement :

- la personne qui va consulter la page ;
- la décision attendue au R2 ;
- la donnée ou le processus qui mérite le plus d'attention ;
- une palette de quatre à six couleurs ;
- une paire typographique ou une famille unique ;
- une règle de mise en page distinctive liée au métier du prospect.

Révise ce plan s'il pourrait être réutilisé sans changement pour n'importe quelle entreprise.

## Architecture recommandée

Adapte ou retire les sections selon les preuves disponibles :

```text
Navigation discrète / identité

Ouverture
├── contexte de la proposition
├── promesse opérationnelle prudente
└── prochaine étape

Ce que nous avons compris
├── processus actuel
├── friction confirmée
└── impacts connus / inconnus

Vos mots, notre réponse
├── citation courte du R1
├── problème compris
├── réponse proposée et part humaine
└── indicateurs + éléments à confirmer

Le changement proposé
├── avant / après
├── ce qui est automatisé
├── ce qui reste humain
└── hypothèses à valider

Mise en œuvre
├── périmètre
├── responsabilités
├── étapes
└── indicateurs de réussite

Investissement ou cadrage restant

À confirmer ensemble

Prochaine étape
```

## Responsive

- Conçois d'abord une lecture linéaire cohérente sur mobile.
- Transforme les schémas horizontaux en étapes verticales sous 720 px.
- N'utilise jamais de largeur fixe provoquant un défilement horizontal.
- Les boutons principaux doivent rester faciles à atteindre sans barre collante envahissante.

## Accessibilité et impression

- Structure sémantique avec un seul `h1`.
- Focus clavier visible.
- Contraste suffisant pour le texte et les données.
- Animations facultatives et désactivées avec `prefers-reduced-motion`.
- En impression : masquer la navigation et les contrôles, éviter les coupures au milieu des sections, conserver les URL utiles.

## Contrôle final

- Aucun placeholder, faux chiffre ou lorem ipsum.
- Aucun texte qui déborde.
- Aucun CTA sans destination ou action claire.
- Toutes les inconnues importantes sont visibles.
- La page reste compréhensible sans animation.
- La proposition peut être présentée en cinq à dix minutes.
