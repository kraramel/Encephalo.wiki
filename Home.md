# Problème abordé

Le problème abordé est la visualisation des données neurales. En effet, les jeux de données issus d’imagerie cérébrale demandent un certain niveau d’expertise (canaux ou électrodes, fréquence, modalités, lien avec les données comportementales).
Ce projet répond à la difficulté d’obtenir des visualisations claires post-processing, c’est-à-dire lorsque les données ont été nettoyées et que l’on souhaite obtenir une première visualisation de l’activité cérébrale. 
Ici, l’objectif principal est de fournir dans un premiier temps une analyse de la connectivité des différents canaux. 


# Public visé

Le public ciblé est un public très spécifique, potentiellement des étudiants ou jeunes chercheurs voulant faire une première analyse générale sur des données neurales issues de magnéto-encéphalographie (MEG). 
Tâche 1 : fournir une heatmap de l’activité cérébrale selon les différents essais et selon une bande de fréquence
Tâche 2 : fournir une visualisation de la connectivité fonctionnelle vis-à-vis des différents canaux MEG (en graphe sur une map crânienne, all-to-all connectivity)
Tâche 3 : fournir une visualisation de la connectivité fonctionnelle en graphe en graphe circulaire. 

# Sources de données

Les données sont composées pour chaque participant, de 144 essais eux-mêmes composés de 246 canaux MEG sur 100 fréquences. L’intérêt principal est d’identifier des patterns d’activation cérébrale (principalement dans le cortex auditif et moteur) en fonction de la modalité (i.e., 3 modalités en 144 essais, soit 48 essais par modalité). 
La principale limite réside dans la grande quantité de données : 144 * 246 * 100 * 30. Ainsi, nous pensons ne pas utiliser entièrement le jeu de données afin de simplifier l’analyse. En ce sens, nous nous concentrerons sur une bande de fréquence, et peut être pour un seul participant. Ces contraintes sont à définir selon les difficultés que nous allons rencontrer. 
Un autre enjeux réside dans la façon dont nous allons croiser les différents jeux de données. En effet, le package MNE de python est conçu pour cela, nous ne savons pas si nous arriverons exactement à reproduire ces résultats avec D3.
 En cas d’imprévu, nous changerons de jeu de données et utiliserons des données issues de nos activités sur les réseaux sociaux. 


# Travaux liés

A Tool for Interactive Data Visualization: Application to Over 10,000 Brain Imaging and Phantom MRI Data Sets
https://www.researchgate.net/publication/298429579_A_Tool_for_Interactive_Data_Visualization_Application_to_Over_10000_Brain_Imaging_and_Phantom_MRI_Data_Sets

Seul article trouvé croisant D3 et l’imagerie cérébrale. Cela peut par conséquent donner de bonnes pistes à approfondir.

Self-portraits of the brain: cognitive science, data visualization, and communicating brain structure and function
https://cns.iu.edu/docs/publications/2015-goldstone-self-portraits.pdf?fbclid=IwAR0jn9Bq_9eWC3mzgLF4Pp2kcohG_j_9V_bS7rBtHjpScmULL3GAX6gbXnk

Ensemble de visualisations possible, peut donner de bonne idées.


https://brainhack.sparkboard.com/project/5c8fb2d88e310700242ba3a5?fbclid=IwAR0CVTWQfiXcRikrHRLy-LJv_-OFDkBwTd_ZUHa8XFGVfpNUr-rFvZi5YTI
Seul travail montrant un résultat de visualisation d’électrodes cérébrales avec D3. 

# Organisation

Nous avons mis en place un groupe Facebook où nous pouvons rapidement converser. Lié à cela, nous avons un répertoire Github afin de centraliser les réalisation. Enfin, nous avons ce document de suivi partagé sous Word. 

Nous avons prévu de réaliser 75% du projet durant les vacances de Noël. Pour ce faire, nous avons réparti les tâches, que nous allons précisément définir le premier weekend des vacances de Noël. En ce sens, chacun aura des objectifs spécifiques à atteindre, et nous avons réservé au minimum 3 demi journées durant les vacances de Noël pour mettre en commun notre travail. 

Pour le moment, le pré-traitement des données sera réalisé par Swann, le design est principalement attribué à Ayoub, et Amin s’occupe de la conception du développement (des différentes étapes, modules, etc.) qui seront réalisés par chacun de nous. 


# Esquisse

cf. cahier d'avancement