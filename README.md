# Détection d'attaques DDoS dans un réseau IoT

**NSL-KDD · PySpark MLlib · Docker** — projet Big Data, ING-5 SSIR, 2026-2027

Peut-on détecter des attaques avec **18 variables au lieu de 41**, sans perdre en performance ?
Ce projet réimplémente sous PySpark la démarche de Nawaz et al. (2025) avec trois modèles légers :
Random Forest, Régression Logistique et Naive Bayes.

![Chaîne de traitement](rapport/figures/pipeline.png)

## Résultats

### Test interne (20 % de `KDDTrain+`)

| Modèle | Variables | Accuracy | F1 |
|---|---|---|---|
| Random Forest | 41 | 99,69 % | 0,9969 |
| **Random Forest** | **18** | **99,73 %** | **0,9973** |
| Régression Logistique | 41 | 95,15 % | 0,9514 |
| Régression Logistique | 18 | 93,59 % | 0,9359 |
| Naive Bayes | 41 | 89,07 % | 0,8900 |
| Naive Bayes | 18 | 89,71 % | 0,8964 |

La réduction à 18 variables ne dégrade pas le Random Forest, améliore légèrement Naive Bayes
et pénalise la Régression Logistique.

### Attaques nouvelles (`KDDTest+`, Random Forest à 18 variables)

`KDDTest+` contient 17 types d'attaques absents de l'entraînement.

| | Seuil 50 % | Seuil calibré (≈16 %) |
|---|---|---|
| Accuracy | 76,48 % | **89,42 %** |
| Attaques détectées | 60,92 % | 84,65 % |
| Attaques de types nouveaux détectées | 21,71 % | 72,99 % |
| Fausses alertes | 2,97 % | 4,28 % |

Le seuil et la méthode sont choisis uniquement sur `KDDTrain+`, en cachant une famille d'attaques
à la fois. `KDDTest+` avait été observé avant cette amélioration, ce qui l'a motivée.

> Les deux colonnes utilisent une forêt apprise sur 80 % du jeu d'entraînement (le reste sert à
> calibrer le seuil). La forêt apprise sur tout le jeu d'entraînement obtient 76,23 % au seuil de 50 %.

![Courbe ROC sur KDDTest+](rapport/figures/roc.png)

## Structure

```
.
├── docker-compose.yml       # environnement PySpark + Jupyter
├── data/                    # dataset (à télécharger) et résultats JSON/CSV
├── notebooks/
│   ├── phase1_preprocessing.ipynb        # nettoyage, encodage, normalisation, découpage
│   ├── phase2_feature_selection.ipynb    # sélection des 18 variables (importance RF)
│   ├── phase3_training.ipynb             # entraînement des trois modèles
│   ├── phase4_evaluation.ipynb           # métriques, temps, validation croisée 10 plis
│   ├── phase5_kddtest.ipynb              # évaluation sur KDDTest+
│   └── phase6_amelioration.ipynb         # seuil calibré, anomalies K-Means, hybride
├── rapport/                 # rapport complet (PDF et Word) et figures
└── presentation/            # présentation animée (HTML hors ligne)
```

## Reproduire

Prérequis : Docker (testé avec Spark 3.5.0 et Python 3.11).

**1. Télécharger le dataset** — placer `KDDTrain+.txt` et `KDDTest+.txt` dans `data/`.
Source : [UNB NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) ou
[Kaggle](https://www.kaggle.com/datasets/hassan06/nslkdd).

**2. Lancer l'environnement**

```bash
docker compose up -d
```

**3. Exécuter les notebooks** — ouvrir http://localhost:8888/lab, puis lancer les phases 1 à 6
**dans l'ordre** (les phases 4 et 6 prennent plusieurs minutes).

**4. Arrêter**

```bash
docker compose down
```

Jupyter est lancé sans token et n'écoute que sur la machine locale (`127.0.0.1`).

La présentation s'ouvre en local : télécharger `presentation/Soutenance_DDoS_IoT.html`,
double-cliquer, puis **F** pour le plein écran.

## Limites

- NSL-KDD est ancien et n'est pas un trafic IoT ; la classe « attaque » ne se limite pas au DDoS.
- L'encodage et la normalisation sont ajustés avant le découpage (légère fuite d'information).
- Les temps d'exécution sont mesurés sur un seul PC.
- Les attaques R2L et U2R restent mal détectées.

## Référence

Nawaz, M., Tahira, S., Shah, D., Ali, S., & Tahir, M. (2025). Lightweight machine learning framework
for efficient DDoS attack detection in IoT networks. *Scientific Reports*, 15(1), 24961.
https://doi.org/10.1038/s41598-025-10092-0

## Auteurs

TBINI Mustapha Amin · YACCOUBI Med Aziz · BEN MOHRA Rayen
