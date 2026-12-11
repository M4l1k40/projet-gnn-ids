# M2 : section résultats (brouillon)

Auteur : M2 (évaluation). À relire par l'équipe avant assemblage du rapport final.

## 1. Protocole

- **Test** : 631 557 flux, dont 52 200 attaques (8,27 %), identique pour tous les modèles.
- **Graines** : 42 à 46 (5 par modèle). XGBoost et Random Forest disposent de 10 graines dans le tableau 2 ; les comparaisons appariées (tableau 3) n'utilisent que les graines 42 à 46.
- **GNN (GraphSAGE, GAT, GCN)** : graphe d'hôtes (représentation A), fenêtres causales de 60 s avec un pas de 15 s, 25 % du train, accumulation de 8 snapshots par pas de gradient, clipping à 1,0, 15 époques au plus, early stopping (patience 5), exécution déterministe (1 thread, algorithmes déterministes). Le seuil de décision est choisi sur la validation.
- **Incertitude** : bootstrap apparié par blocs temporels de 5 minutes (162 blocs non vides), 2000 tirages, sur la **différence** de métrique entre deux modèles. Deux intervalles à 95 % : blocs seuls, puis blocs et graines rééchantillonnés. Correction de Holm sur 14 comparaisons, par métrique.

## 2. Résultats globaux (moyenne ± écart-type sur les graines)

| Modèle | PR-AUC | TPR @ FPR 1 % | FPR @ TPR 95 % |
|---|---|---|---|
| XGBoost (10 graines) | 0,9936 ± 0,0004 | 0,9881 ± 0,0003 | 0,0002 ± 0,0000 |
| GCN | 0,9896 ± 0,0020 | 0,9831 ± 0,0031 | 0,0009 ± 0,0011 |
| Random Forest (10 graines) | 0,9885 ± 0,0002 | 0,9818 ± 0,0013 | 0,0005 ± 0,0000 |
| GAT | 0,9852 ± 0,0048 | 0,9653 ± 0,0182 | 0,0041 ± 0,0080 |
| E-GraphSAGE (M1, hôtes) | 0,9671 ± 0,0059 | 0,9356 ± 0,0041 | 0,0219 ± 0,0126 |
| GraphSAGE | 0,9665 ± 0,0143 | 0,9349 ± 0,0828 | 0,0180 ± 0,0261 |
| MLP sans graphe (M1) | 0,7145 ± 0,0414 | 0,4109 ± 0,0592 | 0,1632 ± 0,0230 |

Le F1 n'est pas comparé : il dépend d'un seuil qui varie d'une graine à l'autre (écarts-types de 0,07 à 0,13 pour les GNN).

## 3. Comparaisons appariées (différence A moins B, PR-AUC)

| A | B | Δ | IC 95 % (blocs + graines) | p (Holm) |
|---|---|---|---|---|
| GCN | XGBoost | −0,0041 | [−0,0244 ; +0,0012] | 0,948 |
| GAT | XGBoost | −0,0084 | [−0,0451 ; −0,0009] | 0,121 |
| GraphSAGE | XGBoost | −0,0272 | [−0,1055 ; −0,0052] | 0,052 |
| GCN | Random Forest | +0,0011 | [−0,0151 ; +0,0078] | 1,000 |
| GAT | Random Forest | −0,0033 | [−0,0349 ; +0,0039] | 1,000 |
| GraphSAGE | Random Forest | −0,0220 | [−0,0973 ; +0,0008] | 0,531 |
| E-GraphSAGE (M1) | XGBoost | −0,0266 | [−0,0824 ; −0,0067] | 0,060 |
| GCN | E-GraphSAGE (M1) | +0,0225 | [−0,0007 ; +0,0708] | 0,531 |
| GAT | E-GraphSAGE (M1) | +0,0181 | [−0,0112 ; +0,0602] | 0,948 |
| GraphSAGE | E-GraphSAGE (M1) | −0,0006 | [−0,0706 ; +0,0414] | 1,000 |
| E-GraphSAGE (M1) | MLP sans graphe (M1) | +0,2526 | [+0,1014 ; +0,4302] | **0,014** |
| GCN | GAT | +0,0044 | [−0,0024 ; +0,0255] | 0,948 |
| GCN | GraphSAGE | +0,0231 | [+0,0028 ; +0,0895] | 0,150 |
| GAT | GraphSAGE | +0,0187 | [−0,0059 ; +0,0811] | 0,861 |

Seule comparaison significative après correction : E-GraphSAGE contre le MLP sans graphe de M1 (PR-AUC et FPR@TPR95 %). Pour la valeur de cet écart, voir les réserves de la section 6.

## 4. Recall par attaque (seuil choisi sur la validation, moyenne sur 5 graines)

