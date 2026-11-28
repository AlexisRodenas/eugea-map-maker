# Eugéa

**Map editor for tabletop RPGs, with direct export to Foundry VTT · Éditeur de cartes de JDR avec export direct vers Foundry VTT**

**[▶ Open Eugéa in your browser / Ouvrir Eugéa dans le navigateur](https://alexisrodenas.github.io/eugea-map-maker/)**

![Generated village](docs/village.jpg)

| Dungeon · Donjon | Forest · Forêt | Cave, lighting preview · Grotte, aperçu de l'éclairage |
| --- | --- | --- |
| ![Donjon](docs/donjon.jpg) | ![Forêt](docs/foret.jpg) | ![Grotte](docs/grotte.jpg) |

🇬🇧 [English](#english) · 🇫🇷 [Français](#français)

---

## English

**Map editor for tabletop role-playing games**: battle maps (dungeons, caves, mazes, forests, villages, multi-floor taverns), city plans and world maps, with a **direct export to Foundry VTT** where everything is already set up: walls, doors, ramparts, lights, every object as a tile, roofs, levels, linked stairs and passages, day or night.

Fast even on large maps, entirely in the browser, no account and no server. Written in **TypeScript** with the Canvas API, built with Vite into a single HTML file. The interface is in French.

### Using Eugéa

- **Online**: [alexisrodenas.github.io/eugea-map-maker](https://alexisrodenas.github.io/eugea-map-maker/).
- **Offline**: download `eugea.html` from the latest [Release](https://github.com/AlexisRodenas/eugea-map-maker/releases/latest) and open it in your browser. One file, nothing to install.
- **From source** (Windows): double-click `Lancer.bat`, or `npm install` then `npm run dev`.

Work is **saved automatically** in the browser. `Ctrl+S` downloads a `.eugea.json` file, to reopen with the Open button or by drag and drop. Custom images used on the map are included in that file.

### Features

**Drawing**
- Rooms (rectangle / ellipse), brush, eraser, fill: walls are created automatically around the floor.
- Partitions, normal / locked / **secret** doors, windows, portcullises.
- Straight, rounded or **organic** walls (natural caves).
- Floors: flagstone, planks, tiles, carpet, dirt, grass, rock, water, deep water, lava, chasm.
- **Outdoor terrain** under buildings: grass, undergrowth, field, path, cobblestones, sand, mud, scree, snow, rivers… without walls or hatching.
- More than 60 vector objects (furniture, stairs, altars, trees, firs, carts, stalls, bridges, tents, lanterns, fortified gates…), sharp at any resolution, with drop shadows.
- **Scatter brush**: drag to sow objects at random (varied size and rotation): mixed forest, undergrowth, scree, marsh, one specific object or your own images.
- Lights with a **live preview**: shadows cast by walls, doors and pillars, as in Foundry.
- Labels and automatic room numbering.
- **Floors**: as many levels as needed (basements, upper floors) on the same grid, with the level below shown in transparency to line up stairs and walls.

**Ramparts** (tool `M`): crenellated stone walls or log palisades, drawn point by point, with towers at the corners. `Shift` + click on a rampart opens a gate. In Foundry, ramparts become walls and gates become real doors. The village generator can surround the village with a wall, with a gate on each road.

**Passages between floors** (tool `J`): one click at the start, one at the end, on the same floor or another (trapdoor to the cellar, ladder, tunnel, portal…). Stairs, ladders and trapdoors are linked to the next floor automatically. In Foundry (v12+), a token entering the area is teleported to the other end.

**Roofs**: thatch, tiles, slate, shingles, awnings, canopies. Drag a rectangle to place a roof, or click "Cover every building". Any object (tree, bridge, image…) can become a roof too. In Foundry, roofs are drawn above tokens and fade when a token walks under them. The `K` key lets you see through them to work on the inside.

**Your images** (*Objects → My images* tab): connect a folder of images (PNG, WebP, SVG…, for example an asset pack), with search and subfolders, or drop images straight onto the map. An image can also **replace the drawing of a built-in object** (your trees instead of Eugéa's, your chests…), including in generated maps, with several variants picked at random. In Foundry they become tiles using the original file, with no loss of quality. If the folder is already in Foundry's data, give its path (*In Foundry*) and the export reuses the files instead of copying them.

**Trees**: a trunk and a canopy. In Foundry, the canopy is drawn above tokens and fades when a token walks under it; the `K` key shows the trunks in the editor.

**GM info**: secret doors, traps, numbers and "GM" texts do not appear in the players' image (`P` key to preview).

**Styles**: 10 themes (Parchment, Ink & paper, Dark stone, Cavern, Blueprint, Outdoors, Sylvan ruins, Glacier, Infernal forge, Neon), every colour customisable, wall effects (hatching, shadow) that can be turned off, object shadows and vignette.

**Random generators** (`Ctrl+G`), with live preview and reproducible seed:
- **Dungeon**: scattered or compact rooms, corridors, loops, doors, round / cross-shaped / pillared rooms, water. A mood (crypt, fortress, temple, lair) decides the furniture of each room.
- **Multi-level dungeon**: basements linked by stairs placed at the same spot.
- **Cave**: cellular automaton, tunnels, water and lava, stalagmites, glowing crystals.
- **Maze**: thick or thin walls, rooms, adjustable dead ends, treasure and traps.
- **Forest**: winding path and forks, stream with a bridge, clearing with a camp, ruins, winter version, tree tops as roofs.
- **Village / town**: streets, central square with a well or fountain, houses, tavern, smithy, shops, chapel, barns, **realistically furnished buildings** (tavern with counter, stools, fireplace, kitchen, storeroom and bedrooms upstairs; houses with common room, bedrooms and upper floor; smithy with forge and anvil…), surroundings (vegetable gardens, logs, troughs, signs, graveyard), **roofs**, fenced fields, river and bridges, lanterns, **town wall** (palisade or stone wall); paved streets and stalls in town mode.
- **City plan** (1 square = 5 m): large fortified city in districts, town or rural market town; streets, market square, cathedral, castle, ramparts and gates, river and bridges, surrounding countryside, district names.
- **World** (1 square = 5 km): continent, archipelago or inland; coasts, rivers, mountains and forests as pictograms, cities linked by roads, named seas and mountains, compass rose.

![Generator](docs/generateur.jpg)

### Export to Foundry VTT

| Format | Content |
| --- | --- |
| **Foundry VTT** (`.foundry.json`) | One file, everything set up on import: images of each level, walls, doors, windows, ramparts, lights, **every object as a tile** (furniture, trees as trunk + canopy, roofs), floors, **linked stairs and passages**, GM notes as hidden drawings, **day or night**. Imported with the **[Eugéa Importer](https://github.com/AlexisRodenas/eugea-importer)** module. |
| **Universal VTT** (`.dd2vtt`) | For the *Universal Battlemap Importer* module and other compatible VTTs. One file per level. |
| **Image** (WebP / PNG / JPEG) | Printing, Roll20, Owlbear, Discord… Player or GM version, with or without roofs. |
| **Scene JSON + images** (`.zip`) | No module needed: unzip into `Data/`, then *Import Data* on a scene. Pick the Foundry version (V14 and later, or v11 to v13). |

**Floors in Foundry**: on Foundry **V14**, a multi-floor map becomes a single scene with **native levels**, and stairs are linked by "Change Level" regions. On V11 to V13, or if you choose so in the module settings, each floor becomes a scene, grouped in a folder and reachable from the navigation bar.

**Transitions**: passages and stairs become teleport regions ("Teleport Token" behaviour, across scenes if needed) from Foundry v12. On v11, which has no regions, they are shown to the GM as hidden drawings.

#### Installing the Eugéa Importer module

The module has its own repository: **[AlexisRodenas/eugea-importer](https://github.com/AlexisRodenas/eugea-importer)**.

1. In Foundry: *Add-on Modules → Install Module*.
2. Paste this manifest URL, then *Install*:
   ```
   https://github.com/AlexisRodenas/eugea-importer/releases/latest/download/module.json
   ```
3. Enable **Eugéa Importer** in your world.
4. **Scenes** tab → **Import an Eugéa map** → pick the `.foundry.json` file.

### Shortcuts

| Key | Action |
| --- | --- |
| `V` `R` `B` `E` `F` `N` `W` `D` `M` `O` `L` `T` `J` `H` | Select, Room, Brush, Eraser, Fill, Terrain, Wall, Door, Rampart, Objects, Light, Text, Passage, Hand |
| Wheel / middle click / Space | Zoom / pan |
| Right click | Erase (room, brush, terrain, door, object, light) |
| `Q` or `Shift`+wheel | Rotate the object |
| `Alt` | Free placement (off grid) |
| `[` `]` | Brush size |
| `Alt`+wheel | Scatter brush radius |
| `Shift`+click on a rampart | Open a gate (Rampart tool) |
| `Page ↑` / `Page ↓` | Upper / lower level |
| `G` / `P` / `I` / `K` / `0` | Grid / player view / lighting preview / see through roofs / fit view |
| `Ctrl+Z` `Ctrl+Y` `Ctrl+S` `Ctrl+G` `Ctrl+E` | Undo, redo, save, generate, export |

### Development

```
npm install
npm run dev      # development server
npm run check    # TypeScript check
npm run build    # standalone dist/index.html (a single file)
```

Code in `src/`: `model.ts` (map, levels, passages), `geometry.ts` (outlines, smoothing, hatching), `render.ts` (Canvas rendering), `lighting.ts` (visibility), `props.ts` (objects and roofs), `ramparts.ts` (ramparts), `assets.ts` (custom images), `generators/` (dungeon, cave, maze, forest, village), `export.ts` (Foundry, Universal VTT, image), `app.ts`, `tools.ts` and `tools-extra.ts` (interface).

What's new in each version is in the [changelog](CHANGELOG.md) (in French). Contributions are welcome: open an [issue](https://github.com/AlexisRodenas/eugea-map-maker/issues) to report a bug or suggest an idea.

---

## Français

**Éditeur de cartes pour le jeu de rôle** : cartes de combat (donjons, grottes, labyrinthes, forêts, villages, tavernes sur plusieurs étages), plans de ville et cartes du monde, avec un **export direct vers Foundry VTT** où tout est déjà posé : murs, portes, remparts, lumières, chaque objet en tuile, toits, niveaux, escaliers et passages reliés, jour ou nuit.

Rapide même sur de grandes cartes, entièrement dans le navigateur, sans compte ni serveur. Écrit en **TypeScript** avec l'API Canvas, compilé avec Vite en un seul fichier HTML.

### Utiliser Eugéa

- **En ligne** : [alexisrodenas.github.io/eugea-map-maker](https://alexisrodenas.github.io/eugea-map-maker/).
- **Hors-ligne** : téléchargez `eugea.html` dans la dernière [Release](https://github.com/AlexisRodenas/eugea-map-maker/releases/latest) et ouvrez-le dans votre navigateur. Un seul fichier, rien à installer.
- **Depuis les sources** (Windows) : double-cliquez sur `Lancer.bat`, ou `npm install` puis `npm run dev`.

Le travail est **sauvegardé automatiquement** dans le navigateur. `Ctrl+S` télécharge un fichier `.eugea.json`, à rouvrir avec le bouton Ouvrir ou par glisser-déposer. Les images personnelles utilisées sur la carte sont incluses dans ce fichier.

### Fonctionnalités

**Dessin**
- Salles (rectangle / ellipse), pinceau, gomme, remplissage : les murs se créent automatiquement autour du sol.
- Cloisons, portes normales / verrouillées / **secrètes**, fenêtres, herses.
- Murs droits, arrondis ou **organiques** (grottes naturelles).
- Sols : dalle, plancher, carrelage, tapis, terre, herbe, roche, eau, eau profonde, lave, gouffre.
- **Terrain extérieur** sous les bâtiments : herbe, sous-bois, champ, chemin, pavés, sable, boue, rocaille, neige, rivières… sans murs ni hachures.
- Plus de 60 objets vectoriels (mobilier, escaliers, autels, arbres, sapins, charrettes, étals, ponts, tentes, lanternes, portes fortifiées…), nets à toute résolution, avec ombres portées.
- **Pinceau de dispersion** : glissez pour semer des objets au hasard (taille et orientation variées) : forêt mixte, sous-bois, rocaille, marais, un objet précis ou vos propres images.
- Lumières avec **aperçu dynamique** : ombres projetées par les murs, portes et colonnes, comme dans Foundry.
- Textes et numérotation automatique des salles.
- **Étages** : autant de niveaux que nécessaire (sous-sols, étages), sur la même grille, avec le niveau inférieur affiché en transparence pour aligner escaliers et murs.

**Remparts** (outil `M`) : murailles de pierre crénelées ou palissades de rondins, tracées sommet par sommet, avec tours aux angles. `Maj` + clic sur un rempart y perce une porte (porte fortifiée ou portail). Dans Foundry, les remparts deviennent des murs et les portes de vraies portes. Le générateur de village peut entourer le bourg d'une enceinte, avec une porte sur chaque route.

**Passages entre étages** (outil `J`) : un clic au départ, un clic à l'arrivée, sur le même étage ou un autre (trappe vers la cave, échelle, tunnel, portail…). Les escaliers, échelles et trappes sont reliés tout seuls à l'étage voisin. Dans Foundry (v12 et plus), un jeton qui entre dans la zone est téléporté à l'autre bout.

**Toits** : chaume, tuiles, ardoise, bardeaux, auvents, frondaisons. Un toit se pose en glissant un rectangle, ou d'un clic sur « Couvrir chaque bâtiment ». N'importe quel objet (arbre, pont, image…) peut aussi devenir un toit. Dans Foundry, les toits passent au-dessus des jetons et s'effacent quand un jeton entre dessous. La touche `K` permet de voir à travers pour travailler l'intérieur.

**Vos images** (onglet *Objets → Mes images*) : connectez un dossier d'images (PNG, WebP, SVG… par exemple un pack d'assets), avec recherche et sous-dossiers, ou glissez des images directement sur la carte. Une image peut aussi **remplacer le dessin d'un objet intégré** (vos arbres à la place des arbres d'Eugéa, vos coffres…), y compris dans les cartes générées, avec plusieurs variantes tirées au hasard. Dans Foundry, elles deviennent des tuiles avec le fichier d'origine, sans perte de qualité. Si le dossier est déjà dans les données de Foundry, indiquez son chemin (*Dans Foundry*) : l'export réutilise les fichiers au lieu de les recopier.

**Arbres** : un tronc et un feuillage. Dans Foundry, le feuillage passe au-dessus des jetons et s'efface quand un jeton passe dessous ; la touche `K` montre les troncs dans l'éditeur.

**Infos MJ** : portes secrètes, pièges, numéros et textes « MJ » n'apparaissent pas dans l'image des joueurs (touche `P` pour prévisualiser).

**Styles** : 10 thèmes (Parchemin, Encre & papier, Pierre sombre, Caverne, Plan d'architecte, Plein air, Ruines sylvestres, Glacier, Forge infernale, Néon), toutes les couleurs personnalisables, effets autour des murs (hachures, ombre) désactivables, ombres des objets et vignette.

**Générateurs aléatoires** (`Ctrl+G`), avec aperçu en direct et graine reproductible :
- **Donjon** : salles dispersées ou compactes, couloirs, boucles, portes, salles rondes / en croix / à colonnes, eau. Une ambiance (crypte, forteresse, temple, repaire) décide du mobilier de chaque salle.
- **Donjon sur plusieurs niveaux** : sous-sols reliés par des escaliers placés au même endroit.
- **Grotte** : automate cellulaire, tunnels, eau et lave, stalagmites, cristaux lumineux.
- **Labyrinthe** : murs pleins ou fins, salles, culs-de-sac réglables, trésors et pièges.
- **Forêt** : sentier sinueux et embranchements, ruisseau avec pont, clairière avec campement, ruines, version hivernale, cimes des arbres en toits.
- **Village / ville** : rues, place centrale avec puits ou fontaine, maisons, taverne, forge, échoppes, chapelle, granges, **bâtiments aménagés de façon réaliste** (taverne avec comptoir, tabourets, cheminée, cuisine, réserve et chambres à l'étage ; maisons avec salle commune, chambres et étage ; forge avec foyer et enclume…), abords (potagers, bûches, abreuvoirs, enseignes, cimetière), **toits**, champs clôturés, rivière et ponts, lanternes, **enceinte** (palissade ou muraille) ; rues pavées et étals en mode ville.
- **Plan de ville** (1 case = 5 m) : grande cité fortifiée en quartiers, ville ou bourg rural ; rues, place du marché, cathédrale, château, remparts et portes, rivière et ponts, campagne alentour, noms des quartiers.
- **Monde** (1 case = 5 km) : continent, archipel ou terres intérieures ; côtes, rivières, montagnes et forêts en pictogrammes, villes reliées par des routes, mers et montagnes nommées, rose des vents.

### Export vers Foundry VTT

| Format | Contenu |
| --- | --- |
| **Foundry VTT** (`.foundry.json`) | Un seul fichier, tout est posé à l'import : images de chaque niveau, murs, portes, fenêtres, remparts, lumières, **chaque objet en tuile** (meubles, arbres en tronc + feuillage, toits), étages, **escaliers et passages reliés**, notes MJ en dessins cachés, **jour ou nuit**. S'importe avec le module **[Eugéa Importer](https://github.com/AlexisRodenas/eugea-importer)**. |
| **Universal VTT** (`.dd2vtt`) | Pour le module *Universal Battlemap Importer* et les autres VTT compatibles. Un fichier par niveau. |
| **Image** (WebP / PNG / JPEG) | Impression, Roll20, Owlbear, Discord… Version joueurs ou MJ, avec ou sans les toits. |
| **Scènes JSON + images** (`.zip`) | Sans module : à décompresser dans `Data/`, puis *Importer des données* sur une scène. Choisissez la version de Foundry (V14 et plus, ou v11 à v13). |

**Étages dans Foundry** : sur Foundry **V14**, une carte à plusieurs étages devient une seule scène avec des **niveaux natifs**, et les escaliers sont reliés par des zones « Changer de niveau ». Sur V11 à V13, ou si vous le choisissez dans les réglages du module, chaque étage devient une scène, regroupées dans un dossier et accessibles depuis la barre de navigation.

**Transitions** : les passages et les escaliers deviennent des zones de téléportation (comportement « Téléporter le jeton », d'une scène à l'autre si besoin) à partir de Foundry v12. Sur v11, qui n'a pas de zones, ils sont signalés au MJ par des dessins cachés.

#### Installer le module Eugéa Importer

Le module a son propre dépôt : **[AlexisRodenas/eugea-importer](https://github.com/AlexisRodenas/eugea-importer)**.

1. Dans Foundry : *Modules complémentaires → Installer un module*.
2. Collez ce lien de manifeste, puis *Installer* :
   ```
   https://github.com/AlexisRodenas/eugea-importer/releases/latest/download/module.json
   ```
3. Activez **Eugéa Importer** dans votre monde.
4. Onglet **Scènes** → **Importer une carte Eugéa** → choisissez le fichier `.foundry.json`.

### Raccourcis

| Touche | Action |
| --- | --- |
| `V` `R` `B` `E` `F` `N` `W` `D` `M` `O` `L` `T` `J` `H` | Sélection, Salle, Pinceau, Gomme, Remplissage, Terrain, Mur, Porte, Rempart, Objets, Lumière, Texte, Passage, Main |
| Molette / clic molette / Espace | Zoom / déplacer la vue |
| Clic droit | Effacer (salle, pinceau, terrain, porte, objet, lumière) |
| `Q` ou `Maj`+molette | Pivoter l'objet |
| `Alt` | Placement libre (hors grille) |
| `[` `]` | Taille du pinceau |
| `Alt`+molette | Rayon du pinceau de dispersion |
| `Maj`+clic sur un rempart | Percer une porte (outil Rempart) |
| `Page ↑` / `Page ↓` | Niveau supérieur / inférieur |
| `G` / `P` / `I` / `K` / `0` | Grille / vue joueurs / aperçu de l'éclairage / voir à travers les toits / recadrer |
| `Ctrl+Z` `Ctrl+Y` `Ctrl+S` `Ctrl+G` `Ctrl+E` | Annuler, rétablir, enregistrer, générer, exporter |

### Développement

```
npm install
npm run dev      # serveur de développement
npm run check    # vérification TypeScript
npm run build    # dist/index.html autonome (un seul fichier)
```

Code dans `src/` : `model.ts` (carte, niveaux, passages), `geometry.ts` (contours, lissage, hachures), `render.ts` (rendu Canvas), `lighting.ts` (visibilité), `props.ts` (objets et toits), `ramparts.ts` (remparts), `assets.ts` (images personnelles), `generators/` (donjon, grotte, labyrinthe, forêt, village), `export.ts` (Foundry, Universal VTT, image), `app.ts`, `tools.ts` et `tools-extra.ts` (interface).

Les nouveautés de chaque version sont dans le [journal des modifications](CHANGELOG.md). Les contributions sont les bienvenues : ouvrez une [issue](https://github.com/AlexisRodenas/eugea-map-maker/issues) pour signaler un bug ou proposer une idée.

## License · Licence

[MIT](LICENSE)
