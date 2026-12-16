# Rapport de TP : SMARTTECH (glsi.lan)

**Intégration des services et partage de fichiers SMB/Samba**

- **Étudiant :** Mohamadou Bamba Ndiaye
- **Formation :** L3 GLSI, DGI-ESP, Services Réseaux Avancés
- **Enseignant :** Dr Gueye
- **Date :** décembre 2026

## Sommaire
1. [Objectif](#1-objectif)
2. [Schéma de l'architecture](#2-schéma-de-larchitecture)
3. [Plan d'adressage](#3-plan-dadressage)
4. [Choix techniques](#4-choix-techniques)
5. [Matrice des droits](#5-matrice-des-droits)
6. [Preuve du chiffrement](#6-preuve-du-chiffrement-tcpdump)
7. [Résultats des tests](#7-résultats-des-tests)
8. [Difficultés rencontrées](#8-difficultés-rencontrées-et-solutions)
9. [Sécurité et remise en état](#9-sécurité-et-remise-en-état)

## 1. Objectif

Faire fonctionner ensemble les services déjà installés (DHCP Kea, DNS bind9, SSH, RDP et VNC/noVNC) autour d'un nouveau service de partage de fichiers SMB, pour la PME SMARTTECH (domaine `glsi.lan`). Les droits d'accès sont décrits dans un fichier YAML, appliqués par un script relançable, et vérifiés par une suite de tests automatisés lancée en une seule commande depuis cli-linux.

## 2. Schéma de l'architecture

```
                    Partage de connexion (Wi-Fi) - Internet
                               |
          +--------------------+---------------------+
          |                                          |
   PC-WIN (Windows 11)                         srv (VM Debian 13)
   Wi-Fi : 192.168.43.x                        enp0s3 : pont (DHCP du partage)
   Host-Only : 192.168.56.1                    enp0s8 : 192.168.56.10 (fixe)
   Partage SMB "Direction"                     Kea, bind9, sshd, Samba, xrdp, noVNC
          |                                          |
          +---- réseau hôte uniquement 192.168.56.0/24 ----+
                               |
                      cli-linux (VM Debian 13)
                      enp0s3 : 192.168.56.50 (réservation Kea)
                      enp0s8 : NAT (installation des paquets)
```

Règle respectée : Kea, bind9 et Samba n'écoutent que sur l'interface hôte uniquement de srv, jamais sur la carte en pont.

## 3. Plan d'adressage

| Machine | Interface | Adresse | Nom(s) DNS |
|---|---|---|---|
| PC-WIN | VirtualBox Host-Only | 192.168.56.1 (fixe) | pc-win.glsi.lan |
| srv | enp0s8 (hôte uniquement) | 192.168.56.10 (fixe) | srv, fichiers, bureau |
| srv | enp0s3 (pont) | DHCP du partage de connexion | (non publié) |
| cli-linux | enp0s3 (hôte uniquement) | 192.168.56.50 (réservation Kea) | cli-linux.glsi.lan |
| cli-linux | enp0s8 (NAT) | 10.0.3.15 (NAT VirtualBox) | (non publié) |
| Autres clients | | 192.168.56.100 à .200 (pool Kea) | |

### Mise en place des machines

- **srv** : ma VM serveur Debian 13, avec deux cartes (pont pour Internet, hôte uniquement pour le réseau de l'entreprise).
- **cli-linux** : créée par clonage complet de ma propre VM Debian, puis rendue unique : nouvelles adresses MAC (VirtualBox), nouveau machine-id, nom d'hôte cli-linux et nouvelles clés SSH d'hôte (script `scripts/reparer-clone.sh`). Une carte NAT provisoire sert à installer les paquets.
- **PC-WIN** : mon portable Windows 11, adaptateur hôte uniquement en 192.168.56.1.

![srv : adresses et services en écoute](captures/01-srv-interfaces.png)
*Figure 1 : srv, adresses des deux cartes ; Kea et bind n'écoutent que sur 192.168.56.10.*

![Kea : bail de cli-linux](captures/02-kea-bail.png)
*Figure 2 : Kea attribue 192.168.56.50 à la MAC de cli-linux, qui reçoit aussi le DNS et le domaine.*

## 4. Choix techniques

**DHCP (Kea).** Kea n'écoute que sur enp0s8, la carte hôte uniquement (`interfaces-config`). La carte en pont enp0s3 n'apparaît nulle part dans le fichier : si Kea répondait dessus, il distribuerait des adresses sur le réseau de mon partage de connexion, en concurrence avec son DHCP. cli-linux est reconnue par la MAC de sa carte hôte uniquement (08:00:27:28:92:97) et reçoit toujours 192.168.56.50. Kea donne aussi le DNS 192.168.56.10 (option 6) et le domaine glsi.lan (option 15). Je n'ai pas mis d'option `routers` : le réseau hôte uniquement n'a pas de passerelle, et cli-linux sort sur Internet par sa carte NAT. J'ai désactivé le DHCP intégré de VirtualBox sur ce réseau, sinon deux serveurs auraient répondu.

**DNS (bind9).** Une zone directe glsi.lan (srv, pc-win, cli-linux) et une zone inverse 56.168.192.in-addr.arpa pour les PTR. `fichiers` et `bureau` sont des CNAME vers srv : si le serveur change d'adresse, une seule ligne est à modifier. bind n'écoute que sur 127.0.0.1 et 192.168.56.10 et ne répond qu'au réseau 192.168.56.0/24 ; les autres noms sont transmis à des DNS publics.

**Résolution sous Windows (NRPT).** Plutôt que de remplacer le DNS de mon PC (je perdrais Internet quand srv est éteint), j'ai ajouté une règle NRPT qui envoie seulement les noms `*.glsi.lan` et la zone inverse vers 192.168.56.10.

**SSH.** Connexion par clé uniquement : `AuthenticationMethods publickey`, `PasswordAuthentication no`, root interdit. J'ai retiré la ligne `Include` du sshd_config, car un fichier de sshd_config.d peut réactiver le mot de passe, et sshd garde la première valeur lue. J'ai copié les clés de Windows et de cli-linux avant de couper le mot de passe, pour ne pas me bloquer dehors.

**RDP et noVNC.** xrdp (port 3389) et noVNC (websockify, port 6080) tournent sur srv. On y accède par le nom bureau.glsi.lan grâce au CNAME.

**Partage Windows Direction.** Groupe local G_Direction et utilisateur u_direction. Droit de partage « Modifier » pour le groupe et droit NTFS « Modification » avec l'héritage coupé, pour que le groupe Utilisateurs n'ait plus accès ; le droit réel est le plus restrictif des deux. SMBv1 est désactivé et le partage exige le chiffrement. Le pare-feu n'ouvre le port 445 qu'au réseau 192.168.56.0/24. Sur cli-linux, le montage est dans /etc/fstab (`vers=3.1.1`, `seal`) et le mot de passe est dans /etc/cifs/direction.cred, lisible seulement par root.

**Samba.** SMB3 minimum, signature obligatoire, chiffrement exigé sur direction seulement (projets sert de témoin pour la preuve tcpdump). Aucun invité : `map to guest = never` et `restrict anonymous = 2`. Samba n'écoute que sur 192.168.56.10, n'accepte que ce réseau (`hosts allow`), et NetBIOS est coupé. Les droits sont contrôlés deux fois : par Samba (`valid users`, `write list`) et par des ACL POSIX sur les dossiers.

**Automatisation.** spec/matrice-droits.yaml est la seule source de vérité : provision.py s'en sert pour créer les groupes, comptes, dossiers et partages, et run_tests.py pour générer un test par case de la matrice. Le script vérifie avant de créer et ne réécrit la config Samba que si elle a changé, après validation par testparm : on peut donc le relancer sans erreur ni doublon. Les mots de passe Samba sont tirés au hasard et rangés dans /root/glsi-secrets, jamais dans Git.

### Vérifications

![DNS](captures/03-dns-dig.png)
*Figure 3 : DNS, enregistrement direct, alias bureau et résolution inverse.*

![NRPT](captures/04-windows-nrpt.png)
*Figure 4 : Windows, règle NRPT ciblée et résolution de bureau.glsi.lan.*

![SSH](captures/05-ssh-cle.png)
*Figure 5 : SSH, configuration effective et refus de l'authentification par mot de passe.*

![Samba](captures/06-samba-securite.png)
*Figure 6 : Samba, SMB3 minimum, signature, chiffrement, réseau limité ; liste anonyme refusée.*

![Partage Windows](captures/07-windows-partage.png)
*Figure 7 : Windows, partage Direction chiffré, droits du groupe G_Direction, SMBv1 désactivé.*

![Montage](captures/08-montage-cifs.png)
*Figure 8 : cli-linux, partage Windows monté en SMB 3.1.1 avec chiffrement (seal).*

![noVNC](captures/14-novnc-bureau.png)
*Figure 9 : noVNC, le bureau de srv dans le navigateur de PC-WIN via http://bureau.glsi.lan:6080/vnc.html.*

### Extraits de configuration (fichiers réels de srv et cli-linux)

**Kea**, `/etc/kea/kea-dhcp4.conf` (extrait) : écoute limitée à enp0s8, options DNS et domaine, réservation de cli-linux.

```json
"interfaces-config": { "interfaces": [ "enp0s8" ], "dhcp-socket-type": "raw" },
"option-data": [
  { "name": "domain-name-servers", "data": "192.168.56.10" },
  { "name": "domain-name",         "data": "glsi.lan" },
  { "name": "domain-search",       "data": "glsi.lan" }
],
"subnet4": [ {
  "id": 1, "subnet": "192.168.56.0/24", "interface": "enp0s8",
  "pools": [ { "pool": "192.168.56.100 - 192.168.56.200" } ],
  "reservations": [ { "hw-address": "08:00:27:28:92:97",
                      "ip-address": "192.168.56.50", "hostname": "cli-linux" } ]
} ]
```

**DNS**, zone directe `/etc/bind/zones/db.glsi.lan` :

```
$TTL 86400
@   IN  SOA srv.glsi.lan. admin.glsi.lan. ( 2026121501 3600 900 604800 86400 )
@           IN  NS     srv.glsi.lan.
srv         IN  A      192.168.56.10
pc-win      IN  A      192.168.56.1
cli-linux   IN  A      192.168.56.50
fichiers    IN  CNAME  srv
bureau      IN  CNAME  srv
```

Zone inverse `/etc/bind/zones/db.192.168.56` : `10 PTR srv.glsi.lan.`, `1 PTR pc-win.glsi.lan.`, `50 PTR cli-linux.glsi.lan.`

`/etc/bind/named.conf.options` (extrait) :

```
acl reseau_glsi { 127.0.0.1; 192.168.56.0/24; };
listen-on { 127.0.0.1; 192.168.56.10; };
listen-on-v6 { none; };
allow-query     { reseau_glsi; };
allow-recursion { reseau_glsi; };
allow-transfer  { none; };
forwarders { 8.8.8.8; 1.1.1.1; };
```

**SSH**, `/etc/ssh/sshd_config` (lignes d'authentification ; le dossier `sshd_config.d` est vide et n'est plus inclus) :

```
PermitRootLogin no
PubkeyAuthentication yes
AuthenticationMethods publickey
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
```

**Samba**, configuration effective (`testparm -s`, extrait de `[global]`) et partage `[direction]` généré par `provision.py` :

```
[global]
	bind interfaces only = Yes
	interfaces = lo 192.168.56.10/24
	hosts allow = 127.0.0.1 192.168.56.0/24
	hosts deny = 0.0.0.0/0
	smb ports = 445
	disable netbios = Yes
	server min protocol = SMB3
	server signing = required
	server smb encrypt = if_required
	restrict anonymous = 2

[direction]
    path = /srv/samba/direction
    guest ok = no
    valid users = dg
    read only = yes
    write list = dg
    server smb encrypt = required
```

**cli-linux**, montage permanent dans `/etc/fstab` (une seule ligne) et fichier d'identifiants :

```
//pc-win.glsi.lan/Direction /mnt/direction cifs credentials=/etc/cifs/direction.cred,vers=3.1.1,seal,uid=1000,gid=1000,file_mode=0660,dir_mode=0770,_netdev,nofail,x-systemd.automount 0 0
```
```
$ sudo ls -l /etc/cifs/
-rw------- 1 root root 40 16 déc.  00:45 direction.cred
```

**cli-linux**, `/etc/dhcpcd.conf` (lignes ajoutées) : la carte NAT ne doit pas imposer son DNS.

```
interface enp0s8
nooption domain_name_servers, domain_name, domain_search
ipv4only
```

## 5. Matrice des droits

Groupes : bouki et toto dans `glsi` ; dg dans `glsi` et `direction`. Source : `spec/matrice-droits.yaml`.

| Partage | bouki | toto | dg | Chiffrement |
|---|---|---|---|---|
| projets | lecture + écriture | lecture seule | lecture + écriture | proposé |
| direction | aucun accès | aucun accès | lecture + écriture | obligatoire |
| homes (dossier perso) | le sien seulement | le sien seulement | le sien seulement | proposé |

Partage Windows : `\\pc-win.glsi.lan\Direction`, groupe local G_Direction (Modifier), monté sur cli-linux dans `/mnt/direction`.

## 6. Preuve du chiffrement (tcpdump)

Méthode : depuis cli-linux, on envoie puis relit sur le partage direction un fichier contenant un marqueur unique, pendant une capture tcpdump du port 445. On cherche ensuite le marqueur dans la capture (`tests/preuve-chiffrement.sh`).

| Capture | Réglage de direction | Marqueur retrouvé | Conclusion |
|---|---|---|---|
| Avant | chiffrement proposé | 2 fois | contenu lisible sur le réseau |
| Après | chiffrement obligatoire | 0 fois | trafic SMB3 chiffré |

![Preuve du chiffrement](captures/09-preuve-chiffrement.png)
*Figure 10 : résumé des captures tcpdump avant et après chiffrement.*

Les fichiers .pcap ne sont pas versionnés car ils contiennent l'échange d'authentification NTLM.

## 7. Résultats des tests

Commande unique, depuis cli-linux : `./tests/run-tests.sh`. Résultat : **53 tests sur 53 réussis**, y compris après un redémarrage complet de srv. Détail ligne par ligne : `docs/rapport-tests.md` (dans le dépôt du TP).

| Catégorie | Ce qui est vérifié | Tests | Résultat |
|---|---|---|---|
| DHCP | adresse .50 reçue par DHCP, DNS 192.168.56.10 et domaine glsi.lan reçus | 4 | OK |
| DNS | directs et inverses des 3 machines, alias fichiers et bureau, résolution système | 9 | OK |
| SSH | connexion par clé acceptée, mot de passe refusé | 2 | OK |
| Ports | 22, 53, 445 ouverts ; 139 fermé ; RDP 3389 et noVNC 6080 sur bureau ; 445 sur pc-win | 7 | OK |
| Matrice | une ligne par utilisateur et par partage, générée depuis le YAML | 15 | OK |
| Invité | liste anonyme, invité et anonyme refusés, SMB2 refusé | 6 | OK |
| Chiffrement | direction chiffré sans le demander, chiffrement exigé accepté, projets témoin | 3 | OK |
| Partage Windows | cifs, SMB 3.x, permanent dans fstab, identifiants protégés, écriture | 7 | OK |
| **Total** | | **53** | **53/53** |

![Tests 1](captures/10-tests-1.png)
*Figure 11 : exécution des tests depuis cli-linux (partie 1).*

![Tests 2](captures/11-tests-2.png)
*Figure 12 : exécution des tests depuis cli-linux (partie 2) : 53/53.*

### Démonstration : ajout d'un utilisateur et idempotence

L'utilisatrice temporaire **khady** (groupe `direction`) est ajoutée dans `spec/matrice-droits.yaml` :

```diff
   dg:
     nom: "Directeur général"
     groupes: [glsi, direction]
+  khady:
+    nom: "Khady - assistante de direction"
+    groupes: [direction]
```

Première exécution de `provision.py` : le compte Unix, le compte Samba et l'ACL sur `direction` sont créés (lignes `+`). Deuxième exécution : uniquement des `=` et une configuration Samba « inchangé », donc aucun doublon et aucune erreur.

![Idempotence](captures/12-idempotence.png)
*Figure 13 : deux exécutions successives de provision.py : création, puis aucune modification.*

Les 9 tests qui concernent khady sont générés automatiquement à partir du YAML et passent tous :

![Tests khady](captures/13-tests-khady.png)
*Figure 14 : tests de la matrice générés pour le nouvel utilisateur.*

Après la démonstration, khady a été retirée de la matrice, et son compte et ses identifiants ont été supprimés : srv est revenu à l'état initial (bouki, dg, toto).

## 8. Difficultés rencontrées et solutions

**1. Le DHCP intégré de VirtualBox.**
*Symptôme* : sur le réseau hôte uniquement, VirtualBox fournit par défaut son propre serveur DHCP ; un client pouvait recevoir une adresse qui ne venait pas de Kea.
*Diagnostic* : `VBoxManage list dhcpservers` montrait un serveur actif sur « VirtualBox Host-Only Ethernet Adapter ».
*Correction* : serveur désactivé (`VBoxManage dhcpserver modify ... --disable`). Le journal de Kea montre ensuite le `DHCPACK` vers 192.168.56.50 (figure 2).

**2. Le clone cli-linux.**
*Symptôme* : cli-linux, clonée depuis ma propre VM, avait la même identité que l'original (MAC, machine-id, nom d'hôte, clés SSH d'hôte) et gardait une adresse fixe héritée sur sa carte NAT.
*Diagnostic* : `ip -br a` montrait 192.168.56.50 sur les deux cartes ; les réponses repartaient par la mauvaise interface (ARP visible, mais ni ping ni SSH).
*Correction* : MAC régénérées dans VirtualBox, `scripts/reparer-clone.sh` (machine-id, hostname, clés SSH), puis les deux cartes passées en DHCP dans `/etc/network/interfaces`.

**3. Le DNS imposé par la carte NAT.**
*Symptôme* : `/etc/resolv.conf` de cli-linux contenait le DNS du NAT VirtualBox en plus de 192.168.56.10 ; les noms `glsi.lan` n'étaient pas toujours résolus.
*Correction* : `nooption domain_name_servers, domain_name, domain_search` pour `enp0s8` dans `/etc/dhcpcd.conf`. Résultat : seul `nameserver 192.168.56.10` et `domain glsi.lan` restent (figure 2).

**4. Kea et AppArmor sous Debian 13.**
*Symptôme* : `kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` lancé en root répondait « Unable to open file ».
*Diagnostic* : `/etc/kea` appartient à `_kea` (droits 750) et le profil AppArmor de Kea limite l'accès.
*Correction* : le test de syntaxe se fait avec le compte du service : `runuser -u _kea -- kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` (dans `scripts/deployer-configs.sh`).

**5. L'authentification par mot de passe de SSH.**
*Risque* : sous Debian, un fichier de `/etc/ssh/sshd_config.d/` peut remettre `PasswordAuthentication yes`, et sshd garde la première valeur lue.
*Correction* : ligne `Include` retirée ; la configuration effective est vérifiée avec `sudo sshd -T` (figure 5). Les clés de Windows et de cli-linux ont été installées avant de couper le mot de passe.

## 9. Sécurité et remise en état

- Aucun mot de passe dans le dépôt Git, les captures ou ce rapport (voir `.gitignore`).
- Mots de passe Samba générés aléatoirement dans `/root/glsi-secrets` (droits 600) ; identifiants CIFS dans `/etc/cifs/direction.cred` (root, 600).
- Fichiers de configuration versionnés : `kea-dhcp4.conf`, zones DNS, `smb.conf`, `sshd_config`.
- Remise en état du PC (après la soutenance, le partage restant nécessaire pour la démonstration) : `windows/restaurer-pc.ps1` supprime le partage, les comptes, les règles de pare-feu et la règle NRPT, d'après l'état sauvegardé avant le TP.
