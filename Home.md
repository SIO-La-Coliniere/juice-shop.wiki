Ce wiki a pour objectif de vous accompagner dans la résolution des défis proposés dans le projet [OWASP Juice Shop](https://pwning.owasp-juice.shop/companion-guide/latest/index.html).
OWASP Juice Shop est un projet open source hébergé par l'association à but non lucratif [Open Worldwide Application Security Project® (OWASP)](https://owasp.org/)

L'application web Juice Shop se veut l'antithèse d'une application modèle ou de bonnes pratiques pour les dévelppeurs web.
**Il s'agit d'un outil de sensibilisation, de formation, de démonstration et d'exercices sur les risques de sécurité des applications web modernes.**


Ce wiki propose d'étudier de [nombreuses vulnérabilités](https://pwning.owasp-juice.shop/companion-guide/latest/part1/categories.html) au travers des missions de pentest.

Afin de mener à bien ces missions, vous devez créer sur ce projet, une branche qui contiendra vos comptes rendus ainsi que vos évolutions de code.

# Visite guidée de l'application

Voici une documentation permettant de réaliser une [visite guidée de l'application](https://pwning.owasp-juice.shop/companion-guide/latest/part1/happy-path.html#_happy_path).
# IMPORTANT : A lire avant de de débuter les challenges : page Legacy ou SPA ? 

OWASP Juice Shop est une application web entièrement développée en **JavaScript** et **TypeScript**.
<img width="1122" height="378" alt="image" src="https://github.com/user-attachments/assets/ab78b5c9-bbe4-4ca1-81c4-28269057afac" />

1. **Côté serveur** : un backend en **Express** (hébergée sur une serveur Node.js) 
  * distribue le code côté client au navigateur
  * expose une API REST offrant certaines fonctionnalités

2. **Côté client** : un frontend développé selon **2 modèles**  
  * **HTML/Javascript sans framework** : pour certaines pages, dîtes **"legacy"** 
  * architecture moderne avec utilisation du **framework Angular** : page SPA, Single Page Application, une seule page HTML, dont le contenu change dynamiquement sans rechargement grâce à JavaScript.


| Critère d’analyse                   | Page Legacy                                     | Page SPA (Angular)                                      |
|-------------------------------------|--------------------------------------------------|---------------------------------------------------------|
| **Structure de l’URL**              | Pas de `/#/`                                     | Présence systématique de `/#/` (routing Angular)        |
| **Chargement des pages**            | Rechargement complet à chaque navigation         | Aucune recharge complète : mise à jour dynamique du DOM |
| **Source visible dans DevTools**    | Fichier HTML autonome (ex : `profile`, `/ftp/...`) | Un seul `index.html` + bundles JS Angular               |
| **Scripts chargés**                 | Peu ou pas de JS, pas de `main.js`/`vendor.js`   | Charge `main.js`, `runtime.js`, `polyfills.js`, etc.    |
| **Rendu du contenu**                | HTML statique, traitement manuel                 | Interpolation et sanitisation automatiques d’Angular    |
| **Interaction API**                 | Rare, logique simple                             | XHR/REST systématiques pour toutes actions              |

Remarque : vous vous apercevrez lorsque vous accéderez au code javascript qu'il a parfois été **[minifié](https://developer.mozilla.org/fr/docs/Glossary/Minification)**. Choisissez bien votre outil de lecture de code !


3. Base de données : [SQLite](https://www.sqlite.org/)
  * Sequelize et finale-rest servent de couche d'abstraction

# Trucs et Astuces

* Etudier les fonctionnalités de l'application et exploiter les **DevTools** à fond : 
  - inspecter le DOM. Rappeler vous qu'il est possible de modifier le code côté client !
  - explorer le code avec la fonctionnalité de recherche, 
  - observer le trafic avec l'onglet Réseau 
  - analyser/modifier les réponses du serveur telles que les erreurs, 
  - modifier les variables de session (Session Storage) 
 
* Utiliser l'[outil professionnel Burp Suite](https://github.com/SIO-La-Coliniere/juice-shop/wiki/Pentest-:-l'outil-Burp-Suite) pour tester la sécurité des applications web.

* Les **charges utiles** (payloads) fournies en exemple dans les défis peuvent être injectés : 
     - comme valeur dans une URL, un champ de saisie,... 
     - via l'**interface web**
     - ou via l'appel à des **points de terminaison d'API** (le mécanisme de sécurisation côté client étant alors outrepassé).
* L'application dispose d'une page d'administration qui vous sera très utile pour résoudre les challenges : commencer par cette quête :)

# Premier Challenge : l'accès au tableau des scores

Une fois l'application installée [Owasp Juice Shop : installation](https://github.com/SIO-La-Coliniere/juice-shop/wiki/Owasp-Juice-Shop-:-installation)

* Résoudre le premier challenge : [Find the Score Board](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/score-board.html)
