# 🧩 Contextualiser

## 🔍 Présentation de la vulnérabilité étudiée (description et principe)

Cross‑Site Scripting (XSS) est une famille de vulnérabilités où une application web renvoie du contenu non fiable dans une page, permettant l’exécution de code (souvent JavaScript) dans le navigateur de la victime avec le contexte de confiance du site. 

<img width="781" height="440" alt="image" src="https://github.com/user-attachments/assets/8bd619bd-6935-4cf5-a4e4-ce285b9cae47" />

_(source : portswigger)_

On distingue trois formes principales :

- **attaque XSS réfléchie** : le script injecté, provient de la requête en cours et est renvoyé immédiatement par le serveur web par exemple dans un message d'erreur, un résultat de recherche ou tout autre réponse.

- **attaque XSS stockée** : le script est persisté (stocké) côté serveur (base de données, forum, journal d'activité, etc.). La victime récupère le script malveillant depuis le serveur lorsqu'elle accède aux informations stockées. 

- **attaque XSS DOM‑based** : la vulnérabilité réside au niveau du code-côté client (JavaScript) lorsque le DOM du navigateur de la victime est modifié avec des données non fiables.

## 📘 Cas où la vulnérabilité apparaît  : 
- l'application réagit à une entrée utilisateur (saisie dans un champ de formulaire, en-tête HTTP, paramètre d'URL,...)
- l'application restitue une information à l'utilisateur (en provenance de la base de données par exemple)
- du code Javascript côté client s'exécute et manipule le DOM.  

## 🎯 Ce que permet la vulnérabilité (impacts possibles en contexte réel)
La variété des attaques XSS est quasi illimitée ; elles consistent généralement à transmettre à l'attaquant, des données privées telles que des cookies ou d'autres informations de session, à rediriger la victime vers un contenu web contrôlé par l'attaquant, ou à effectuer d'autres opérations malveillantes sur la machine de l'utilisateur en se faisant passer pour le site vulnérable.

Cela peut donc se traduire par : 
- Vol de cookies et usurpation de session.
- Défiguration de site web
- Exécution d’actions au nom de l’utilisateur (amplification CSRF).
- Exfiltration de données sensibles et pivot vers d’autres attaques (malware, keylogging).
- Dégradation de la confiance utilisateur et compromission d’intégrité des pages.

# 🧭 Cartographier
## Ce qu’il faut chercher à analyser dans l’application
* Points d'entrée de l'interface  : champs de recherche, de formulaires, de profil, d’upload ; paramètres d’URL
* Points de terminaison d'API : interaction directe avec l'API (via l'utilisation d'un client REST comme `Insomnia`, ou en ligne de commande avec `curl`)
* Zones de réflexion : tout endroit où l’entrée utilisateur est affichée (texte, attributs HTML, valeurs d’input, titres, messages d’erreur).
* Manipulations DOM côté client: recherche d'éléments à risques comme `innerHTML`, `document.write`, `eval`, ... sans encodage. 
* Vérification de la configuration et du comportement des en‑têtes : redirections, messages d’erreur, pages accessibles après authentification, en-tête CSP ([Content Security Policy](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/CSP) via la directive `script-src`).
* Stockage côté serveur : endpoints acceptant et stockant du contenu (feedback, reviews, profile updates).


# 🧪 Tester/Observer/Analyser 
## Exemples de charges utiles (payloads) à utiliser :

**💡Rappel : les payloads présentés ci-dessous (et fournis en exemple dans les défis) peuvent être injectés comme valeur dans une URL, un champ de saisie soit via l'interface web, soit via l'appel à des points de terminaison d'API (le mécanisme de sécurisation côté client étant alors outrepassé)**.

### 📦  Structure générale d'un payload XSS
L’OWASP rappelle que les XSS peuvent se produire même sans balise `<script>` .
Selon le contexte d’injection (HTML, événements, URL, DOM, etc.), les vecteurs diffèrent :
- Vecteur HTML (injection de balise/attribut)
- Vecteur URL (code javascript ou données non fiables insérées dans un lien) 
- Vecteur événement (`onerror`, `onclick`, etc.)
- Vecteur DOM (données injectées puis écrites via des fonctions sensibles comme `innerHTML`, `outerHTML`, `document.write`, etc.)
 
### 🧪 Exemples de payload(s) neutres (non dangereux) pour vérifier un comportement 

