# Synthèse portant sur la partie Mail théorie

## Introduction 

MIME ou Multipurpose Internet Mail Extensions est un standard d'internet qui permet de pouvoir utiliser différents types de codages non-ASCII et de pouvoir utiliser des pièces jointes tel que les images, vidéos, sons, documents,...

## Histoire de MIME

Dans les années 80 le protocole SMTP pouvait seulement envoyer tu texte en format ASCII sur 7 bits. Le problème c'est que ducoup il y avait une incapacité à utiliser des caractère non-ASCII ainsi que d'envoyer des fichiers tels que des images ou des sons.

Pour combler ce manque en 1992, la RFC 1341 introduit MIME tout en restant compatibles avec les infrastructures précedentes. 

## Comment MIME fonctionne ?

MIME fonctionne sur plusieurs principes:

* Le MIME-Version qui représente la version de MIME utilisé:

> Exemple : MIME-Version: 1.0

* Le Content-Type qui représente la nature du contenu : 

> Le champ Content-Type donne le type de média. Exemples: text/plain, image/jpeg, application/pdf,...

* Le Content-Transfert-Encoding qui représente l'encodage utilisé : 

> Le champ Content-Transfert-Encoding dicte comment le contenu est transformé afin d'être utilsé sur des systèmes ne supportant que l'ASCII. Exemples: 7bit pour indiquer que le message est déjà encoder en ASCII, base 64 pour les fichiers binaires,...

* Le Content-ID qui représente un identifiant unique à une partie MIME:

> Exemple : Content-ID: <image@exemple.com>

* Le Content-Description qui représente une description du contenu du message:

> Exemple : Content-Description: Image du logo

* Le Content-Disposition qui représente les paramètres de la pièce jointe:

> Exemple : Content-Disposition: attachment; filename="synthese_theorie_admin_2.pdf"

## Evolutions de MIME

Mime a connu plusieurs évolutions au fur et à mesures des années voici les plus importantes:

* Support international (RFC 2047)



* Extensions de contenu (RFC 2046)



* Sécurité : S/MIME



* Intégration avec HTML et CSS 



## Désavantages de MIME

* Complexité de l'interprétation



* Sécurité



* Accessibilité et compatibilité




## Conclusion 

MIME a énormément apporté aux mails en les rendant compatibles avec les médias modernes.

Cependant, MIME a atteint ses limites. Il continue à évoluer pour suivre les nouvelles technologies, mais il se heurte à plusieurs problèmes : des soucis de compatibilité entre clients mails, des failles de sécurité à cause des contenus actifs ou malveillants, et des difficultés d’accessibilité pour certains utilisateurs.

Aujourd’hui, même si MIME reste essentiel, il devient de plus en plus difficile à adapter aux besoins modernes sans créer de complications. On arrive à un point où une remise à plat ou un nouveau standard pourrait être nécessaire.

## Bibliographie

* https://fr.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions
* https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/MIME_types/Common_types
* https://www.altospam.com/actualites/le-standard-mime/
* https://help.perforce.com/sourcepro/2022.1/HTML/index.html#page/SourcePro_Net/protocolsug-MIMEAdvanced.26.05.html
* http://www.tcpipguide.com/free/t_MIMEContentTransferEncodingHeaderandEncodingMethod-2.htm
* https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/MIME_types


## Utilisation de L'IA

J'ai utilisé l'IA chatgpt pour :
 
* Trouver de la documentation.
* Corriger les fautes d'orthographes et de grammaires 
* Mettre mon texte en format Markdown