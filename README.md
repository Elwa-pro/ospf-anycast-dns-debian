# Routage OSPF et DNS Anycast sous Debian 13

> Projet réalisé pendant ma formation **Administrateur système DevOps** (titre professionnel niveau 6, M2i). Auteur : Wahid EL MAGAES.

## Résumé
Des routeurs Debian 13 échangent leurs routes avec **OSPF** (FRRouting). Ils sont reliés en triangle : si un lien tombe, le trafic prend l'autre chemin. Derrière deux d'entre eux, deux serveurs **DNS Unbound** partagent la même adresse, `10.0.0.1` (Anycast). Quand l'un des deux s'arrête, l'autre répond, et rien ne change sur les clients.

Le travail s'est fait en deux temps :

| Quand | Où | Ce qui a été vérifié |
|---|---|---|
| Juillet 2026 | VM VMware | PC 1, PC 2, routeurs 1 et 2 : voisins OSPF, routes, capture, ping |
| 27 décembre 2026 | labo Linux (`ip netns`, FRR 8.4.4) | Tout le réseau avec les fichiers de ce dépôt : troisième routeur, Anycast, DNS, pannes et délais |

## Contexte
Une entreprise fictive a trois sous-réseaux et prévoit de s'agrandir. Avec des routes statiques, chaque nouveau réseau oblige à reprendre la configuration de tous les routeurs. Avec OSPF, on configure seulement le routeur concerné et les autres apprennent la route. Le DNS doit aussi continuer à répondre si un serveur tombe.

Le sujet vient du module « Réseaux virtuels » de la formation, adapté d'un [article de Brian Linkletter](https://www.brianlinkletter.com/2016/07/how-to-use-virtualbox-to-emulate-a-network/). Il était prévu pour VirtualBox. Sous VMware, les réseaux internes deviennent des LAN Segments, et les cartes s'appellent `ens33`, `ens37` et `ens38` à la place de `enp0s8`, `enp0s9` et `enp0s10`.

## Architecture
![Schéma du réseau](img/schema.png)

| Machine | `ens33` | `ens37` | `ens38` | Router-id |
|---|---|---|---|---|
| PC 1 | 192.168.1.10 | | | |
| Routeur 1 | 192.168.1.254 | 192.168.100.1 (routeur 2) | 192.168.101.1 (routeur 3) | 192.168.1.254 |
| Routeur 2 | 192.168.2.254 | 192.168.100.2 (routeur 1) | 192.168.102.1 (routeur 3) | 192.168.2.254 |
| Routeur 3 | 192.168.3.254 | 192.168.101.2 (routeur 1) | 192.168.102.2 (routeur 2) | 192.168.3.254 |
| Serveur 1 (PC 2 en juillet) | 192.168.2.10 | | | 192.168.2.10 |
| Serveur 2 | 192.168.3.10 | | | 192.168.3.10 |

Toutes ces adresses sont en `/24`. Les deux serveurs ont en plus `10.0.0.1/32` sur `lo:0`. Sous VMware, chaque lien est un LAN Segment isolé des autres, et chaque routeur a une quatrième carte en NAT (`ens39`) pour installer les paquets et se connecter en SSH.

## Technologies
Debian 13.5 (Trixie), FRRouting, Unbound, nftables, tcpdump, VMware Workstation Pro.

## Déroulé

### 1. Préparer les machines
Je pars d'une seule VM Debian : un compte avec `sudo`, plus de connexion SSH en root, `nftables`, `tcpdump` et `traceroute` installés. Je la clone ensuite. Chaque clone reçoit son nom, son `machine-id` et ses propres clés SSH, sinon toutes les machines ont la même identité.
```bash
sudo hostnamectl set-hostname Routeur1
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo rm -f /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server
```
Sur les routeurs, j'installe FRRouting et j'active `ospfd` :
```bash
sudo apt install -y frr frr-pythontools
sudo sed -i 's/^ospfd=no/ospfd=yes/' /etc/frr/daemons
```
FRR lance un programme par protocole. `zebra` écrit les routes dans le noyau, `ospfd` parle OSPF, et `watchfrr` les relance s'ils s'arrêtent.

### 2. Configurer OSPF
Extrait de [`routeur1/frr.conf`](routeur1/frr.conf) :
```
router ospf
 ospf router-id 192.168.1.254
 passive-interface ens33
 network 192.168.1.0/24 area 0.0.0.0
 network 192.168.100.0/24 area 0.0.0.0
 network 192.168.101.0/24 area 0.0.0.0
```
Le réseau du PC est annoncé, mais aucun message OSPF ne part vers lui : `ens33` est passive. Le `router-id` est écrit à la main, on verra pourquoi dans les problèmes rencontrés.

Le noyau doit aussi accepter de faire passer les paquets d'une carte à l'autre. Sans ce réglage, les routes s'affichent correctement et rien ne traverse le routeur.
```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl -p /etc/sysctl.d/99-ip-forward.conf
sudo systemctl restart frr
```

