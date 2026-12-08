## Consignes

Cet exercice se base sur un réseau similaire au réseau des TPs. 

Dans la situation reprise dans le fichiers GNS3, le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations. 

***

# Troubleshooting DNS - situation 1

* Auteur : Julien Lambrechts
* Date : 25/11/2026
* Usage des IAGs : Utilisation de l'ia pour la correction/formulation de certaines parties du texte.

## 1. Bug Report

### Description du système

L'infrastructure utilisée dans l'exercice tourne sur le logiciel GNS3 à l'aide d'une machine virtuelle.
Elle se compose d'un serveur DHCP (`dhcp`), d'un résolver DNS autoritaire (`soa`) ainsi qu'un serveur DNS récursif (`resolver`), elle se compose également de deux pc clients (`direction` et `atelier`), d'un switch, d'un routeur et d'un nuage internet (`internet`), les pc et serveurs tournent tous sous linux.

<p align="center">
<img width="330" height="260" alt="{2458ECF4-3DC9-4C0F-92E1-6F0E5A9D1D83}" src="https://github.com/user-attachments/assets/b5bd84ae-e915-4e61-a413-d77e0cf5eb88" />
</p>

### Circonstances du bug

Le bug ce produit après avoir démaré les machines, le dhcp (via `dhcpd -d`) et les dns (via `named`), quand un client (direction ou atelier) essaye de joindre un service interne au réseau (via `dig www.woodytoys.lab` et `dig mail.woodytoys.lab`).

### Bug observé

Lors de l'exécution des commandes `dig` citées ci-dessus, elle nous renvoie le status "**REFUSED**" à la place de "**NOERROR**".
<p align="center">
<img width="546" height="332" alt="{4F28F87E-2FE3-43D4-952D-9FB81685884B}" src="https://github.com/user-attachments/assets/6452c37c-722d-4328-95fe-e69d1c59d84e" />

<img width="545" height="325" alt="{C481D644-D4F1-40ED-B9EA-A593FDA9C236}" src="https://github.com/user-attachments/assets/1ef65d1d-9afb-4e48-bf84-11e4ccb506df" />
</p>

Le bug empêche donc les utilisateurs d'accéder aux ressources internes.

## 2. Collecte des symptômes

* Pas d'accès aux services internes

### Liste des outils :

* **Netstat**: 
Pour trouver la panne, j'ai utilisé la commande "netstat -tulnp" sur les serveurs dhcp, resolver et soa afin de vérifier si les daemons sont bien actifs et si ils écoutent sur les bons ports réseau.
Ce qui confirme que les services fonctionnent normalement, ce n'est donc pas une panne liée à un service arrêté.

<p align="center">
<img width="603" height="99" alt="{66B53436-B5D4-4105-ACA9-188AF4C6B5A4}" src="https://github.com/user-attachments/assets/0321f92d-cd15-4423-93c5-da0f961ec824" />

<img width="607" height="336" alt="{68B359DB-9F9E-4501-A3FA-7AB379D94C7E}" src="https://github.com/user-attachments/assets/86b93535-679d-43ff-a5ca-df3721a40f68" />

<img width="605" height="252" alt="{07E1DCC5-917F-41BC-B1C9-2295AFDC3D2A}" src="https://github.com/user-attachments/assets/d24e71b1-8b5a-46c2-9521-ce2e976c080f" />
</p>

Avec ces tests on se rend compte que le client reçoit bien une configuration IP valide (Il atteint la passerelle du routeur (.254), il reçoit une ip et voit le DNS) mais quand on essaie d'accéder aux services internes (via la commande "dig www.woodytoys.lab" et "dig mail.woodytoys.lab") on voit qu'on n'y a pas accès.


* **WireShark**:
Cette capture Wireshark confirme que le problème vient de la configuration du serveur resolver, le client envoie bien une requête DNS a www.woodytoys.lab vers 192.168.0.2, mais le résolveur répond immédiatement par un code d'erreur Refused sans interroger le serveur soa.

<img width="1070" height="30" alt="{C75C07A2-D1D3-415E-9499-E5770E1E5E87}" src="https://github.com/user-attachments/assets/57a5e916-99b1-4b14-8ef9-641906504b21" />


* **Logs** (des serveurs):
_On va utiliser les logs plus tard lors de la correction et la vérification de la résolution de l'exercice._

## 3. Identification et description du problème

### Indices récoltés:

* **Resolver**: status: **REFUSED**, allow-recursion dans le fichier configuration autorise le mauvais sous réseau (`192.168.1.0`)

Avec toutes les informations que l'on a à disposition, on peut en déduire que le problème viens de la configuration du resolver.

Vérification de notre hypothèse:
On va aller voir le fichier de configuration du resolver, une fois dans le fichier, on constate que les zones de transfert vers soa sont bien présentes, mais que la directive "allow-recursion" n'autorise que le sous-réseau 192.168.1.0/24 à la place de notre spus réseau 192.168.0.0/24.

 <img width="363" height="36" alt="{84AD50BC-94EB-404A-979F-EE20D88DEDA6}" src="https://github.com/user-attachments/assets/fa1f8685-3b12-47e7-8b02-2f94869ac86c" />


_preuve au niveau des logs:_

<img width="1120" height="133" alt="{27E3F769-FD6A-4A47-AD54-7DE6B35A8892}" src="https://github.com/user-attachments/assets/3d2bd97f-77fb-4792-97c7-0fc01a4f4d1a" />

## 4. Proposition de solution

### **Correction du problème services internes**

Correction du fichier named.conf du resolver (remplacement de 192.169.1.0 par 192.168.0.0):

<img width="388" height="207" alt="{136AF9E3-FB28-48C9-8B70-5F19E713972C}" src="https://github.com/user-attachments/assets/d46c00a6-0f76-4deb-a55d-ffaae78f636d" />



_Preuve:_

<img width="550" height="347" alt="{BA9C56E9-9613-4489-9A83-A4A0AE410799}" src="https://github.com/user-attachments/assets/9d95893d-e2d3-4856-9001-97c05c1af0f7" />


Pour redémarer le serveur (pour apliquer la configuration après avoir modifier le fichier) il faut utiliser la commande `rndc reload`.

## Utilisation de l'ia.

J'ai utilisé Gemini pour corriger l'orthographe et la formulation de certaines phrases