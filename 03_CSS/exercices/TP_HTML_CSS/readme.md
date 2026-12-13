# Travaux pratiques — HTML & CSS

**Module : Développement Web (Dev/Web)**  
**Sujet :** Mise en page, positionnement et responsive design  
**Technologies autorisées :** HTML5 et CSS3 uniquement  
**Niveaux :** Débutant · Intermédiaire · Avancé

## Objectifs pédagogiques

À la fin de ces travaux pratiques, vous devez être capables de :

- Structurer une page avec les balises HTML sémantiques.
- Utiliser Flexbox pour aligner et répartir les éléments (`flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap`).
- Utiliser CSS Grid pour construire une mise en page en lignes et colonnes (`grid-template-columns`, `repeat()`, `1fr`, `minmax()`, `grid-template-areas`).
- Positionner des éléments avec `position: relative`, `absolute`, `sticky` et, en variante, `fixed` ; maîtriser `top`, `right`, `bottom`, `left` et `z-index`.
- Adapter une interface aux écrans d'ordinateur, de tablette et de téléphone avec les media queries.
- Organiser un code CSS lisible, réutilisable et maintenable.

## Consignes générales

1. Reproduire les maquettes ci-dessous le plus fidèlement possible, sur ordinateur et mobile.
2. Réaliser les interfaces avec HTML et CSS uniquement : **aucun JavaScript, Bootstrap, Tailwind CSS ou autre framework**.
3. Utiliser Flexbox et Grid lorsque cela est pertinent. Le positionnement absolu est réservé aux éléments superposés ou décoratifs, et non à la mise en page complète.
4. Les boutons, liens, compteurs et champs sont des éléments visuels : aucune logique applicative, authentification ni base de données n'est demandée.
5. Utiliser des images libres de droits, des icônes locales ou des illustrations personnelles. Les illustrations des maquettes sont indicatives ; des images équivalentes sont acceptées. Ne pas utiliser la capture complète comme image de fond du site.
6. Vérifier le rendu à 390 px (mobile), 768 px (tablette) et 1150 px (ordinateur), ainsi qu'à 320 px pour contrôler l'absence de débordement horizontal global.

---

# TP 01 — Carte de profil

**Niveau :** Débutant  
**Durée indicative :** 30 à 45 minutes

Réaliser une carte de profil centrée à l'écran avec une couverture, un avatar superposé et des informations personnelles.

## Maquette ordinateur

![Carte de profil, version ordinateur](maquettes/01-profil-desktop.png)

## Maquette mobile

![Carte de profil, version mobile](maquettes/01-profil-mobile.png)

## Travail demandé

- Créer une carte blanche avec des angles arrondis, une ombre légère et une couverture colorée.
- Positionner la photo de profil circulaire à cheval entre la couverture et le contenu.
- Superposer un point vert sur l'avatar et un badge « En ligne » en haut à droite de la couverture.
- Afficher le nom **Adam Amine**, la profession **Développeur Web Junior** et une courte description.
- Disposer trois informations sur une ligne : **24 Projets**, **180 Abonnés**, **95 Abonnements**.
- Placer les boutons « Suivre » et « Message » côte à côte, de largeur identique.
- Ajouter un effet de survol sur les boutons.

## Notions CSS à pratiquer

| Propriété | Application attendue |
|---|---|
| `display: flex` | Centrage de la carte, statistiques et boutons |
| `justify-content`, `align-items` | Centrage et répartition des éléments |
| `flex-direction`, `flex: 1`, `gap` | Organisation et largeur des boutons |
| `position: relative` | Couverture et avatar comme références de positionnement |
| `position: absolute` | Avatar, badge et point vert |
| `top`, `right`, `bottom`, `left` | Positionnement des éléments superposés |
| `transform: translateX()` | Centrage horizontal de l'avatar |
| `border-radius`, `box-shadow` | Apparence de la carte |
| `max-width`, `width`, `@media` | Adaptation à la largeur disponible |
| `:hover`, `transition` | Effets au survol |

## Responsive design

| Ordinateur | Mobile |
|---|---|
| Carte centrée horizontalement et verticalement | Carte centrée avec marges latérales |
| Largeur maximale d'environ 410 px | Largeur fluide, sans dépasser l'écran |
| Avatar superposé et boutons côte à côte | Même organisation, avec espacements réduits |
| Trois statistiques sur une ligne | Trois statistiques sur une ligne, avec texte lisible |

