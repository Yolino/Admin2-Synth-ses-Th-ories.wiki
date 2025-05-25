# Synthèse portant sur la partie Mail théorie

## Introduction

MIME ou Multipurpose Internet Mail Extensions est un standard d'internet qui permet de pouvoir utiliser différents types de codages non-ASCII et de pouvoir utiliser des pièces jointes tel que les images, vidéos, sons, documents,...

## Histoire de MIME

Dans les années 80 le protocole SMTP pouvait seulement envoyer tu texte en format ASCII sur 7 bits. Le problème c'est que ducoup il y avait une incapacité à utiliser des caractère non-ASCII ainsi que d'envoyer des fichiers tels que des images ou des sons.

Pour combler ce manque en 1992, la RFC 1341 introduit MIME tout en restant compatibles avec les infrastructures précedentes. 

## Comment MIME fonctionne ?

MIME fonctionne sur plusieurs principes:

* Le MIME-Version qui représente la version de MIME utilisé:

  Exemple : MIME-Version: 1.0

* Le Content-Type qui représente la nature du contenu : 

  Le champ Content-Type donne le type de média. Exemples: text/plain, image/jpeg, application/pdf,...

* Le Content-Transfert-Encoding qui représente l'encodage utilisé : 

  Le champ Content-Transfert-Encoding dicte comment le contenu est transformé afin d'être utilsé sur des systèmes ne supportant que l'ASCII. Exemples: 7bit pour indiquer que le message est déjà encoder en ASCII, base 64 pour les fichiers binaires,...

* Le Content-ID qui représente un identifiant unique à une partie MIME:

  Exemple : Content-ID: <image@exemple.com>

* Le Content-Description qui représente une description du contenu du message:

  Exemple : Content-Description: Image du logo

* Le Content-Disposition qui représente les paramètres de la pièce jointe:

  Exemple : Content-Disposition: attachment; filename="synthese_theorie_admin_2.pdf"

### Multipart

Un courriel multipart peut contenir plusieurs sections de types différents. Exemples : 
* multipart/alternative : pour fournir une version texte et une version HTML du message
* multipart/mixed : pour joindre plusieurs types de contenus (texte, pièces jointes)

## Evolutions de MIME

Mime a connu plusieurs évolutions au fur et à mesures des années voici les plus importantes:

* Support international (RFC 2047)

  Ajout l'encodage de caractères non-ASCII dans les en-têtes des mails.

* Extensions de contenu (RFC 2046)

  Ajout des types de contenu (Content-Type) comme text/plain, text/html, image/jpeg, etc., permettant ainsi la transmission de différents formats de données dans les messages.

* Sécurité : S/MIME

  Ajout du S/MIME(Secure/Multipurpose Internet Mail Extensions) qui va permettre de signer et chiffrer les mails. Ce qui garantis une meilleure authenticité, intégrité et confidentialité.

* Intégration avec HTML et CSS 

  Ajout de l'intégration d'HTML et de CSS dans les mails. Cette ajout permet de pouvoir envoyer des mails avec une mise en forme plus moderne.

## Désavantages de MIME

* Complexité de l'interprétation

  Les logiciels de messageries mails doivent impérativement être capablmes d'interprréter tous les types de MIME. Si ce n'est pas le cas, ça pourrait provoquer des problèmes de compatibilité.

* Sécurité

  Les pièces jointes sont une source très importante de malware. Le standart MIME ne prévoit aucune sécurité/vérification pour palier à ce problème. 

* Accessibilité et compatibilité

  L'envoi d'un message multipart ne garantit pas que le destinataire pourra accéder à la version la plus appropriée. De plus, certains clients ne gèrent pas correctement le HTML ou les CSS.

# Partie orienté plus sur les aspects évolutifs et sécurité de MIME

## S/MIME: 

S/MIME (Secure/Multipurpose Internet Mail Extensions) est une extension du standard MIME qui a été ajouté afin de combler l'absence de mécanisme de sécurité.

S/MIME se base sur quelques fonctionnalités principales:

1. Chiffrement des messages

* Le message est chiffré à l'aide de la clé publique du destinataire.
* Seul le destinateur peut lire le message à l'aide de sa clé privée.
* Ce chiffrement nous assure que si le message est intercepté, il est impossible de le déchiffrer sans la clé privée du destinataire.

2. Signature numérique

* L’expéditeur signe le message à l'aide de sa clé privée.
* Le destinataire peut vérifier l'authenticité ainsi que l'intégrité de ce message à l'aide de la clé publique du destinataire.
* Cette signature numérique va permettre de garantir l'auhenticité de l’expéditeur et l'intégrité du message.

3. Certificats X.509

* Chaque utilisateur doit posséder un certificat numérique délivré par une autorité de certification (CA).
* Ces certificats servent à vérifier les identités et à établir la chaîne de confiance.

