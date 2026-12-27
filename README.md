# Routage OSPF et DNS Anycast sous Debian 13

> Projet réalisé à quatre sur des VM VMware, pendant ma formation **Administrateur système DevOps** (titre professionnel niveau 6, M2i). Dépôt tenu par Wahid EL MAGAES.

## Résumé
Trois routeurs Debian 13 échangent leurs routes avec **OSPF** (FRRouting). Ils sont reliés en triangle : si un lien tombe, le trafic prend l'autre chemin. Derrière deux d'entre eux, deux serveurs **DNS Unbound** partagent la même adresse, `10.0.0.1` (Anycast). Quand l'un des deux s'arrête, l'autre répond, et rien ne change sur les clients.

Le TP date de juillet 2026. Les fichiers ont été rejoués le 27 décembre 2026 avant d'être publiés, ce qui a fait ressortir deux erreurs, corrigées ici (voir [Problèmes rencontrés](#problèmes-rencontrés)).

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
| Serveur 1 | 192.168.2.10 | | | 192.168.2.10 |
| Serveur 2 | 192.168.3.10 | | | 192.168.3.10 |

Toutes ces adresses sont en `/24`. Les deux serveurs ont en plus `10.0.0.1/32` sur `lo:0`. Chaque lien est un LAN Segment isolé des autres.

## Technologies
Debian 13 (Trixie), FRRouting, Unbound, nftables, tcpdump, VMware Workstation Pro.

## Déroulé

### 1. Installer FRRouting sur les routeurs
```bash
sudo apt install -y frr frr-pythontools traceroute
sudo chown frr:frrvty /etc/frr && sudo chmod g+rwx /etc/frr
sudo usermod -aG frr,frrvty $USER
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
Le réseau du PC est annoncé, mais aucun message OSPF ne part vers lui : `ens33` est passive.

Le noyau doit aussi accepter de faire passer les paquets d'une carte à l'autre. Sans ce réglage, les routes s'affichent correctement et rien ne traverse le routeur.
```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl -p /etc/sysctl.d/99-ip-forward.conf
sudo systemctl restart frr
```

### 3. Vérifier les voisins et les routes
Sur le routeur 1, les deux voisins sont en `Full` : ils ont fini d'échanger leurs informations.
```
$ sudo vtysh -c "show ip ospf neighbor"
Neighbor ID    Pri State        Address         Interface
192.168.2.254    1 Full/Backup  192.168.100.2   ens37
192.168.3.254    1 Full/DR      192.168.101.2   ens38
```
Les routes marquées `proto ospf` ont été apprises toutes seules. Le réseau entre les routeurs 2 et 3 a deux chemins de même coût :
```
$ ip route
192.168.2.0/24 via 192.168.100.2 dev ens37 proto ospf metric 20
192.168.3.0/24 via 192.168.101.2 dev ens38 proto ospf metric 20
192.168.102.0/24 proto ospf metric 20
        via 192.168.100.2 dev ens37
        via 192.168.101.2 dev ens38
