# Décisions de méthode (règle R3)

Document à signer à quatre. Les valeurs de la colonne « Proposition M4 » sont
celles actuellement appliquées dans le dépôt (`configs/data.yaml` et rapports).
Une case cochée signifie que l'équipe accepte la décision ; toute modification
ensuite est discutée à quatre et documentée ici.

Données de référence : **V3** (`data/processed_v3/`, `models/scaler_v3.joblib`).

| # | Décision | Proposition M4 | Justification et source | M1 | M2 | M3 | M4 |
|---|---|---|---|:-:|:-:|:-:|:-:|
| 1 | Découpage de référence | V3 : coupures par segment d'attaque, flux BENIGN rattachés à la fenêtre officielle qui les contient | Le découpage 60/15/25 du guide laisse 1 classe sur 15 exploitable en multiclasse ([class_by_split.md](../reports/class_by_split.md)) ; V2 étire les fenêtres d'attaque ([split_v3.md](../reports/split_v3.md)) | ☐ | ☐ | ☐ | ☐ |
| 2 | Gap entre blocs | 3 minutes (`split.final.gap_minutes`) | Durée maximale d'un flux : 120 s ([gap_suggestion.md](../reports/gap_suggestion.md)) | ☐ | ☐ | ☐ | ☐ |
| 3 | Seuil d'exploitabilité d'une classe | au moins 50 flux dans train et test (`min_flows_per_block`) | 11 classes retenues en multiclasse ([configs/classes.yaml](../configs/classes.yaml)) | ☐ | ☐ | ☐ | ☐ |
| 4 | Réglage des hyperparamètres | validation croisée purgée à 5 plis, pas la validation seule | Des classes d'attaque entières sont absentes de la validation V3, par exemple DDoS, DoS Hulk et PortScan ([split_v3.md](../reports/split_v3.md)) | ☐ | ☐ | ☐ | ☐ |
| 5 | Choix du seuil de décision | FPR de 1 % sur prédictions hors-pli | Écart au guide (seuil sur validation) ; voir [xgboost_v3.md](../reports/xgboost_v3.md) | ☐ | ☐ | ☐ | ☐ |
| 6 | Labels | labels d'origine ; labels d'audit en analyse de sensibilité uniquement | Écarts d'audit non confirmés comme erreurs ([label_audit.md](../reports/label_audit.md)) | ☐ | ☐ | ☐ | ☐ |
| 7 | Test | test complet et test strict (`seen_in_train == False`) rapportés séparément | 22,7 % du test a un vecteur identique au train dans la même classe ([leakage_report.md](../reports/leakage_report.md)) | ☐ | ☐ | ☐ | ☐ |
| 8 | Normalisation | `standard` ajustée sur train V3 ; log-z reste une option expérimentale | Audit du scaler : [resume_v3.md](../reports/scaler_audit/resume_v3.md) ; [normalization_v3_logz.md](../reports/normalization_v3_logz.md) | ☐ | ☐ | ☐ | ☐ |
| 9 | Colonnes exclues des features | `flow_id`, IP, `src_port`, `dst_port`, `ts_end`, labels, méta | Plus strict que le guide (qui ne cite que le port source) | ☐ | ☐ | ☐ | ☐ |
| 10 | Durées de flux négatives ou nulles | conservées (115 flux) | Le guide n'impose rien ; voir [data_card.md](../reports/data_card.md) | ☐ | ☐ | ☐ | ☐ |
| 11 | Graines | 10 graines, 42 à 51, pour XGBoost et Random Forest | Guide : 5 à 10 graines | ☐ | ☐ | ☐ | ☐ |
| 12 | Flux du gap | absents des splits finaux | Évite le chevauchement des attaques entre blocs | ☐ | ☐ | ☐ | ☐ |
| 13 | Classes multiclasse | liste de `configs/classes.yaml` ; Heartbleed, Infiltration, SQL injection exclues | Classes trop rares pour les trois blocs | ☐ | ☐ | ☐ | ☐ |

## À décider à quatre, hors responsabilité de M4

| # | Décision | Qui |
|---|---|---|
| 14 | Pas de glissement et taille W des fenêtres causales (60 s, 5 min) | M2, M1 |
| 15 | Mode inductif causal : contexte autorisé pour le graphe de test | M1 |
| 16 | Représentation du graphe de référence : hôtes ou IP+port | M1 |
| 17 | Métriques et tests statistiques retenus (bootstrap en blocs, Wilcoxon, McNemar) | M2 |

## Historique

| Date | Modification | Décidé par |
|---|---|---|
| | | |
