# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)

La **SQL Injection (SQLi)** est une vulnérabilité permettant à un attaquant d’injecter des commandes SQL dans une requête normalement prévue pour manipuler la base de données.  
Elle apparaît lorsque des données utilisateur sont **intégrées dans une requête SQL sans sanitisation ni requêtes préparées**.  


## 📘 Énumérer les cas où la vulnérabilité apparaît  

Une faille SQLi survient lorsque l’application :
- concatène des entrées utilisateur dans une requête SQL ;
- ne valide pas les données (type, format, contenu) ;
- ne paramètre pas ses requêtes ;
- renvoie des messages d’erreur SQL détaillés (ex. `SQLITE_ERROR`).  
  
## 🎯 Indiquer ce que permet la vulnérabilité (impacts possibles en contexte réel)

- Contournement de l’authentification 
- Extraction massive de données sensibles (emails, mots de passe hashés, adresses, etc.)  
- Lecture du schéma SQL de la base  
- Exécution indirecte de logique non prévue par les développeurs  
- Escalade de privilèges  
- Dans un SGBD différent : possibilité d’aller jusqu’à la prise de contrôle du serveur

# 🧭 Cartographier

## Donner des pistes sur ce qu’il faut chercher à analyser dans l’application

- Les paramètres GET / POST modifiables librement :  
- La présence d’erreurs SQL révélées dans la réponse du serveur  
- Le comportement anormal d’un champ : modification du nombre de résultats, comportements inattendus.  
- Le nombre de colonnes attendues 

# 🧪 Tester / Observer / Analyser

## Proposer des payloads à utiliser

### 🧱 Structure générale du payload SQLi
`<entrée initiale>')) UNION SELECT  --`

### 🧪 Payloads neutres (non dangereux)

`'"))'))` : permettent de détecter la présence d’une SQLi

### 🚫 Payloads dangereux (exploitants)
`' OR 1=1--`

'`)) UNION SELECT '1'-- ')) UNION SELECT '1','2'--')) UNION SELECT '1','2','3','4','5','6','7','8','9'--`


`qwert')) UNION SELECT sql,'2','3','4','5','6','7','8','9' FROM sqlite_master--`

`')) UNION SELECT id,email,password,'4','5','6','7','8','9' FROM Users--`

# 🏱 Attendus du pentest
## 📣 Présentation du.des défi.s
Il existe plusieurs défis Injections (ordre croissant de difficultés), parmi lesquels : 

1. Login Admin :star::star:
> Se connecter avec le compte utilisateur de l'administrateur.

2. Login Jim :star::star::star:
> Se connecter avec le compte utilisateur de Jim

3. Login Bender :star::star::star:
> Se connecter avec le compte utilisateur de Bender

4. Database Schema :star::star::star:
> Exfiltrer la définition du schéma de la base de données via une injection SQL

5. User Credentials :star::star::star::star:
> Afficher la liste des comptes utilisateurs à l'aide d'une injection SQL

6. Compte éphémère :star::star::star::star:
> Se connecter avec un compte inexistant sans enregistrer cet utilisateur

7. Manipulation NoSQL :star::star::star::star:
> Mettre à jour plusieurs avis en même temps

8. NoSQL DoS :star::star::star::star:
> Laisser le serveur dormir un peu ...

9. NoSQL Exflitration :star::star::star::star::star:
> « Toutes vos commandes nous appartiennent! Même celles qui ne le sont pas. »

10. Injection SSTI :star::star::star::star::star::star:


## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir
> Pour les vulnérabilités de type Injection, s'assurer d'avoir répondu au minimum aux questions suivantes :
> - 

# Sources et pour aller plus loin :
