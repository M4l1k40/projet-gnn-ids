# projet-gnn-ids

Détection d'intrusions réseau par graphes de neurones (GNN) sur CIC-IDS2017.
Projet d'équipe à quatre : M1 graphe, M2 évaluation, M3 auto-supervisé et démo,
M4 données. Le guide de référence est le *Guide du projet V3*.

## 1. Règle d'or : tout le monde utilise les mêmes données (V3)

Pour que les modèles soient comparables (expérience E3 : graphe contre Random
Forest, mêmes flux, mêmes features), **toute l'équipe entraîne et évalue sur la
variante V3**. Aucune autre variante n'est utilisée sans accord de l'équipe.

| Élément | Valeur de référence |
|---|---|
| Données | `data/processed_v3/` (`train`, `val`, `test`, `meta`, `folds`) |
| Scaler | `models/scaler_v3.joblib` (ajusté sur le train V3 seul) |
| Features | 69, dans l'ordre de `models/features.json` |
| Labels | d'origine (`label_bin`, `label_multi`) |
| Test | complet, plus le test strict (`seen_in_train == False`) en analyse séparée |
| Graine du pipeline | 42 (déterministe) |

Les variantes `data/processed/` (V2, jugée défaillante : fenêtres d'attaque
étirées) et `data/processed_v3_logz/` (log-z, expérimentale) existent mais **ne
sont pas** des références. Les accéder demande un `variant="v2"` ou
`variant="v3_logz"` explicite dans le code.

Les Parquet ne sont pas versionnés : chacun les régénère (section 3) ou les
reçoit par le lien partagé (section 3 bis), puis **vérifie ses chiffres de
contrôle** (section 4).

## 2. Installation

Sous PowerShell (Windows) ou WSL2 (Ubuntu), Python 3.10 ou plus :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Sous WSL2 : `source .venv/bin/activate` à la place de l'activation Windows.
Pour PyTorch et PyTorch Geometric (M1, M2, M3), choisir la commande adaptée à
votre matériel dans la documentation officielle avant d'installer le reste.
`torch` n'est pas nécessaire pour la partie données (M4) : les tests de
`test_encoder.py`, `test_graph_causal.py` et `test_heads.py` le demandent.

Tests sans PyTorch :

```powershell
python -m pytest -q --ignore=tests/test_encoder.py --ignore=tests/test_graph_causal.py --ignore=tests/test_heads.py
```

## 3. Obtenir les données V3

Placer les huit CSV de `GeneratedLabelledFlows` dans
`data/raw/GeneratedLabelledFlows/TrafficLabelling/`, puis, depuis la racine du
dépôt, dans cet ordre :

```powershell
python -m src.data.build          # nettoyage, horodatages, split V2, scaler, fuite
python -m src.data.relabel        # audit des labels (label_audit.parquet)
python -m src.data.labels_v2      # labels_v2.parquet (requis par la construction V3)
python -m src.data.split_v3       # split V3, scaler_v3.joblib, rapport
python -m src.data.p2             # plis P2/E5 (seulement pour l'expérience E5)
```

Ne pas utiliser `--force` sur une première génération : l'option réécrit les
sorties existantes. Si une étape signale des sorties déjà présentes, ne la
relancez pas. La durée et la mémoire d'une génération complète ne sont pas
mesurées dans les rapports du dépôt.

### 3 bis. Alternative : archive partagée

M4 dépose une archive des données déjà générées. Pour l'utiliser :

- Remise : par clé USB (M4), fichier `donnees_v3.zip`.
- MD5 de l'archive : `3BA18AE3EBC7EBD4971A31A76F068172`
- Décompresser à la racine du dépôt. Elle contient `data/processed_v3/` et
  `models/scaler_v3.joblib`.

Vérifier la somme avec `Get-FileHash <archive> -Algorithm MD5`, puis faire les
contrôles de la section 4.

## 4. Vérifier que vous avez les mêmes données que M4

Chiffres de contrôle V3 :

| Bloc | Lignes |
|---|---:|
| train | 1 649 128 |
| val | 241 111 |
| test | 631 557 |
| Source `clean.parquet` | 2 827 677 |
| Conservés V3 / perdus en gap | 2 521 796 / 305 881 |
| Features | 69 |

