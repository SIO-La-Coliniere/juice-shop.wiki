# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
La vulnérabilité **Broken Authentication** regroupe l’ensemble des faiblesses permettant à un attaquant de compromettre le **mécanisme d’[authentification](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)** d’une application web.

Au delà de la simple connexion à une application, les fonctionnalités liées à l'authentification couvre aussi le stockage des credentials, la récupération ou le changement de mot de passe.

## 📘 Enumérer les cas où la vulnérabilité apparaît

Une faille **Broken Authentication** apparaît lorsqu’une application :
- ne protège pas correctement les entrées du **formulaire de connexion**,
- autorise des **mots de passe** par défaut, faibles ou connus, trop simples,
- utilise des **identifiants** codés en dur,
- ne limite pas les **tentatives de connexion** (absence de verrouillage de compte, de mécanisme de captcha,..),
- expose des **informations sur les utilisateurs ou des données sensibles** (identifiants de session dans URL, jetons d'authentification, champ caché accessible au client,...),
- dispose d'une mauvaise implémentation des **messages d'erreur**,
- propose des **processus de modification ou de récupération d'identifiants et de mots de passe** peu sécurisés,
- utilise un **stockage** faible pour les mots de passe (en clair, chiffrés ou faiblement hachés),
- expose une **API insuffisamment sécurisée** : défaut de sécurisation des jetons (authenticité, expiration, signature,..). 

Une application vulnérable permet des attaques telles que le bourrage d'identifiants, l'attaque par force brute,...

## 🎯 Impacts possibles
- Compromission de comptes utilisateurs ou administrateurs,
- Vol ou altération de données,
- Prise de contrôle de session,
- Accès non autorisé à des fonctions sensibles.

# 🧭 Cartographier
## Ce qu’il faut chercher à analyser dans l’application :
- Points d'entrée de l'interface : formulaire de connexion, paramètres des URL,
- Points de terminaison d'API : interaction directe avec l'API (via l'utilisation d'un client REST comme `Insomnia`, ou en ligne de commande avec `curl`),
- Schéma de la base de données notamment celui de la table contenant les utilisateurs,
- Mécanismes de récupération de mot de passe,
- Messages d’erreurs.

# 🧪 Tester / Observer / Analyser
## Exemples de charges utiles (payloads) à utiliser

💡Rappel : les payloads présentés ci-dessous (et fournis en exemple dans les défis) peuvent être injectés comme valeur dans une URL, un champ de saisie soit via l'interface web, soit via l'appel à des points de terminaison d'API (le mécanisme de sécurisation côté client étant alors outrepassé).

### 📦 Structure générale d'un payload
Compromettre l'authentification repose souvent sur la corruption du **formulaire de login** notamment au niveau de la requête à la base de la vérification des crédentials. 

### 🧪 Exemples de payload(s) neutres (non dangereux) pour vérifier un comportement

Les tests « neutres » suivants servent à observer : messages d’erreur, codes HTTP, logs, et différences de comportement, sans déclencher un accès non autorisé.

`'` : permet de tester le caractère spécial pour sonder la validation (login email du formulaire de connexion) 

`' OR 'x'='x` : vérification de l'interprétation de la chaîne dans une requête 

`jim@juice-sh.op'--` : email avec commentaire SQL pour cartographier la surface 


### 🚫 Exemples de payload(s) dangereux

**Vecteur d'attaque : injection SQL sur le formulaire de connexion**

`' OR 1=1--` : bypass d’authentification par tautologie ; court-circuite la condition d'authentification si la requête est vulnérable

`admin@juice-sh.op'--` : cible directement un compte connu via commentaire SQL

**Faille dans le mécanisme d'authentification OAuth Google utilisé**

Mot de passe “par défaut” est généré lors d’un login OAuth Google (analyse du code nécessaire).

<img width="701" height="331" alt="image" src="https://github.com/user-attachments/assets/de9ab23e-c2c8-4c17-81cf-184ae142c762" />


## ✅ Liste de vérification à réaliser 
🔲 Détecter si une injection est possible 

🔲 Analyser les messages d’erreur afin d'identifier un aspect révélateur

🔲 Tester l'accès au compte administrateur

🔲 Tester les mots de passe afin de percevoir leur complexité

# 🏱 Attendus du pentest
## 📣 Présentation des défis
L'application Juice Shop propose plusieurs défis liés à Broken Authentication.

1. [Password Strength](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_log_in_with_the_administrators_user_credentials_without_previously_changing_them_or_applying_sql_injection) ⭐⭐ : "tout est une question de HASH"
> Se connecter avec les identifiants de l'administrateur _sans les avoir préalablement modifiés ni avoir recours à l'injection SQL_.
  
2. [Reset Jim’s Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_reset_jims_password_via_the_forgot_password_mechanism) ⭐⭐⭐ : "Commentaires et question de sécurité : si tu n'as pas la REF..."
> Réinitialiser le mot de passe de Jim _via la fonction « Mot de passe oublié » en répondant honnêtement à sa question de sécurité_.

_Défis similaires : [Reset Bjoerns Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_reset_the_password_of_bjoerns_owasp_account_via_the_forgot_password_mechanism) et [Reset Bender's Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_reset_benders_password_via_the_forgot_password_mechanism)_

3. [GDPR Data Erasure](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_log_in_with_chris_erased_user_account) ⭐⭐⭐ : "Tout est une question de date : la suppression laisse une trace temporelle" 
> Se connecter avec le compte utilisateur effacé de Chris en utilisant une injection SQL pour récupérer son email.

4. [Change Bender’s Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_change_benders_password_into_slurmcl4ssic_without_using_sql_injection_or_forgot_password) ⭐⭐⭐⭐ : "Tout est dans le test du backend Change-Password"
> Changer le mot de passe de Bender en slurmCl4ssic _sans utiliser d'injection SQL ni la fonction « Mot de passe oublié »_.

5. [Login Bjoern](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_log_in_with_bjoerns_gmail_account) ⭐⭐⭐⭐ : "Tout repose dans la compréhension de 'btoa'"
> Se connecter au compte Gmail de Bjoern _sans avoir préalablement modifié son mot de passe, utilisé d'injection SQL ou piraté son compte Google_.

6. Reset Morty’s password 
> Rediger/compléter/analyser le [script](https://gist.github.com/philly-vanilly/70cd34a7686e4bb75b08d3caa1f6a820) permettant de ... via the Forgot Password mechanism

7. [Two Factor Authentication](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_solve_the_2fa_challenge_for_user_wurstbrot) ⭐⭐⭐⭐⭐ : "Trop facile, une fois la clé OTP exposée !"
> Résoudre le problème d'authentification à deux facteurs pour l'utilisateur « wurstbrot ». _(Désactiver, contourner ou modifier ses paramètres d'authentification à deux facteurs ne constitue pas une solution.)_

## 🏆 Résolution du.des défi.s

Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir
> Pour les vulnérabilités de type Broken Authentification, s'assurer d'avoir répondu au minimum aux questions suivantes :
> - Quels sont les 5 critères d'une bonne question de sécurité ?

# Sources et pour aller plus loin :
- https://owasp.org
- https://pwning.owasp-juice.shop
- [CNIL : Mots de passe : recommandations pour maîtriser sa sécurité](https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite)