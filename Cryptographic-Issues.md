
# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
Les **Cryptographic Issues** désignent les erreurs, mauvaises pratiques ou faiblesses dans l'utilisation de mécanismes cryptographiques. Cela inclut l’usage d’algorithmes obsolètes, des clés exposées, des valeurs manipulables ou prévisibles, des secrets mal protégés, ou encore une cryptographie dite "maison" (non standard).

Au-delà de la sécurisation de la couche transport (utilisation de TLS), il est important de déterminer quelles données nécessitent un chiffrement au repos ainsi que quelles données requièrent un chiffrement supplémentaire en transit. Ainsi certaines données comme des informations personnelles, exigent une protection renforcée, notamment si ces données sont soumises à des lois sur la protection des données, comme le Règlement général sur la protection des données (RGPD) de l'UE.

---

## 📘 Énumérer les cas où la vulnérabilité apparaît
Une défaillance cryptographique apparaît lorsqu’une application :

- ❌ utilise un algorithme ou un protocole cryptographique faible ou obsolète (MD5, SHA1, ou chiffrements obsolètes) ;
- ❌ expose des clés, secrets ou tokens dans des fichiers accessibles (comme les dépôts sources par exemple) ;
- ❌ génère des valeurs cryptographiques prévisibles (faible entropie) ;
- ❌ signe des données avec un secret faible ;
- ❌ stocke des mots de passe sans sel ou avec un hachage réversible ;
- ❌ repose sur de la cryptographie maison ou non éprouvée ;
- ❌ réalise une mauvaise gestion des clés cryptographiques : réutilisation d'une même une clé pour plusieurs opérations, absence de rotation,...

---

## 🎯 Impacts possibles en contexte réel
- récupération ou falsification de tokens/coupons ;
- usurpation ou compromission de comptes ;
- modification illégitime de données ;
- contournement de mécanismes d’intégrité ;
- exfiltration d'informations sensibles non protégées.

---

# 🧭 Cartographier

## Pistes d’analyse dans l’application
- explorer `/ftp` pour trouver clés, backups, signatures ;
- analyser les scripts front-end pour repérer secrets intégrés ;
- étudier les API retournant hachages ou métadonnées cryptographiques ;
- inspecter la structure des coupons, challenge-codes ou tokens ;
- rechercher l’utilisation d’algorithmes faibles dans les valeurs exposées ;
- vérifier la présence de données chiffrées mais triviales à renverser.

---

# 🧪 Tester / Observer / Analyser

Les défis de cette catégorie ne reposent pas sur des “payloads” classiques (comme XSS ou SQLi), mais sur la manipulation de mécanismes cryptographiques faibles, l’exposition de clés, ou la reconstruction de signatures. Il s'agit avant tout de comprendre comment l'application met en oeuvre les mécanismes de protection.

## Payloads à utiliser

### 🔧 Structure générale
Un "payload" ici n’est pas une attaque directe mais une **variation cryptographique** pour analyser un comportement :
- tester une variation d’un coupon ou code signé ;
- manipuler une valeur encodée (Base64) pour comprendre sa structure ;
- modifier un paramètre dépendant d’un secret exposé.

### 🧪 Payloads neutres (non dangereux)
- décoder une valeur en Base64 et observer sa structure ;
- tester un coupon non modifié pour analyser la validation ;
- inspecter un hachage pour déterminer l’algorithme utilisé.

### 🚫 Payloads dangereux (uniquement en environnement Juice Shop)
- modifier un coupon signé puis reconstruire une signature si la clé est exposée ;
- rejouer une signature triviale issue d’un secret trouvé ;
- simuler une falsification de token dont la structure est prévisible.

---

## ✅ Liste de vérification
- [ ] Des fichiers exposent-ils des secrets, clés, tokens ?
- [ ] Les coupons ou tokens utilisent-ils une signature forte ?
- [ ] L’algorithme utilisé semble-t-il sécurisé ?
- [ ] Les valeurs générées sont-elles prévisibles ?
- [ ] Existe-t-il de la cryptographie maison ?

---

# 🏱 Attendus du pentest

## 📣 Présentation des défis
Les défis [Cryptographic Issues d'Owasp Juice Shop](https://pwning.owasp-juice.shop/companion-guide/latest/part2/cryptographic-issues.html) demandent d’identifier et d’exploiter :
- des secrets exposés dans des fichiers oubliés ;
- des signatures/coupons construits avec une logique faible ;
- des algorithmes obsolètes ;
- des structures cryptographiques prévisibles ou triviales à manipuler.

---

## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir


---

# 📚 Sources et pour aller plus loin
- [A04:2025 Défaillances cryptographiques](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/)
- OWASP Cheat Sheets : [Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html#cryptographic-storage-cheat-sheet), [Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- CNIL : [Chiffrement, hachage, signature](https://www.cnil.fr/fr/securite-chiffrement-hachage-signature)