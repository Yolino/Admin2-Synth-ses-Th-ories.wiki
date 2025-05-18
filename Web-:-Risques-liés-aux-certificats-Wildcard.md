# Synthèse portant sur la partie Web - Théorie

## Les certificats Wildcard, c'est quoi ?

### Les certificats TLS

Un certificat TLS est un certificat numérique attribué à un domaine ou une URL. Il garantit que les échanges entre un client et un serveur sont bien chiffrés et authentiques, ce qui permet de sécuriser les communications électroniques des utilisateurs.

### Comment ça fonctionne ?

1. **Génération d'une paire de clés** : une clé publique et une clé privée.
2. **Création du certificat** : il contient la clé publique ainsi que des métadonnées (nom de domaine, date d'expiration, etc.).
3. **Validation par une autorité de certification (CA)** : comme Let's Encrypt, qui vérifie que vous êtes bien le propriétaire du domaine.
4. **Signature du certificat** : la CA signe le certificat, attestant ainsi de sa validité.
5. **Distribution** : le certificat est installé sur votre serveur, qui le présente aux clients.
6. **Vérification côté client** : le navigateur ou l’application vérifie la signature de la CA, puis chiffre la communication avec la clé publique du certificat.

### Les certificats Wildcard

Contrairement à un certificat TLS standard, un certificat Wildcard ne s’applique pas uniquement à un sous-domaine spécifique (exemple : un certificat pour `mail.exemple.com`, un autre pour `blog.exemple.com`). Il permet de sécuriser tous les sous-domaines d’un même domaine (exemple : un certificat Wildcard pour `*.exemple.com` couvre à la fois `mail.exemple.com`, `blog.exemple.com`, etc.).

## Avantages des certificats Wildcard

Les certificats Wildcard offrent une solution efficace pour simplifier la gestion de plusieurs sous-domaines. L’un de leurs principaux avantages est qu’ils permettent de sécuriser à la fois les sous-domaines existants et ceux qui pourraient être créés à l’avenir. Leur renouvellement est également plus simple et plus rapide que celui de plusieurs certificats individuels.

## Problèmes liés aux Wildcards

Bien qu’utiles, les certificats Wildcard peuvent introduire des vulnérabilités importantes s’ils sont mal utilisés.

Prenons l’exemple d’un certificat Wildcard utilisé sur une architecture comportant plusieurs serveurs (un pour le mail, un autre pour le blog, etc.). Si un pirate compromet le serveur du blog et récupère le certificat Wildcard, il pourra se faire passer pour le serveur mail et intercepter le trafic e-mail — sans même avoir besoin de pirater le serveur mail lui-même.

## Bonnes pratiques

1. **Certificats spécifiques par service** : `mail.exemple.com` et `images.exemple.com` devraient avoir des certificats distincts.
2. **Limiter la portée des Wildcards** : restreindre leur usage à des sous-domaines bien délimités, comme `*.utilisateurs.exemple.com`, si nécessaire.
3. **Surveillance et rotation des certificats** : utiliser des durées de vie courtes (Let's Encrypt propose 90 jours) et automatiser leur renouvellement.
4. **Segmentation des clés privées** : ne jamais réutiliser la même clé privée sur plusieurs serveurs, sauf s’ils font partie d’un cluster homogène.
5. **Préférer les solutions automatisées** : comme Certbot ou d'autres orchestrateurs compatibles ACME.

## Conclusion

Les certificats Wildcard, bien qu’utiles dans certains cas précis, sont souvent mal utilisés et peuvent poser de sérieux problèmes de sécurité. Leur simplicité apparente masque des implications profondes, en particulier en cas de compromission d’un serveur.

La compartimentation des certificats par service et par machine demeure la meilleure garantie de sécurité. L’accessibilité croissante de ces certificats, notamment via Let's Encrypt, rend plus que jamais essentiel de bien comprendre leurs limites avant de les adopter.


## Bibliographie:

## Utilisation de L'IA: 