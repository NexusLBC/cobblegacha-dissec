# Audit méga skins — Cobblegacha (analyse sans correction)

## 1. Résumé exécutif

- Le dépôt audité **ne contient pas un pack serveur complet**, mais l’artefact d’un seul mod Fabric : `cobbledgacha` v2.1.1 (`fabric.mod.json` + classes + assets + datapack interne).  
- Aucune trace de système de méga-évolution (Mega Showdown, CobblemonMegas, Genesis Forms, etc.) n’est présente dans ce dépôt : pas de namespaces dédiés, pas de classes, pas de configs, pas d’assets de formes méga, pas de `resolver`/`poser` Pokémon.  
- Les seules occurrences textuelles de `mega` sont des faux positifs (`yanmega`, `meganium`) et **pas** des formes méga.  
- La chaîne de rendu méga (état méga -> forme/aspect -> resolver -> modèle/texture) **n’est pas implémentée ici** : ce mod délègue la création Pokémon à Cobblemon (`PokemonProperties` / `PokemonSpawnDetail`) sans logique graphique spécifique.  
- Cause la plus forte, sur la base de ce dépôt uniquement : **le problème de skin méga est externe à ce repo** (mod méga absent/incomplet côté client, resource pack méga non distribué, ou collision d’overrides dans un autre repo/pack non fourni ici).

---

## 2. Système de méga détecté

### 2.1 Ce que contient réellement ce dépôt

Le dépôt contient uniquement :

- un mod Fabric `cobbledgacha` (`fabric.mod.json`),
- ses classes compilées (`com/hisroyalty/cobbledgacha/**`),
- ses assets (`assets/cobbledgacha/**`),
- ses données spawn/config (`data/cobbledgacha/**`).

Il n’y a pas de dossier racine `mods/`, `config/`, `resourcepacks/`, `datapacks/`, `kubejs/`, `scripts/`, `patchouli/` dans ce dépôt.

### 2.2 Détection de mods/addons méga

Recherche ciblée (mots-clés : `mega`, `mega-x`, `mega-y`, `megastone`, `keystone`, `resolver`, `aspect`, `primal`, `species_additions`, `pokemonmodels`, `poser`, etc.) :

- **Aucun fichier de mod/addon méga identifié**.
- Aucun namespace type `megashowdown`, `cobblemonmegas`, `genesisforms`, `allthemons`.
- Aucune dépendance Fabric explicite à Cobblemon ou à un addon méga dans `fabric.mod.json`.

### 2.3 Dépendances observables

`fabric.mod.json` ne déclare que :

- `fabricloader`, `fabric-api`, `minecraft`, `java`.

Donc, dans ce dépôt, la présence de Cobblemon est implicite côté runtime (imports dans classes), mais pas verrouillée en dépendance Fabric dans le manifest.

---

## 3. Inventaire des fichiers et assets liés aux mégas

## 3.1 Fichiers explicitement liés aux mégas

Aucun.

## 3.2 Occurrences de termes “mega*”

Occurences détectées :

- `data/cobbledgacha/spawn_pool_files/sinnoh/yanmega.json` -> espèce `yanmega` (nom Pokémon, pas méga forme).  
- `data/cobbledgacha/spawn_pool_files/johto/johto/meganium.json` -> espèce `meganium` (nom Pokémon, pas méga forme).  

Aucune entrée `mega`, `mega-x`, `mega-y`, `primal`, `megastone`, `keystone`.

## 3.3 Références Charizard / Mewtwo

- `charizard` présent uniquement dans un spawn custom : `data/cobbledgacha/spawn_pool_files/kanto/charizard.json` avec `"species": "charizard"`.
- `mewtwo` : aucune occurrence détectée.

## 3.4 Assets visuels présents dans le dépôt

Assets présents uniquement pour le mod gacha (`assets/cobbledgacha/**`) :

- modèles bloc/item gacha,
- textures gacha,
- géométries/animations geckolib gacha,
- lang files.

Aucun asset Pokémon (pas de modèles/skins Charizard/Mewtwo, pas de formes méga).

---

## 4. Chaîne technique complète : état méga -> forme/aspect -> modèle/texture

