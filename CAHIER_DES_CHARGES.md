# Newcalidraw — Cahier des charges

| | |
|---|---|
| **Projet** | Newcalidraw : fork personnel d'Excalidraw pour la prise de notes de cours |
| **Responsable (Lead Developer)** | Max |
| **Développement** | Claude |
| **Version du document** | 1.0 |
| **Créé le** | 2026-12-16 |
| **Dernière mise à jour** | 2026-12-17 |
| **Statut global** | Phase 0 terminée (2026-12-17) ; Phase 1 à démarrer après réponses aux questions Q5 à Q7 |

---

## 0. Règle de suivi (OBLIGATOIRE)

Ce fichier est la source de vérité de l'avancement du projet.

**Après CHAQUE fin de tâche, Claude met à jour ce fichier avant de passer à la suivante :**

1. Cocher la tâche dans la section 8 (`[ ]` → `[x]`) et renseigner sa date de fin.
2. Mettre à jour le tableau de synthèse des phases (section 8.0) et le « Statut global » en en-tête.
3. Ajouter une ligne au journal d'avancement (section 13) : date, tâche, résultat, fichiers touchés, points à tester par Max.
4. Reporter toute nouvelle décision en section 3, tout nouveau risque en section 10, toute nouvelle question en section 11.
5. Mettre à jour la date de « Dernière mise à jour ».

Légende des statuts : `[ ]` à faire · `[~]` en cours · `[x]` terminé · `[!]` bloqué.

---

## 1. Contexte et objectifs

Max prend ses notes de cours avec Excalidraw (https://excalidraw.com, code source : https://github.com/excalidraw/excalidraw, licence MIT). L'outil est limité sur le texte : un bloc de texte n'a qu'un seul style global (une couleur, une police, une taille). Il n'est pas possible de mélanger gras, souligné, couleurs et listes dans un même bloc, ni de créer des tableaux.

**Objectif** : forker Excalidraw et l'améliorer pour un usage strictement personnel, avec une édition de texte « Word simplifié », des tableaux, des bordures de texte et une palette de couleurs étendue.

**Principe directeur** : ne changer que ce qui est demandé. Le reste d'Excalidraw (outils de dessin, trait « dessiné à la main », zoom, annuler/rétablir, etc.) reste tel quel.

---

## 2. Périmètre

### 2.1 V1 (ce document)

- Texte riche dans un même bloc : souligné, surligné, italique, gras, barré, liste à puces, liste numérotée (avec niveaux imbriqués), changement de couleur.
- Tableaux simples avec texte riche dans les cellules.
- Bordures sur les blocs de texte (couleur, épaisseur, style, coins arrondis).
- Palette étendue de 10 teintes × 10 nuances plus saisie hexadécimale, partagée par le texte, le surlignage, les bordures et les formes.
- Conservation des polices Excalifont (notes) et Nunito (sections) ; gras et italique natifs pour Nunito, simulés pour Excalifont.
- Sauvegarde et ouverture de fichiers `.excalidraw` sur le PC.
- Application web servie par un serveur local à la demande, puis hébergée sur le VPS de Max.

### 2.2 V2 (hors V1, voir section 12)

- Lien de partage en lecture seule.
- Exports (PNG, SVG, PDF) avec rendu correct du texte riche et des tableaux.

### 2.3 Hors périmètre

- Pull Request vers le dépôt officiel (abandonnée).
- Compatibilité avec l'Excalidraw officiel (les fichiers enrichis ne doivent pas forcément s'y rouvrir).
- Collaboration temps réel.
- Autres polices, autres tailles de texte, autres formes.
- Import de tableaux depuis Excel ou Markdown.
- Application de bureau (Electron, Tauri).

---

## 3. Décisions prises

