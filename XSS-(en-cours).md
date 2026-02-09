# 🧩 Contextualiser

## 🔍 Présenter la vulnérabilité étudiée (description et principe)
Cross‑Site Scripting (XSS) — vulnérabilité permettant l’injection et l’exécution de code (JavaScript ou HTML) dans le contexte d’une page web visitée par un utilisateur. Elle survient lorsque des données contrôlées par un attaquant sont renvoyées au navigateur sans validation ni encodage adaptés.

## 📘 Enunérer les cas où la vulnérabilité apparaît  : 
- l'application réagit à une entrée utilisateur (saisie dans un champ de formulaire, en-tête HTTP, paramètre d'URL,...)
- l'application restitue une information à l'utilisateur (en provenance de la base de données par exemple)
- du code Javascript côté client s'exécute et manipule le DOM.  

## 🎯 Indiquer ce que permet la vulnérabilité (impacts possibles en contexte réel)
- Vol de cookies et usurpation de session.
- Défiguration de site web
- Exécution d’actions au nom de l’utilisateur (amplification CSRF).
- Exfiltration de données sensibles et pivot vers d’autres attaques (malware, keylogging).
- Dégradation de la confiance utilisateur et compromission d’intégrité des pages.

# 🧭 Cartographier
## Donner des pistes sur ce qu’il faut chercher à analyser dans l’application
* Points d'entrée de l'interface  : champs de recherche, de formulaires, de profil, d’upload ; paramètres d’URL
* Points de terminaison d'API : interaction directe avec l'API (via l'utilisation d'un client REST comme Insomnia, ou en ligne de commande avec curl)
* Zones de réflexion : tout endroit où l’entrée utilisateur est affichée (texte, attributs HTML, valeurs d’input, titres, messages d’erreur).
* Manipulations DOM côté client: recherche de innerHTML, insertAdjacentHTML, document.write, eval, setAttribute sans encodage. Vérifier l’utilisation de location.* et document.referrer.
* Comportement des en‑têtes : redirections, messages d’erreur, pages accessibles après authentification, en-tête CSP ([Content Security Policy](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/CSP)).
* Stockage côté serveur : endpoints acceptant et stockant du contenu (feedback, reviews, profile updates).


# 🧪 Tester/Observer/Analyser 
## Proposer des payloads à utiliser :
   * explication de la structure générale du payload
   * payload(s) neutres (non dangereux) pour vérifier un comportement 
   * 🚫 payload(s) dangereux 

## ✅ Proposer une liste de vérification à réaliser (optionnel)

# 🏱 Attendus du pentest

OWASP Juice Shop est une application volontairement vulnérable, riche en scénarios XSS (y compris DOM XSS) pour l’apprentissage.

## 📣 Présentation du défi

## 🏆 Résolution du défi
Déposer sur le dépôt moodle prévu à cet effet <NOM_DU_DEPOT> un compte rendu de l'activité de pentest précisant :
* 🔍 La démarche d’exploitation : payloads utilisés et résultats obtenus (avec preuves/captures)
* 🛡️ Les mesures de correction envisageables au niveau de code (ces dernières ne sont pas nécessairement implémentées)
* 📝 Un retour d’expérience : ce qui est à retenir
