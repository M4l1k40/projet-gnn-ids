# M2 : section validité (brouillon)

Cette section reprend la checklist anti-fuite du guide (section 16) et indique, pour chaque ligne, **ce que M2 a vérifié lui-même** et **ce qui reste à confirmer par M4 ou M1**. Les lignes « à confirmer » ne doivent pas passer en « vérifié » dans le rapport final sans la confirmation de leur responsable.

## 1. Checklist anti-fuite

| Point de la checklist | Responsable | État | Preuve ou action |
|---|---|---|---|
| Doublons exacts supprimés avant le split | M4 | **à confirmer** | rapport de nettoyage chiffré de M4 |
| Split intra-journée avec écart ; tableau classe × bloc | M4 | **à confirmer** | tableau classe × bloc de M4. Observation M2 : sur le test, Infiltration n'a que 9 flux ; vérifier si elle figure dans la liste figée des classes exclues ou regroupées. M1 signale que la validation V3 ne contient ni DDoS, ni DoS Hulk, ni PortScan : à vérifier avec ce tableau |
| Normaliseur ajusté sur le train seul | M4 | **à confirmer** | normaliseur sauvegardé et rapport de M4 |
| IP, port source, horodatage, Flow ID absents des features ; IP remappées | M1 | **à confirmer** | le mécanisme existe (`feature_columns` exclut une liste de colonnes ; `remap_seed` dans la construction des nœuds) ; M2 n'a pas relu la liste exacte des colonnes exclues |
| Seuils et hyperparamètres choisis sur validation | M2, M1 | **vérifié par M2** (avec une réserve) | seuil choisi sur val dans `run_one` ; choix accumulation/clipping sur la courbe de validation ; autres hyperparamètres fixés a priori. **Réserve** : un diagnostic comparant deux réglages sur le test a été consulté pendant la mise au point. De plus, la validation ne contient ni DDoS, ni DoS Hulk, ni PortScan (information de M1) : le seuil et l'arrêt anticipé n'ont jamais vu ces classes |
| Graphe de test causal, aucune arête vers un flux postérieur, aucun label de test utilisé | M1, M2 | **vérifié par M2** (avec une approximation) | `assert_causal` (M1 et M2) appelé avant chaque entraînement et prédiction ; tests pytest ; le label d'un flux de test n'est jamais une entrée du modèle. **Approximation** : un flux du dernier pas peut voir des flux du même pas se terminant juste après lui, d'au plus le pas (15 s) |
| Diagnostic du plus proche voisin | M4 | **à confirmer** | rapport de distances de M4 |
| 5 à 10 graines ; résultats par classe ; intervalles de confiance et test statistique | M2 | **vérifié par M2** | 5 graines (GNN, M1), 10 (XGBoost, RF) ; rappel par attaque (sans IC) ; bootstrap apparié en blocs de 5 min, 2000 tirages, Holm |
| Version des labels et limites de CIC-IDS-2017 mentionnées | M4, M2 | **à confirmer** pour la version des labels | limites listées dans la section 3 ci-dessous ; version (d'origine ou corrigée) à préciser par M4 |

## 2. Contrôles propres à M2

- **Reproductibilité.** Avant les corrections, deux exécutions de GraphSAGE avec la même graine et les mêmes réglages ont donné des PR-AUC de 0,879 et 0,930. Le mode déterministe (1 thread, algorithmes déterministes) donne des fichiers de prédictions identiques sur deux passes **courtes** (1 époque, 5 % du train, graine 43, trois modèles). Les 15 entraînements finaux n'ont pas été rejoués deux fois.
- **Un seul jeu de test.** Les comparaisons de ce rapport utilisent le même test (631 557 flux, 52 200 attaques). Des fichiers XGBoost issus d'un autre test (87 589 attaques) existent dans le dépôt : ils ne sont pas comparables et ne figurent dans aucun tableau.
- **Protocole d'entraînement différent entre M1 et M2.** Les GNN de M2 utilisent 25 % du train ; M1 utilise 100 %. L'accumulation de gradient et les époques diffèrent aussi. Les comparaisons M1 contre M2 sont à lire avec cette réserve.
- **Équité arbres contre GNN.** XGBoost est tuné sur validation ; les GNN ne le sont pas de la même façon (hyperparamètres ajustés sur un seul cas, GraphSAGE graine 44).
- **Stabilité du seuil.** Le seuil est choisi par graine, et le F1 varie beaucoup d'une graine à l'autre pour les GNN (écarts-types de 0,07 à 0,13). Le F1 n'est pas retenu pour comparer.
- **Seuils de décision hétérogènes** (information de M1 pour son modèle) : seuil fixe de 0,5 non calibré pour E-GraphSAGE (M1), seuil maximisant le F1 sur la validation, par graine, pour les GNN de M2, seuil calibré pour XGBoost (M4). Les F1, rappels et FPR bruts, ainsi que McNemar, ne sont donc pas comparables entre ces familles. Les TPR@FPR et FPR@TPR (courbe ROC, seuil lu sur le test, « à FPR égal ») le sont, et M1 et M2 les calculent de la même façon : leurs chiffres concordent (TPR@FPR 1 % moyens : E-GraphSAGE hôtes 0,936, IP+port 0,756, sans graphe 0,411, XGBoost 0,988, Random Forest 0,982).
- **Validation non représentative** (information de M1, à confirmer avec le tableau classe × bloc de M4) : elle ne contient ni DDoS, ni DoS Hulk, ni PortScan, qui représentent l'essentiel des attaques du test. Conséquences : le seuil des GNN et l'arrêt anticipé (PR-AUC de validation) ne reflètent pas la détection de ces classes, ce qui explique en partie l'instabilité des rappels au seuil par graine et par jour alors que le PR-AUC par jour est élevé. Cela relève du protocole de split (règle R3) et ne peut pas être corrigé côté M2 sans changer la méthode figée.
- **Puissance statistique.** 162 blocs de 5 minutes et 5 graines : les intervalles sont larges. L'absence de différence significative n'est pas une preuve d'équivalence.
- **Deux bootstraps dans le dépôt.** `m2_block_bootstrap_v3.csv` (produit par `run_m2_report.py`) utilise des blocs de 5 000 lignes et 50 tirages : provisoire, à ne pas citer. La référence est `m2_paired_bootstrap.csv` (blocs de 5 minutes, 2000 tirages, différences appariées, Holm sur 16 comparaisons).

## 3. Limites scientifiques à annoncer

- **CIC-IDS-2017 est ancien, issu d'un banc de test**, avec des erreurs de labels documentées (Engelen et al. 2021, Lanvin et al. 2022, Liu et al. 2022, références à vérifier dans les publications d'origine). Un score élevé ne prouve pas une bonne détection en conditions réelles.
- **Le test est le dernier quart de chaque journée.** Les attaques d'une journée apparaissent donc dans le train et dans le test : le protocole mesure la détection de campagnes déjà vues, pas de campagnes inédites. Une indication sur la généralisation vient des modèles XGBoost évalués par split de groupe (E5, M4, une graine) : PR-AUC de 0,02 (jeudi) à 0,94 (mercredi), à lire avec la composition de chaque journée. Aucun GNN n'a été évalué ainsi.
- **Prévalence irréaliste.** 8,27 % des flux du test sont des attaques. En trafic réel, la précision chute (voir l'illustration dans `m2_fiche_el_mahdaouy.md`).
- **Classes inutilisables.** Infiltration (9 flux de test) ne se lit pas. Bot (476 flux) n'est détectée par aucun modèle, arbres compris : cause à établir avec M4 (split, labels ou nature de l'attaque).
- **Pas de seconde base de données.** La généralisation entre jeux (NF-TON-IoT) n'est pas démontrée.
- **Entrées différentes de l'article de référence** : CSV de CICFlowMeter, pas de NetFlow brut.

## 4. À compléter avant le rapport final

1. Les six lignes « à confirmer » du tableau 1 (M4 pour cinq d'entre elles, M1 pour la liste des colonnes exclues).
2. Le sort de la classe Infiltration dans la liste figée des classes (M4).
3. La version des labels utilisée (M4).