```python
import pyarrow.parquet as pq
from src.utils.config import load_config

dossier = load_config()["paths"]["processed_v3"]
attendu = {"train": 1_649_128, "val": 241_111, "test": 631_557}
for nom, n in attendu.items():
    lignes = pq.ParquetFile(f"{dossier}/{nom}.parquet").metadata.num_rows
    print(nom, lignes, "OK" if lignes == n else f"ERREUR (attendu {n})")
```

Les effectifs par classe et par bloc sont dans
[reports/split_v3.md](reports/split_v3.md). Les empreintes SHA des Parquet ne
sont pas comparées : deux régénérations peuvent différer octet par octet sans
différer en contenu. Si un chiffre ne correspond pas, ne lancez aucun
entraînement : prévenez M4.

## 5. Charger les données

Utiliser uniquement les fonctions de [src/data/access.py](src/data/access.py).
La variante par défaut est `v3`.

```python
from src.data.access import feature_names, load_split, strict_test_mask

features = feature_names()                       # 69 noms, ordre canonique
train = load_split("train", columns=[*features, "label_bin", "label_multi"])
test = load_split("test", columns=["flow_id", *features, "label_bin"])
test_strict = test.loc[strict_test_mask()]       # seen_in_train == False
```

| Je veux… | J'utilise… |
|---|---|
| Entraîner | `load_split("train")` et `feature_names()` |
| Régler par CV purgée | `get_cv_fold(k)` : positions train/validation dans l'ordre de `train.parquet` |
| Mesure finale | `load_split("test")` une fois modèle et seuils fixés |
| Test strict | `strict_test_mask()` |
| Métadonnées | `load_meta()` |
| Labels d'audit (sensibilité) | `load_audit_labels(split)` |
| Expérience E5 | `load_p2_fold("day_Tuesday")` ou `load_p2_fold("family_dos")` |

Les clés de jointure sont `flow_id` : ne jamais joindre par position seule.

## 6. Règles anti-fuite

- Utiliser exactement `feature_names()` et conserver leur ordre.
- Ne jamais ajouter aux features : `flow_id`, IP, ports (`src_port` **et**
  `dst_port`), `ts_end`, labels, méta.
- Scaler ajusté sur le train seul : ne jamais le réajuster sur val ou test.
- Seuils et hyperparamètres choisis sans le test (validation ou CV purgée).
- Graphe de test causal : aucune arête vers un flux postérieur, aucun label de
  test utilisé comme entrée.
- Sous-échantillonnage du BENIGN : entraînement uniquement, jamais le test.
- Préciser dans chaque rapport la version des labels, la variante de données
  et le seuil utilisés.

## 7. Prédictions

Format commun (`PREDICTION_COLUMNS` dans [src/data/schema.py](src/data/schema.py)) :
`flow_id`, `y_true`, `y_pred`, `score`, `recon_error`, `seed`.

- Écrire dans `predictions/<modèle>/` (pas ailleurs), un fichier par graine ou
  une colonne `seed` identifiable.
- Pour E-GraphSAGE : `python -m src.models.train_egraphsage ... --out predictions/e_graphsage`.
- Les prédictions ne sont pas versionnées. M4 partage les siennes (XGBoost,
  Random Forest, multiclasse, P2) via : clé USB de M4, fichier `predictions_m4.zip` (MD5 `E76862F96753DD30608E7BFFE0F9A0E8`).
  Décompresser à la racine du dépôt.
- M2 lit tous les fichiers de `predictions/` avec un script unique.

## 8. Ce qui est déjà fait

| Rôle | Contenu dans le dépôt |
|---|---|
| M4 | nettoyage, horodatages, splits V2/V3, scalers, fuite, audit des labels, plis CV, P2, XGBoost, Random Forest, SHAP, multiclasse |
| M1 | construction du graphe causal, E-GraphSAGE, encodeur, entraînement, tests ; voir [docs/M1_fiche_synthese.md](docs/M1_fiche_synthese.md) |
| M2 | à venir : `src/eval/` (métriques, bootstrap, tests statistiques), GraphSAGE/GAT/GCN, fenêtres |
| M3 | à venir : MAE, dashboard (`app/`), démo Zeek (`src/zeek/`) |

Documentation des données : [docs/DONNEES.md](docs/DONNEES.md) (schéma, pièges,
décisions R3 à signer, dépannage).

### Résultats provisoires (test V3, labels d'origine)

