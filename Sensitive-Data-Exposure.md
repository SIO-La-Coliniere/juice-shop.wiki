# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
La vulnérabilité **Sensitive Data Exposure** correspond aux situations où une application ou une API divulgue involontairement des données sensibles.

Les API s'appuient sur les clients pour le filtrage des données. Comme elles servent de sources de données, il arrive que les développeurs implémentent les API de manière générique, sans tenir compte de la sensibilité des données exposées. 

## 📘 Enumérer les cas où la vulnérabilité apparaît
Une faille apparaît lorsque l’application :
- expose des fichiers internes ;
- transmet des données sensibles en clair ;
- montre des messages d’erreur trop détaillés ;
- laisse accessibles des répertoires ou backups ;
- utilise un stockage non chiffré.

## 🎯 Impacts possibles
- divulgation de données sensibles comme la fuite de données personnelles,
- compromission de comptes,
- exploitation d’autres vulnérabilités,
- reconnaissance système facilitée.

# 🧭 Cartographier
## Pistes d’analyse
- Fichiers exposés : contenu de répertoires publics (/ftp, /support/logs) avec des fichiers listables
- réponses JSON détaillées,
- points de terminaison (API) internes insuffisamment protégés accessibles.

# 🧪 Tester / Observer / Analyser

L'exploitation d'une exposition excessive de données par une API est relativement simple et consiste généralement à analyser le trafic pour détecter les réponses de l'API et rechercher les données sensibles qui ne devraient pas être renvoyées à l'utilisateur.

## Payloads

Les défis de cette catégorie ne nécessite pas de payload. Il s'agit souvent de rechercher les failles par simple navigation ou appel direct d'API dans le cas de "pure exposition" de données. 


### "Payloads" dangereux
Attaque de type Poison Byte 
```
/ftp/package.json.bak%00.adoc
```
Chemin relatif
```
../../etc/passwd
```

## Liste de vérification
- [ ] Répertoires listables ?
- [ ] Backups accessibles ?
- [ ] Logs contenant des données sensibles ?
- [ ] API interrogeable ? 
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
- [API3:2019 Excessive Data Exposure](https://owasp.org/API-Security/editions/2019/en/0xa3-excessive-data-exposure/)
- https://pwning.owasp-juice.shop