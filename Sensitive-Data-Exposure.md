# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
La vulnérabilité **Sensitive Data Exposure** correspond aux situations où une application divulgue involontairement des données sensibles.

## 📘 Enumérer les cas où la vulnérabilité apparaît
Une faille apparaît lorsque l’application :
- expose des fichiers internes ;
- transmet des données sensibles en clair ;
- montre des messages d’erreur trop détaillés ;
- laisse accessibles des répertoires ou backups ;
- utilise un stockage non chiffré.

## 🎯 Impacts possibles
- fuite de données personnelles,
- compromission de comptes,
- exploitation d’autres vulnérabilités,
- reconnaissance système facilitée.

# 🧭 Cartographier
## Pistes d’analyse
- Répertoires publics (/ftp, /support/logs),
- fichiers .bak/.zip/.md exposés,
- réponses JSON détaillées,
- endpoints internes accessibles.

# 🧪 Tester / Observer / Analyser
## Payloads
### Structure générale
```
/ftp
/support/logs
```

### Payloads neutres
```
/ftp/package.json.bak
/support/logs/access.log
```

### Payloads dangereux
```
/ftp/package.json.bak%00.adoc
../../etc/passwd
```

## Liste de vérification
- [ ] Répertoires listables ?
- [ ] Backups accessibles ?
- [ ] Logs contenant des données sensibles ?
- [ ] XXE possible ?

# 🏱 Attendus du pentest
## 📣 Défis
[Présentation des défis d'Owasp Juice Shop liée à l'exposition de données sensibles](https://pwning.owasp-juice.shop/companion-guide/latest/part2/sensitive-data-exposure.html).

## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir

# Sources et pour aller plus loin :
- https://owasp.org
- https://pwning.owasp-juice.shop