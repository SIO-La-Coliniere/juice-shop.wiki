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
## 📣 Défis
Analyse des défis Juice Shop liés au Broken Access Control : HPP, IDOR, accès admin…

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

# Sources et pour aller plus loin :