> <<XSS>>` (texte brut) → vérifie les mécanismes d'encodage et la réflexion dans la page.

:white_check_mark: Une application correctement protégée doit renvoyer quelque chose comme : `&lt;&gt;`

> `&lt;script&gt;test&lt;/script&gt;` → vérifie si l’application échappe correctement les caractères spéciaux.

:white_check_mark: Le contenu doit rester du texte, jamais une balise HTML interprétable, et surtout ne jamais devenir : `<script>test</script>`

> `"><XSS test>` → brise un attribut (fermeture anticipée, teste si l’on peut sortir d’un attribut HTML => rupture du contexte) pour réinjecter du HTML arbitraire et révèle une éventuelle injection d’attribut.

:white_check_mark: Le navigateur doit afficher le texte sans briser la structure HTML.

> ``{{7*7}}`` (si moteur de template ou framework JS) → détecte des évaluations côté client non désirées

:white_check_mark: Le navigateur doit afficher le texte tel quel sans aucune interprétation.


### 🚫 Exemples de payload(s) dangereux 

> Balise `<script>` / événement `inline` qui déclenche une exécution JavaScript (PoC).

`<iframe src="javascript:alert('xss')">`

> URL javascript: dans des attributs de navigation (href, src) quand autorisé par le contexte.

`<iframe src="javascript:alert('xss')">` → _L’élément <iframe …> est injecté dans le DOM_

> Payloads DOM‑based visant des points où l’appli écrit dans le DOM avec des données non fiabilisées (`innerHTML`, `location.hash`, etc.).

> Combinaison de plusieurs techniques : rupture de contexte + script inline + URL Javascript
`<<script>Test</script>iframe src="javascript:alert(`xss`)">` 


## ✅ Liste de vérification à réaliser 

OWASP Juice Shop est une application volontairement vulnérable, riche en scénarios XSS (y compris DOM XSS) pour l’apprentissage.

:black_square_button: Détecter la réflexion brute

:black_square_button: Repérer les contextes non protégés (HTML, attribut, DOM, JS, etc.)

:black_square_button: Evaluer la qualité de l’encodage

:black_square_button: Identifier les filtres naïfs (suppression, Regex simple, blacklist).


# 🏱 Attendus du pentest

## 📣 Présentation du.des défi.s
Il existe plusieurs défis XSS (ordre croissant de difficultés), parmi lesquels : 

1. [DOM XSS](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html#_perform_a_dom_xss_attack) :star:
> Réaliser une attaque DOM XSS

2. [Reflected XSS](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html#_perform_a_reflected_xss_attack) :star::star: 
> Réaliser une attaque XSS réflechie en utilisant pour l'injection un vecteur URL

3. [API-only XSS](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html#_perform_a_persisted_xss_attack_without_using_the_frontend_application_at_all) :star::star::star:
> Effectuer une attaque XSS persistée _sans utiliser l'application frontend_ 

4. [CSP Bypass](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html#_bypass_the_content_security_policy_and_perform_an_xss_attack_on_a_legacy_page) :star::star::star::star:
> Effectuer une attaque XSS en outrepassant la [Content Security Policy](https://www.vaadata.com/blog/fr/content-security-policy-csp-techniques-de-contournement-et-bonnes-pratiques-securite/#autorisation-du-javascript-inline-unsafe-inline) depuis une [page legacy](https://github.com/SIO-La-Coliniere/juice-shop/wiki/Home) (CSP visible dans l'entête de la réponse du serveur → DevTools>Network>Headers).

5. [Server-side XSS Protection](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html#_perform_a_persisted_xss_attack_bypassing_a_server_side_security_mechanism) :star::star::star::star: 
> Effectuer une attaque XSS persistée en contournant le mécanisme de protection côté serveur

> 🔍 Piste : la plateforme d'analyse de code Snyk a detecté une vulnérabilité XSS parmi les dépendances du projet (pakcage.json : sanitize-html@1.4.2). Cette vulnérabilité a notamment fait l'objet d'une [issue sur le dépôt github](https://github.com/apostrophecms/sanitize-html/issues/29).  


## 🏆 Résolution du.des défi.s
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : pour chacun des défis relevés, indiquer les payloads utilisés et les résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir


# 📚 Sources et pour aller plus loin :
- [Cross-site scripting (PortSwigger)](https://portswigger.net/web-security/cross-site-scripting)
- [Attaques DOM-based XSS](https://www.vaadata.com/blog/fr/attaques-dom-based-xss-principes-impacts-exploitations-et-bonnes-pratiques-securite/)