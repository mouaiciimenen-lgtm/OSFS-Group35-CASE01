###CASE 1 – Group 35
Audit of EpCAM Analysis in Colorectal Cancer Images

###1. Introduction

Ce projet porte sur l’analyse et l’évaluation indépendantes de l’expression d’EpCAM dans des images simulées de cancer colorectal (CCR). Deux laboratoires, Northbridge et Westhaven, ont rapporté des résultats différents concernant l’expression d’EpCAM.

Notre groupe a réalisé une analyse indépendante à l’aide de Fiji/ImageJ et de Python afin d’examiner les images et les mesures disponibles, d’évaluer la qualité des données et de comparer les résultats rapportés par les deux laboratoires. L’objectif est de déterminer si les preuves expérimentales disponibles permettent de soutenir les conclusions des deux laboratoires.

###2. Objectifs

L'objectif est de mener une contre-expertise indépendante afin de vérifier les mesures des deux laboratoires, d'évaluer la qualité des données et de comparer les résultats obtenus. Cette analyse vise également à identifier les incohérences, déterminer quelles conclusions sont soutenues par les données et préciser les limites de l'étude.

### 3. Organisation et contributions du groupe

- Étudiant 1 – Ikram Beghiah : Analyse des images avec Fiji/ImageJ et interprétation des résultats.

- Étudiant 2 – Lydia Seraiaia : Analyse des données avec Python et Google Colab, nettoyage et comparaison des résultats.

- Étudiant 3 – Hanaa Touati : Rédaction du README.md : introduction, objectifs et méthodologie.

- Étudiant 4 – MOUAICI Imene : Rédaction du README.md : présentation et interprétation des résultats des trois analyses, discussion et conclusion. Gestion du projet avec Git et GitHub.

###5. Méthodologie générale

L'analyse des images est réalisée avec Fiji/ImageJ sur l'intégralité des champs. Elle comprend neuf images IHC pour mesurer la fraction de surface DAB positive (dab_area_pct), trois images IF pour mesurer l'intensité rouge moyenne (mean_red) et deux images de viabilité pour compter les cellules vivantes et mortes (live_count et dead_count).

Les 16 mesures sont enregistrées dans fiji_results.csv, avec les exports Fiji, les quatre tableaux de comptage et les preuves visuelles conservés dans results/.

L'analyse Python utilise Google Colab et analysis_starter.ipynb pour contrôler les données, identifier les valeurs manquantes, les doublons et les anomalies, puis effectuer un nettoyage documenté sans modifier le fichier original measurements_raw.csv.

Enfin, les mesures indépendantes sont comparées aux résultats exploitables des deux laboratoires. Les résultats sont exportés dans comparison_all.csv, ihc_summary.csv et viability_summary.csv, avec deux graphiques comparatifs : ihc_comparison.png et viability_comparison.png. 
Résultats

###6.1. Résultats de l'analyse IHC

L'analyse des neuf images IHC montre une différence du marquage DAB entre les trois conditions.

Condition| Image| Surface DAB positive (%)
Negative| IHC_NEG_01.tif| 3.776
Negative| IHC_NEG_02.tif| 9.943
Negative| IHC_NEG_03.tif| 9.943
Positive| IHC_POS_01.tif| 50.150
Positive| IHC_POS_02.tif| 52.388
Positive| IHC_POS_03.tif| 49.501
Treated| IHC_TRT_01.tif| 29.811
Treated| IHC_TRT_02.tif| 35.047
Treated| IHC_TRT_03.tif| 35.867

La moyenne du marquage DAB est d'environ 7,89 % dans le groupe négatif, 50,68 % dans le groupe positif et 33,58 % dans le groupe traité. Ces résultats montrent une diminution du marquage DAB après traitement par rapport au groupe positif.

###6.2. Résultats de l'analyse IF

L'analyse du canal rouge donne les résultats suivants :

Condition| Image           | Intensité moyenne du canal rouge
Negative | IF_NEG_01.tif   | 1.578
Positive | IF_POS_01.tif   | 64.045
Treated  | IF_TRT_01.tif   | 28.813

Le signal rouge est plus faible dans le groupe traité que dans le groupe positif, ce qui indique une diminution du signal EpCAM détectable.

##6.3. Résultats de la viabilité cellulaire

Condition| Cellules vivantes| Cellules mortes| Viabilité (%)
Before   | 74               | 5              | 93,67
After    | 32               | 28             | 53,33

La viabilité apparente diminue après traitement, passant de 93,67 % à 53,33 %. Le nombre de cellules mortes augmente également.

###6.4. Comparaison avec les résultats des laboratoires

Les résultats indépendants obtenus avec Fiji sont comparés aux données de Northbridge et de Westhaven à l'aide de Python. Cette comparaison permet d'évaluer les tendances communes et les différences quantitatives entre les analyses.

Les tableaux comparatifs détaillés sont disponibles dans les fichiers suivants :