**Palette indicative :** `#4F46E5` (primaire), `#818CF8` (couverture), `#22C55E` (statut), `#FFFFFF` (carte), `#E9EEF5` (fond).

---

# TP 02 — UrbanShop : boutique en ligne

**Niveau :** Intermédiaire  
**Durée indicative :** 1 h 30 à 2 h

Réaliser une page d'accueil e-commerce statique avec une navigation, une section Hero et une grille de produits.

## Maquette ordinateur

![Boutique en ligne, version ordinateur](maquettes/02-boutique-desktop.png)

## Maquette mobile

![Boutique en ligne, version mobile](maquettes/02-boutique-mobile.png)

## Travail demandé

**Header :** logo UrbanShop, liens Accueil / Produits / Contact, icône de panier avec un compteur superposé affichant 2.

**Hero :** titre « Le style qui fait la différence. », description, bouton « Voir la collection » et illustration d'un produit.

**Catalogue :** titre « Nos produits populaires », lien « Voir tout », catégories Tous / Chaussures / Accessoires / High-Tech et six cartes produits.

| Produit | Prix | Badge |
|---|---:|---|
| Sneakers Urban | 499 DH | -20 % |
| Casque Studio | 349 DH | Nouveau |
| Sac City | 299 DH | — |
| Smart Watch | 599 DH | -15 % |
| Lunettes Classic | 199 DH | — |
| Appareil Photo | 899 DH | — |

Chaque carte doit contenir une image, le nom du produit, son prix, une icône de favoris et un bouton d'ajout au panier. Les badges sont positionnés dans le coin supérieur gauche des images, les favoris dans le coin supérieur droit. Les catégories et les boutons n'ont pas besoin de fonctionner.

## Notions CSS à pratiquer

| Propriété | Application attendue |
|---|---|
| `display: flex` | Header, Hero, catégories et prix |
| `justify-content: space-between` | Répartition du header et des éléments d'une carte |
| `align-items: center`, `flex-wrap` | Alignement et retour à la ligne |
| `display: grid` | Grille de produits |
| `grid-template-columns`, `repeat()`, `1fr` | Nombre et largeur des colonnes |
| `gap` | Espacement des cartes et des éléments |
| `position: relative`, `position: absolute` | Badges, favoris et compteur du panier |
| `object-fit: cover` ou `contain` | Adaptation des images selon leur nature |
| `overflow: hidden`, `border-radius` | Délimitation des visuels |
| `:hover`, `transition` | Effets au survol |
| `@media` | Passage de trois à deux puis une colonne |

## Responsive design

| Largeur de l'écran | Organisation |
|---|---|
| Plus de 850 px | Trois colonnes ; navigation et Hero horizontaux |
| De 541 à 850 px | Deux colonnes |
| 540 px et moins | Une colonne ; liens de navigation sur une deuxième ligne ; Hero vertical ; catégories pouvant passer à la ligne |

**Palette indicative :** `#EA580C` (primaire), `#172033` (Hero), `#F8FAFC` (fond), `#FFFFFF` (cartes), `#64748B` (texte secondaire).

---

# TP 03 — DMI Digital : dashboard administratif

**Niveau :** Avancé  
**Durée indicative :** 2 à 3 heures

Réaliser une interface administrative statique destinée à un département universitaire. Le dashboard ne comporte **ni graphiques, ni cartes de statistiques, ni tableau de données**. Il sert de page d'accueil et de navigation vers les différents modules.

## Maquette ordinateur

![Dashboard administratif, version ordinateur](maquettes/03-dashboard-desktop.png)

## Maquette mobile

![Dashboard administratif, version mobile](maquettes/03-dashboard-mobile.png)

## Travail demandé

### 1. Menu latéral (sidebar)

Afficher le logo « DMI Digital », le sous-titre « Espace Admin », les liens Accueil, Étudiants, Enseignants, Formations, Demandes, Services et Paramètres, ainsi qu'un lien Déconnexion en bas. Le lien Accueil doit être mis en évidence. Sur ordinateur, la sidebar reste visible pendant le défilement.

### 2. Header

Afficher le titre « Tableau de bord », un champ de recherche visuel, une icône de notification avec un badge rouge affichant 3, et un avatar administrateur avec les initiales AD. Le header reste visible lors du défilement. Sur mobile, remplacer le titre par le logo texte et masquer le champ de recherche pour gagner de la place.

### 3. Bannière de bienvenue

Afficher le titre « Bonjour, Administrateur ! », le texte « Retrouvez les services et les outils du département. » et le bouton « Nouvelle demande ». Ajouter un élément décoratif superposé, sans masquer le texte.

