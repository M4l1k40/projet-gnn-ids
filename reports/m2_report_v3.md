# Synthèse Évaluation M2 — Variantes V3

## 1. Tableau comparatif multi-graines (test complet et test strict)

  model_dir              tag  n_seeds  pr_auc_mean  pr_auc_std  roc_auc_mean  roc_auc_std  tpr_at_fpr_0.01_mean  tpr_at_fpr_0.01_std  fpr_at_tpr_0.95_mean  fpr_at_tpr_0.95_std  f1_mean  f1_std  strict_pr_auc_mean  strict_pr_auc_std  strict_tpr_at_fpr_0.01_mean  strict_tpr_at_fpr_0.01_std
e_graphsage         e6_B1_v3        5       0.8923      0.0818        0.9841       0.0119                0.7965               0.2052                0.0721               0.0593   0.7034  0.1630              0.8992             0.0738                       0.8119                      0.1352
e_graphsage      mlp_feat_v3        5       0.9647      0.0205        0.9950       0.0015                0.9229               0.0938                0.0172               0.0151   0.8508  0.1277              0.9586             0.0259                       0.9417                      0.0724
e_graphsage mlp_only_long_v3        5       0.7065      0.0326        0.9514       0.0053                0.3873               0.0225                0.1796               0.0160   0.4785  0.0086              0.7606             0.0116                       0.6126                      0.0286
 xgboost_v3   xgb_bin_b0__v3       10       0.9936      0.0004        0.9987       0.0002                0.9881               0.0003                0.0002               0.0000   0.9711  0.0006              0.9872             0.0006                       0.9784                      0.0005
 xgboost_v3  xgb_bin_v2a__v3       10       0.9986      0.0001        0.9997       0.0000                0.9967               0.0002                0.0003               0.0000   0.9642  0.0010              0.9958             0.0002                       0.9926                      0.0005
 xgboost_v3  xgb_bin_v2b__v3       10       0.9828      0.0013        0.9956       0.0006                0.9386               0.0033                0.0172               0.0035   0.9357  0.0018              0.9546             0.0033                       0.8971                      0.0035

## 2. Recall moyen et écart-type par type d'attaque

  model_dir              tag  Bot_mean  Bot_std  DDoS_mean  DDoS_std  DoS Hulk_mean  DoS Hulk_std  DoS Slowhttptest_mean  DoS Slowhttptest_std  DoS slowloris_mean  DoS slowloris_std  FTP-Patator_mean  FTP-Patator_std  Infiltration_mean  Infiltration_std  PortScan_mean  PortScan_std  SSH-Patator_mean  SSH-Patator_std  Web Attack - Brute Force_mean  Web Attack - Brute Force_std  Web Attack - XSS_mean  Web Attack - XSS_std
e_graphsage         e6_B1_v3    0.0000   0.0000     0.8516    0.1282         0.5092        0.3126                 0.8896                0.0043              0.9804             0.0108            0.9829           0.0150             0.0222            0.0497         0.4023        0.3778            0.9846           0.0170                         0.8946                        0.0804                 0.9242                0.1050
e_graphsage      mlp_feat_v3    0.1244   0.0298     0.8249    0.0980         0.7545        0.2771                 0.8933                0.0005              0.9333             0.1412            0.9996           0.0003             0.2667            0.2166         0.8009        0.4395            1.0000           0.0000                         0.9685                        0.0349                 0.9273                0.0930
e_graphsage mlp_only_long_v3    0.0000   0.0000     0.7481    0.0115         0.3137        0.0098                 0.3217                0.3109              0.6860             0.1232            0.6944           0.1652             0.2222            0.0786         0.0262        0.0321            0.4861           0.0031                         0.3277                        0.3931                 0.2879                0.3770
 xgboost_v3   xgb_bin_b0__v3    0.0000   0.0000     0.9978    0.0001         0.9911        0.0001                 0.9976                0.0003              0.9902             0.0007            0.9962           0.0000             0.9222            0.0537         0.9997        0.0000            0.9901           0.0018                         1.0000                        0.0000                 0.9697                0.0000
 xgboost_v3  xgb_bin_v2a__v3    0.9958   0.0000     0.9978    0.0000         0.9954        0.0011                 0.9991                0.0003              0.9887             0.0008            0.9962           0.0000             1.0000            0.0000         0.9999        0.0000            0.9992           0.0000                         1.0000                        0.0000                 0.9545                0.0000
 xgboost_v3  xgb_bin_v2b__v3    0.9958   0.0000     0.9978    0.0000         0.8262        0.0074                 0.3324                0.0007              0.8839             0.0008            0.6187           0.1340             1.0000            0.0000         0.9998        0.0000            0.7212           0.1227                         0.7981                        0.2579                 0.7500                0.2741