| # | Décision | Date |
|---|---|---|
| D1 | On forke et on améliore pour usage personnel, pas de PR vers l'officiel | 2026-12-16 |
| D2 | Aucune compatibilité requise avec l'Excalidraw officiel | 2026-12-16 |
| D3 | Sauvegarde dans des fichiers `.excalidraw` sur le PC de Max ; pas de collaboration | 2026-12-16 |
| D4 | (révisée) Conserver Excalifont (notes) et Nunito (sections). Nunito : vrais gras et italique. Excalifont n'a qu'une graisse : gras et italique simulés, à valider visuellement. Remplace la décision initiale de changer de police. | 2026-12-17 |
| D5 | Édition : barre flottante à la sélection, raccourcis clavier, raccourcis Markdown, listes imbriquées | 2026-12-16 |
| D6 | Palette : 10 teintes × 10 nuances + champ hexadécimal ; même palette pour texte, surlignage, bordures et formes | 2026-12-16 |
| D7 | Bordure de texte : couleur, épaisseur, style (plein/pointillé), coins arrondis | 2026-12-16 |
| D8 | Tableaux : texte riche en cellule, fusion de cellules, ajout/suppression de lignes et colonnes à la souris, redimensionnement des colonnes, couleur de fond par cellule ; pas de taille max (repli sur 10×10 si cela gêne) | 2026-12-16 |
| D9 | Bordures et tableaux gardent le trait « dessiné à la main » | 2026-12-16 |
| D10 | Web app, serveur local à la demande, hébergement ultérieur sur le VPS de Max | 2026-12-16 |
| D11 | Exports et lien de partage lecture seule reportés en V2 | 2026-12-16 |
| D12 | Dossier de travail et racine du dépôt : `D:\Dev_Web\Newcalidraw` (pas de sous-dossier) | 2026-12-17 |
| D13 | Dépôt GitHub distinct (pas un fork GitHub). Créé par Max : `https://github.com/MaximeCode/Newcalidraw`, actuellement **public** (voir Q6) ; remote `upstream` = dépôt officiel ; branches `master` et `dev` | 2026-12-17 |
| D14 | Développement en local sans Docker (`pnpm start`) ; le `Dockerfile` (build + nginx) sert au déploiement sur le VPS | 2026-12-17 |
| D15 | Navigateur cible : Chrome | 2026-12-17 |
| D16 | Outillage imposé par le dépôt : Node ≥ 22.13 et pnpm 11 (et non yarn / Node 20) | 2026-12-17 |
| D17 | Serveur de développement sur le port 3002 (`VITE_APP_PORT` dans `.env.development`) | 2026-12-17 |

---

## 4. Environnement et contraintes

- **Système** : Windows. **Node** : 22.13 minimum (champ `engines` du `package.json`). Installé chez Max : Node 24.22.1 et pnpm 11.28.12, conformes. Application fonctionnelle sur `http://localhost:3002`.
- **IDE** : Cursor (le détail de version n'a pas d'incidence sur le projet).
- **Gestionnaire de paquets** : **pnpm 11** (version épinglée par `packageManager`, activable avec Corepack). `npm` est inutilisable ici (protocole `workspace:*`). Monorepo : `excalidraw-app`, `packages/*` (common, element, history, math, sloppy, fractional-indexing, laser-pointer, excalidraw) et `examples/*`.
- **Docker** disponible en local (MariaDB, phpMyAdmin) : non nécessaire en V1, aucune base de données (fichiers sur le PC). Utile éventuellement en V2 pour le lien de partage.
- **Hébergement** : VPS de Max. Build statique servi par un serveur web. Le dépôt fournit un `Dockerfile` (build pnpm puis image nginx) : il servira au déploiement (Phase 5), pas au développement. Le `docker-compose.yml` d'origine (mode développement, port 3000) n'est pas utilisé.
- **Accès de Claude** : Claude lit et écrit les fichiers dans `D:\Dev_Web\Newcalidraw` mais **ne peut pas exécuter de commandes sur le PC de Max** (git, pnpm, serveur de dev). Claude dispose d'un environnement séparé pour analyser le code, lancer des tests et vérifier le typage. Voir section 11 (workflow).
- **Navigateur cible** : Chrome (enregistrement direct de fichiers `.excalidraw`).

---

## 5. Architecture technique

### 5.1 Base de départ