| Classe (flux de test) | XGBoost | RF | GCN | GAT | GraphSAGE | E-GraphSAGE (M1) |
|---|---|---|---|---|---|---|
| PortScan (20 046) | 1,000 | 0,998 | 0,829 | 0,980 | 0,360 | 0,996 |
| DoS Hulk (14 152) | 0,991 | 0,986 | 0,997 | 0,992 | 0,896 | 0,669 |
| DDoS (12 501) | 0,998 | 0,997 | 1,000 | 1,000 | 0,904 | 0,789 |
| FTP-Patator (1 579) | 0,996 | 0,997 | 0,993 | 0,999 | 0,998 | 0,999 |
| DoS Slowhttptest (1 205) | 0,998 | 0,916 | 0,883 | 0,883 | 0,885 | 0,894 |
| SSH-Patator (1 192) | 0,990 | 0,975 | 0,723 | 0,656 | 0,743 | 0,995 |
| DoS slowloris (714) | 0,990 | 0,982 | 0,883 | 0,855 | 0,721 | 0,996 |
| Bot (476) | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 | 0,117 |
| Web Attack - Brute Force (260) | 1,000 | 1,000 | 0,941 | 0,932 | 0,938 | 0,942 |
| Web Attack - XSS (66) | 0,970 | 0,906 | 0,858 | 0,821 | 0,858 | 0,827 |
| Infiltration (9) | non interprété | | | | | |

Ces recalls n'ont pas d'intervalle de confiance. Web Attack - XSS (66 flux) se lit avec prudence ; Infiltration (9 flux) n'est pas interprétable.

## 5. Interprétation

1. **Aucun modèle de graphe ne dépasse significativement les arbres sur le PR-AUC global.** GCN n'est pas distinguable de XGBoost (Δ = −0,004) ni du Random Forest (Δ = +0,001). GAT et GraphSAGE sont en retrait, sans que l'écart soit significatif après correction (p Holm = 0,121 et 0,052).
2. **Entre les trois convolutions, aucune différence n'est significative après correction.** GraphSAGE est le plus instable d'une graine à l'autre.
3. **Le PR-AUC global masque des profils différents par attaque.** GCN et GAT égalent les arbres sur les plus gros volumes (DDoS, DoS Hulk) ; une explication par le contexte de voisinage est une hypothèse, non testée ici. En revanche, les GNN sont en retrait sur SSH-Patator, DoS slowloris, DoS Slowhttptest et les attaques web, et GraphSAGE et GCN sur PortScan. Le modèle E-GraphSAGE de M1 est complémentaire (très bon sur SSH-Patator, slowloris et PortScan, faible sur DDoS et Hulk).
4. **La classe Bot (476 flux) n'est détectée par aucun modèle, arbres compris.** La cause (split, labels, nature de l'attaque) reste à établir avec M4.

## 6. Limites

- **Faible puissance** : 5 graines et 162 blocs. « Pas de différence détectable » ne signifie pas « équivalent » : les intervalles n'excluent pas un avantage de XGBoost de l'ordre de 0,02 de PR-AUC.
- **Comparaison arbres contre GNN déséquilibrée** : les GNN utilisent 25 % du train et des hyperparamètres ajustés sur un seul cas problématique (GraphSAGE, graine 44, sur la validation) ; XGBoost est tuné. L'écart observé peut en partie venir de là. Le protocole d'entraînement de M1 (100 % du train) diffère aussi.
- **Consultation du test pendant la mise au point** : un diagnostic comparant deux réglages sur le test a été consulté. Le choix final (accumulation et clipping) repose sur la courbe de validation.
- **Valeur du gain « graphe » chez M1** : le MLP sans graphe est très en dessous de XGBoost (PR-AUC 0,71 contre 0,99) malgré des features comparables. L'écart de +0,25 est donc mesuré par rapport à une référence sans graphe faible ; sa construction est à confirmer avec M1.
- **Représentativité du jeu de test** : environ 91,7 % des flux sont bénins, et seules 5 journées de CIC-IDS2017 sont concernées. Un score élevé ne prouve pas une bonne détection en conditions réelles.
- **Recalls par attaque sans intervalle de confiance**, et au seuil de validation propre à chaque graine.

## 7. Ce qui n'est pas réalisé (côté M2)

- **E4** (fenêtres causales) : seule l'analyse du coût des fenêtres de 60 s et 5 min sur la validation est faite ; aucun modèle n'a été évalué en 5 min ni sans fenêtre.
- **E5** (généralisation par groupe) pour les GNN : non réalisé ; des prédictions XGBoost par split de groupe existent (M4).
- **E2** (multiclasse) pour les GNN : non réalisé ; les modèles GNN sont binaires.
- **GNNExplainer** : prototype livré à M1, testé sur un graphe aléatoire avec un modèle non entraîné, jamais appliqué à un modèle entraîné.
- **Fiche de lecture de l'article** (El Mahdaouy et al.) et **section validité** : brouillons rédigés (`reports/m2_fiche_el_mahdaouy.md`, `reports/m2_section_validite.md`). Il reste à faire confirmer par M4 et M1 les points marqués « à confirmer » avant de consolider le rapport de fuite.
- **Performance par jour** : script prêt (`scripts/run_m2_perf_over_time.py`), résultats à intégrer une fois le script lancé.