### 4. Accès aux modules

Créer une grille de six cartes. Chaque carte contient une icône, un titre, une description et un lien « Accéder » avec une flèche. Les liens sont visuels uniquement.

| Module | Description |
|---|---|
| Étudiants | Consulter les dossiers étudiants. |
| Enseignants | Accéder à l'annuaire des enseignants. |
| Formations | Consulter et organiser les formations. |
| Demandes | Accéder aux demandes administratives. |
| Services | Gérer les services du département. |
| Paramètres | Configurer les préférences de l'espace. |

## Notions CSS à pratiquer

| Propriété | Application attendue |
|---|---|
| `display: grid` | Structure générale et grille des modules |
| `grid-template-areas` | Zones sidebar, header et contenu |
| `grid-template-columns`, `grid-template-rows` | Dimensions des zones |
| `minmax()`, `repeat()`, `1fr` | Colonnes flexibles |
| `display: flex`, `flex-direction: column` | Menu vertical, header et contenu des cartes |
| `justify-content`, `align-items`, `gap` | Alignements et espacements |
| `margin-top: auto` | Lien Déconnexion en bas et lien Accéder au bas des cartes |
| `position: sticky`, `top: 0` | Sidebar et header visibles au défilement |
| `position: relative`, `position: absolute` | Badge de notification et décoration de la bannière |
| `z-index` | Header au-dessus du contenu |
| `overflow-x: auto` | Défilement horizontal du menu sur mobile |
| `:root`, `var()` | Couleurs, espacements et tailles réutilisables |
| `:hover`, `:focus-visible`, `transition` | Interactions visuelles accessibles |
| `@media` | Réorganisation du dashboard sur tablette et mobile |

> **Variante facultative :** réaliser la sidebar avec `position: fixed` au lieu de `sticky`. Dans ce cas, réserver explicitement sa largeur dans la mise en page afin que le contenu ne passe pas dessous. Vous pouvez également utiliser `grid-column` ou `grid-row` pour expérimenter une carte occupant deux cellules.

## Responsive design

| Largeur de l'écran | Organisation |
|---|---|
| Plus de 900 px | Sidebar verticale, header horizontal, six cartes sur trois colonnes |
| De 601 à 900 px | Sidebar verticale plus étroite, cartes sur deux colonnes |
| 600 px et moins | Header compact, menu horizontal défilable sous le header, bannière verticale et cartes sur une colonne |

Le menu mobile reste accessible sans JavaScript : les liens sont disposés horizontalement et défilent dans leur propre conteneur. Il n'est pas nécessaire de créer un menu hamburger interactif.

**Palette indicative :** `#111C30` (sidebar), `#2563EB` (primaire), `#F1F5F9` (fond), `#FFFFFF` (cartes), `#64748B` (texte secondaire), `#EF4444` (notification).

---

# Organisation des fichiers à rendre

```text
TP-HTML-CSS/
├── TP-01-Profil/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── images/
├── TP-02-Boutique/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── images/
└── TP-03-Dashboard/
    ├── index.html
    ├── css/
    │   └── style.css
    └── images/
```

Chaque TP doit pouvoir être ouvert directement dans un navigateur. Utilisez des chemins relatifs, un encodage UTF-8, une balise viewport et des attributs `alt` adaptés aux images informatives. Les trois dossiers doivent être livrés dans une archive ZIP.

# Progression pédagogique

| Notion | TP 01 | TP 02 | TP 03 |
|---|:---:|:---:|:---:|
| HTML sémantique | ✓ | ✓ | ✓ |
| Flexbox et alignements | ✓ | ✓ | ✓ |
| Position relative et absolute | ✓ | ✓ | ✓ |
| Responsive design | ✓ | ✓ | ✓ |
| Grid, repeat et 1fr | — | ✓ | ✓ |
| Object-fit | Facultatif | ✓ | Facultatif |
| Position sticky, z-index | — | Facultatif | ✓ |
| Position fixed | — | — | Variante |
| Grid-template-areas et minmax | — | Facultatif | ✓ |
| Variables CSS | Facultatif | Facultatif | ✓ |


**Important :** le but n'est pas seulement d'obtenir le même résultat visuel, mais également de savoir expliquer pourquoi Flexbox, Grid ou une propriété de positionnement a été choisie. Aucun corrigé HTML/CSS n'est fourni : les maquettes sont les références à reproduire.
