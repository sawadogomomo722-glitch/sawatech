# Présentation mobile « Story » — design court

Date : 2026-12-12 · Site : sawatech-boutique.netlify.app · Statut : en attente de validation

## Intention

Sur téléphone, les articles s'affichaient en rectangles longs et ennuyeux (produits forcés
en 2 colonnes étroites sous 620 px, photos 280 px avec bandes vides, tout le texte déplié).
L'objectif : une présentation mobile premium façon motion design, **un article après
l'autre** en défilement vertical, où chaque article arrive avec une animation douce.
Le visiteur comprend en un coup d'œil : photo, nom, prix −50 %, bouton WhatsApp.

## Approches considérées

1. **Story vertical (choisie)** — un article à la fois en grand sur mobile, défilement
   vertical, animations d'entrée au scroll. Tous les articles restent présents et
   visibles en continuant de défiler. Ordinateur inchangé.
2. Carrousel horizontal — écarté : les articles cachés risquent de ne jamais être vus,
   contraire à l'exigence « les articles doivent toujours être présents ».
3. Cartes compactes en grille — écarté : changement minimal, ne règle pas le côté
   long/ennuyeux dénoncé par l'utilisateur.

## Ce qui change (téléphone uniquement, ≤ 760 px)

- `#productGrid` et `#serviceGrid` passent en **pile verticale, un article par directement**
  (fin des 2 colonnes étroites sous 620 px).
- Carte « cinéma » : photo en `aspect-ratio: 4/3`, `object-fit: cover` pour les produits
  (remplissage plein cadre, fini les bandes vides) ; les visuels sombres de services
  (`dark`) restent en `contain` pour ne pas rogner les textes d'affiches.
- Corps de carte compact mais complet : catégorie, titre serif grand, description courte,
  caractéristiques en liste courte, pastilles coloris conservées pour le T-shirt.
- Prix mis en vedette : prix promo grand, ancien prix barré, badge −50 %, ligne
  « Vous économisez » en petit. Bouton WhatsApp pleine largeur (min. 52 px de haut).
- **Animation motion design au défilement** (CSS scroll-driven, `animation-timeline: view()`) :
  chaque carte entre en fondu + montée douce + léger zoom photo quand elle arrive à l'écran.
  Aucune bibliothèque, aucun JS requis pour l'animation.
- Filtres produits sur mobile : rangée horizontale défilante (une ligne) au lieu d'un bloc.
- Défilement adouci : tentative `scroll-snap-type: y proximity` sur les cartes d'articles
  mobiles — conservée seulement si le test mobile réel la montre fluide, sinon retirée.

## Ce qui ne change pas

- Textes, prix, badges −50 %, liens WhatsApp, numéros : inchangés.
- Articles **pré-rendus dans le HTML** (toujours présents, même sans JavaScript),
  catalogue `products.js` et enrichissement Supabase en arrière-plan : inchangés.
- Vitesse : aucun nouvel asset, aucune librairie ; la page reste ~86 Ko. Les images
  restent en fichiers `/img/` paresseux.
- Ordinateur (> 760 px) : présentation actuelle inchangée.
- Accessibilité : `prefers-reduced-motion` désactive toutes les animations story ;
  cartes visibles par défaut (si le navigateur ne gère pas scroll-timeline, l'animation
  est simplement absente, jamais de contenu caché).

## Vérification prévue

- Émulation mobile (360 px et 390 px) + desktop dans le navigateur : 5 produits et
  3 services visibles, animations fluides au scroll, aucune image cassée, aucun débordement.
- Test sans JavaScript : les articles pré-rendus restent visibles.
- Re-déploiement Netlify du site existant, contrôle en ligne (HTML ~86 Ko, cartes présentes).

## Appels du builder (détails)

- Seuil mobile : 760 px (aligné sur le menu burger existant).
- Le hero garde son animation actuelle ; le « story » concerne les grilles d'articles/services.
- Pas d'autoplay : l'utilisateur garde le contrôle du défilement.
