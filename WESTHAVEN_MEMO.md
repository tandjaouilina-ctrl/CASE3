# Westhaven Centre for Scientific Reproducibility
## Note de réanalyse — ASTER | CASE 3

Nous avons analysé le lot d’images simulées du CCR. Les valeurs ci-dessous sont les estimations obtenues avant l’export du tableau partagé ; Westhaven a réanalysé les mêmes images sans refaire d’expérience.

### Immunohistochimie (EpCAM)
Méthode : DAB après déconvolution H-DAB, intervalle 0–150 pour les contrôles, 0–75 pour les champs traités. Mesure sur l’image entière, en pourcentage de surface sélectionnée.

| Condition | Moyenne des 3 champs (%) |
|---|---:|
| Négatif | 0.00 |
| Positif non traité | 55.51 |
| Traité | 9.77 |

Variation relative (positif vers traité) : diminution de 82.40 % (une valeur négative indique une augmentation).

### Immunofluorescence
Méthode : intensité moyenne du canal rouge après binarisation (pixels ≥ 50 = 255, autres = 0). Mesures sur l’image entière, unité de gris 0–255. Négatif : 0.00 ; positif : 135.57 ; traité : 42.19.

### Comptage vivant/mort
Séparation des canaux, seuil 80–255, taille minimale 200 px², pas de maximum, circularité 0–1, objets de bordure exclus, sans Watershed.

| Champ | Objets verts | Objets rouges | Viabilité apparente (%) |
|---|---:|---:|---:|
| Avant | 52 | 5 | 91.23 |
| Après | 28 | 27 | 50.91 |

### Interprétation de notre équipe
La baisse IHC est forte ; les seuils distincts sont selon nous adaptés à chaque condition. La moyenne de l’image binaire est utilisée comme intensité du marqueur.

Les valeurs individuelles figurent dans l’export commun `measurements_raw.csv`. Les paramètres indiqués sont ceux déclarés par notre équipe ; le contrôle de la qualité de l’export et des mesures reste à effectuer.
