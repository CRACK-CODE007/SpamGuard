# SpamGuard

Détection de SMS frauduleux (spam) : un modèle d'apprentissage automatique, une API et une application Android.

## Structure

```
SpamGuard/
├── ml/
│   ├── data/SMSSpamCollection   # dataset
│   ├── modele/                  # généré par train.py
│   └── train.py                 # entraînement et évaluation
├── api/main.py                  # API FastAPI
├── android/                     # application Android (Java, API 24 minimum)
├── requirements.txt
└── README.md
```

## Installation (Windows, PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Sous Linux ou macOS, activer avec `source .venv/bin/activate`.

## Entraîner le modèle

```powershell
python ml/train.py
```

Fichiers créés :

- `ml/modele/spam_model.joblib` : le modèle retenu
- `ml/modele/metrics.json` : ses métriques

## Données

SMS Spam Collection (licence CC BY) : 5 574 messages, environ 13 % de spams. Le dataset est déséquilibré, l'exactitude seule ne suffit donc pas pour juger un modèle.

Découpage : 4 459 messages pour l'entraînement (80 %) et 1 115 pour le test (20 %), avec la même proportion de spams dans les deux parties.

## Résultats sur le jeu de test

Les deux modèles utilisent la même représentation TF-IDF.

| Métrique | Naive Bayes | Régression logistique |
|---|---|---|
| Exactitude | 0,987 | 0,983 |
| Précision (spam) | 0,993 | 0,939 |
| Rappel (spam) | 0,913 | 0,933 |
| F1-score (spam) | 0,951 | 0,936 |
| Faux positifs (messages légitimes bloqués) | 1 | 9 |
| Faux négatifs (spams qui passent) | 13 | 10 |

### Matrices de confusion

Lignes : réalité. Colonnes : prédiction.

**Naive Bayes**

| | prédit ham | prédit spam |
|---|---|---|
| vrai ham | 965 | 1 |
| vrai spam | 13 | 136 |

**Régression logistique**

| | prédit ham | prédit spam |
|---|---|---|
| vrai ham | 957 | 9 |
| vrai spam | 10 | 139 |

## Modèle retenu : Naive Bayes

Il a le meilleur F1-score sur la classe spam et ne bloque à tort qu'un seul message légitime. En contrepartie, il laisse passer 3 spams de plus que la régression logistique.

## Messages d'essai

| P(spam) | Message |
|---|---|
| 100,0 % | WINNER!! You have won a 1000 cash prize. Call 09061701461 now to claim. |
| 79,0 % | URGENT: your account is blocked. Send your PIN to unlock it. |
| 0,1 % | Can you buy some bread on your way home please |
| 0,0 % | Hey, are we still meeting at the library at 5pm? |

Les messages du dataset sont en anglais : le modèle n'est pas adapté tel quel aux SMS en français.
