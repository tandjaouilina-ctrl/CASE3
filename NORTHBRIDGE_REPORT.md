# Northbridge Institute for Experimental Pharmacology
## Rapport initial — ASTER | CASE 3

Nous avons analysé le lot d’images simulées du CCR. Les valeurs ci-dessous sont les estimations obtenues avant l’export du tableau partagé ; Westhaven a réanalysé les mêmes images sans refaire d’expérience.

### Immunohistochimie (EpCAM)
Méthode : DAB après déconvolution H-DAB, intervalle 0–200 pour tous les champs. Mesure sur l’image entière, en pourcentage de surface sélectionnée.

| Condition | Moyenne des 3 champs (%) |
|---|---:|
| Négatif | 0.05 |
| Positif non traité | 66.61 |
| Traité | 47.98 |

Variation relative (positif vers traité) : diminution de 27.97 % (une valeur négative indique une augmentation).

### Immunofluorescence
Méthode : intensité moyenne des pixels du canal rouge, sans binarisation. Mesures sur l’image entière, unité de gris 0–255. Négatif : 1.58 ; positif : 64.05 ; traité : 28.81.

### Comptage vivant/mort
Séparation des canaux, seuil 40–255, taille minimale 200 px², pas de maximum, circularité 0–1, objets de bordure exclus, sans Watershed.

| Champ | Objets verts | Objets rouges | Viabilité apparente (%) |
|---|---:|---:|---:|
| Avant | 37 | 6 | 86.05 |
| Après | 29 | 29 | 50.00 |

### Interprétation de notre équipe
Le signal reste étendu après traitement. Nous retenons une baisse modeste, et considérons qu’un seuil peu restrictif conserve tous les objets cellulaires.

Les valeurs individuelles figurent dans l’export commun `measurements_raw.csv`. Les paramètres indiqués sont ceux déclarés par notre équipe ; le contrôle de la qualité de l’export et des mesures reste à effectuer.
