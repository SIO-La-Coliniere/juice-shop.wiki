# 🧩 Contextualiser

## 🔍 Présentation de la vulnérabilité étudiée (description et principe)

La **SQL Injection (SQLi)** est une vulnérabilité permettant à un attaquant d’injecter des commandes SQL dans les données d'entrée afin d'influencer l'exécution d'une requête normalement prévue pour manipuler la base de données.  

## 📘 Les cas où la vulnérabilité apparaît  

Une faille SQLi survient lorsque l’application :
- concatène des entrées utilisateur dans une requête SQL ;
- ne valide pas les données (type, format, contenu) ;
- n'utilise pas des requêtes paramétrées;
- renvoie des messages d’erreur SQL détaillés trop explicites (ex. `SQLITE_ERROR`).  
  
## 🎯 Ce que permet la vulnérabilité (impacts possibles en contexte réel)

- Usurpation d'identité 
- Contournement de l’authentification 
- Extraction de données sensibles (emails, mots de passe hashés, adresses, etc.)  
- Modification des données (insertion, mise à jour et suppression), risque d'indisponibilité du système
- Lecture du schéma SQL de la base  
- Exécution indirecte de logique non prévue par les développeurs  
- Élévation de privilèges  
- Dans un SGBD différent : possibilité d’aller jusqu’à la prise de contrôle du serveur

# 🧭 Cartographier

## Ce qu’il faut chercher à analyser dans l’application

- Points d'entrée de l'interface : formulaire de connexion, paramètres des URL,...
- Points de terminaison d'API (paramètres des méthodes GET/POST/...): interaction directe avec l'API (via l'utilisation d'un client REST comme Insomnia, ou en ligne de commande avec curl)
- La présence d’erreurs SQL révélées dans la réponse du serveur  
- L'exécution simultanée par le serveur de base de données de plusieurs instructions SQL (séparées par des ";")
- Le comportement anormal d’un champ : modification du nombre de résultats, comportements inattendus  
- La structure des résultats renvoyés par les requêtes comme le nombre de colonnes par exemple

# 🧪 Tester / Observer / Analyser

## Proposer des payloads à utiliser

Les attaquants peuvent exploiter les injections SQL dans une application comportant des requêtes de base de données dynamiques utilisant la concaténation de chaînes de caractères et des données saisies par l'utilisateur.
Certains payloads vont volontairement provoquer des erreurs afin d'analyser les messages SQL générés.

### 📦 Structure générale du payload SQLi

Un paramètre d'entrée, non validé, est simplement ajouté à la requête ; un attaquant peut y insérer du code SQL que l'application exécutera sur la base de données.

Les données proposées pour les charges utiles sont utilisées pour construire dynamiquement une requête SQL qui comporte une clause WHERE contournable (forcée l'évaluation systématique à Vrai).
L'usage de la paire de tirets "--" indique que ce qui suit est à traiter en tant que commentaire

`<entrée initiale>' <commande SQL> --` : le caractère ' permet la fermeture de l'entrée utilisateur attendu concaténée à au code.
 
<img width="781" height="440" alt="image" src="https://github.com/user-attachments/assets/3e7940a9-d7d4-4d80-b868-8251ac43589e" />
source : [portswigger](https://portswigger.net/web-security/sql-injection)

### 🧪 Exemples de payload(s) neutres (non dangereux) pour vérifier un comportement 
`'` : permet de tester le caractère spécial pour sonder la validation (login email du formulaire de connexion)

`'"))'))` : permettent de détecter la présence d’une SQLi


### 🚫 Exemples de payload(s) dangereux

> Modification du comportement de la requête ce qui peut conduire à un résultat plus conséquent en terme de données 

`' OR 1=1--` : permet de forcer une clause `WHERE` à Vrai (`OR 1=1`) et commente la suite `--`

> Le mot clé `UNION` permet d'exécuter un SELECT additionnel et de concaténer le résultat à la celui de la requête initiale. Attention, le nombre de champ projetés dans chacun des SELECT doit être identique. 

`' UNION SELECT nom_champ1, nom_chammp2 FROM autre_table--` : permet de récupérer des données provenant d'une autre table
 
> Etude de la base de données système

`' UNION SELECT * FROM information_schema.tables` : cette autre table peut correspondre à une table système (dépend du SGBD)

`' UNION SELECT @@version--` : version de la base de données en MySQL

> Pour déterminer le nombre de colonnes requises

`' UNION SELECT '1'--` : on note au passage qu'un SELECT peut aussi recevoir des valeurs "statiques" comme '1'. On pourrait même noter  1 as 'id'.

`' UNION SELECT '1','2'-- `

`' UNION SELECT NULL,NULL,NULL--`

`etc.`

ou avec `ORDER BY`:

`' ORDER BY 1--`

`' ORDER BY 2--`

`' ORDER BY 3--`


# 🏱 Attendus du pentest
## 📣 Présentation du.des défi.s
Il existe plusieurs défis Injections (ordre croissant de difficultés), parmi lesquels : 

1. [Login Admin](https://pwning.owasp-juice.shop/companion-guide/latest/part2/injection.html#_log_in_with_the_administrators_user_account) :star::star:
> Se connecter avec le compte utilisateur de l'administrateur en réalisant une injection SQL _(autre méthode proposée pour le défi n°1 de Broken Atuhentication)_

Même chemin d'attaque pour [Login Jim](https://pwning.owasp-juice.shop/companion-guide/latest/part2/injection.html#_log_in_with_jims_user_account) :star::star::star: et [Login Bender](https://pwning.owasp-juice.shop/companion-guide/latest/part2/injection.html#_log_in_with_benders_user_account) :star::star::star:

2. [Database Schema](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/injection.html#_exfiltrate_the_entire_db_schema_definition_via_sql_injection) :star::star::star: : "Très souvent, réponse est dans la FAQ"
> Exfiltrer la définition du schéma de la base de données via une injection SQL

3. [User Credentials](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/injection.html#_retrieve_a_list_of_all_user_credentials_via_sql_injection) :star::star::star::star: : "L'union fait la force"
> Afficher la liste des comptes utilisateurs à l'aide d'une injection SQL

4. [Compte éphémère](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/injection.html#_log_in_with_the_non_existing_accountant_without_ever_registering_that_user) :star::star::star::star: : "Un Select peut aussi recevoir directement les valeurs"
> Se connecter avec un compte inexistant sans enregistrer cet utilisateur

5. [Manipulation NoSQL]() :star::star::star::star:
> Mettre à jour plusieurs avis en même temps

6. [NoSQL DoS]() :star::star::star::star:
> Laisser le serveur dormir un peu ...

7. [NoSQL Exflitration]() :star::star::star::star::star:
> « Toutes vos commandes nous appartiennent! Même celles qui ne le sont pas. »

8. [Injection SSTI](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/injection.html#_infect_the_server_with_juicy_malware_by_abusing_arbitrary_command_execution) :star::star::star::star::star::star:
> Infecter le serveur avec un logiciel malveillant en exploitant l'exécution de commandes arbitraires.
> L'équipe de développeurs met à disposition un malware nommé `[juicy malware](https://github.com/J12934/juicy-malware)`. ⚠️ Prenez le temps de lire de README avant de télécharger ce logiciel.



## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir

> Pour les vulnérabilités de type Injection, s'assurer d'avoir répondu au minimum aux questions suivantes :
> - 

# Sources et pour aller plus loin :
- [SQL  Injection](https://portswigger.net/web-security/sql-injection)
- [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)