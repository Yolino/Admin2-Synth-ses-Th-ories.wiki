# Synthèse portant sur la partie Web théorie

## Les certificats Wildcards c'est quoi ?

### Les certifications TLS:

Un certificat TLS est un certificat numérique qu'on donne a un domaine ou une URL. Il garantis que les echanges entre un client et un serveur est bien chiffré et authentiques. Ce qui permet de sécuriser les echanges électroniques des utilisateurs.

### Comment ça fonctionne ?

1. On génère une paire de clés: une clé publique et une clé privée.
2. Création du certificat : il contient la clé publique et des métadonnées comme le nom de domaine ou la date d'expiration,...
3. Validation par une autorité de certification (CA) : comme Let's Encrypt, qui va vérifier si vous êtes le priopriétaire de ce domaine.
4. Signature du certificat : la CA signe le certificat, attestant sa validité.
5. Distribution : le certificat est installé sur votre serveur, qui le présente aux clients.
6. Vérification côté client : le navigateur ou l’application vérifie la signature de la CA, puis chiffre la communication avec la clé publique du certificat.

### Les certifications Wildcard:

En comparaison avec un certificat TLS standart, le certificat Wildcard ne va pas seulement agir sur un domaine spécifique (exemple : un certificat pour le mail, un autre pour le blog,...) , il va permettre de recouvrir plusieurs sous-domaine.( exemple : ce certificat wildcard permettra de recouvrir le mail ainsi que le blog,...) 

## Avantages des certificats Wildcard:

Les certificats Wildcard offrent une solution efficace pour simplifier la gestion de plusieurs sous-domaines. L’un de leurs principaux avantages est qu’ils permettent de sécuriser à la fois les sous-domaines existants et ceux qui pourraient être créés à l’avenir. Le renouvellement d’un tel certificat est également plus simple et plus rapide que de devoir renouveler séparément chaque sous-domaine.

## Problèmes liés aux Wildcard:

Les Wildcards sont bien pratiques mais ils introduisent des vulnérabilités majeures quand ils sont mal utilisés.
En effet prenont l'exemple d'un certifcat wildcard utilisés sur une architecture comprenant plusieurs serveurs(un serveur qui heberge le mail un autre pour le blog,...).
Un pirate compromet le serveur blog et il réussit à récuperer le certificat wildcard. Ce pirate peut utiliser ce certificat pour se faire passer pour le serveur mail et intercepter le trafic e-mail et ça sans pirater le serveur mail. 


## Les bonnes pratiques:

1. Certificats spécifiques par service : mail.exemple.com et images.exemple.com devraient avoir des certificats distincts.
2. Limiter la portée des Wildcards : si nécessaire, restreindre leur utilisation à des sous-domaines bien délimités, comme *.utilisateurs.exemple.com.
3. Surveillance et rotation des certificats : utiliser des durées de vie courtes (Let's Encrypt propose 90 jours) et renouveler automatiquement.
4. Segmentation des clés privées : ne jamais réutiliser la même clé privée sur des serveurs différents, à moins qu’ils soient dans un cluster homogène.
5. Préférence pour des solutions automatisées : comme Certbot ou des orchestrateurs compatibles ACME.

## Conclusion:

Les certificats Wildcard, bien qu’utiles dans des cas très spécifiques, sont souvent mal utilisés et source de risques de sécurité importants. Leur simplicité apparente cache des implications profondes, notamment en cas de compromission d’un serveur. La compartimentation des certificats par service et par machine reste la meilleure garantie de sécurité.

L’accessibilité croissante de ces certificats, notamment via Let's Encrypt, rend plus que jamais crucial de comprendre leurs limites avant de les adopter.


## Bibliographie:

## Utilisation de L'IA: 