### 3. Vérifier entre deux routeurs
Sorties du 4 juillet 2026, sur les VM. Les deux routeurs se voient et sont en `Full` : ils ont fini d'échanger leurs informations.
```
wawad@Routeur1:~$ sudo vtysh -c "show ip ospf neighbor"
Neighbor ID    Pri State        Up Time  Dead Time  Address        Interface
192.168.2.254    1 Full/Backup  1m56s    38.864s    192.168.100.2  ens37:192.168.100.1
```
Le routeur 1 a appris tout seul la route vers le réseau de PC 2 (`proto ospf`) :
```
wawad@Routeur1:~$ ip route
192.168.1.0/24 dev ens33 proto kernel scope link src 192.168.1.254
192.168.2.0/24 nhid 25 via 192.168.100.2 dev ens37 proto ospf metric 20
192.168.100.0/24 dev ens37 proto kernel scope link src 192.168.100.1
```
Le ping de PC 1 vers PC 2 revient avec un TTL de 62 : parti de 64, il a traversé deux routeurs.
```
wawad@PC1:~$ ping -c 4 192.168.2.10
64 bytes from 192.168.2.10: icmp_seq=1 ttl=62 time=3.42 ms
64 bytes from 192.168.2.10: icmp_seq=2 ttl=62 time=3.10 ms
4 packets transmitted, 4 received, 0% packet loss
```

### 4. Regarder passer les messages OSPF
```
wawad@Routeur1:~$ sudo tcpdump -i ens37 proto ospf -c 5
20:26:00.956322 IP 192.168.100.1 > ospf-all.mcast.net: OSPFv2, Hello, length 48
20:26:06.288215 IP 192.168.100.2 > ospf-all.mcast.net: OSPFv2, Hello, length 48
20:26:10.958956 IP 192.168.100.1 > ospf-all.mcast.net: OSPFv2, Hello, length 48
```
Chaque routeur envoie un Hello toutes les 10 secondes à l'adresse multicast `224.0.0.5`. OSPF n'a pas de port : c'est le protocole IP numéro 89, à côté de TCP et d'UDP. Son TTL vaut 1, donc ces messages ne sortent pas du lien.

En juillet, `nftables` était installé mais laissait tout passer. Si on ferme l'entrée du routeur, les voisins disparaissent au bout de 40 secondes et toutes les routes apprises avec. Une règle suffit pour les retrouver, écrite avec le protocole puisqu'il n'y a pas de port :
```bash
sudo nft add rule inet filter input ip protocol ospf accept
```

### 5. Ajouter le troisième routeur
À partir d'ici, les sorties viennent du labo du 27 décembre 2026. Avec le triangle complet, le routeur 1 a deux voisins, et le réseau entre les routeurs 2 et 3 a deux chemins de même coût :
```
$ ip route
192.168.2.0/24 nhid 18 via 192.168.100.2 dev ens37 proto ospf metric 20
192.168.3.0/24 nhid 22 via 192.168.101.2 dev ens38 proto ospf metric 20
192.168.102.0/24 nhid 23 proto ospf metric 20
        nexthop via 192.168.100.2 dev ens37 weight 1
        nexthop via 192.168.101.2 dev ens38 weight 1
```

### 6. Donner la même adresse aux deux serveurs
Les machines derrière les routeurs 2 et 3 deviennent `serveur1` et `serveur2`. Chacune reçoit `10.0.0.1/32` sur sa loopback ([`interfaces.lo`](serveur1/interfaces.lo)) et fait tourner FRR pour l'annoncer. Sur ces deux routeurs, `ens33` ne doit plus être passive : tant qu'elle l'est, ils ne voient pas les serveurs et `10.0.0.1` ne répond pas. Extrait de [`serveur1/frr.conf`](serveur1/frr.conf) :
```
router ospf
 ospf router-id 192.168.2.10
 network 10.0.0.1/32 area 0.0.0.0
 network 192.168.2.0/24 area 0.0.0.0
 passive-interface lo:0
 redistribute connected metric-type 1
 distribute-list ANYCAST out connected
!
access-list ANYCAST permit 10.0.0.1/32
```
La liste `ANYCAST` limite la redistribution à cette seule adresse, pour ne pas annoncer un autre réseau par erreur.

Vu du routeur 1, les deux serveurs sont à la même distance. Il garde les deux routes, et le noyau choisit selon les adresses source et destination : un même client tombe toujours sur le même serveur tant que celui-ci répond.

### 7. Installer le DNS
Unbound interroge lui-même les serveurs racine et garde les réponses en cache. Il écoute seulement sur l'adresse commune et n'accepte que les réseaux du labo ([`unbound.conf`](serveur1/unbound.conf)).
```bash
sudo apt install -y unbound
sudo unbound-checkconf && sudo systemctl restart unbound
```
Les clients ont une seule ligne dans `/etc/resolv.conf` : `nameserver 10.0.0.1`. Pour savoir quel serveur répond, un nom de test renvoie sur chacun son propre nom :
```
$ dig +short TXT qui.labo.test @10.0.0.1      # les deux serveurs tournent
"serveur1"
$ dig +short TXT qui.labo.test @10.0.0.1      # FRR arrêté sur le serveur 1
"serveur2"
```