## Problèmes de sécurité persistants avec MIME
1. Propagation de malwares via pièces jointes
* MIME permet d’envoyer des fichiers .docx, .exe, .js... potentiellement dangereux.
* Pas de filtrage natif : repose sur les antivirus/antispam du client.

2. HTML actif dans les mails
* Les mails HTML peuvent contenir du JavaScript, des iframes, des liens de phishing.
* Attaques possibles : XSS, tracking invisible, spoofing visuel.

3. Complexité d’interprétation MIME
* Certains clients mail n’interprètent pas MIME correctement.
* Un message multipart mal construit peut afficher une version trompeuse (HTML malicieux au lieu du texte).

4. Contournement de détection
* Les malwares exploitent des structures MIME inhabituelles pour contourner les filtres.
* Des attaques utilisent des types Content-Type déguisés pour faire exécuter un code non prévu.

## Évolutions de S/MIME en cours et futures

### S/MIME v4 
C'est une nouvelle version en cours de noramlisation qui va:
* Utilisation de CMS : S/MIME 4.0 repose sur la Cryptographic Message Syntax (CMS), définie dans le RFC 5652, pour encapsuler les données signées ou chiffrées.
* Support de la compression : possibilité de compresser les données avant le chiffrement pour réduire la taille des messages.
* Compatibilité étendue : S/MIME peut être utilisé non seulement pour les courriels, mais aussi avec d'autres protocoles transportant des données MIME, comme HTTP ou SIP.

## Un future pour MIME ?

MIME a essencielement été conçu pour palier une absence de compatibilité mais n'a pas été conçu pour la sécurité. Avec l'émergence de nouveaux besoins technologiques comme la confidentialité rendorcée, l'accessibilté , les conformité lié aux RGPD, on peut se demander si le standard MIME ne nécessiterait pas une réinvention partielle ou complète.


## Conclusion

MIME a énormément apporté aux mails en les rendant compatibles avec les médias modernes.

Cependant, MIME a atteint ses limites. Il continue à évoluer pour suivre les nouvelles technologies, mais il se heurte à plusieurs problèmes : des soucis de compatibilité entre clients mails, des failles de sécurité à cause des contenus actifs ou malveillants, et des difficultés d’accessibilité pour certains utilisateurs.

Aujourd’hui, même si MIME reste essentiel, il devient de plus en plus difficile à adapter aux besoins modernes sans créer de complications. On arrive à un point où une remise à plat ou un nouveau standard pourrait être nécessaire.

## Bibliographie

* Multipurpose Internet Mail Extensions : https://fr.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions
* Liste des types MIME communs : https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/MIME_types/Common_types
* Le standard MIME : https://www.altospam.com/actualites/le-standard-mime/
* The Content-ID Header : https://help.perforce.com/sourcepro/2022.1/HTML/index.html#page/SourcePro_Net/protocolsug-MIMEAdvanced.26.05.html
* MIME Content-Transfer-Encoding Header and Encoding Methods : http://www.tcpipguide.com/free/t_MIMEContentTransferEncodingHeaderandEncodingMethod-2.htm
* Types MIME : https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/MIME_types

## Références RFC

- [RFC 1341 - MIME: Mechanisms for Specifying and Describing the Format of Internet Message Bodies (1992)](https://datatracker.ietf.org/doc/html/rfc1341)  
  *Introduction de MIME. Première version décrivant les structures de contenu pour les mails.*

- [RFC 2045 - MIME Part One: Format of Internet Message Bodies (1996)](https://datatracker.ietf.org/doc/html/rfc2045)  
  *Décrit le format général des corps de messages MIME, y compris les en-têtes MIME.*

- [RFC 2046 - MIME Part Two: Media Types (1996)](https://datatracker.ietf.org/doc/html/rfc2046)  
  *Spécifie les types de contenu MIME comme text/plain, image/jpeg, etc.*

- [RFC 2047 - MIME Part Three: Message Header Extensions for Non-ASCII Text (1996)](https://datatracker.ietf.org/doc/html/rfc2047)  
  *Support des caractères non-ASCII dans les en-têtes des messages.*

- [RFC 2048 - MIME Part Four: Registration Procedures (1996)](https://datatracker.ietf.org/doc/html/rfc2048)  
  *Procédures d’enregistrement des types MIME.*

- [RFC 2049 - MIME Part Five: Conformance Criteria and Examples (1996)](https://datatracker.ietf.org/doc/html/rfc2049)  
  *Exemples d'utilisation de MIME et critères de conformité.*

- [RFC 8551 - S/MIME Version 4.0 Message Specification (2019)](https://datatracker.ietf.org/doc/html/rfc8551)  
  *Dernière version de S/MIME, ajoutant chiffrement et signature aux courriels.*

## Utilisation de L'IA

J'ai utilisé l'IA chatgpt pour :
 
* Trouver de la documentation.
* Corriger les fautes d'orthographes et de grammaires 
* Mettre mon texte en format Markdown
* Trouver les références RFC.