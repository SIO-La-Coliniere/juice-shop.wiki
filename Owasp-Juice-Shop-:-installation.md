# Procédure d'installation de l'application

## Création de la machine virtuelle
* Déployer une nouvelle machine depuis le modèle : modele-debian13-owasp_juiceshop (à détailler)
    * cocher "Mise sous tension de la machine" 
* Depuis la console web, utiliser les identifiants de connexion fournis pour vous connecter sur la machine (mode console)
* Configurer les paramètres réseau (à détailler)
* Par la suite, la connexion à la VM se fera en ssh depuis un terminal (un serveur ssh est installé sur la VM)

## Démarrer l'application Web
L'application Juice-shop  est une application web développée en nodejs.

L'application web a été installé localement sur le modèle fourni pour la création de la VM. 
[Lien d'installation](https://pwning.owasp-juice.shop/companion-guide/latest/part1/running.html#_local_installation)

Pour démarrer l'application installée sur la VM :
* Se déplacer dans le répertoire ~/juice-shop
* Lancer la commander npm start 

L'application est alors accessible à l'adressse : http://@IP_DE_VOTRE_VM:3000

## Troubleshooting 
* Hote non joignable -> vérifier la table de routage locale  (présence d'une route "parasite" 172.17.0.0 qu'il faut supprimer)


