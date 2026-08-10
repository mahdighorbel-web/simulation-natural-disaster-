# Plan LiDAR HD — état d'implémentation (Phase 2 → 6)

Mapping entre le plan « Adresse → Jumeau numérique 3D réel → Visualisation des
risques → Simulation de catastrophes naturelles » et les fichiers de ce
workspace. Les fichiers `.py` documentent le pipeline backend (à intégrer dans
Typhoon2-Alpha : `app/digital_twin/`), le viewer HTML est la démonstration
fonctionnelle Track A.

---

## Phase 1 — Adresse → footprint (déjà existant, rien à changer)

- `footprint.py` — emprise polygonale réelle (EPSG:2154 → repère local métrique)
- `geometry_builder.py` — bloc `geometry` du contrat (étages, toit, matériaux, ouvertures)
- `collector_agent` — géocodage BAN + BDNB (dans Typhoon2-Alpha)

## Phase 2 — Récupération du nuage de points LiDAR HD ⚙️ NOUVEAU

**Fichier : `digital_twin/lidar_agent.py`**

- `bbox_from_diagnostic(diagnostic, margin_m)` — bbox WGS84 du bâtiment (+5 m) depuis `bien.coordonnees` + emprise réelle
- `discover_copc_tiles(bbox)` — découverte des dalles `.copc.laz` via l'API de téléchargement Géoplateforme (flux Atom RFC 4287, parse XML stdlib)
- `filter_and_crop_laz(path, bbox, classes, max_points, ...)` — ouverture laspy, filtre `classification` (bâtiment=6 + sol=2), recadrage bbox strict, passage en repère local métrique (x=Est, z=Sud, y=hauteur, altitude ramenée au sol)
- `export_pts(points, path)` — écrit le `.pts` (x y z r g b) consommé par le viewer Track A
- `simulate_lidar(diagnostic, density)` — générateur SYNTHÉTIQUE hors-ligne (dev/test sans réseau)

CLI : `python -m digital_twin.lidar_agent --diagnostic ... --export out.pts`
(avec `--laz <fichier>` pour un vrai .laz, `--simulate` pour un nuage synthétique).
Dépendance optionnelle : `laspy[lazrs]` (lire le .laz). stdlib pour le reste.

## Phase 3a — Track A : rendu direct du nuage de points 🖥️ NOUVEAU

**Fichier : `jumeau-lidar-trackA.html`** (viewer three.js autonome, CDN)

- Rendu `THREE.Points` + ShaderMaterial (taille atténuée, couleur par point)
- Source : glisser-déposer un `.pts` réel (sortie de `lidar_agent.py`) **ou** nuage simulé généré depuis le diagnostic (murs par étage, toit 2 pans réel, cheminée, sol)
- Choix du bien (Bourgueil / Bordeaux), pas de moteur physique : les désastres agissent directement sur les vitesses/positions des points

## Phase 4 — Intégration viewer

Le viewer Track A est la preuve de concept de l'intégration : même contrat
`DIAGNOSTICS`, même style UI que la démo procédurale, chargement du nuage en
remplacement de la boîte. Dans Typhoon2-Alpha, le branchement se fait dans
`scene-engine.js` : priorité Track B (mesh .glb) → Track A (point cloud) →
procédural (fallback).

## Phase 5 — Remapping des zones de risque sur la géométrie réelle ⚙️ NOUVEAU

**Dans `jumeau-lidar-trackA.html`** — `assignZones()` : zonage SPATIAL (pas de
facettes, conforme au plan §7 Track A) :

- `y < -0.15` → `sous_sol` (si has_basement) sinon `fondations`
- `y ≤ 0.5` → `fondations` (bande de base)
- `y ≥ eaveH - 0.4` → `toiture`
- sinon → `murs_nord/sud/est/ouest` par cap cardinal depuis le centroïde

Vue risque : chaque point coloré selon le score de sa zone (vert/ambre/rouge).

## Phase 6 — Simulation de catastrophes ⚙️ NOUVEAU

**Dans `jumeau-lidar-trackA.html`** — 4 désastres sur le nuage :

| Désastre | Mécanique |
|---|---|
| 🌪️ Tornade | centre de force mobile, swirl + aspiration des points (état libre → gravité) |
| 🌊 Inondation | plan d'eau à vagues (vertex déformés), niveau animé, flottabilité + courant, teinte bleue puis restauration one-shot |
| ☄️ Météores | sphères qui tombent, impact = flash + souffle radial + cratères au sol |
| 🔥 Incendie | graines sur le toit, propagation par grille spatiale (front BFS, O(voisins)), flamme → carbonisation → chute |

**Contrat : `digital_twin/diagnostic_builder.py`** — `build_disaster_simulation()`
ajoute le bloc `disaster_simulation: { type, intensity, source_data, affected_zones }`
au diagnostic (découplé du score statique, prêt pour un déclenchement à la
demande « simuler une crue 2050 »).

---

## Ordre de build suivi (cf. plan §9)

1. ✅ Phase 2 (lidar_agent.py) — bloquant, terminé
2. ✅ Phase 3a (Track A, viewer) — premier résultat visuel « réel »
3. ✅ Phase 4 (intégration viewer, chemin A)
4. ✅ Phase 5 (remapping zones sur nuage)
5. ⬜ Phase 3b (Track B : reconstruction Open3D + texture BD ORTHO) — à venir
6. ⬜ Phase 4/5 étendues au mesh Track B
7. ⬜ Phase 6 affinée (hauteur d'eau réelle AZI/TRI, RGA, séisme) — le bloc
   `disaster_simulation` et le viewer sont prêts à consommer ces données

## Points ouverts du plan (§11)

- Couverture LiDAR HD à vérifier sur les adresses cibles (quasi complète 2025-2026)
- Stratégie de cache par adresse (Track B coûteux) : recommandé cache disque
- Mapillary pour les façades : à vérifier par zone
- Sismicité : décider selon la répartition réelle des adresses
