# Troubleshooting DNS - situation 1

* Auteur : Julien Lambrechts
* Date : 25/11/2026
* Usage des IAGs : Utilisation de l'ia pour la correction/reformulation de certaines parties du texte.

## 1. Bug Report

### Description du système

L'infrastructure utilisée dans l'exercice utilise le logiciel **GNS3** à l'aide d'une machine virtuelle.
Elle se compose des éléments suivants (tous sous **Linux**) :
* Un serveur DHCP (`dhcp` - `192.168.0.1`)
* Un serveur DNS récursif (`resolver` - `192.168.0.2`)
* Un serveur DNS autoritaire (`soa` - `192.168.0.3`)
* Deux serveurs internes (`www` - `192.168.0.4` et `mail` - `192.168.0.5`)
* Deux postes clients (`direction` et `atelier`)
* Un switch, un routeur (`192.168.0.254`) et un nuage réseau (`Internet`)

<p align="center">
<img width="330" height="260" alt="{2458ECF4-3DC9-4C0F-92E1-6F0E5A9D1D83}" src="https://github.com/user-attachments/assets/b5bd84ae-e915-4e61-a413-d77e0cf5eb88" />
</p>

### Circonstances du bug

Le bug se produit après avoir démarré les machines, le dhcp (via `dhcpd -d`) et les dns (via `named`), quand un client essaye de joindre un service interne au réseau (via `dig www.woodytoys.lab` et `dig mail.woodytoys.lab`).

### Bug observé

* **Résultat attendu :** Le résolveur DNS renvoie  "status: **`NOERROR`**" et l'adresse IP interne du service demandé (`192.168.0.4`).
* **Résultat obtenu :** Les commandes `dig` renvoient "status: **`REFUSED`** sans réponse dans la partie `ANSWER` (ce qui empêche les utilisateurs d'accéder aux ressources internes).
<p align="center">
<img width="546" height="332" alt="{4F28F87E-2FE3-43D4-952D-9FB81685884B}" src="https://github.com/user-attachments/assets/6452c37c-722d-4328-95fe-e69d1c59d84e" />

<img width="545" height="325" alt="{C481D644-D4F1-40ED-B9EA-A593FDA9C236}" src="https://github.com/user-attachments/assets/1ef65d1d-9afb-4e48-bf84-11e4ccb506df" />
</p>


## 2. Collecte des symptômes

* Pas d'accès aux services internes

### Liste des outils :

### 1) Vérification réseau de base (`ip a` et `ping` sur le client `direction`):

**Output attendu :** Le client reçoit une adresse IP valide, connaît la passerelle (`192.168.0.254`) et le serveur DNS (`192.168.0.2`), et peut les joindre via `ping`.

**Output obtenu & déduction :** Le client reçoit une configuration IP valide via DHCP et joint la passerelle (192.168.0.254) ainsi que le serveur DNS (192.168.0.2) sont également bons. Le problème ne vient donc ni du DHCP ni de la connectivité réseau locale.

### 2) **Netstat** (sur `dhcp`, `resolver` et `soa`): 

**Résultat attendu :** Les démons `dhcpd` et `named` doivent être actifs et en écoute (`LISTEN`) sur les interfaces réseau correspondantes.

**Résultat obtenu :**

<p align="center">
  <img width="603" height="99" alt="netstat dhcp" src="https://github.com/user-attachments/assets/0321f92d-cd15-4423-93c5-da0f961ec824" />
</p>
<p align="center">
  <img width="607" height="336" alt="netstat resolver" src="https://github.com/user-attachments/assets/86b93535-679d-43ff-a5ca-df3721a40f68" />
</p>
<p align="center">
  <img width="605" height="252" alt="netstat soa" src="https://github.com/user-attachments/assets/d24e71b1-8b5a-46c2-9521-ce2e976c080f" />
</p>

**Déduction :** Sur `dhcp` et `soa`, les services écoutent déjà sur les bons ports. Sur `resolver`, `named` n'était pas lancé au premier test ; après démarrage, il écoute bien sur `192.168.0.2:53`. La panne n'est donc pas due à un démon arrêté ou un mauvais port d'écoute.


### 3) **WireShark** (sur le lien entre `direction` et le switch):
**Résultat attendu :** Le client (`192.168.0.11`) envoie une requête DNS à `resolver` (`192.168.0.2`), qui interroge `soa` (`192.168.0.3`) et renvoie la réponse IP au client.
**Résultat obtenu :**

<img width="1070" height="30" alt="{C75C07A2-D1D3-415E-9499-E5770E1E5E87}" src="https://github.com/user-attachments/assets/57a5e916-99b1-4b14-8ef9-641906504b21" />

**Déduction :** Le client envoie bien sa requête DNS pour `www.woodytoys.lab` vers `192.168.0.2`, mais le resolver (`resolver`) répond immédiatement par un code d'erreur **`Refused`** sans contacter le serveur autoritaire (`soa`).

### 4) **Logs** du service DNS (sur `resolver`):
**Résultat attendu :** La requête du client est acceptée et transmise vers le serveur `soa`.

**Résultat obtenu :**

<img width="1120" height="133" alt="{27E3F769-FD6A-4A47-AD54-7DE6B35A8892}" src="https://github.com/user-attachments/assets/3d2bd97f-77fb-4792-97c7-0fc01a4f4d1a" />

## 3. Identification et description du problème

### Synthèse des indices et hypothèse
* **Indices :** Le client a une IP valide, le démon `named` tourne bien, mais Wireshark montre que `resolver` refuse les requêtes de `192.168.0.11` (`query denied`).
* **Hypothèse :** La configuration du contrôle d'accès dans le fichier de configuration de `resolver` n'autorise pas le sous-réseau local `192.168.0.0/24`.

### Vérification de notre hypothèse:
On va aller voir le fichier de configuration du resolver, une fois dans le fichier, on constate que les zones de transfert vers soa sont bien présentes, mais que la directive "allow-recursion" n'autorise que le sous-réseau 192.168.1.0/24 à la place de notre sous réseau 192.168.0.0/24.

<p align="center">
  <img width="363" height="36" alt="{84AD50BC-94EB-404A-979F-EE20D88DEDA6}" src="https://github.com/user-attachments/assets/fa1f8685-3b12-47e7-8b02-2f94869ac86c" />
</p>
<p align="center">
  <img width="388" height="207" alt="image" src="https://github.com/user-attachments/assets/de099c96-e7e0-4823-be66-0d57d6774312" />
</p>

## 4. Proposition de solution

### **Correction du problème services internes**

Correction du fichier named.conf du resolver (remplacement de 192.168.1.0 par 192.168.0.0 dans le fichier `/etc/bind/named.conf` au niveau de l'access list):
<p align="center">
<img width="388" height="207" alt="{136AF9E3-FB28-48C9-8B70-5F19E713972C}" src="https://github.com/user-attachments/assets/d46c00a6-0f76-4deb-a55d-ffaae78f636d" />
</p>
<p align="center">
Preuve:
</p>
<p align="center">
<img width="550" height="347" alt="{BA9C56E9-9613-4489-9A83-A4A0AE410799}" src="https://github.com/user-attachments/assets/9d95893d-e2d3-4856-9001-97c05c1af0f7" />
</p>

Pour redémarer le serveur (afin d'apliquer la configuration après avoir modifier le fichier) il faut utiliser la commande `rndc reload`.

## Utilisation de l'ia.

J'ai utilisé Gemini pour corriger l'orthographe et la formulation de certaines phrases