```
De PC 1 vers les deux autres réseaux, le ping revient avec un TTL de 62 : parti de 64, il a traversé deux routeurs.

### 4. Regarder passer les messages OSPF
```
$ sudo tcpdump -i ens37 proto ospf -c 5
IP 192.168.100.1 > ospf-all.mcast.net: OSPFv2, Hello, length 48
IP 192.168.100.2 > ospf-all.mcast.net: OSPFv2, Hello, length 48
```
Chaque routeur envoie un Hello toutes les 10 secondes à l'adresse multicast `224.0.0.5`. OSPF n'a pas de port : c'est le protocole IP numéro 89, à côté de TCP et d'UDP. Son TTL vaut 1, donc ces messages ne sortent pas du lien.

Le pare-feu s'autorise donc par protocole :
```bash
sudo nft add rule inet filter input ip protocol ospf accept
sudo nft add rule inet filter forward ip protocol ospf accept
```

### 5. Donner la même adresse aux deux serveurs
PC 2 et PC 3 deviennent `serveur1` et `serveur2`. Chacun reçoit `10.0.0.1/32` sur sa loopback ([`interfaces.lo`](serveur1/interfaces.lo)) et fait tourner FRR pour l'annoncer. Extrait de [`serveur1/frr.conf`](serveur1/frr.conf) :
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

### 6. Installer le DNS
Unbound interroge lui-même les serveurs racine et garde les réponses en cache. Il écoute seulement sur l'adresse commune et n'accepte que les réseaux du labo ([`unbound.conf`](serveur1/unbound.conf)).
```bash
sudo apt install -y unbound
sudo unbound-checkconf && sudo systemctl restart unbound
```
Les clients ont une seule ligne dans `/etc/resolv.conf` : `nameserver 10.0.0.1`. Avec `dig tf1.fr @10.0.0.1`, le champ `SERVER` de la réponse affiche bien `10.0.0.1`.

### 7. Provoquer des pannes

| Panne | Commande | Ce qui se passe |
|---|---|---|
| Lien entre les routeurs 1 et 3 | `ip link set ens38 down` sur le routeur 1 | Le trafic passe par le routeur 2. Un saut de plus : le TTL descend à 61 |
| Serveur 1 | `systemctl stop frr` sur le serveur 1 | Le ping et le DNS continuent avec le serveur 2 |

Pendant le TP, la bascule du serveur 1 a pris une petite minute. Les délais ont été mesurés au rejeu :

| Situation | Temps sans réponse |
|---|---|
| FRR arrêté proprement : le serveur prévient avant de partir | moins de 1 s |
| Serveur débranché d'un coup, délais par défaut (Hello 10 s, dead-interval 40 s) | 35 s, et jusqu'à 40 s selon le moment du dernier Hello |
| Serveur débranché d'un coup, Hello 1 s et dead-interval 4 s | 4 s |

Le rejeu a été fait avec les fichiers de ce dépôt dans des espaces réseau Linux (`ip netns`), avec FRR 8.4.4. Les autres sorties de ce README viennent des VM du TP.

## Problèmes rencontrés

| Symptôme | Cause | Correction |
|---|---|---|
| `zebra.conf` et `ospfd.conf` d'exemple introuvables après l'installation de FRR | Le paquet FRR de Debian 13 n'a pas de fichiers `.sample`, et le sujet partait de là | Fichiers écrits à la main, puis réunis dans `frr.conf` |
| Les routeurs 2 et 3 ne voient pas les serveurs, et `10.0.0.1` ne répond pas | `passive-interface ens33`, utile quand il n'y avait que des PC derrière, bloque les Hello | Ligne retirée sur les routeurs 2 et 3, gardée sur le routeur 1 |
| Les clients perdent leur DNS après un redémarrage | `dhclient` réécrit `/etc/resolv.conf` | Noté pour la suite : passer par `systemd-resolved` |
| Au rejeu, un serveur et son routeur ne deviennent jamais voisins | Dans le rapport du TP, ils avaient le même `router-id` | Un identifiant par machine : `192.168.2.10` et `192.168.3.10` |
| Au rejeu, `unbound-checkconf` refuse le fichier : `unknown keyword 'do-ipv4'` | L'option s'appelle `do-ip4`. La faute venait du sujet | `do-ip4: yes` |

## Limites
- **La détection est lente par défaut.** Avec `ip ospf hello-interval 1` et `ip ospf dead-interval 4` sur chaque lien, on passe de 35 s à 4 s, avec dix fois plus de messages Hello.
- **Unbound n'est pas surveillé.** Si Unbound s'arrête et que FRR tourne encore, `10.0.0.1` reste annoncée et les clients de ce serveur reçoivent `connection refused`. Vérifié au rejeu : rien ne bascule. Il faudrait retirer l'adresse de la loopback dès que le DNS ne répond plus.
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
