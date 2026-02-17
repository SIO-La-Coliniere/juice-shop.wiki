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
Analyse et exploitation de plusieurs défis liés à Broken Authentication dans Juice Shop.

## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir

# Sources et pour aller plus loin :
- https://owasp.org
- https://pwning.owasp-juice.shop