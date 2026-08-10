# typhoon-dt — Éléments du jumeau numérique (copie depuis Typhoon2-Alpha)

Copie des éléments qui participent à la création du **jumeau numérique d'un bien**
depuis son adresse, dans le projet `Typhoon2-Alpha` (`sumer camp/Typhoon2-Alpha`).

## Chaîne de création du jumeau numérique

```
Adresse ──► collector_agent (BDNB, Géorisques, IGN, Open-Meteo, CATNAT)
            │
            ▼
        geometry_builder.py   ──► bloc `geometry` du contrat (footprint, étages,
            │                        toit, matériaux, ouvertures, porte)
            ▼
        diagnostic_builder.py ──► contrat complet (geometry + zones de risque
            │                        + projection_2050)
            ▼
        gltf_builder.py       ──► .glb PBR (emprise réelle extrudée, toit en
                                      pente, fenêtres DPE, textures matériaux)
```

## Fichiers copiés

| Fichier | Rôle |
|---|---|
| `footprint.py` | Emprise au sol RÉELLE depuis le polygone BDNB `geom_groupe` (EPSG:2154 → repère local métrique x=Est/z=Sud, simplification, classification de forme L/T/U/croix, rectangularité, orientation de façade rue pour la porte) |
| `geometry_builder.py` | Traduit l'enregistrement BDNB en bloc `geometry` du contrat (étages, hauteur sous plafond, matériaux normalisés, toit + pente selon matériau, ouvertures DPE, entrée rue) |
| `diagnostic_builder.py` | Assemble le contrat de diagnostic complet (geometry + zones + projection 2050) |
| `gltf_builder.py` | Générateur glTF 2.0 (.glb) pur Python — modèle PBR : murs/étages/toit/planchers/fenêtres/porte, couleurs & textures selon les matériaux BDNB |
| `house_geometry.py` | Schéma Pydantic du bloc `geometry` (contrat consommé par la scène 3D) |
| `textures/` | Textures PBR embarquées dans le .glb (murs brique/pierre/meulière/parpaing/béton/bois, toits tuiles/ardoises/zinc/béton, sol, plancher, porte) |
| `bourgueil_37031_diagnostic.json` | Diagnostic réel — 26 Rue Victor Hugo, 37140 Bourgueil (maison 1850, meulière, ardoises 42°, 2 étages, emprise irrégulière 154 m²) |
| `exemple_diagnostic.json` | Exemple 12 rue des Lilas, Bordeaux (parpaing, tuiles, garage, jardin) |

## Modèle physique PBR pour la simulation

`maison-desastres-jumeau.html` (à la racine du workspace) lit le bloc `geometry`
de ces diagnostics et construit le bien **réel** :

- emprise polygonale exacte extrudée (pas une boîte) en blocs physiques cannon-es,
- matériaux PBR issus des slugs BDNB (meulière / ardoises / parpaing / tuiles…),
  avec chargement fail-soft des textures de `typhoon-dt/textures/`,
- toit à deux pans avec pente réelle (`pente_toit_deg`), faîtage aligné sur l'axe
  dominant des façades,
- étages réels (`floors_count`, `hauteur_sous_plafond_m`), cave/sous-sol
  (`has_basement`), porte sur la façade rue (`entree_facade`),
- fenêtres sur les façades vitrées DPE (`ouvertures` — aucune si non disponible),
- vue « zones de risque » colorant chaque partie selon son score (fondations,
  murs nord/sud/est/ouest, toiture, sous-sol),
- puis les 4 désastres : tornade, inondation, météores, incendie.

> Nota : les fichiers `.py` ne tournent pas ici (il faut le backend FastAPI +
> BDNB/Géorisques), ils documentent le pipeline. Le diagnostic JSON embarqué dans
> le HTML est la sortie réelle du pipeline, utilisée pour la simulation.
