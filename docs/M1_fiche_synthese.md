# Fiche de synthèse M1 : E-GraphSAGE (Lo et al., IEEE/IFIP NOMS 2022)

*Source : arXiv:2103.16329v8. Tout ce qui suit sur l'article est tiré de sa lecture ; le code officiel des auteurs n'a pas été consulté.*

## 1. Problème et idée
Les NIDS classiques classent chaque flux isolément, ce qui rate les attaques distribuées (botnets, scans distribués, amplification DNS). Un flux est ici une **arête** (extrémités = nœuds, champs du flux = features d'arête). GraphSAGE ne classe que des **nœuds** à partir de features de **nœuds** ; E-GraphSAGE l'étend à la **classification d'arêtes**.

## 2. Algorithme (Algorithme 1, éq. 4 à 6)
| Étape | Contenu |
|---|---|
| Initialisation | `h⁰ᵥ = xᵥ = (1,…,1)`, de dimension égale au nombre de features d'arête (les nœuds n'ont pas de features) |
| Agrégation (couche k) | `hᵏ_N(v) = AGGₖ({eᵏ⁻¹_uv : u ∈ N(v), uv ∈ E})`, AGG = **moyenne** des features des **arêtes** voisines (éq. 6) |
| Mise à jour | `hᵏᵥ = σ(Wᵏ · CONCAT(hᵏ⁻¹ᵥ, hᵏ_N(v)))` |
| Embedding d'arête | `z_uv = CONCAT(z_u, z_v)` (éq. 5), soit **256 dimensions**, puis softmax |
| Hyperparamètres | K = 2, 128 unités, ReLU, dropout 0,2 entre les couches, entropie croisée, Adam (lr 0,001), voisinage **complet** (pas d'échantillonnage) |

**Graphe de l'article** : nœud = couple (IP, port) ; les IP sources sont remappées aléatoirement vers 172.16.0.1–172.31.0.1 pour qu'un petit nombre d'IP attaquantes ne serve pas de label implicite.

**Évaluation de l'article** : 4 jeux IoT (BoT-IoT, NF-BoT-IoT, ToN-IoT sous-échantillonné à 10 %, NF-ToN-IoT), **split aléatoire 70/30, une seule exécution, aucun intervalle de confiance**. F1 binaire de 0,97 à 1,00 ; F1 pondéré multiclasse de 0,63 (NF-ToN-IoT) à 1,00.

## 3. Points ambigus ou à vérifier dans l'article
1. **Exposant k−1 sur les features d'arête (éq. 4).** L'algorithme ne met jamais à jour `e_uv` d'une couche à l'autre. Lu littéralement, l'agrégation de la 2ᵉ couche redonne la même information qu'à la 1ʳᵉ et n'apporte pas de 2ᵉ saut, alors que l'article parle d'un voisinage à deux sauts. Non tranché sans le code des auteurs.
2. **Numéros de ligne incohérents.** Le texte situe `z_v = hᴷᵥ` à la « ligne 8 » et l'embedding d'arête à la « ligne 10 », alors que l'algorithme imprimé a `z_v` en ligne 6 et `z_uv` en ligne 8.
3. **Sens du voisinage** : `N(v)` n'est pas défini (flux entrants, sortants ou les deux).
4. **Split aléatoire 70/30** : des flux quasi identiques d'une même attaque se retrouvent des deux côtés, ce qui gonfle les scores. Notre protocole (split chronologique) donnera donc des scores plus bas, sans que ce soit une régression.
5. L'article cite **GNNExplainer comme travail futur** : il ne fournit aucune méthode d'explicabilité sur laquelle s'appuyer.

## 4. Nos écarts par rapport à l'article
| | Article | Ce projet |
|---|---|---|
| Nœud | (IP, port) | IP (noyau) ; (IP, port) en ablation E6 |
| Remappage des IP | Aléatoire vers 172.16.x.x | Permutation aléatoire des identifiants de nœud, aucune IP dans les features. À poids fixés, le supprimer ne change aucun score de test (écart nul, graine 42, hôtes et IP+port) ; ablation avec réentraînement au §6 |
| Message | Lecture ambiguë (point 1) | `node_edge` (défaut) : `ReLU(W [hᵤ ; e_uv])` ; `edge_only` (lecture littérale) en ablation. Propagation dans les deux sens |
| Voisinage et mémoire | Complet, graphe entier | Snapshots **causaux** (contexte `ts_end` ≤ t), fenêtre 60 s, pas 15 s, à la place de NeighborLoader (16 Go). Au sein d'un pas, un flux peut voir des flux jusqu'à 15 s plus tardifs : fuite bornée, écart au §5.2 du guide (mesurée à 0,5 s dans une mesure antérieure), à valider à quatre (décisions 14 et 15) |
| Split | Aléatoire 70/30 | Chronologique par segment d'attaque (V3), gap 3 min ; test complet et test strict (`seen_in_train == False`) |
| Perte / entraînement | Entropie croisée, 1 exécution | Entropie croisée pondérée, early stopping sur la PR-AUC de validation (patience 4 avec graphe, 8 pour le MLP sans graphe), 5 graines (42-46), snapshots mélangés, entraînement reproductible (un seul fil et algorithmes déterministes, PR #21) |
| Métriques | Accuracy, F1, DR, FAR | + PR-AUC, ROC-AUC, **test strict**, résultats par attaque |

## 5. Ce que le projet en retient
L'idée d'un embedding d'arête `CONCAT(z_u, z_v)` appliquée à des flux, comme comparaison de graphe face au Random Forest et à XGBoost de M4, avec un protocole sans fuite que l'article n'a pas.

## 6. Résultats V3 (5 graines, 42 à 46, entraînement reproductible)
TPR@FPR 1 %, moyenne (min–max). Le seuil est pris sur le test pour chaque modèle (comparaison à FPR égal) : ce n'est pas un seuil fixé à l'avance sur la validation.

| Modèle | Test complet | Test strict | PR-AUC (complet) |
|---|---|---|---|
| Graphe d'hôtes, principal (`mlp_feat_det_v3`) | 0,936 (0,932–0,940) | 0,924 (0,877–0,979) | 0,967 (0,960–0,976) |
| Graphe IP+port (`e6_B1_det_v3`) | 0,756 (0,588–0,948) | 0,886 (0,804–0,940) | 0,914 (0,872–0,974) |
| MLP sans graphe (`mlp_only_det_v3`) | 0,411 (0,355–0,512) | 0,597 (0,576–0,618) | 0,714 (0,677–0,781) |
| XGBoost (rapport de M4) | 0,988 | n/d | n/d |
| Random Forest (rapport de M4) | 0,982 | n/d | n/d |

Les valeurs XGBoost et Random Forest sont reprises des rapports de M4, non recalculées ici.

- **Graphe contre MLP sans graphe** : écart net (le pire cas du graphe est au-dessus du meilleur cas du MLP). Le MLP reste très en dessous de XGBoost sur les mêmes features, donc il est peut-être mal optimisé dans ce montage (snapshots comme lots) : la comparaison vaut pour un MLP entraîné dans le même montage.
- **Hôtes contre IP+port (E6)** : hôtes meilleur sur 4 graines sur 5 (test complet) et 3 sur 5 (test strict, plages qui se chevauchent). Écart indicatif, non testé statistiquement ici (protocole de M2).
- **Remappage (E6)** : réentraînés sans remappage, hôtes 0,860 (0,754–0,933) et IP+port 0,655 (0,489–0,882). Le modèle ne dépendant pas de la numérotation des nœuds, cet écart est probablement dû à la variabilité d'entraînement : la plage étroite du modèle principal la sous-estime sans doute. Hôtes reste devant IP+port dans les deux cas.
- **Face à XGBoost et au Random Forest** : le graphe reste en dessous au global.
- **Par attaque** (diagnostic, seuil pris sur le test) : le graphe d'hôtes détecte 13 à 23 % des flux Bot, contre 0 % pour le MLP sans graphe et pour XGBoost. Le graphe IP+port donne 99,6 % sur une seule graine et 0 % sur quatre : résultat non fiable. La détection de DoS Hulk et de DDoS varie selon la graine.
- **Entraînement** : courbes dans `reports/figures/training_curves_v3.png`. La validation V3 ne contient ni DDoS, ni DoS Hulk, ni PortScan : sa PR-AUC n'est pas représentative du test complet.

## 7. Explicabilité (GNNExplainer, version M1)
Masque unique par flux (appliqué aux deux sens du modèle), masque sur les features du flux expliqué, sous-graphe à 2 sauts vérifié identique au snapshot complet. Validation par retrait des éléments jugés importants, comparée à un retrait aléatoire (graine 42, 10 flux par classe : Bot, PortScan, DoS Hulk, plus un témoin bénin).

- Retirer les features les mieux notées baisse la probabilité de la classe bien plus que le retrait aléatoire (Bot : baisse moyenne de 0,72 pour 5 features, contre 0,04 au hasard).
- Retirer les flux voisins les mieux notés ne bat pas le hasard de façon régulière : l'explication par le graphe n'est pas validée.
- Limites : diagnostic local sur une graine, mise à 0 d'une feature (= moyenne du train, features standardisées à queues lourdes) qui sort de la distribution, seuil pris sur le test, adaptation de GNNExplainer aux arêtes à interpréter avec prudence.

## 8. Limites
CIC-IDS2017 est ancien et ses labels sont imparfaits. Un seul jeu de données : la généralisation n'est pas démontrée. Seuils pris sur le test pour les comparaisons à FPR égal. 5 graines, sans test statistique dans cette fiche. Écart de causalité du pas de 15 s à valider à quatre.
