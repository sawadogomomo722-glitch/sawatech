# Présentation mobile Story — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Sur téléphone (≤ 760 px), présenter les articles un par un en cartes cinématiques plein cadre avec animations d'entrée au défilement façon motion design, sans rien changer aux textes, prix, liens ni à la version ordinateur.

**Architecture:** Un seul fichier modifié, `index.html`. Un bloc CSS mobile dédié (≤ 760 px) transforme `#productGrid`/`#serviceGrid` en pile verticale 1 colonne ; les animations utilisent les scroll-driven animations CSS (`animation-timeline: view()`) avec repli statique automatique ; les cartes pré-rendues et le JS existant restent inchangés (le JS re-rend les mêmes cartes avec classes `cover`/`dark`).

**Tech Stack:** HTML/CSS existants du site (aucune librairie), vérification par navigateur.

**Spec:** `docs/superpowers/specs/2026-12-12-mobile-story-design.md`

## Global Constraints

- Textes, prix, badges −50 %, liens WhatsApp : inchangés.
- Articles pré-rendus dans le HTML : toujours présents, visibles même sans JavaScript.
- Aucun nouvel asset, aucune librairie ; page ≤ ~95 Ko.
- Ordinateur (> 760 px) : présentation inchangée.
- `prefers-reduced-motion` : animations story désactivées.
- Site Netlify existant uniquement (`sawatech-boutique.netlify.app`), jamais recréé.

## Review Focus

- Navigateur sans scroll-timeline (Safari ancien) : cartes statiques mais visibles, jamais masquées.
- Utilisateur sans JavaScript : cartes pré-rendues visibles, boutons WhatsApp fonctionnels.
- Filtre par catégorie : la pile story doit se re-rendre correctement après filtrage (le JS régénère les cartes).
- Images sombres de services (`dark`) : pas de rognage du texte des affiches (contain conservé).
- Petit écran 320–360 px : aucun débordement horizontal, bouton WhatsApp atteignable.

---

### Task 1: CSS mobile story dans index.html

**Files:**
- Modify: `index.html` (bloc `<style>` : neutraliser la règle 2 colonnes existante `#productGrid` sous 620 px ligne ~361 ; ajouter un bloc mobile story avant `</style>`)

**Interfaces:**
- Consumes: structure existante `.grid`, `#productGrid`, `#serviceGrid`, `.tilt > .card`, `.photo`, `.card-body`, `.filters`.
- Produces: classes/hooks CSS mobiles uniquement : `.story` non requise — portée via médias ≤ 760 px sur `#productGrid`/`#serviceGrid` et leurs `.card`.

- [ ] **Step 1: Écrire le contrôle d'échec (état avant)**

Vérifier dans le navigateur (vue mobile 390 px) : `#productGrid` a 2 colonnes sous 620 px et les cartes sont des rectangles longs. Noter le rendu avant.

- [ ] **Step 2: Implémenter le bloc CSS story**

Points obligatoires du bloc (≤ 760 px) :
1. `#productGrid, #serviceGrid { grid-template-columns: 1fr; gap: 28px }` et suppression de la règle `repeat(2,...)` sous 620 px.
2. `.photo { height: auto; aspect-ratio: 4/3 }`, `.photo img { object-fit: cover }`, sauf `.photo.dark img { object-fit: contain }`.
3. Carte premium : `.card { border-radius: 26px }`, ombre douce, `.card-body` padding 20–22 px, titre `clamp(1.6rem, 7vw, 2rem)`, `.price .now` plus grand, `.card-foot .btn { min-height: 54px; width: 100% }`.
4. Filtres en rangée défilante : `.filters { flex-wrap: nowrap; overflow-x: auto; justify-content: flex-start; padding-bottom: 6px }` sous 760 px.
5. Animations d'entrée au scroll (navigateurs compatibles) :
   `@media (prefers-reduced-motion: no-preference)` : `#productGrid .card, #serviceGrid .card { animation: story-in linear both; animation-timeline: view(); animation-range: entry 0% entry 45% }` avec `@keyframes story-in { from { opacity: .3; transform: translateY(44px) scale(.97) } to { opacity: 1; transform: none } }`, et zoom photo lié : `.photo img { animation: story-zoom linear both; animation-timeline: view(); animation-range: entry 0% cover 40% }` de `scale(1.08)` à `scale(1)`.
6. Snap : tentative `html { scroll-snap-type: y proximity }` + `scroll-snap-align: start` sur les `.tilt` des deux grilles — **à retirer si le test Task 2 montre un défilement accroché**.

- [ ] **Step 3: Contrôles statiques**

Run: script existant `verify_hero_only.py` (syntaxe JS `node --check`, absence d'anciens effets) → attendu `OK GLOBAL`.
Run: grep `repeat(2,minmax(0,1fr)` sur `#productGrid` → attendu : aucune règle mobile 2 colonnes pour les produits.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Mobile story : un article apres l'autre, animations au defilement"
```

### Task 2: Vérification navigateur (mobile, desktop, sans JS)

**Files:** aucun changement attendu sauf correctifs CSS de Task 1 si échec.

- [ ] **Step 1: Mobile 390 px et 360 px**

Ouvrir `index.html` dans le navigateur, viewport mobile : 5 produits en pile 1 colonne, animation d'entrée visible au scroll, photo plein cadre, prix et bouton WhatsApp visibles, aucun débordement horizontal (`document.scrollWidth <= innerWidth`). Refaire le test après clic sur un filtre catégorie (ex. « Mode » : seul le T-shirt, plein cadre).

- [ ] **Step 2: Desktop 1280 px**

Grille 3 colonnes inchangée, aucun effet story.

- [ ] **Step 3: Sans JavaScript**

Désactiver JS (ou ouvrir la source) : les cartes pré-rendues restent visibles et les boutons WhatsApp sont cliquables.

- [ ] **Step 4: Reduced motion**

Émuler `prefers-reduced-motion: reduce` : aucune animation, contenu affiché normalement.

- [ ] **Step 5: Commit des correctifs éventuels**

```bash
git add index.html
git commit -m "Correctifs mobile story apres verification navigateur"
```

### Task 3: Déploiement et contrôle en ligne

**Files:** aucun.

- [ ] **Step 1: Publier**

```bash
git push origin main
npx netlify deploy --prod --dir .
```

- [ ] **Step 2: Contrôle en ligne**

Récupérer `https://sawatech-boutique.netlify.app/` sans cache : HTML ≈ 86–95 Ko, 8 cartes articles dans le source (9 occurrences avec le template JS), images `/img/` en HTTP 200. Puis rechargement navigateur sans cache, viewport mobile : 5 produits + 3 services rendus, aucune erreur console.

- [ ] **Step 3: Commit final si correctifs**

Arbre Git propre (`git status` vide), HEAD poussé sur `origin/main`.
