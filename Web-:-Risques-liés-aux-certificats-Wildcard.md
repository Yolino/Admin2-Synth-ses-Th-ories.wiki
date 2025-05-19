# Synthèse portant sur la partie Web théorie

## Les certificats Wildcards, c'est quoi ?

### Les certifications TLS

Un certificat TLS est un certificat numérique qu'on donne à un domaine ou une URL.  
Il garantit que les échanges entre un client et un serveur sont bien chiffrés et authentiques, ce qui permet de sécuriser les échanges électroniques des utilisateurs.

### Comment ça fonctionne ?

1. **On génère une paire de clés** : une clé publique et une clé privée.  
2. **Création du certificat** : il contient la clé publique et des métadonnées comme le nom de domaine ou la date d'expiration, etc.  
3. **Validation par une autorité de certification (CA)** : comme Let's Encrypt, qui va vérifier si vous êtes le propriétaire de ce domaine.  
4. **Signature du certificat** : la CA signe le certificat, attestant sa validité.  
5. **Distribution** : le certificat est installé sur votre serveur, qui le présente aux clients.  
6. **Vérification côté client** : le navigateur ou l’application vérifie la signature de la CA, puis chiffre la communication avec la clé publique du certificat.

### Les certifications Wildcard

En comparaison avec un certificat TLS standard, le certificat **Wildcard** ne va pas seulement agir sur un domaine spécifique  
*(exemple : un certificat pour `mail.exemple.com`, un autre pour `blog.exemple.com`, etc.)*,  
il va permettre de **couvrir l'ensemble des sous-domaines d'un domaine principal avec un seul certificat**  
*(exemple : ce certificat Wildcard permettra de couvrir `mail.exemple.com`, `blog.exemple.com`, `www.exemple.com`, etc.)*.

---

## Avantages des certificats Wildcard

Les certificats Wildcard offrent une solution efficace pour simplifier la gestion de plusieurs sous-domaines.

L’un de leurs principaux avantages est qu’ils permettent de **sécuriser à la fois les sous-domaines existants et ceux qui pourraient être créés à l’avenir**.  
Le renouvellement d’un tel certificat est également **plus simple et plus rapide** que de devoir renouveler séparément chaque sous-domaine.

> **Limite** : Les certificats Wildcard **ne couvrent pas** les sous-domaines de second niveau.

---

## Problèmes liés aux Wildcard

Les Wildcards sont bien pratiques, mais ils introduisent des **vulnérabilités majeures** quand ils sont mal utilisés.

- Sur une architecture à un **seul serveur**, l'utilisation d’un Wildcard ne présente pas vraiment de souci.  
  Si le serveur est compromis, l'impact reste relativement limité : seul ce serveur est affecté.

- Par contre, prenons l'exemple d’un certificat Wildcard utilisé sur une **architecture multi-serveurs**  
  (un serveur qui héberge le mail, un autre pour le blog, etc.).  
  Si un pirate compromet le serveur **blog** et récupère le certificat Wildcard, il peut **se faire passer pour le serveur mail**  
  et intercepter le trafic e-mail, **sans avoir besoin de pirater le serveur mail**.

---

## Les bonnes pratiques

1. **Certificats spécifiques par service** : le service mail et le service blog devraient avoir des certificats distincts.  
2. **Limiter la portée des Wildcards** : si nécessaire, restreindre leur utilisation à des sous-domaines bien délimités.  
3. **Surveillance et rotation des certificats** : utiliser des durées de vie courtes (Let's Encrypt propose 90 jours) et renouveler automatiquement.  
4. **Segmentation des clés privées** : ne jamais réutiliser la même clé privée sur des serveurs différents.  
5. **Préférence pour des solutions automatisées** : utilisation de solutions comme Certbot.

---

## Conclusion

Les certificats **Wildcard**, bien qu’utiles dans des cas très spécifiques, sont souvent mal utilisés et sources de **risques de sécurité** importants.  
Leur simplicité apparente cache des implications profondes, notamment en cas de compromission d’un serveur.  

L’accessibilité croissante de ces certificats, notamment via **Let's Encrypt**, rend plus que jamais crucial de **comprendre leurs limites** avant de les adopter.

> **La compartimentation des certificats par service et par machine reste la meilleure garantie de sécurité.**

## Bibliographie:

* Qu'est-ce que les certificats TLS/SSL ? : https://www.digicert.com/fr/tls-ssl/tls-ssl-certificates
* Tout savoir sur les certificats SSL ou TLS : https://www.certeurope.fr/blog/tout-savoir-sur-les-certificats-ssl/
* Les dangers des certificats Wildcard : https://blog.nameshield.com/fr/2020/11/05/les-dangers-des-certificats-wildcard/
* L'ennemi de la disponibilité : Un certificat SSL expiré : https://www.keyfactor.com/fr/blog/the-enemy-of-uptime-an-expired-ssl-certificate/
* Quelles sont les limitations des certificats Wildcard ou OmniDomaine ? : https://www.tbs-certificats.com/FAQ/fr/320.html


## Références RFC

Voici les principales RFC associées aux certificats TLS et aux certificats Wildcard :

- [RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280) — *Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*  
  → Spécifie le format des certificats X.509 utilisés dans TLS/SSL.

- [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446) — *The Transport Layer Security (TLS) Protocol Version 1.3*  
  → Décrit la version actuelle de TLS, le protocole de sécurisation des échanges.

- [RFC 6125](https://datatracker.ietf.org/doc/html/rfc6125) — *Representation and Verification of Domain-Based Application Service Identity within Internet Public Key Infrastructure Using X.509 (PKIX) Certificates in the Context of Transport Layer Security (TLS)*  
  → Décrit la vérification de l'identité du serveur via les noms de domaine dans les certificats.

- [RFC 6818](https://datatracker.ietf.org/doc/html/rfc6818) — *Updates to the Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile*  
  → Mise à jour de la RFC 5280, avec des clarifications notamment sur les extensions.

## Utilisation de L'IA

J'ai utilisé l'IA chatgpt pour

* Trouver de la documentation.
* Corriger les fautes d'orthographes et de grammaires.
* Mettre mon texte en format Markdown.
* Trouver les références RFC.
