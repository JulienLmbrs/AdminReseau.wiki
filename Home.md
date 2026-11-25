## Consignes

Cet exercice se base sur un réseau similaire au réseau des TPs. 

Dans la situation reprise dans le fichiers GNS3, le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations. 

***

# Troubleshooting DNS

* Auteur : Julien Lambrechts
* Date : 25/11/2026
* Usage des IAGs : /

## 1. Bug Report

* Le bug apparait quand un client appartenant au réseau interne essaye de joindre un serveur externe ou un service interne au réseau.

<img width="546" height="332" alt="{4F28F87E-2FE3-43D4-952D-9FB81685884B}" src="https://github.com/user-attachments/assets/6452c37c-722d-4328-95fe-e69d1c59d84e" />
<img width="609" height="152" alt="{92750D85-25DC-4883-A636-C504E7E4CA6F}" src="https://github.com/user-attachments/assets/f894bc4b-28f1-46e8-8b37-efca4074caa9" />


* Le bug empêche donc les utilisateurs d'accéder à internet et aux ressources internes (malgré le fait qu'ils aient une bonne configuration DHCP).

## 2. Collecte des symptômes

* DHCP OK
* Pas d'accès à internet.
* Pas d'accès aux services internes

### Liste des outils :

* Netstat
* Logs (des serveurs)
* WireShark

## 3. Identification et description du problème

Pour résoudre le problème, il faut d'abord l'identifier et pour ce faire j'ai utilisé netstats (sur DHCP, resolver et soa; netstat -tulnp) pour vérifier le deamon et le filtrage.

<img width="665" height="418" alt="{25B332B5-11A5-4F56-9CC0-9010C5475447}" src="https://github.com/user-attachments/assets/0f4dcde2-eaab-4e0d-adb5-cdba1bde121a" />
<img width="641" height="438" alt="{2F0406C8-B7E3-4314-B347-44B9016FFC3C}" src="https://github.com/user-attachments/assets/4e116522-c8ad-45a8-ad29-83535a62334f" />
<img width="659" height="345" alt="{4BED94EF-4977-40A2-ACA3-8D541141E18D}" src="https://github.com/user-attachments/assets/a173a6d2-faf5-4198-84af-03a7b913d440" />


Ensuite j'ai testé la configuration ip des clients.

<img width="645" height="273" alt="{D5770CF2-64C5-4271-B207-A669C8B520F1}" src="https://github.com/user-attachments/assets/1025fc36-8863-4618-99c9-eedacf38bc22" />
<img width="602" height="174" alt="{E92B0577-D840-482F-94BE-FE691979CFBF}" src="https://github.com/user-attachments/assets/91f7e6ce-bb8c-43a0-bbed-e1626307a227" />


Avec ce test on se rends compte que le client reçoit bien une configuration DHCP valide (Il atteint la passerelle du routeur (.254) et il reçoit une ip) mais n'a pas accès à internet (le router a tout de suite renvoyé "Destination Net Unreachable") donc qu'un des problèmes est entre le routeur et internet.

Ensuite, quand on essaie d'accéder aux services internes (via la commande "dig www.woodytoys.lab" et "dig mail.woodytoys.lab") on se rends compte qu'on n'a pas non plus accès aux services internes.

<img width="545" height="325" alt="{C481D644-D4F1-40ED-B9EA-A593FDA9C236}" src="https://github.com/user-attachments/assets/1ef65d1d-9afb-4e48-bf84-11e4ccb506df" />


Cette capture WireShark confirme qu'il y a un problème avec la configuration du resolver.
<img width="1070" height="30" alt="{C75C07A2-D1D3-415E-9499-E5770E1E5E87}" src="https://github.com/user-attachments/assets/57a5e916-99b1-4b14-8ef9-641906504b21" />

On va voir le fichier de configuration du resolver, on peut voir pourquoi le resolver refuse toutes les requêtes des clients (pas d'autorisations ni de zones). C'est parce que il autorise le sous réseau 192.168.1.0 et pas notre sous réseau 192.168.0.0 .

<img width="363" height="36" alt="{84AD50BC-94EB-404A-979F-EE20D88DEDA6}" src="https://github.com/user-attachments/assets/fa1f8685-3b12-47e7-8b02-2f94869ac86c" />


_preuve au niveau des logs:_

<img width="1120" height="133" alt="{27E3F769-FD6A-4A47-AD54-7DE6B35A8892}" src="https://github.com/user-attachments/assets/3d2bd97f-77fb-4792-97c7-0fc01a4f4d1a" />

**Revenons sur le problème router <-> internet**

On va vérifier les interfaces réseau du routeur:
* Avec ip a on voit que l'interface eth0 n'a pas d'adresse ip.
<img width="650" height="292" alt="{BF1AD736-DDE8-40A2-A5B5-6EB58CFE08C8}" src="https://github.com/user-attachments/assets/d2d6c05f-eba9-48ab-8cfd-1bc98c275aa6" />


* Avec ip route on voit que la table ne contient que le réseau local (donc pas de route par défaut)
<img width="531" height="35" alt="{B60FFBCC-6859-4F6B-9E0E-F05DDACD334F}" src="https://github.com/user-attachments/assets/07e912de-4744-4ecb-ae52-28586f11d511" />


## 4. Proposition de solution

### **Correction du problème services internes**

Correction fichier named.conf du resolver:

<img width="388" height="207" alt="{136AF9E3-FB28-48C9-8B70-5F19E713972C}" src="https://github.com/user-attachments/assets/d46c00a6-0f76-4deb-a55d-ffaae78f636d" />


_Preuve:_

<img width="550" height="347" alt="{BA9C56E9-9613-4489-9A83-A4A0AE410799}" src="https://github.com/user-attachments/assets/9d95893d-e2d3-4856-9001-97c05c1af0f7" />


### **Correction du problème internet**

Activation de l'interface eth0 dans le routeur:

