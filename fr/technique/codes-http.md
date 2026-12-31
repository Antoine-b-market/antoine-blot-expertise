---
title: "Codes HTTP et refonte : réussir vos redirections"
description: "Découvrez comment réussir vos redirections côté serveur lors d'une refonte sans pénaliser votre référencement naturel."
author: "Antoine Blot"
author_url: "https://www.antoine-blot.com/fr/a-propos-de-moi/"
canonical_url: "https://expertise.antoine-blot.com/technique/codes-http/"
date: "2026-12-29"
date_modified: "2026-12-29"
lang: "fr"
category: "Technique"
robots: "index, follow"
---

# Codes HTTP et refonte : réussir vos redirections

Par [Antoine Blot](https://www.antoine-blot.com/fr/a-propos-de-moi/). Article d'origine : <https://expertise.antoine-blot.com/technique/codes-http/>

> **Essentiel à retenir**
>
> Privilégiez une redirection permanente côté serveur (301 ou 308) chaque fois qu'une page change d'adresse définitivement. Pour les pages qui disparaissent sans remplaçante, un code 404 ou 410 est la bonne réponse. Ne redirigez jamais vers l'accueil par défaut.

Si vous préparez une refonte, vous allez devoir décider page par page. Cette lecture vous donnera les règles de base pour ne pas perdre de trafic ni induire Google en erreur. Si c'est un message d'erreur qui vous a amené ici, vous comprendrez ce qu'il signale et si vous devez agir vite.

## Choisir la redirection permanente côté serveur

La redirection permanente côté serveur est la méthode à privilégier quand une page change d'adresse pour de bon. Google le dit clairement : utilisez ce type de redirection chaque fois que possible pour que les visiteurs et le moteur arrivent à la bonne destination.[^1]

Les codes 301 et 308 signalent tous deux qu'une page a quitté son ancienne adresse définitivement.[^1] La différence technique entre les deux est mineure pour la plupart des sites. En pratique, le 301 reste le plus courant et le mieux compris par tous les robots.

Ce qui change concrètement pour votre visibilité : une redirection permanente demande à Google d'afficher la nouvelle adresse dans les résultats de recherche. Une redirection temporaire, elle, maintient l'ancienne adresse dans l'index.[^1] Si vous restructurez votre boutique et que vous savez que le changement est définitif, utilisez une redirection permanente. Si vous hésitez encore ou que vous testez une nouvelle structure, une redirection temporaire est plus honnête envers le moteur.

Je recommande de ne poser une redirection permanente que lorsque vous êtes certain de ne pas revenir en arrière.[^1] Changer d'avis après coup complique inutilement la situation.

**Redirection permanente ou temporaire**

| Critère | Permanente (301 / 308) | Temporaire |
|---|---|---|
| Adresse affichée dans Google | Nouvelle | Ancienne |
| Quand l'utiliser | Changement définitif confirmé | Test ou retour prévu |

**Comment lire :** choisissez la colonne selon votre intention réelle. Par exemple, une page de produit déplacée sans retour prévu appelle une redirection permanente, pas une temporaire.

Deux cas particuliers méritent attention.

Pendant une maintenance, le code 503 indique aux robots que l'indisponibilité est temporaire. C'est le signal correct à envoyer. Mais un 503 qui s'étire sur plusieurs jours ou semaines peut finir par être interprété comme une fermeture définitive, ce qui risque de faire sortir le site de l'index. Résolvez la panne rapidement.

Pour une page supprimée, les codes 404 et 410 se traitent de manière équivalente pour l'indexation. Cependant, le 410 pousse généralement les robots à revenir moins souvent sur cette adresse. Si vous savez qu'une page ne reviendra jamais, le 410 est un signal plus propre.

## Traiter les adresses disparues sans fausse 404

Quand une page disparaît sans remplaçante évidente, la réponse correcte est un 404 ou un 410. Renvoyer des erreurs pour des pages qui n'existent plus fait partie du fonctionnement normal du web et ne pénalise ni le classement ni l'indexation du reste de votre site.

Une erreur fréquente lors des refontes : rediriger toutes les anciennes adresses vers la page d'accueil, faute de mieux. C'est une mauvaise idée. Google traite ces redirections comme des erreurs soft 404, ce qui désoriente à la fois les visiteurs et le moteur.[^2] Un visiteur qui cherche une fiche produit précise et atterrit sur l'accueil sans explication ne trouvera pas ce qu'il veut. Ne redirigez vers une autre page que si cette page est réellement une alternative pertinente.

Après une refonte, vous constaterez peut-être que vos anciennes adresses continuent d'apparaître dans Google pendant un certain temps, même après que les nouvelles sont indexées. Ce n'est pas un bug. Google peut continuer à afficher occasionnellement une ancienne URL si une requête suggère que l'internaute la reconnaît ou lui fait confiance.[^1] Ce comportement se résorbe progressivement. Pas de panique.

Dernier point, et celui-là touche au bon sens technique : répondre avec un code 200, qui signifie « succès », tout en affichant un message du type « contenu introuvable » est une mauvaise pratique.[^2] Le navigateur et le robot croient que la page fonctionne, alors qu'elle n'a rien à montrer. Cela nuit à l'expérience et fausse l'analyse. Si la page n'existe pas, dites-le avec le bon code.

Vous voulez savoir ce qui freine votre site ? Voyez comment se passe un mandat SEO.

[Demander un audit](https://www.antoine-blot.com/fr/consultant-seo/)

## Questions fréquentes

### Quels sont les signaux les plus fréquents qu'un serveur envoie ?

Les familles 2xx (succès), 3xx (redirection), 4xx (erreur côté client) et 5xx (erreur côté serveur) couvrent la quasi-totalité des situations. Un 200 signale que tout va bien. Un 301 indique un déplacement permanent. Un 404 annonce une page absente. Un 503 signale une indisponibilité temporaire.

### Comment savoir si une panne de machine est temporaire ou définitive ?

Le code 503 est conçu pour signaler une panne temporaire. Si le serveur répond avec ce code, la panne est déclarée temporaire. Si le site ne répond plus du tout ou renvoie des erreurs persistantes sans 503, il peut s'agir d'un problème plus grave qui nécessite l'intervention d'un technicien.

### Pourquoi la plateforme affiche une panne interne générale sans détail ?

Les erreurs 5xx indiquent que le serveur n'a pas pu traiter la requête, sans en exposer la cause à l'utilisateur. C'est un comportement voulu : les détails techniques restent côté serveur pour des raisons de sécurité. Un hébergeur ou un développeur peut consulter les journaux d'erreur pour identifier la cause réelle.

## Références

[^1]: Google, « Redirects and Google Search ». https://developers.google.com/search/docs/crawling-indexing/301-redirects

[^2]: Google, « Troubleshoot Google Search Crawling Errors ». https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors
