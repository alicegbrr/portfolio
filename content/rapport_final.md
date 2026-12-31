# Les retraits de graffitis à Bâle : analyse spatiale et modélisation 

*Alice Gerber, projet individuel de Géoinformatique II, décembre 2026*

## **1. Contexte et objectifs**
Les graffitis sont une forme d’expression visuelle qui s’implante dans l’espace urbain de manière inégale. Les graffitis illégaux entrent en tension avec les autorités publiques qui appliquent des politiques répressives et d’effacement. Leur retrait peut dépendre des caractéristiques des lieux (centralité, fréquentation, fonction urbaine) et peut également refléter des différences dans les pratiques de signalement et de contrôle de l’espace public et privé. 
Ce projet étudie la répartition spatiale des retraits de graffitis dans la commune de Bâle. La question de recherche est la suivante : **dans quelle mesure la densité de retraits de graffitis sur les installations publiques et les bâtiments privés est-elle expliquée par la centralité, la fréquentation et la fonction urbaine des lieux, et que révèlent les écarts au modèle sur la manière dont le contrôle s'exerce dans l'espace urbain ?**
[schéma_graffitis_bale.pdf](https://github.com/user-attachments/files/37056957/schema_graffitis_bale.pdf)

Les hypothèses ci-dessous ont été ajustées après l'analyse exploratoire des géodonnées. Elles intègrent les résultats obtenus sur les effets des variables.
- **H1** : les retraits sont plus nombreux près des lieux visibles et fréquentés, comme les gares, les arrêts et les commerces. 
- **H2** : les retraits publics suivent les infrastructures de transport, les retraits privés le bâti résidentiel et d’activité.
- **H3** : les résidus positifs signaleraient une surveillance et un signalement plus importants, les résidus négatifs des zones peu surveillées ou tolérées.

## **2. Méthodologie**

### **2.1 Données**
L’analyse se base sur des retraits enregistrés entre le 31 octobre 2023 et le 28 octobre 2026. Les données de départ sont anonymisées, chaque point correspond au coin sud-ouest d’une maille de 50 m de côté. Ils sont complétés par les limites communales, des données OpenStreetMap, la population et les emplois à l’hectare et les quartiers (section 4).

Incertitudes de mesure : la position d'un retrait est connue à +/-35 m près
(demi-diagonale d'une maille de 50 m) ; la population et les emplois sont
localisés à +/-100 m près (maille hectométrique) ; les valeurs inférieures à 3
sont ramenées à 3 (protection des données, OFS). La précision d'OpenStreetMap
n'a pas été quantifiée.

### **2.2 Chaîne de pré-traitements**
La chaîne de pré-traitements est automatisée avec le Modeleur graphique de QGIS (schéma en annexe), dans le SCR EPSG:2056. Les points sont décalés de 25 m en x et en y (centre de leur maille), découpés sur Bâle, filtrés sur la période, puis comptés dans une grille de 100 m (total, public « SprayEx », privé « SprayOut »). Sur 4 940 retraits, 4 934 tombent dans les 2 379 cellules retenues. Les couches OSM sont limitées à un tampon de 1 km autour de Bâle. Pour chaque cellule, on calcule : le nombre de commerces (restaurants, cafés, bars, pubs, restauration rapide, supermarchés, épiceries, habillement, boulangeries, kiosques, centres commerciaux et grands magasins), le nombre d’arrêts de tram et de bus, la longueur des routes, la part de surface bâtie et les distances du centre de la cellule aux éléments les plus proches (gare, arrêt, Rhin sélectionné par osm_id). La population, les emplois et le quartier sont ensuite joints ; les cellules hors quartier sont rattachées au quartier le plus proche.

### **2.3 Modélisation**
Les trois variables expliquées sont : les retraits totaux, publics et privés. Les prédicteurs sont les distances (gare, arrêt, Rhin), les commerces, la longueur des routes, la part bâtie, la population et les emplois ; les trois variables de commerces, population et emplois sont transformées en logarithme (log(1+x)), puis toutes sont standardisées. Une régression de Poisson a d'abord été envisagée mais les données présentent une surdispersion (dispersion comprise entre 3,88 et 5,37 selon la variable expliquée). Une régression binomiale négative, avec un paramètre de dispersion estimé par maximum de vraisemblance, a donc été utilisée. Elle est comparée à une forêt aléatoire (300 arbres, 5 observations minimum par feuille, graine 42) et à la moyenne. L’évaluation porte sur six quartiers entiers laissés de côté (828 cellules ; 1 551 pour l’entraînement). Pour les cartes de résidus et de prédictions, chaque quartier est prédit par un modèle ajusté sans lui.

## **3. Résultats et discussion**

### **3.1 Répartition observée**
L'analyse exploratoire montre que les retraits sont répartis de manière inégale dans la ville. Environ 56 % des cellules ne présentent aucun retrait, cela souligne la concentration spatiale du phénomène. Au total, 4 934 retraits sont comptabilisés, dont 2 211 sur des installations publiques et 2 723 sur des bâtiments privés (Fig. 1). La maille de 100 m est conservée, car la loi binomiale négative peut représenter des comptages comportant beaucoup de zéros, et une classification présence/absence perdrait l’information sur l’intensité.

<img width="465" height="179" alt="image" src="https://github.com/user-attachments/assets/a5938b65-7a0b-4551-bfb2-5a63e6fa3634" />

*Fig. 1. Retraits observés par cellule de 100 m, 2023–2026 (échelle plafonnée au 99e centile).*

### **3.2 Performance des modèles**
| Erreur sur les quartiers de test | Total | Public | Privé | Unité |
| :--- | :---: | :---: | :---: | :--- |
| Moyenne : MAE / RMSE | 2,84 / 4,68 | 1,51 / 3,36 | 1,63 / 2,63 | retraits |
| Binomiale négative : MAE / RMSE | 1,80 / 3,73 | 1,07 / 3,04 | 1,10 / 2,32 | retraits |
| Forêt aléatoire : MAE / RMSE | 1,82 / 3,72 | 1,15 / 2,85 | 1,01 / 2,10 | retraits |

Les caractéristiques urbaines expliquent en partie la répartition. Pour le total, la MAE passe de 2,84 à 1,80 retraits par cellule. La forêt aléatoire fait jeu égal pour le total, donne des résultats partagés pour le public et fait mieux pour le privé. La régression binomiale négative est néanmoins conservée, car elle permet d’interpréter directement les relations.

### **3.3 Variables associées aux retraits (H1 et H2)**
Les effets sont exprimés en rapport de comptages attendus pour une hausse d’un écart-type (Fig. 2). Pour le total, la proximité du Rhin se distingue (0,63 pour la distance), de même que la population (1,47), la longueur des routes (1,41) et les emplois (1,30). Les retraits publics sont liés au Rhin (0,48), aux routes (1,52), aux emplois (1,29) et aux arrêts (0,78 pour la distance). Les retraits privés sont surtout liés à la population (2,87), aux emplois (1,74), à la part bâtie (1,50) et aux routes (1,30).

<img width="454" height="111" alt="image" src="https://github.com/user-attachments/assets/b738a729-ed1d-4f9a-8df0-23f1c095a27e" />

*Fig. 2. Effets des variables et intervalles de confiance à 95 % (axe logarithmique ; 1 = aucun effet). D_ : distance ; NB_COMM : commerces ; L_ROUTES : longueur des routes ; PART_BATI : part bâtie ; POP : population.*

L'hypothèse H1 est partiellement confirmée. La proximité des arrêts est associée à davantage de retraits au total et pour le public ; aucun effet de la distance aux gares n’est établi, tandis que celui des commerces reste incertain. Les lieux de loisirs n’ont pas été mesurés. 
L'hypothèse H2 est globalement confirmée. Le public suit surtout les infrastructures et les abords du Rhin, le privé la population, les emplois et le bâti. L’effet marqué du Rhin n’avait pas été anticipé. 

### **3.4 Résidus (H3)**
Les résidus (observé – prédit, Fig. 3) sont en moyenne positifs à Matthäus (+4,2 retraits par cellule), Altstadt Kleinbasel (+4,1), Altstadt Grossbasel (+2,2), Am Ring (+1,9) et Gotthelf (+1,5). Ils sont négatifs à Breite (−1,9), Klybeck (−1,3), Kleinhüningen (−1,1), Clara (−1,1) et Hirzbrunnen (−1,0). Ces écarts peuvent traduire des différences de signalement, de surveillance ou de pratiques de retrait, mais aussi de production de graffitis ou des variables manquantes. L’hypothèse H3 est donc explorée mais ne peut pas être confirmée seulement à partir des résidus.

<img width="454" height="174" alt="image" src="https://github.com/user-attachments/assets/1be5c7b2-5127-415a-aee7-916bd22b910b" />

*Fig. 3. Résidus de la régression binomiale négative par cellule (échelle plafonnée au 98e centile de leur valeur absolue).*

### **3.5 Prédictions et incertitudes**
La Fig. 4 présente les retraits attendus et la borne haute d’un intervalle de prédiction à 90 %, tiré de la loi binomiale négative. Ce type d’intervalle est choisi parce que l’intérêt porte sur le nombre de retraits de chaque cellule. La valeur observée s’y trouve dans 96 % des cellules (total et public) et 97 % (privé) : les intervalles sont un peu trop larges. Ils n’incluent pas l’incertitude sur les coefficients.

<img width="454" height="250" alt="image" src="https://github.com/user-attachments/assets/637d90e6-e209-482a-835a-96eb02544776" />

*Fig. 4. Retraits totaux attendus (gauche) et borne haute de l’intervalle de prédiction à 90 % (droite), en retraits par cellule de 100 m.*

- Mesure : après centrage, la position d'un retrait est connue à environ 35 m près (demi-diagonale d’une maille de 50 m). La population et les emplois sont localisés à 100 m près et les valeurs de l'OFS inférieures à 3 sont ramenées à 3. La précision d’OpenStreetMap, carte collaborative, n’a pas été quantifiée.
- Estimation : l’erreur absolue moyenne est de 1,80, 1,07 et 1,10 retrait par cellule (total, public, privé). Les cellules voisines ne sont probablement pas indépendantes : les intervalles de confiance sont sans doute trop étroits. Les résultats reposent sur un seul découpage de test.
- Visualisation : la grille de 100 m masque les variations internes et les échelles plafonnées atténuent les valeurs extrêmes.

En outre, les données décrivent les retraits et non l’ensemble des graffitis présents dans la ville de Bâle. Un nombre élevé de retraits ne traduit pas nécessairement une présence plus importante de graffitis mais peut aussi refléter une surveillance ou un signalement plus fréquent. Les résultats sont des associations spatiales et non des relations causales. 

## **4. Données et métadonnées**
| Donnée (lien) | Fournisseur | Type | SCR (EPSG) | Téléchargée |
| :--- | :--- | :--- | :---: | :---: |
| [Sprayereien](https://opendata.swiss/de/dataset/sprayereien) | Canton de Bâle-Ville | points, 50 m | 4326 | 28.10.2026 |
| [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/de/landschaftsmodell-swissboundaries3d#swissBOUNDARIES3D---Download) | swisstopo | polygones | 2056 | 05.11.2026 |
| [OpenStreetMap](https://download.geofabrik.de/europe/switzerland/index.html) | Geofabrik | points, lignes, polygones | 4326 | 05.11.2026 |
| [STATPOP 2025](https://data.geo.admin.ch/ch.bfs.statistik-bevoelkerung_haushalte/statistik-bevoelkerung_haushalte_2025/statistik-bevoelkerung_haushalte_2025_ha_2056.csv) | OFS | table, 100 m | 2056 | 05.11.2026 |
| [STATENT 2024](https://data.geo.admin.ch/ch.bfs.betriebszaehlungen/betriebszaehlungen_2024/betriebszaehlungen_2024_ha_2056.csv ) | OFS | table, 100 m | 2056 | 05.11.2026 |
| [Wohnviertel](https://data.bs.ch/explore/assets/100042/export/) | Statistisches Amt BS | polygones | 4326 | 05.11.2026 |

*Projet empaqueté (GeoPackage, notebook, modèle, README et environnement) : [lien OneDrive](https://unils-my.sharepoint.com/:u:/r/personal/alice_gerber_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Falice%5Fgerber%5Funil%5Fch%2FDocuments%2Fprojet%5Fgraffitis%5Fbale%5Falice%5FGerber%2Fgerber%5Falice%5Fprojet%2Ezip&parent=%2Fpersonal%2Falice%5Fgerber%5Funil%5Fch%2FDocuments%2Fprojet%5Fgraffitis%5Fbale%5Falice%5FGerber&share=cQojZ4X6STcnRIVsyB4dtMXjEgUDqzHm%2DICBs3UiyaUImqIjsg)*

## **Annexe - Schéma de la chaîne de pré-traitement**
<img width="2000" height="1125" alt="schéma_graffitis_bale_page-0001" src="https://github.com/user-attachments/assets/2139107d-6f19-476a-9fb8-2c11600d94c6" />

*Fig. A1. Chaîne de pré-traitement QGIS (Modeleur graphique). Les étapes
ajoutées après l'étape 1 sont intégrées : filtre du Rhin par `osm_id`,
rattachement des cellules au quartier le plus proche, calcul des distances
(gare, arrêt, Rhin) et jointure des données OFS. Le détail des paramètres
figure dans le modèle `pretraitements_graffitis.model3` du projet empaqueté.*

[Version PDF du schéma](https://github.com/user-attachments/files/37056964/schema_graffitis_bale.pdf)