| Expérience | Résultat principal | Source |
|---|---|---|
| XGBoost binaire | PR-AUC 0,9936 ± 0,0004 ; TPR à FPR ≤ 1 % : 0,9881 ± 0,0003 | [reports/xgboost_v3.md](reports/xgboost_v3.md) |
| Random Forest binaire | PR-AUC 0,9885 ± 0,0002 ; TPR à FPR ≤ 1 % : 0,9818 ± 0,0013 | [reports/rf_v3.md](reports/rf_v3.md) |
| Multiclasse XGBoost (test strict) | Macro-F1 avec/sans Bot : 0,6914 / 0,7606 | [reports/multiclass_v3.md](reports/multiclass_v3.md) |
| Multiclasse RF (test strict) | Macro-F1 avec/sans Bot : 0,6699 / 0,7369 | [reports/multiclass_v3.md](reports/multiclass_v3.md) |
| XGBoost P2, vendredi | PR-AUC 0,75307 ; TPR à FPR ≤ 1 % : 0,2848 | [reports/xgboost_p2.md](reports/xgboost_p2.md) |

Ce sont des résultats de banc de test CIC-IDS2017 avec labels d'origine ; ils ne
démontrent pas une généralisation en production.

## 9. Limites à annoncer

- Labels d'origine imparfaits : Bot et PortScan diffèrent des règles d'audit
  ([reports/label_audit.md](reports/label_audit.md)) ; les labels corrigés ne
  sont qu'une analyse de sensibilité.
- Fuite potentielle : 22,7 % du test a un vecteur identique au train dans la
  même classe (PortScan 98 %) ; d'où le test strict
  ([reports/leakage_report.md](reports/leakage_report.md)).
- Classes rares (Heartbleed, Infiltration, SQL injection) inutilisables en
  multiclasse ; la liste est dans `configs/classes.yaml`.
- Les splits V3 contiennent des plis zéro-shot après purge : les métriques CV ne
  représentent pas toutes les classes.
- La normalisation standard reste le défaut ; log-z est expérimental.
- Les validations à quatre restent à signer (section 10 de `docs/DONNEES.md`).

## 10. Structure

```text
configs/              Configuration YAML du projet
data/raw/             Données sources (non versionnées)
data/interim/         Données intermédiaires (non versionnées)
data/processed/       Split V2 (non versionné, non référence)
data/processed_v3/    Split V3, RÉFÉRENCE (non versionné)
data/processed_v3_logz/ Variante log-z (non versionnée)
models/               Scalers, modèles, liste des features
predictions/          Prédictions au format commun (non versionnées)
src/data/             Données : nettoyage, splits, accès
src/graph/            Graphe causal (M1)
src/models/           Modèles (M1, M2, M3, M4)
src/eval/             Évaluation (M2)
src/explain/          Explicabilité
src/zeek/             Intégration Zeek (M3)
src/utils/            Utilitaires partagés
app/                  Application (M3)
tests/                Tests
reports/              Rapports générés
docs/                 Documentation
```

Les suffixes de sortie distinguent `_v3`, `_multi`, `_p2`, `_rf` et `_logz`.

## 11. Règles de travail

- Ne pas coder de chemin de données en dur : déclarer chemins et paramètres dans
  `configs/*.yaml` et les charger via la configuration.
- Chaque membre travaille sur sa propre branche ; toute modification passe par
  une pull request relue par le consommateur du livrable.
- Toute modification d'un format (schéma, prédictions, graphe) est discutée à
  quatre.
- Avant chaque résultat : vérifier la checklist anti-fuite (section 6) et les
  chiffres de contrôle (section 4).

## 12. Références (à vérifier avant citation)

- Lo et al. (2022), *E-GraphSAGE*, IEEE/IFIP NOMS.
- Guerra et al. (2025), *GraphIDS*, arXiv:2509.16625.
- El Mahdaouy et al. (2026), arXiv:2602.05594.
- Pekár, Plný et Hynek (2026), arXiv:2601.04089.
- Engelen et al. (2021), *Troubleshooting an Intrusion Detection Dataset: The CICIDS2017 Case Study*.
- Sharafaldin, Habibi Lashkari et Ghorbani (2018), CIC-IDS2017,
  [page dataset UNB](https://www.unb.ca/cic/datasets/ids-2017.html).