- "Mesures nettoyées" (results/measurements_clean.csv)
- "Comparaison de toutes les mesures" (results/comparison_all.csv)
- "Résumé des résultats IHC" (results/ihc_summary.csv)
- "Résumé de la viabilité" (results/viability_summary.csv)
### 6.5. Représentation graphique des résultats

Comparaison des résultats IHC :

![Comparaison IHC](results/figures/ihc_comparison.png)

Comparaison de la viabilité cellulaire :

![Comparaison de la viabilité](results/figures/viability_comparison.png)
### 7. Qualité des données et évaluation FAIR

Le contrôle qualité des données initiales a permis d'identifier deux doublons, une valeur manquante et une valeur aberrante de 140 %, considérée comme non plausible. Après nettoyage, 30 mesures ont été conservées sur les 34 mesures initiales. Le fichier original measurements_raw.csv a été préservé sans modification.

Les 16 mesures indépendantes obtenues avec Fiji/ImageJ ont ensuite été intégrées aux données nettoyées afin de réaliser une comparaison entre les trois sources.

Concernant les principes FAIR :
- Findable : les fichiers sont organisés avec des noms explicites.
- Accessible : le dépôt GitHub public permet l'accès aux fichiers du projet.
- Interoperable : les données sont enregistrées dans des formats courants, notamment CSV.
- Reusable : le notebook Python, les fichiers de résultats et les graphiques facilitent la traçabilité et la reproduction de l'analyse.

La réutilisation des données reste toutefois dépendante de la disponibilité des méthodes et des paramètres de mesure.
### 8. Discussion et comparaison des laboratoires

La comparaison des résultats indépendants du groupe 35 avec ceux de Northbridge et Westhaven montre des différences quantitatives entre les trois sources.

Pour l'analyse IHC, la moyenne de la surface DAB positive obtenue par notre analyse est de 7,89 % pour la condition négative, 50,68 % pour la condition positive et 33,58 % pour la condition traitée. Pour la condition positive, Northbridge obtient 40,82 %, tandis que Westhaven obtient 55,51 %. Pour la condition traitée, les valeurs sont de 9,77 % pour Northbridge et 28,80 % pour Westhaven. Ces différences montrent une variabilité importante entre les analyses, notamment pour la condition traitée.

Pour l'immunofluorescence, les intensités rouges moyennes (mean_red) obtenues sont les suivantes :

- Independent : 1,578 en condition négative, 64,045 en condition positive et 28,813 en condition traitée.
- Northbridge : 0 en condition négative, 135,573 en condition positive et 42,193 en condition traitée.
- Westhaven : 1,578 en condition négative, 64,045 en condition positive et 28,813 en condition traitée.

Les résultats de Northbridge sont nettement plus élevés dans les conditions positive et traitée. Toutefois, les méthodes de mesure diffèrent : Northbridge utilise une mesure après binarisation, tandis que Westhaven mesure directement le canal rouge. La comparaison doit donc être interprétée avec prudence.


Concernant la viabilité cellulaire apparente, les trois équipes montrent une diminution après traitement. Pour notre analyse indépendante, elle passe de 93,67 % (74 cellules vivantes et 5 mortes) avant traitement à 53,33 % (32 vivantes et 28 mortes) après traitement. Chez Northbridge, elle passe de 91,23 % à 50,91 %, tandis que chez Westhaven, elle passe de 98,11 % à 52,17 %. Les trois analyses indiquent donc une tendance similaire à la diminution de la viabilité apparente après traitement.


### 9. Verdict scientifique et limites (conclusion)

Les résultats indépendants confirment une augmentation du marquage DAB dans la condition positive par rapport à la condition négative. Ils montrent également une diminution de la viabilité cellulaire après traitement, tendance observée dans les résultats des deux laboratoires.

Cependant, les différences entre les mesures, notamment pour la condition traitée en IHC, ainsi que le nombre limité d'images analysées, constituent des limites de cette étude. Les résultats doivent donc être interprétés avec prudence et ne permettent pas, à eux seuls, de tirer des conclusions définitives.
Les comptages de viabilité apparente ne constituent pas une preuve clinique ni une validation biologique de l'efficacité thérapeutique.

### 10. Reproductibilité et assistance technique/IA

L'analyse peut être reproduite à partir des images originales, des fichiers CSV et du notebook "analysis_starter.ipynb". Les mesures d'images sont réalisées avec Fiji/ImageJ, tandis que le traitement et la comparaison des données sont effectués avec Python dans Google Colab.

Les résultats sont conservés dans le dossier "results/", comprenant les tableaux CSV et les graphiques comparatifs. Le notebook exécuté permet de suivre les différentes étapes de l'analyse.

Traçabilité : une assistance par intelligence artificielle (ChatGPT) a été utilisée pour compléter le code Python, transcrire les mesures Fiji et résoudre certaines difficultés techniques. Le notebook a ensuite été exécuté par l'étudiante dans Google Colab.