> Objectif ici : prouver ce qui est implémenté **dans ce repo**, et où la chaîne méga est absente.

## 4.1 Étape A — Donnée “Pokémon à créer”

Deux chemins de génération dans `CobblemonGacha` :

1. **Spawn pool Cobblemon monde** (`useCobblemonWorldSpawns`) : prend des `PokemonSpawnDetail` depuis `CobblemonSpawnPools.WORLD_SPAWN_POOL` et crée via `PokemonProperties.create(...)`.
2. **Spawn pool custom gacha** (`useGachaSpawns`) : lit des entrées JSON `GachaSpawnEntry` puis crée le Pokémon.

### Ce que contient `GachaSpawnEntry`

Champs codec :

- `species` (String),
- `bucket`, `weight`, `minLevel`, `maxLevel`, `biomes`.

Dans `create(...)`, la string `species` est découpée puis chaque token `key=value` est appliqué via les utilitaires `PokemonProperties` (donc support générique de propriétés Cobblemon).

**Important :** aucune logique spécifique `mega`, `mega-x`, `mega-y` n’est codée ici.

## 4.2 Étape B — Forme interne / aspect

Dans ce dépôt :

- aucune définition de formes méga,
- aucun resolver d’aspect Pokémon,
- aucun fichier `species_additions`, `pokemonmodels`, `posers`.

Le mod gacha délègue à Cobblemon et aux data/assets disponibles au runtime.

## 4.3 Étape C — Résolution modèle/texture finale

Aucun code de rendu Pokémon dans ce dépôt.

Le seul renderer custom est pour les machines gacha (`GachaMachineModel`, `GachaMachineRenderer`) avec chemins texture du type :

- `textures/block/gacha_machine_%d.png`,
- `animations/gacha_machine_%d.animation.json`.

Donc la résolution visuelle des Pokémon méga ne peut pas “casser” dans ce code, car elle n’y existe pas.

## 4.4 Où la chaîne peut casser (hors dépôt)

Le problème “méga actif mais skin normal” peut casser dans les couches non présentes ici :

1. Mod méga qui bascule état/forme sans injecter l’aspect visuel attendu.
2. Resource pack client méga absent/non activé/non distribué.
3. Resolver d’aspect moddé qui ne reconnaît que `mega` mais pas `mega-x`/`mega-y`.
4. Override datapack/resourcepack d’un autre pack qui remplace les species/models sans variantes méga.

---

## 5. Cas spéciaux Mega X / Mega Y

## 5.1 Charizard Mega X / Y

Constat dans le repo :

- présence d’un spawn `charizard` normal uniquement,
- aucune occurrence `mega-x`, `mega-y`, `charizard x`, `charizard y`,
- aucun asset/model/texture associé.

## 5.2 Mewtwo Mega X / Y

Constat dans le repo :

- aucune occurrence `mewtwo`,
- aucune occurrence `mega-x` / `mega-y`,
- aucun asset/model/texture associé.

## 5.3 Support `mega` vs `mega-x`/`mega-y`

Ce dépôt ne contient **aucun** système méga. Il est donc impossible de conclure à un support interne `mega` seulement vs `mega-x`/`mega-y` : la logique est absente ici.

---

## 6. Conflits / overrides détectés

## 6.1 Override présent dans ce mod (mais pas lié aux skins)

`GachaSpawnPoolReloadListenerFabric` gère un mécanisme d’override datapack :

- fichier spécial `spawn_pool_files/_override.json`,
- si présent, filtrage des ressources non-`file/` (priorité override),
- chargement des JSON `spawn_pool_files/*.json` du namespace `cobbledgacha`.

Ce mécanisme impacte les **spawns gacha**, pas le rendu des modèles Pokémon.

## 6.2 Collisions potentielles méga

Impossible à auditer dans ce repo :

- pas de packs multiples,
- pas d’assets Pokémon à comparer,
- pas de second namespace méga.

Conclusion : aucune collision méga prouvable à partir de ce dépôt seul.

---

## 7. Vérification resource pack client / distribution

Aucune trace trouvée de :

