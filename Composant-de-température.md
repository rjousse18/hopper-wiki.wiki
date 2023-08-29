# Présentation

Le composant de température (modèle DHT11) est un composant de récupération de température et d'humidité haute précision.

Il pourra vous être utile dans de nombreuses configurations, allant de la station météo domotisé, ou bien tout simplement la récupération de la température et de l'humidité ambiante de votre pièce de vie.

# Fonctionnement

Le composant de température se branche sur le port PWM de votre Grove Pi. Cela dépend de votre Grove Pi, mais celui recommandé par l'équipe du projet Hopper ne possède qu'un seul port PWM, il va donc falloir faire un choix !

# Installation

Après avoir installé Hopper sur votre box domotique, ajoutez un nouveau composant.

![ajout composant](https://gist.github.com/rjousse18/09856304afa4c42c28de61c937027a73/raw/ce6eb30385837a59593e78eb7eac94f58b6f1992/add-component.png)

Sélectionnez le type "Température".

![sélection composant](https://gist.github.com/rjousse18/09856304afa4c42c28de61c937027a73/raw/a7d278d73ce0cb3730a1ca597560e6b6c928cdea/selection-component.png)

Sélectionnez ensuite, "DHT11" (modèle de votre capteur).

![sélection script](https://gist.github.com/rjousse18/09856304afa4c42c28de61c937027a73/raw/a7d278d73ce0cb3730a1ca597560e6b6c928cdea/model-selection.png)

Puis renseignez le Nom qui apparaîtra sur votre interface ainsi qu'une description. Enfin, sélectionnez l'endroit où vous avez branché votre composant.

![sélection port](https://gist.github.com/rjousse18/09856304afa4c42c28de61c937027a73/raw/a7d278d73ce0cb3730a1ca597560e6b6c928cdea/selection-port.png)

Vous avez désormais accès à la température de votre pièce !

![affichage composant](https://gist.github.com/rjousse18/09856304afa4c42c28de61c937027a73/raw/a7d278d73ce0cb3730a1ca597560e6b6c928cdea/affichage-component.png)