### 8. Provoquer des pannes

| Panne | Ce qui se passe | Temps sans réponse |
|---|---|---|
| Lien coupé sur le routeur 1 (`ip link set ens38 down`) | Le trafic passe par le routeur 2, le TTL descend à 61 | aucune perte visible |
| FRR arrêté sur le serveur 1 | Il prévient ses voisins avant de partir, le serveur 2 répond | moins de 1 s |
| Serveur 1 débranché d'un coup, réglages par défaut | Le routeur 2 attend un Hello qui ne vient plus, jusqu'au bout du délai | 35 s |
| Serveur 1 débranché d'un coup, Hello 1 s et dead-interval 4 s | Même chose, avec un délai plus court | 4 s |

## Problèmes rencontrés

En juillet, sur les VM :

| Symptôme | Cause | Correction |
|---|---|---|
| SSH ne répond plus sur la VM modèle après un redémarrage | J'avais effacé les clés du serveur SSH avant de cloner, et Debian ne les recrée pas au démarrage | `dpkg-reconfigure openssh-server` depuis la console VMware, puis `ssh-keygen -R` sur mon PC |
| Même `machine-id` sur tous les clones | Le clonage copie aussi ce fichier | `systemd-machine-id-setup` sur chaque clone |
| Pas d'exemple de `zebra.conf` ni d'`ospfd.conf` | Le paquet FRR de Debian 13 n'a pas de fichiers `.sample`, et le sujet partait de là | Fichiers écrits à la main, puis réunis dans `frr.conf` |
| `/etc/sysctl.conf` n'existe pas | Debian 13 n'utilise plus que `/etc/sysctl.d/` | `99-ip-forward.conf` dans ce dossier |
| Aucun voisin sur le routeur 2, et `ospfd is not running` sur le routeur 1 | `ospfd` était resté à `no` dans `/etc/frr/daemons` sur le routeur 1 | `ospfd=yes`, puis `systemctl restart frr` |
| Le voisin s'affiche avec `192.168.255.141`, une adresse hors du réseau de labo | Sans `router-id`, FRR avait pris l'adresse de la carte NAT, donnée par DHCP et donc susceptible de changer | `ospf router-id` écrit à la main sur chaque routeur |

Au rejeu de décembre, en relisant les fichiers :

| Symptôme | Cause | Correction |
|---|---|---|
| Un serveur et son routeur ne deviennent jamais voisins | Mon rapport de TP leur donnait le même `router-id` | Un identifiant par machine |
| `unbound-checkconf` refuse le fichier : `unknown keyword 'do-ipv4'` | L'option s'appelle `do-ip4`. La faute venait du sujet | `do-ip4: yes` |

## Limites
- **La détection est lente par défaut.** Avec `ip ospf hello-interval 1` et `ip ospf dead-interval 4` sur chaque lien, on passe de 35 s à 4 s, avec dix fois plus de messages Hello.
- **Unbound n'est pas surveillé.** Si Unbound s'arrête et que FRR tourne encore, `10.0.0.1` reste annoncée et les clients de ce serveur reçoivent `connection refused`. Vérifié dans le labo : rien ne bascule. Il faudrait retirer l'adresse de la loopback dès que le DNS ne répond plus.
- **OSPF n'est pas authentifié.** Une machine branchée sur un de ces liens pourrait annoncer de fausses routes. En production, il faut une clé sur chaque interface et des interfaces passives partout où il n'y a pas de routeur.

## Reproduire
1. Créer six VM Debian 13 et un LAN Segment par lien du schéma. Pour que les serveurs résolvent des noms publics, leur ajouter une carte NAT.
2. Donner les adresses du tableau dans `/etc/network/interfaces`. Pour `ens37` sur le routeur 1 :
   ```
   auto ens37
   iface ens37 inet static
       address 192.168.100.1/24
   ```
   Sur PC 1, ajouter `gateway 192.168.1.254`.
3. Installer FRR sur les routeurs et les serveurs (étape 1), et activer `ip_forward` sur les routeurs (étape 2).
4. Copier chaque `frr.conf` dans `/etc/frr/`, puis `sudo systemctl restart frr`.
5. Sur les serveurs, ajouter `interfaces.lo` à `/etc/network/interfaces`, lancer `sudo ifup lo:0`, puis copier `unbound.conf` dans `/etc/unbound/`.
6. Depuis PC 1 : `dig debian.org @10.0.0.1`.

## Structure du dépôt
```
routeur1/  routeur2/  routeur3/   frr.conf
serveur1/  serveur2/              frr.conf, interfaces.lo, unbound.conf
img/                              schéma
```
