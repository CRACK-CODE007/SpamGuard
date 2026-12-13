# REPONSES : SpamGuard (TP Sup'Ptic, Licence 3)

**Étudiant : SANAMA ATEBA Christ Dylan**

## Étape 1 : Question 1

**Un « modèle » qui répond toujours ham aurait quelle exactitude ? Pourquoi l'exactitude seule est-elle trompeuse ?**

Le jeu de test contient 1 115 messages : 966 ham et 149 spams. Un classifieur
trivial qui prédit toujours la classe majoritaire obtient donc une exactitude de
966 / 1 115 ≈ **86,6 %**. Pourtant, il ne détecte **aucune** arnaque : son rappel
sur la classe spam vaut 0 %. Ce chiffre sert de **référence de base (baseline)** :
un vrai modèle doit d'abord être comparé à lui, pas à 0 %.

Sur un jeu de données déséquilibré, l'exactitude mesure surtout la capacité à
reconnaître la classe majoritaire. Un score élevé ne garantit donc rien sur la
classe qui nous intéresse vraiment. Deux exemples le montrent :

- L'**exactitude équilibrée** (moyenne des rappels des deux classes) du
  classifieur trivial n'est que de (100 % + 0 %) / 2 = **50 %**, autant qu'un
  tirage à pile ou face.
- Nos modèles atteignent 98,7 % (Naive Bayes) et 98,3 % (régression logistique).
  Présenté ainsi, le gain semble faible : à peine 12 points de plus que le
  classifieur trivial. Raisonné en **taux d'erreur**, il est en réalité
  considérable : on passe de 13,4 % à 1,3 % d'erreurs, soit environ **10 fois
  moins** d'erreurs.

Il faut donc évaluer le modèle avec des métriques centrées sur la classe
minoritaire : **précision, rappel et F1 de la classe spam**, lus à partir de la
**matrice de confusion**.

## Étape 1 : Question 2

**Pour un filtre anti-arnaque, quelle erreur est la plus grave ? Quelle métrique surveiller en priorité ?**

Les deux erreurs n'ont pas le même coût :

| Erreur | Conséquence | Réversibilité |
|---|---|---|
| Faux positif (FP) | Un message légitime est signalé : gênant, parfois sérieux (code bancaire, rendez-vous) | Rattrapable : l'utilisateur peut encore lire le message |
| Faux négatif (FN) | Une arnaque passe pour fiable : perte d'argent, vol d'identifiants ou de code mobile money | Souvent irréversible |

Le **faux négatif** est l'erreur la plus grave. Non seulement il expose
directement l'utilisateur, mais le filtre affiche en plus « Message fiable » :
il lui donne une fausse assurance au moment précis où il devrait être méfiant.

La métrique prioritaire est donc le **rappel de la classe spam**,
VP / (VP + FN), c'est-à-dire la part des arnaques réellement interceptées. La
précision ne peut pas être sacrifiée pour autant : un filtre qui crie au loup
trop souvent finit par être ignoré, et ses alertes perdent toute valeur. Le F1,
moyenne harmonique des deux, pénalise tout déséquilibre entre précision et
rappel. Il sert donc d'arbitre.

Résultats obtenus (149 spams dans le jeu de test) :

| Modèle | FP | FN | Rappel spam | Précision spam | F1 spam |
|---|---|---|---|---|---|
| Naive Bayes | 1 | 13 | 136/149 = 91,3 % | 136/137 = 99,3 % | **95,1 %** |
| Régression logistique | 9 | 10 | 139/149 = **93,3 %** | 139/148 = 93,9 % | 93,6 % |

Naive Bayes est retenu pour son meilleur F1, mais ce choix a un prix : **13
arnaques sur 149** lui échappent. La régression logistique en laisse passer 3 de
moins, au prix de 8 fausses alertes supplémentaires. Vu l'asymétrie des coûts,
ce compromis peut se défendre. On peut aussi garder Naive Bayes et **abaisser son
seuil de décision** (par exemple de 0,5 à 0,3) : on déplace alors le point de
fonctionnement sur la courbe précision/rappel vers plus de rappel, sans changer
de modèle.

## Étape 4 : Test d'un SMS d'arnaque en français

Message testé : « Félicitations ! Vous avez gagné 1000 euros. Cliquez sur ce lien pour réclamer votre prix. »

Résultat : verdict **« Message fiable »** avec une confiance de **82 %**, soit
une probabilité de spam d'environ **18 %**. C'est un **faux négatif**, sur une
arnaque pourtant caricaturale.

Ce n'est pas un bug de l'application : c'est un **décalage de domaine** entre
les données d'entraînement et les données réelles. Le dataset SMS Spam
Collection est entièrement en anglais. Le vectoriseur TF-IDF a donc construit
son vocabulaire uniquement sur des mots anglais (« free », « prize », « claim »,
« winner »…). Un mot absent de ce vocabulaire (« félicitations », « gagné »,
« cliquez », « réclamer ») reçoit un poids nul : pour le modèle, il n'existe
tout simplement pas. Le message est alors réduit à quelques tokens résiduels et
peu discriminants, et la décision retombe sur la probabilité a priori, qui
favorise largement la classe ham (86,6 %).

L'expérience inverse le confirme : la version anglaise du même type de message
(« WINNER!! You have won a 1000 cash prize. Call 09061701461 now to claim. ») est
classée **« Arnaque probable » à 100 %**. Le modèle sait reconnaître une
arnaque, mais seulement dans la langue qu'il a apprise.

Pistes d'amélioration, de la plus rapide à la plus solide :

1. **Traduire le message** en anglais avant de l'analyser (solution rapide, mais
   elle dépend d'un service externe).
2. **Traduire le dataset** en français et réentraîner le modèle.
3. Constituer un **corpus de SMS francophones réels**, avec les arnaques locales
   (mobile money, faux transferts Orange Money / MTN MoMo, faux gains).
4. Utiliser un **modèle multilingue** (embeddings de type multilingual BERT), qui
   rapproche des mots de sens voisin d'une langue à l'autre.

Ce cas illustre la règle de la question 2 : le faux négatif est l'erreur la plus
dangereuse, et un modèle n'est fiable que sur la distribution de données sur
laquelle il a été entraîné.

## Étape 5 : Que devient l'historique à la fermeture de l'application ?

L'historique est **perdu**. Il est stocké dans le Repository (un singleton),
donc uniquement en mémoire vive : il vit aussi longtemps que le **processus** de
l'application. À la fermeture complète de l'app, ou quand Android tue le
processus en arrière-plan pour libérer de la mémoire, la liste disparaît.

Il faut distinguer deux cycles de vie :

- **Rotation d'écran** : l'Activity est détruite puis recréée, mais le ViewModel
  et le singleton survivent. L'historique est **conservé**.
- **Mort du processus** : tout ce qui est en RAM est libéré. L'historique est
  **perdu**.

Pour le conserver, il faut une **persistance locale**, comme dans le TP « Carnet
de Personnes » : une base SQLite avec **Room** (entité `Analyse`, DAO, requêtes
exposées en `LiveData`), ou à défaut SharedPreferences ou un fichier JSON. Le
Repository devient alors la **source unique de vérité** : il charge l'historique
au démarrage et enregistre chaque nouvelle analyse. Comme le ViewModel et l'UI
passent uniquement par le Repository, ce changement de stockage ne les touche
pas.
