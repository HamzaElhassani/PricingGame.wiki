# Welcome to the PricingGame wiki!

## Contexte

Je récapitule où on en est et je remets mes codes en pièce jointe. Hamza si tu peux ajouter le code qu'on a fait ensemble le WE dernier ça serait cool. J'ai ajouté le code 999 qui calcul les prédictions sur la base test de charpentier. Le code est clairement dégueux car pas optimisé mais bon ça marche j'ai pas la foi de faire mieux pour ce soir. 

## Construction de la Base d'apprentissage/validation

La base de Charpentier a été découpé en 80%, 20%. Ensuite chaque modèle est construit sur une base d'apprentissage différente en découpant la base d'apprentissage globale en 80%, 20% de façon aléatoire.

<img src="https://github.com/HamzaElhassani/PricingGame/blob/master/00-IMG/image1.png" width="500">
## Modèle final

Au delà du GLM qu'on a donné le 20 septembre, on a un modèle blendé qui ressemble à ça :
<img src="https://github.com/HamzaElhassani/PricingGame/blob/master/00-IMG/image2.png" width="500">

J'ai construit notre modèle blendé sur la base test de chapentier. Je suis venu plotter les prédictions avec celle de nos concurrents et celle que nous avions envoyé. J'ai rescalé toutes les prédictions pour que la somme soit égale à 2 350 000 (allez voir le code 999). Voici ce qu'on obtient :

## Comparaison avec les autres modèles
DGH : Notre première prédiction
pred_c1 : Concurrent 1
pred_c2 : Concurrent 2
PP_pred_blend : le modèle blendé
<img src="https://github.com/HamzaElhassani/PricingGame/blob/master/00-IMG/image3.png" width="500">
<img src="https://github.com/HamzaElhassani/PricingGame/blob/master/00-IMG/image4.png" width="500">
<img src="https://github.com/HamzaElhassani/PricingGame/blob/master/00-IMG/image5.png" width="500">

Le modèle blend vient écraser les prédictions de notre GLM, nous passons de prédictions qui allaient de 7 à 400 à des prédictions qui vont de 18 à 241.

J'ai tenté différent chose sur le blending notamment un XGB par cross validation, ça ne donnait pas des résultats meilleurs que par le GLM.

## Pour la suite 

Hamza proposait qu'on mette l'intégralité de notre projet sur Github, il est un peu tard pour faire une plateforme collaborative mais ça nous apprendra au moins à le faire.

Geoffrey propose de regarder sur des segments de population la moyenne de nos prédictions sur chacun des modèles afin de voir quel modèle arrive le mieux à capter tel ou tel type de population. Avec ça on pourrait essayer de faire un modèle blendé un peu plus intelligent qu'une moyenne.

Si on doit donner un descriptif à charpentier vous pouvez aussi améliorer mes graphiques, ils sont dans le zip. Pour que le zip passe j'ai supprimé les data, relancer le code 00 pour les ravoir.