- Fork du dépôt `excalidraw/excalidraw` (monorepo TypeScript/React : `packages/` pour l'éditeur, `excalidraw-app/` pour l'application hébergée, tests avec Vitest).
- Le commit de départ est **figé** en Phase 0 (pas de fusion régulière avec l'amont). Il sera noté ici.
- Branches : `master` (stable, taguée à chaque fin de phase ; nom hérité du dépôt officiel) et `dev` (travail en cours). Le dépôt officiel est conservé comme remote `upstream` en lecture seule ; `origin` pointera vers le dépôt GitHub privé de Max.

**Commit de départ** : `0d0121807d4b` (position de `origin/master` lue dans le clone le 2026-12-17) — à confirmer avec `git rev-parse HEAD`.

### 5.2 Points d'intervention prévus

Chemins confirmés par la lecture du code le 2026-12-17.

| Sujet | Zone du code concernée (hypothèse) |
|---|---|
| Palette de couleurs | `packages/common/src/colors.ts` (`COLOR_PALETTE` : 12 familles × 5 nuances, types `ColorTuple` de 5 éléments, `COLORS_PER_ROW = 5`, filtre de thème sombre `applyDarkModeFilter`) ; sélecteur dans `packages/excalidraw/components/ColorPicker/` (`ColorPicker`, `ColorInput`, `PickerColorList`, `ShadeList`, `TopPicks`, `CustomColorList`) |
| Police | `packages/excalidraw/fonts/` (`Fonts.ts`, `FontRegistry.ts`, `fonts.css`, dossiers `Excalifont`, `Nunito`, etc.) ; familles de police dans `@excalidraw/common` ; mesure du texte dans `packages/element/src/textMeasurements.ts` |
| Texte riche | type `ExcalidrawTextElement` (`packages/element/src/types.ts`, vers la ligne 295) ; mesure et retours à la ligne (`textElement.ts`, `textMeasurements.ts`) ; rendu canvas (`packages/element/src/renderElement.ts`, vers les lignes 672 à 705) ; éditeur (`packages/excalidraw/wysiwyg/textWysiwyg.tsx`) ; scène statique (`packages/excalidraw/renderer/staticScene.ts`) ; presse-papiers (à localiser en Phase 2) |
| Bordure de texte | rendu canvas, boîte de sélection/collision, redimensionnement automatique |
| Tableaux | nouveau type d'élément, nouvel outil dans la barre, rendu, édition de cellule, poignées |
| Sauvegarde | export/import `.excalidraw`, sauvegarde automatique navigateur |

### 5.3 Modèle de données (proposition, à valider en spike Phase 2)

Principe : le texte brut (`text`, `originalText`) reste présent pour compatibilité interne et recherche ; le contenu riche est stocké dans un champ `richText` en JSON simple, indépendant de la bibliothèque d'édition.

```jsonc
// Élément texte enrichi (ajouts en gras)
{
  "type": "text",
  "text": "texte brut de secours",
  "originalText": "texte brut de secours",
  "richText": {
    "version": 1,
    "paragraphs": [
      {
        "list": null,                       // null | { "type": "bullet" | "ordered", "level": 0..3 }
        "runs": [
          { "text": "Définition : ", "bold": true },
          { "text": "un processus", "color": "#f08c00", "highlight": "#ffec99" },
          { "text": " léger", "italic": true, "underline": true, "strike": false }
        ]
      }
    ]
  },
  "border": {                               // null si pas de bordure
    "color": "#1971c2",
    "width": 2,
    "style": "solid",                       // "solid" | "dashed"
    "radius": 8,
    "padding": 8
  }
}
```

```jsonc
// Nouvel élément tableau
{
  "type": "table",
  "rows": 3,
  "cols": 4,
  "columnWidths": [140, 140, 140, 140],
  "rowHeights": [40, 40, 40],               // min ; la hauteur réelle suit le contenu
  "headerRow": true,
  "headerCol": false,
  "strokeColor": "#1e1e1e",
  "strokeWidth": 2,
  "roughness": 1,
  "cells": [
    [
      { "richText": { "version": 1, "paragraphs": [] },
        "backgroundColor": "#e7f5ff",
        "rowSpan": 1, "colSpan": 2 },
      { "mergedInto": [0, 0] }              // cellule absorbée par une fusion
    ]
  ]
}
```

Règles de compatibilité :

- Un texte sans `richText` s'affiche comme avant ; à la première modification, `richText` est créé à partir du style de l'élément (couleur, police, taille).
- Le style de l'élément (couleur, taille, police, alignement) sert de style de base ; les `runs` ne portent que les écarts.
- Les fichiers `.excalidraw` existants de Max doivent s'ouvrir dans Newcalidraw sans perte.

### 5.4 Constats de l'analyse du code (Phase 0, 2026-12-17)

- **Texte actuel** : un élément texte porte une seule chaîne `text` et un seul style (`fontFamily`, `fontSize`, `strokeColor`). Le rendu canvas applique un seul `context.font` et un seul `fillStyle` pour tout le bloc, puis appelle `fillText` ligne par ligne. L'édition passe par un champ `<textarea>` superposé (texte brut). Le texte riche demande donc bien un nouveau modèle, un nouveau rendu et un nouvel éditeur (hypothèse H3 confirmée).
- **Thème sombre** : toute couleur est transformée par `applyDarkModeFilter` (inversion + rotation de teinte) quand le thème sombre est actif. Chaque couleur ajoutée (segments de texte, surlignage, bordures, cellules) devra passer par ce filtre au rendu.
- **Palette** : 5 nuances par famille, qui sont les indices 0, 2, 4, 6, 8 des 10 nuances d'Open Color. Passer à 10 nuances impose de modifier les types `ColorTuple` (tuple de 5) et la mise en page du sélecteur (`COLORS_PER_ROW = 5`). Les couleurs libres (hexadécimal) et les « couleurs personnalisées » existent déjà dans le sélecteur.
- **Polices** : le registre de polices décrit une famille par une liste de fichiers de police avec descripteurs. Plusieurs graisses/styles pour Nunito semblent donc possibles ; à prototyper en T2.1.
- **Configuration** : `.env.development` contient des adresses et une configuration Firebase publiques d'Excalidraw, ainsi que `VITE_APP_ENABLE_TRACKING=true` : à désactiver en Phase 4 (F6). Aucun secret propre à Max n'est présent ; ne jamais en committer (utiliser `.env.local`).
- **Commits** : le dépôt déclenche des hooks Husky (`.husky`, `lint-staged`) à chaque commit ; un commit peut donc échouer si le code ne respecte pas le lint.

---

## 6. Spécifications fonctionnelles

### F1 — Palette de couleurs étendue

**Description** : remplacer le sélecteur de couleur actuel par une palette unique de 10 teintes × 10 nuances, plus un champ hexadécimal.

**Spécifications**

- F1.1 Grille de 10 teintes × 10 nuances (base : Open Color, 10 nuances par famille ; sélection des 10 teintes à valider visuellement avec Max, voir Q5).
- F1.2 Champ de saisie hexadécimal (`#RGB`, `#RRGGBB`) avec validation et aperçu ; saisie invalide refusée sans planter.
- F1.3 Option « transparent » conservée pour les fonds.
- F1.4 Couleurs récentes (dernières utilisées) affichées au-dessus de la grille.
- F1.5 La **même** palette est utilisée pour : couleur du texte, surlignage, bordures de texte, contour et fond des formes, contour et fond des tableaux et cellules.
- F1.6 Les couleurs déjà présentes dans les fichiers existants continuent de s'afficher correctement, même hors palette.

**Critères d'acceptation** : les 100 couleurs sont sélectionnables partout où une couleur est demandée ; un hexadécimal saisi est appliqué et réapparaît dans les récentes ; un ancien fichier s'ouvre avec ses couleurs d'origine.

### F2 — Bordures de texte

**Description** : ajouter une bordure autour d'un bloc de texte.

**Spécifications**

- F2.1 Activation/désactivation de la bordure dans le panneau de propriétés du texte.
- F2.2 Réglages : couleur (palette F1), épaisseur, style (plein ou pointillé), rayon des coins arrondis, espacement intérieur.
- F2.3 Le tracé garde le style « dessiné à la main » (même moteur de rendu que les formes), avec le réglage de rugosité existant.
- F2.4 La bordure fait partie de l'élément : sélection, déplacement, redimensionnement et suppression se font sur le bloc entier ; la zone cliquable inclut la bordure.
- F2.5 Le bloc grandit avec son texte en tenant compte de l'espacement intérieur.

**Critères d'acceptation** : un bloc de texte peut recevoir une bordure bleue en pointillé à coins arrondis ; elle suit le texte lors de l'édition, du déplacement et du redimensionnement ; elle persiste après sauvegarde et réouverture.

### F3 — Polices (Excalifont et Nunito conservées)

**Description** : conserver Excalifont (notes) et Nunito (sections) et rendre le gras et l'italique disponibles dans le texte riche.

**Spécifications**

- F3.1 Nunito : intégrer des variantes gras et italique natives (fichiers `woff2` auto-hébergés). Le système de polices du dépôt décrit chaque famille par une liste de fichiers de police avec des descripteurs (`Fonts.ts`) : faisabilité de plusieurs graisses/styles à confirmer en Phase 0.
- F3.2 La police est **auto-hébergée** (fichiers `woff2` dans le projet) : pas de dépendance à un CDN, fonctionnement hors ligne.
- F3.3 Excalifont n'a qu'une graisse : gras simulé (épaississement des glyphes) et italique simulé (inclinaison) dessinés sur le canvas ; rendu à valider visuellement par Max (T2.1). Si le résultat ne convient pas, repli possible vers une autre police manuscrite (hors périmètre sauf accord de Max).
- F3.4 Aucune police ajoutée ni retirée ; les textes existants gardent leur police et leurs dimensions. La mesure du texte tient compte de l'épaississement du gras simulé.

**Critères d'acceptation** : gras et italique lisibles en Nunito et en Excalifont à toutes les tailles ; les anciens fichiers s'ouvrent sans changement d'aspect.

### F4 — Texte riche

**Description** : un même bloc de texte peut mélanger plusieurs styles.

**Spécifications**

- F4.1 Marques en ligne : gras, italique, souligné, barré, couleur du texte, surlignage (couleur de fond du texte). Cumulables.
- F4.2 Blocs : paragraphe, liste à puces, liste numérotée, avec niveaux imbriqués (4 niveaux). Retrait/avancée par `Tab` / `Maj+Tab`.
- F4.3 Barre d'outils flottante affichée à la sélection de texte en mode édition : gras, italique, souligné, barré, couleur, surlignage, puces, numérotation. L'état actif suit la position du curseur.
- F4.4 Raccourcis clavier : `Ctrl+B`, `Ctrl+I`, `Ctrl+U`, barré `Ctrl+Maj+X`, surlignage `Ctrl+Maj+H`, puces `Ctrl+Maj+8`, numérotation `Ctrl+Maj+7` (modifiables si conflit avec les raccourcis d'Excalidraw).
- F4.5 Raccourcis Markdown à la frappe : `- ` ou `* ` en début de ligne crée une puce ; `1. ` crée une liste numérotée ; `Entrée` sur un élément vide sort de la liste.
- F4.6 Numérotation correcte des listes ordonnées imbriquées (1., 1.1 ou a., selon niveau ; format à valider).
- F4.7 Retour à la ligne automatique selon la largeur du bloc, indentation des listes respectée, puces et numéros alignés.
- F4.8 Copier-coller : à l'intérieur de Newcalidraw, le style est conservé ; coller depuis l'extérieur donne du texte brut.
- F4.9 Annuler/rétablir fonctionnent sur les changements de style et de structure.
- F4.10 Alignement du bloc (gauche, centre, droite) conservé comme aujourd'hui.

**Critères d'acceptation** : dans un seul bloc, on peut écrire une phrase avec un mot en gras orange surligné, suivie d'une liste à puces à deux niveaux et d'une liste numérotée ; le tout se sauvegarde, se rouvre à l'identique, se copie-colle et s'annule correctement.

### F5 — Tableaux

**Description** : outil « Tableau » pour créer et modifier des tableaux simples.

**Spécifications**

- F5.1 Création : choix du nombre de lignes et de colonnes à la création, avec/sans ligne d'en-tête, avec/sans colonne d'en-tête.
- F5.2 Contenu des cellules : texte riche (F4) avec les mêmes styles et raccourcis.
- F5.3 Lignes et colonnes : ajout et suppression à la souris (poignées « + » aux bords au survol, menu contextuel pour supprimer).
- F5.4 Colonnes : redimensionnement par glisser sur les séparateurs ; la hauteur des lignes suit le contenu.
- F5.5 Cellules fusionnées : sélection de plusieurs cellules adjacentes (rectangle), fusion et scission via menu contextuel.
- F5.6 Couleur de fond par cellule (palette F1).
- F5.7 Bordure du tableau : couleur et épaisseur (palette F1), trait « dessiné à la main ».
- F5.8 Style de l'en-tête : fond et gras par défaut, modifiables.
- F5.9 Taille : aucun maximum imposé ; si les performances se dégradent, limitation à 10×10 avec message clair.
- F5.10 Le tableau se comporte comme un élément Excalidraw : sélection, déplacement, duplication, suppression, annuler/rétablir, sauvegarde.

**Critères d'acceptation** : créer un tableau 4×3 avec en-tête, y écrire du texte riche, ajouter une colonne, redimensionner une colonne, fusionner deux cellules, colorer une cellule, sauvegarder, rouvrir : tout est conservé.

### F6 — Allègement de l'application

À vérifier en Phase 0, sans casser le reste :

- F6.1 Retirer ou désactiver la collaboration temps réel et les liens de partage (la V2 ajoutera un partage en lecture seule).
- F6.2 Retirer les outils de suivi d'erreurs et d'analyse (Sentry, etc.) et les liens vers l'offre payante d'Excalidraw.
- F6.3 Conserver : sauvegarde automatique dans le navigateur, ouverture/enregistrement de fichiers `.excalidraw`, mode sombre, bibliothèque de formes.

### F7 — Sauvegarde et ouverture

- F7.1 Enregistrer et ouvrir un fichier `.excalidraw` sur le PC (boîte de dialogue du navigateur ; enregistrement direct sur Chromium).
- F7.2 Sauvegarde automatique dans le navigateur conservée comme filet de sécurité.
- F7.3 Les nouvelles données (`richText`, `border`, `table`) sont incluses dans le fichier et rechargées sans perte.

---

## 7. Exigences non fonctionnelles

- **Performance** : édition fluide avec un tableau de 10×10 et plusieurs pages de notes ; pas de latence perceptible à la frappe.
- **Fiabilité** : jamais de perte de données ; un fichier invalide affiche une erreur claire.
- **Maintenabilité** : modifications isolées et commentées, nouveaux modules dans des fichiers dédiés plutôt que dispersés dans le code d'origine, afin de limiter les conflits.
- **Tests** : tests unitaires (Vitest) sur le modèle de données, la mise en page du texte riche et la logique des tableaux (fusion, ajout/suppression) ; recette manuelle par Max en fin de phase.
- **Langue** : interface d'origine conservée (français disponible dans Excalidraw) ; textes ajoutés en français.
- **Licence** : MIT conservée (mention de copyright d'origine maintenue).

---

## 8. Plan de développement et suivi

### 8.0 Synthèse des phases

| Phase | Contenu | Estimation | Statut | Fin |
|---|---|---|---|---|
| P0 | Mise en place et analyse du code | 1 j | `[x]` | 2026-12-17 |
| P1 | Palette étendue + bordures de texte | 4 à 6 j | `[ ]` | |
| P2 | Police + texte riche | 14 à 19 j | `[ ]` | |
| P3 | Tableaux | 10 à 14 j | `[ ]` | |
| P4 | Finitions, allègement, tests, recette | 4 à 6 j | `[ ]` | |
| P5 | Déploiement sur le VPS | 1 à 2 j | `[ ]` | |
| **Total** | | **≈ 35 à 48 j** de travail effectif | | |

L'estimation a augmenté par rapport à la première (25 à 35 j) car le périmètre a grossi : cellules fusionnées, redimensionnement des colonnes, listes imbriquées, coins arrondis et pointillés, changement de police. L'incertitude principale porte sur la P2 (rendu canvas et édition du texte riche).

### 8.1 Phase 0 — Mise en place et analyse

- [x] T0.1 Réponses de Max aux questions ouvertes (section 11) — 2026-12-17
- [x] T0.2 Cloner le dépôt, l'aplatir à la racine `D:\Dev_Web\Newcalidraw`, installer et lancer l'application — 2026-12-17 (fonctionne sur le port 3002)
- [x] T0.3 Dépôt GitHub créé par Max (`MaximeCode/Newcalidraw`, public), `upstream` = officiel, branches `master` et `dev` — 2026-12-17
- [x] T0.4 Analyse du code : chemins, palette, polices et flux d'édition/rendu du texte confirmés — 2026-12-17 (voir 5.2 et 5.4)
- [x] T0.5 Mise à jour des sections 4, 5.1, 5.2 et 5.4 de ce document — 2026-12-17

### 8.2 Phase 1 — Palette et bordures

- [ ] T1.1 Nouvelle palette 10×10 (données)
- [ ] T1.2 Nouveau sélecteur de couleur (grille, hexadécimal, récentes, transparent)
- [ ] T1.3 Branchement sur texte, formes (contour et fond)
- [ ] T1.4 Modèle `border` sur l'élément texte
- [ ] T1.5 Rendu de la bordure (trait main levée, pointillé, coins arrondis, épaisseur)
- [ ] T1.6 Panneau de propriétés de la bordure
- [ ] T1.7 Sélection, collision, redimensionnement avec bordure
- [ ] T1.8 Tests et recette P1 par Max

### 8.3 Phase 2 — Police et texte riche

- [ ] T2.1 Prototype : gras/italique simulés pour Excalifont, vrais gras/italique pour Nunito ; validation visuelle par Max
- [ ] T2.2 Intégration des variantes gras/italique de Nunito (auto-hébergées) et du rendu simulé pour Excalifont
- [ ] T2.3 Spike : choix de l'éditeur (éditeur contenteditable de type ProseMirror/Tiptap ou Lexical) et de la stratégie de rendu canvas ; décision consignée en section 3
- [ ] T2.4 Modèle de données `richText` + migration des textes simples
- [ ] T2.5 Moteur de mise en page (mesure par segment, retours à la ligne, hauteur de ligne)
- [ ] T2.6 Rendu canvas : gras, italique, souligné, barré, couleur, surlignage
- [ ] T2.7 Rendu des listes (puces, numéros, niveaux, retraits)
- [ ] T2.8 Éditeur : intégration au flux d'édition de texte d'Excalidraw
- [ ] T2.9 Barre d'outils flottante
- [ ] T2.10 Raccourcis clavier et raccourcis Markdown
- [ ] T2.11 Copier-coller interne, annuler/rétablir
- [ ] T2.12 Sauvegarde et rechargement `.excalidraw`
- [ ] T2.13 Tests et recette P2 par Max

### 8.4 Phase 3 — Tableaux

- [ ] T3.1 Modèle de données `table` et nouvel outil
- [ ] T3.2 Dialogue de création (lignes, colonnes, en-têtes)
- [ ] T3.3 Rendu main levée du tableau (grille, bordures, fonds de cellule)
- [ ] T3.4 Édition de cellule en texte riche
- [ ] T3.5 Ajout/suppression de lignes et colonnes à la souris
- [ ] T3.6 Redimensionnement des colonnes, hauteur automatique des lignes
- [ ] T3.7 Sélection multi-cellules, fusion/scission
- [ ] T3.8 Couleur de fond par cellule, style de l'en-tête
- [ ] T3.9 Sélection, déplacement, duplication, annuler/rétablir, sauvegarde
- [ ] T3.10 Tests et recette P3 par Max

### 8.5 Phase 4 — Finitions et recette

- [ ] T4.1 Allègement (F6)
- [ ] T4.2 Correction des anomalies remontées en recette
- [ ] T4.3 Tests de non-régression sur les anciens fichiers `.excalidraw` de Max
- [ ] T4.4 Tests de performance (tableau 10×10, longs textes)
- [ ] T4.5 Recette finale (section 14)

### 8.6 Phase 5 — Déploiement

- [ ] T5.1 Build de production
- [ ] T5.2 Configuration du serveur web sur le VPS (HTTPS, mise en cache)
- [ ] T5.3 Procédure de mise à jour documentée dans le dépôt

---

## 9. Hypothèses

- H1 Max fournit les retours de test visuel (Claude ne peut pas voir l'application s'exécuter sur son PC).
- H2 Le dépôt fonctionne avec Node 22.13+ et pnpm 11 (confirmé en P0 : Node 24.22.1 et pnpm 11.28.12).
- H3 Le rendu du texte se fait sur canvas et l'édition via une surcouche HTML (confirmé en P0).
- H4 Aucune dépendance à un service externe n'est nécessaire en V1.

---

## 10. Risques

| # | Risque | Impact | Parade |
|---|---|---|---|
| R1 | Le texte riche touche le rendu, l'édition et le modèle : zone la plus complexe | Dépassement de délai | Spike T2.3 avant de se lancer ; livraison par sous-étapes testables |
| R2 | Excalifont n'a ni gras ni italique natifs | Gras/italique simulés, rendu moins soigné | Prototype T2.1 validé par Max ; repli possible vers une autre police |
| R3 | Mesure du texte avec gras simulé | Largeurs de ligne incorrectes, débordements | Intégrer l'épaississement dans la mesure (T2.5) |
| R4 | Mesure de texte canvas différente de l'édition HTML | Décalage entre édition et affichage | Une seule source de mise en page (T2.5), tests visuels |
| R5 | Fusion de cellules : cas limites (fusion de fusions, suppression de ligne traversée) | Bugs de données | Tests unitaires dédiés, règles de fusion explicites |
| R6 | Mise à jour du code amont impossible une fois le fork modifié | Pas de nouveautés d'Excalidraw | Accepté (D1) |
| R7 | Claude ne peut pas lancer l'application sur le PC de Max | Cycles de test plus longs | Vérifications automatisées côté Claude, recette ciblée par Max |

---

## 11. Questions ouvertes

| # | Question | Statut |
|---|---|---|
| Q1 | Polices utilisées dans les notes | Réglée (2026-12-17) : Excalifont pour les notes, Nunito pour les sections ; on conserve les deux (D4) |
| Q2 | Workflow (Max installe et lance, Claude modifie les fichiers et vérifie le code) | Validée implicitement (Max a cloné le dépôt) ; à reconfirmer après le premier démarrage |
| Q3 | Dépôt Git | Réglée (2026-12-17) : GitHub créé par Max, public (visibilité à confirmer en Q6) |
| Q4 | Navigateur utilisé | Réglée (2026-12-17) : Chrome (D15) |
| Q5 | Sélection des 10 teintes : valider en P1 sur aperçu (proposition de départ : gris, rouge, rose, violet, indigo, bleu, vert d'eau, vert, jaune, orange). | À valider avant P1 |
| Q6 | Dépôt GitHub public ou privé ? Public : je peux le cloner dans mon environnement pour lancer vérification de types et tests avant de te livrer chaque tâche. Aucun secret n'y figure ; la licence MIT conserve la mention d'origine. | Ouverte |
| Q7 | Workflow Git : je modifie les fichiers dans `D:\Dev_Web\Newcalidraw` ; Max teste sur le port 3002, puis commite et pousse sur `dev` après chaque tâche validée. OK ? | Ouverte |

---

## 12. Backlog V2

- Lien de partage en lecture seule (stockage côté serveur, éventuellement avec la base MariaDB déjà disponible en local, à concevoir).
- Exports PNG, SVG, PDF avec texte riche et tableaux.
- À étudier : recherche dans le texte riche, styles prédéfinis (titre, définition, remarque).

---

## 13. Journal d'avancement

| Date | Tâche | Résultat | Fichiers touchés | À tester par Max |
|---|---|---|---|---|
| 2026-12-16 | Cadrage | Analyse préalable du dépôt et du guide de contribution ; décisions D1 à D12 validées par Max ; création de ce cahier des charges | `CAHIER_DES_CHARGES.md` | Relire le périmètre et répondre aux questions ouvertes |
| 2026-12-17 | T0.1 + début T0.2 | Réponses de Max intégrées (D4 révisée, D13 à D16). Lecture du clone : le dépôt utilise **pnpm 11 et Node ≥ 22.13**, pas yarn/Node 20 ; l'erreur `workspace:*` venait d'un `npm install` (commande de la doc d'intégration, inutile ici). Dossier intact (ni `node_modules` ni `package-lock.json`). Système de polices repéré dans `packages/excalidraw/fonts/` (Excalifont, Nunito présents) | `CAHIER_DES_CHARGES.md` | Installer Node 22.13+, puis `corepack enable`, `pnpm install`, `pnpm start` |
| 2026-12-17 | T0.2 (aplatissement) | Fichiers et dossiers du clone déplacés de `excalidraw\` vers la racine, `.git` compris. Restent dans `excalidraw\` : `examples`, `excalidraw-app`, `packages`, `public`, `scripts` (déplacement refusé : fichiers verrouillés, probablement serveur de dev ou Cursor) et `node_modules` (liens pnpm à réinstaller, non déplaçable). Parasites d'un ancien `yarn` / `npm` déplacés dans `_a_supprimer\` (à supprimer par Max) | dossier du projet | Arrêter le serveur de dev, fermer les terminaux ouverts dans ce dossier, puis me prévenir |
| 2026-12-17 | Phase 0 terminée (T0.2 à T0.5) | Aplatissement terminé, application OK sur le port 3002, Node 24.22.1 / pnpm 11.28.12. Remotes lus : `origin` = `MaximeCode/Newcalidraw`, `upstream` = officiel, branche courante `dev`. Analyse du code consignée en 5.2 et 5.4 : texte à un seul style rendu par `fillText`, édition par `<textarea>`, palette à 5 nuances, filtre de thème sombre à respecter | `CAHIER_DES_CHARGES.md` | Répondre à Q5, Q6, Q7 |

---

## 14. Check-list de recette finale (V1)

- [ ] Palette : 100 couleurs + hexadécimal disponibles pour texte, surlignage, bordures, formes
- [ ] Texte riche : gras, italique, souligné, barré, couleur, surlignage dans un même bloc
- [ ] Listes à puces et numérotées, imbriquées, avec raccourcis Markdown
- [ ] Bordures de texte : couleur, épaisseur, plein/pointillé, coins arrondis
- [ ] Tableaux : création, en-tête, texte riche, lignes/colonnes, redimensionnement, fusion, fond de cellule
- [ ] Police remplacée, gras et italique lisibles
- [ ] Sauvegarde/ouverture `.excalidraw` sans perte, anciens fichiers compris
- [ ] Annuler/rétablir cohérents
- [ ] Application hébergée et accessible sur le VPS
