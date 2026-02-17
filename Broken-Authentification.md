# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
La vulnérabilité **Broken Authentication** regroupe l’ensemble des faiblesses permettant à un attaquant de compromettre le mécanisme d’authentification d’une application web.

## 📘 Enumérer les cas où la vulnérabilité apparaît
Une faille **Broken Authentication** apparaît lorsqu’une application :
- ne protège pas correctement les entrées du formulaire de login,
- accepte des mots de passe faibles,
- utilise des identifiants codés en dur,
- ne limite pas les tentatives de connexion,
- expose des informations sur les utilisateurs,
- utilise un stockage faible pour les mots de passe.

## 🎯 Impacts possibles
- Compromission de comptes utilisateurs ou administrateurs,
- vol ou altération de données,
- prise de contrôle de session,
- accès non autorisé à des fonctions sensibles.

# 🧭 Cartographier
## Pistes d’analyse
- Formulaire de connexion,
- Mécanisme de récupération de mot de passe,
- Messages d’erreurs,
- Sessions et cookies,
- Exposition d’identifiants dans des fichiers publics.

# 🧪 Tester / Observer / Analyser
## Payloads
### Structure générale
```
' OR 1=1--
```

### Payloads neutres
```
'
' OR 'x'='x
```

### Payloads dangereux
```
' OR 1=1--
admin@juice-sh.op'--
```

## Liste de vérification
- [ ] Injection possible ?
- [ ] Messages d’erreur révélateurs ?
- [ ] Compte administrateur accessible ?
- [ ] Mots de passe faibles ?

# 🏱 Attendus du pentest
## 📣 Présentation des défis
L'application Juice Shop propose plusieurs défis liés à Broken Authentication.

1. Password Strength ⭐⭐ : "tout est une question de HASH"
> Se connecter avec les identifiants de l'administrateur _sans les avoir préalablement modifiés ni avoir recours à l'injection SQL_.
  
2. Reset Jim’s Password ⭐⭐⭐ : "Commentaires et question de sécurité : si tu n'as pas la REF..."
> Réinitialiser le mot de passe de Jim _via la fonction « Mot de passe oublié » en répondant honnêtement à sa question de sécurité_.

(_Défis similaires : [Reset Bjoerns Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_reset_the_password_of_bjoerns_owasp_account_via_the_forgot_password_mechanism) et [Reset Bender's Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_reset_benders_password_via_the_forgot_password_mechanism)_

3. [GDPR Data Erasure](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_log_in_with_chris_erased_user_account) ⭐⭐⭐ : "Tout est une question de date : la suppression laisse une trace temporelle" 
> Se connecter avec le compte utilisateur effacé de Chris en utilisant une injection SQL pour récupérer son email.

4. [Change Bender’s Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_change_benders_password_into_slurmcl4ssic_without_using_sql_injection_or_forgot_password) ⭐⭐⭐⭐ : "Tout est dans le test du backend Change-Password"
> Changer le mot de passe de Bender en slurmCl4ssic _sans utiliser d'injection SQL ni la fonction « Mot de passe oublié »_.

5. [Login Bjoern](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html#_log_in_with_bjoerns_gmail_account) ⭐⭐⭐⭐ : "Tout repose dans la compréhension de 'btoa'"
> Se connecter au compte Gmail de Bjoern _sans avoir préalablement modifié son mot de passe, utilisé d'injection SQL ou piraté son compte Google_.

6. Reset Morty’s password 
> Rediger/compléter/analyser le [script](https://gist.github.com/philly-vanilly/70cd34a7686e4bb75b08d3caa1f6a820) permettant de ... via the Forgot Password mechanism

7. Two Factor Authentication ⭐⭐⭐⭐⭐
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