## 3. Bootstrap en blocs temporels (graines 42–46)

  model_dir              tag  seed  pr_auc_est  pr_auc_ci95_low  pr_auc_ci95_high  f1_est  f1_ci95_low  f1_ci95_high
e_graphsage      mlp_feat_v3    42      0.9703           0.9436            0.9814  0.6345       0.4501        0.8210
e_graphsage      mlp_feat_v3    43      0.9782           0.9604            0.9890  0.9301       0.8827        0.9735
e_graphsage      mlp_feat_v3    44      0.9773           0.9482            0.9897  0.9255       0.8591        0.9530
e_graphsage      mlp_feat_v3    45      0.9288           0.8586            0.9566  0.8338       0.6567        0.9186
e_graphsage      mlp_feat_v3    46      0.9689           0.9477            0.9838  0.9302       0.8742        0.9786
e_graphsage mlp_only_long_v3    42      0.6936           0.5766            0.8285  0.4695       0.3293        0.6505
e_graphsage mlp_only_long_v3    43      0.7365           0.5960            0.8381  0.4878       0.2764        0.6729
e_graphsage mlp_only_long_v3    44      0.7461           0.6130            0.8330  0.4692       0.2912        0.6314
e_graphsage mlp_only_long_v3    45      0.6782           0.4681            0.7677  0.4826       0.3452        0.6468
e_graphsage mlp_only_long_v3    46      0.6780           0.5766            0.8102  0.4836       0.3244        0.6659
e_graphsage         e6_B1_v3    42      0.8936           0.8152            0.9511  0.7166       0.5992        0.8350
e_graphsage         e6_B1_v3    43      0.8525           0.7720            0.9217  0.6256       0.4926        0.7659
e_graphsage         e6_B1_v3    44      0.9491           0.8963            0.9732  0.6924       0.4939        0.8091
e_graphsage         e6_B1_v3    45      0.7788           0.5907            0.8572  0.5208       0.3105        0.6850
e_graphsage         e6_B1_v3    46      0.9875           0.9780            0.9946  0.9615       0.9199        0.9845
 xgboost_v3   xgb_bin_b0__v3    42      0.9929           0.9701            0.9993  0.9713       0.9412        0.9801
 xgboost_v3   xgb_bin_b0__v3    43      0.9940           0.9791            0.9995  0.9711       0.9503        0.9816
 xgboost_v3   xgb_bin_b0__v3    44      0.9934           0.9831            0.9995  0.9705       0.9555        0.9813
 xgboost_v3   xgb_bin_b0__v3    45      0.9941           0.9753            0.9995  0.9719       0.9262        0.9823
 xgboost_v3   xgb_bin_b0__v3    46      0.9939           0.9813            0.9993  0.9716       0.9523        0.9834

## 4. Tests statistiques appariés et corrections Holm / BH

                     comparison                        test    statistic  p_value_raw                                      detail  p_value_holm  p_value_bh
mlp_feat_v3 vs mlp_only_long_v3 wilcoxon_pr_auc_seeds_42_46     0.000000       0.0625             median_diff=0.250581, n_pairs=5          0.25      0.0625
mlp_feat_v3 vs mlp_only_long_v3     wilcoxon_f1_seeds_42_46     0.000000       0.0625             median_diff=0.442336, n_pairs=5          0.25      0.0625
mlp_feat_v3 vs mlp_only_long_v3              mcnemar_seed42  5367.078143       0.0000 n01=3062, n10=12077, method=chi2_continuity          0.00      0.0000
  mlp_feat_v3 vs xgb_bin_b0__v3 wilcoxon_pr_auc_seeds_42_46     0.000000       0.0625            median_diff=-0.022609, n_pairs=5          0.25      0.0625
  mlp_feat_v3 vs xgb_bin_b0__v3     wilcoxon_f1_seeds_42_46     0.000000       0.0625            median_diff=-0.045022, n_pairs=5          0.25      0.0625
  mlp_feat_v3 vs xgb_bin_b0__v3              mcnemar_seed42 21086.827489       0.0000 n01=27879, n10=2548, method=chi2_continuity          0.00      0.0000
