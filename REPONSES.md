# REPONSES.md : SpamGuard (TP Sup'Ptic, Licence 3)

## Étape 1 : Question 1

**Un « modèle » qui répond toujours ham aurait quelle exactitude ? Pourquoi l'exactitude seule est-elle trompeuse ?**

Le dataset contient environ 86,6 % de ham et 13,4 % de spam. Un modèle qui répond
toujours « ham » aurait donc une exactitude d'environ **86,6 %** (sur le jeu de
test : 966 ham sur 1 115 messages), sans détecter aucune arnaque.

L'exactitude est trompeuse quand les classes sont déséquilibrées : un score élevé
peut venir uniquement de la classe majoritaire. Il faut regarder la précision, le
rappel et le F1 de la classe spam, ainsi que la matrice de confusion. Nos modèles
ont 98,7 % (Naive Bayes) et 98,3 % (régression logistique), soit seulement 12
points de plus que le modèle qui ne détecte rien.

## Étape 1 : Question 2

**Pour un filtre anti-arnaque, quelle erreur est la plus grave ? Quelle métrique surveiller en priorité ?**

| Erreur | Conséquence |
|---|---|
| Faux positif (FP) | Un message légitime est bloqué : gênant, parfois grave (code bancaire, rendez-vous) |
| Faux négatif (FN) | Une arnaque passe : l'utilisateur peut perdre de l'argent ou ses identifiants |

Pour un filtre anti-arnaque, le **faux négatif** est l'erreur la plus grave, car
elle expose directement l'utilisateur. La métrique à surveiller en priorité est
donc le **rappel de la classe spam**. La précision reste importante : un filtre
qui bloque trop de messages légitimes perd la confiance de l'utilisateur. Le F1
sert à arbitrer entre les deux.

Sur nos résultats :

| Modèle | Faux positifs | Faux négatifs | Rappel spam | Précision spam |
|---|---|---|---|---|
| Naive Bayes | 1 | 13 | 91,3 % | 99,3 % |
| Régression logistique | 9 | 10 | 93,3 % | 93,9 % |

Naive Bayes est retenu (meilleur F1 : 95,1 % contre 93,6 %), mais 13 arnaques sur
149 lui échappent. Si l'on privilégiait le rappel, la régression logistique serait
un choix défendable.

## Étape 4 : Test d'un SMS d'arnaque en français

Message testé : « [recopier le message exact] »

Résultat : probabilité de spam de **[XX %]**, verdict **[Arnaque probable / Message fiable]**.

Le dataset SMS Spam Collection est entièrement en anglais. Le vocabulaire TF-IDF
(« free », « prize », « claim »...) ne contient presque aucun mot français : les
mots d'une arnaque en français sont inconnus du modèle et ignorés, d'où un score
[faible / peu fiable]. C'est une limite du modèle, pas de l'application.

Pistes d'amélioration : constituer un jeu de données de SMS francophones (y
compris les arnaques locales de type mobile money), traduire le dataset, ou
utiliser un modèle multilingue.

## Étape 5 : Que devient l'historique à la fermeture de l'application ?

L'historique est **vidé**. Il est stocké dans le Repository (singleton), donc
uniquement en mémoire vive : sa durée de vie est celle du processus de
l'application. À la fermeture complète, le processus est détruit et la liste
disparaît. Une simple rotation d'écran ne l'efface pas, car le ViewModel et le
singleton survivent à la recréation de l'Activity.

Pour le conserver, il faut un **stockage persistant**, comme dans le TP « Carnet de
Personnes » : une base SQLite avec Room (entité `Analyse`, DAO, lecture en
`LiveData`), ou à défaut SharedPreferences ou un fichier JSON. Le Repository
charge alors l'historique au démarrage et y écrit chaque nouvelle analyse.