# Vers la version 1.3 (page en cours de rédaction, version non encore validée)
* Vous pouvez passer à la version 1.3 depuis n'importe quelle version antérieure
* Téléchargez le fichier zip contenant les sources de la version 1.3 (lien à venir)
* transférez le fichier zip sur le serveur, au même niveau de l'arborescence que le HOME de votre instance de VelObs en production (e.g. velobsProd)
* dézippez le fichier zip, vous obtiendrez le répertoire de VelObs "velobsNewVersion"
* copiez le fichier velobsNewVersion/upgradeVelobs.sh au même niveau que velobsNewVersion et velobsProd
* exécutez la commande `sh upgradeVelobs.sh` et s suivez les instructions du script de mise à jour.

Celui-ci vous demandera : 
* le nom du répertoire (en relatif) où se trouve la version de VelObs à passer en production (e.g. velobsNewVersion)
* le nom du répertoire (en relatif) où se trouve la version de VelObs en production (e.g. velobsProd)
Il vérifiera un minimum de choses  : 
* existence des répertoires précités, 
* absence des fichiers key.php et key.js dans le répertoire où se trouve la version de VelObs à passer en production

Si tout est OK, il : 
* copiera velobsProd/resources/pictures dans velobsNewVersion/resources (photos associés aux observations)
* copiera velobsProd/resources/icon/marker dans velobsNewVersion/resources/icon/ (icônes associées aux catégories d'observation)
* copiera velobsProd/lib/php/key.php dans velobsNewVersion/lib/php/ (fichier de config)
* copiera velobsProd/lib/js/key.js dans velobsNewVersion/lib/js/ (fichier de config)


Modifier le contenu de velobsNewVersion/lib/php/key.php et velobsNewVersion/lib/js/key.js en fonction du contenu des fichiers respectivement velobsNewVersion/lib/php/key.php.template et velobsNewVersion/lib/js/key.js.template (non nécessaire pour passer de la version 1.2 à 1.3, aucune modification n'y ayant été apportée)

Après cela, le script : 
* donnera les droits d'écriture sur les répertoires velobsNewVersion/resources/pictures, velobsNewVersion/resources/icons, velobsNewVersion/resources/csv (répertoire où sont enregistrés les fichiers plats contenant les observations en téléchargement)
* switchera les répertoires velobsProd et velobsNewVersion (velobsProd  sera renommé en velobsProdTimeStamp et velobsNewVersion sera renommé en velobsProd 
* exécutera velobsProd/resources/upgrade/upgradeSQL-V1_3.php
Ce script php permet de fusionner automatiquement les tables photos et commentaires de la version 1.2 et antérieures , dans la table commentaires de façon à n'avoir plus qu'une seule table permettant d'améliorer cette fonctionnalité (lien entre texte et photo + e-mail de la personne qui a soumis)

Ci-dessous une capture d'écran du passage à la version V1_3 : 
![](https://user-images.githubusercontent.com/10177830/31769193-de2dd940-b4d2-11e7-89e4-dd5f44910c84.png)