- `server.properties` avec `resource-pack=...`,
- dossier `resourcepacks/` serveur,
- zip de pack méga,
- doc d’installation client,
- config de distribution automatique.

Le seul `pack.mcmeta` présent décrit le contenu du mod `cobbledgacha`, pas un pack méga dédié.

Conclusion : ce dépôt ne permet pas de vérifier la distribution client des assets méga.

---

## 8. Tableau des Pokémon méga trouvés et état des assets

| Pokémon/cible | Référence trouvée | Forme méga trouvée | Aspect méga trouvé | Modèle/texture méga trouvé | Namespace | Statut |
|---|---|---|---|---|---|---|
| Charizard | `spawn_pool_files/kanto/charizard.json` | Non | Non | Non | `cobbledgacha` (spawn data uniquement) | Spawn normal seulement |
| Mewtwo | Aucune | Non | Non | Non | N/A | Absent du dépôt |
| Mega X/Y (générique) | Aucune occurrence `mega-x`/`mega-y` | Non | Non | Non | N/A | Non implémenté dans ce repo |
| Primal | Aucune occurrence | Non | Non | Non | N/A | Non implémenté dans ce repo |

---

## 9. Cause probable la plus forte

## Cause probable la plus forte

Le dépôt audité ne contient **pas** le système méga ni les assets visuels Pokémon méga. Le bug “méga évolution OK mais skin normal” est donc très probablement situé dans l’environnement runtime externe à ce repo (mod méga, data pack espèces/formes, resource pack client, ou ordre de priorité des packs côté serveur/client).

### Classement des hypothèses

- **Très probable** : assets/modèle/texture méga absents côté client (pack non fourni/non activé/non poussé).  
- **Très probable** : addon méga (hors repo) applique l’état gameplay mais pas l’aspect exploité par son resolver visuel.  
- **Probable** : conflit d’overrides entre plusieurs datapacks/resourcepacks non présents dans ce dépôt.  
- **Possible** : incompatibilité de versions Cobblemon <-> addon méga (resolver/aspects renommés).  
- **Peu probable** : bug dans ce repo `cobbledgacha` (aucun code de rendu Pokémon méga ici).

---

## 10. Plan de correction minimal recommandé

> Sans corriger ici (audit only), plus petite zone à inspecter dans le prochain patch global serveur :

1. **Inventaire runtime complet** : liste réelle de `mods/` côté serveur et côté client (versions exactes), surtout addons mégas/forms.  
2. **Extraction des assets méga** du mod/addon méga : vérifier existence des modèles/textures pour Charizard X/Y et Mewtwo X/Y.  
3. **Audit resolver/aspects** dans ces mods : confirmer les clés attendues (`mega`, `mega-x`, `mega-y` ou autres).  
4. **Audit des overrides** : comparer packs prioritaires (serveur + client) qui redéfinissent species/models/resolvers.  
5. **Distribution pack client** : vérifier `server.properties` + checksum pack + acceptance client.  
6. **Test dirigé** : forcer une méga connue (Charizard X) avec logs debug resolver pour confirmer la valeur d’aspect lue vs modèle résolu.

---

## Annexes — preuves brutes importantes

### A. Mod identifié

- `fabric.mod.json` -> id `cobbledgacha`, version `2.1.1`, dépendances Fabric/Minecraft/Java uniquement.

### B. Entrées spawn illustratives

- `data/cobbledgacha/spawn_pool_files/kanto/charizard.json` -> `"species": "charizard"`.
- `data/cobbledgacha/spawn_pool_files/paldea/dudunsparce_landsnake_form_three_segment.json` -> exemple de propriété de forme (`landsnake_form=three-segment`) gérée via la string `species`.

### C. Preuve d’absence méga

- Recherches globales : aucune occurrence de `mega-x`, `mega-y`, `megastone`, `keystone`, `primal`, `species_additions`, `pokemonmodels`, `poser`.

### D. JAR inspecté

- JAR présent : `cobbledgacha-fabric-1.21.1-2.1.1.jar` (contenu aligné avec les fichiers extraits).
- Inspection de classes : aucune classe de rendu Pokémon méga, aucune classe resolver/aspect méga.
