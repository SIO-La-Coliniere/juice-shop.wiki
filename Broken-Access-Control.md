# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
La vulnérabilité **Broken Access Control** regroupe les faiblesses qui permettent à un attaquant d’accéder à des ressources, fonctionnalités ou données auxquelles il ne devrait pas avoir accès. Cela résulte d’un contrôle d’accès mal implémenté, absent ou contournable.

## 📘 Enumérer les cas où la vulnérabilité apparaît
Une faille **Broken Access Control** apparaît lorsqu’une application :
- ne vérifie pas correctement les autorisations d’un utilisateur ;
- expose des endpoints accessibles malgré un rôle insuffisant ;
- utilise des identifiants prévisibles (IDs séquentiels, BasketId, UserId…) ;
- applique la logique d’accès uniquement côté client ;
- ne protège pas les routes sensibles (ex : administration) ;
- permet la modification de paramètres côté client (HPP, IDOR…).

## 🎯 Impacts possibles
- accès non autorisé à des comptes utilisateurs ;
- modification ou suppression de données d’un autre utilisateur ;
- escalade de privilèges (ex : accès à l’administration) ;
- exposition de données sensibles ;
- prise de contrôle de l’application.

# 🧭 Cartographier
## Pistes d’analyse
- Endpoints sensibles : `/administration`, `/api/*`, `/rest/*` ;
- Analyse des IDs manipulés côté client : `UserId`, `BasketId`, etc. ;
- Vérification de la logique de rôle dans les requêtes ;
- Test de modification de paramètres transmis via API ;
- Observation de la présence d’IDOR (Insecure Direct Object References).

# 🧪 Tester / Observer / Analyser
## Payloads
### Structure générale
test via manipulation de paramètres :
```
/api/BasketItems?BasketId=1
```

### Payloads neutres
```
Changer un BasketId via sessionStorage
Manipuler un paramètre d’API : BasketId=2
```

### Payloads dangereux
```
HTTP Parameter Pollution :
{"ProductId": 14, "BasketId": "1", "quantity": 1, "BasketId": "2"}
```

```
Modification d'un UserId pour accéder aux données d'un autre utilisateur
```

## Liste de vérification
- [ ] ID prédictibles ?
- [ ] Endpoints accessibles sans permissions ?
- [ ] Données d’un autre utilisateur visibles ?
- [ ] Rôle vérifié côté client uniquement ?

# 🏱 Attendus du pentest
## 📣 Présentation du.des défi.s
Il existe plusieurs défis Broken Access Control (ordre croissant de difficultés), parmi lesquels : 

[Admin Section](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html#_access_the_administration_section_of_the_store) ⭐⭐
> Accéder à la section administration

[Five-Star Feedback](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/broken-access-control.html#_get_rid_of_all_5_star_customer_feedback) ⭐⭐ : "Facile par l'interface"
> Supprimer tous les commentaires clients 5 étoiles.

[View another user’s shopping basket](https://pwning.owasp-juice.shop/companion-guide/snapshot/appendix/solutions.html#_view_another_users_shopping_basket) ⭐⭐ : "Le temps d'une session"
> Afficher le panier d'un autre utilisateur.

[Forged Feedback](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/broken-access-control.html#_post_some_feedback_in_another_users_name) ⭐⭐⭐ : "Tout repose sur l'identification de l'auteur"
> Poster un commentaire sous le nom d'un autre utilisateur.

[Manipulate Basket](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/broken-access-control.html#_put_an_additional_product_into_another_users_shopping_basket) ⭐⭐⭐ : "Tout est dans l'art de polluer les paramètres HTTP"
>  Ajouter un produit supplémentaire au panier d'un autre utilisateur.

[Product Tampering]() ⭐⭐⭐
> Modifiez hrefle lien dans la description du produit OWASP SSL Advanced Forensic Tool (O-Saft) en https://owasp.slack.com/ .

[CSRF]()⭐⭐⭐
> Modifier le nom d'un utilisateur en effectuant une falsification de requête intersite (CSRF) depuis une autre origine.

[Forged Review](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html#_post_a_product_review_as_another_user_or_edit_any_users_existing_review)⭐⭐⭐ : "Burp est votre allié"
> Publier un avis sur un produit en tant qu'autre utilisateur ou modifier l'avis existant d'un utilisateur.

[Easter Egg]() ⭐⭐⭐⭐
> Trouvez l'œuf de Pâques caché.

[SSRF](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html#_request_a_hidden_resource_on_server_through_server) ⭐⭐⭐⭐⭐⭐
> Demander une ressource cachée sur le serveur via le serveur.
Pré-requis : il faut avoir résolu ce challenge Infect the server with juicy malware by abusing arbitrary command execution





## 🏆 Résolution
- Démarche d’exploitation,
- Payloads utilisés,
- Preuves (captures),
- Mesures correctives,
- Retour d’expérience.

# 📚 Sources
- https://owasp.org
- https://pwning.owasp-juice.shop
## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir

# 📚 Sources et pour aller plus loin :

## Sources
- [HTTP Parameter Pollution](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_HTTP_Parameter_Pollution)

## Défis supplémentaires

[Find an accidentally deployed code sandbox](https://pwning.owasp-juice.shop/companion-guide/snapshot/part2/broken-access-control.html#_find_an_accidentally_deployed_code_sandbox) ⭐⭐
> Trouver un environnement de test de code déployé par erreur pour écrire des contrats intelligents à la volée.
