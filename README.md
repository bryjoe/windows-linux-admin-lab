# Lab d'Administration Système — Windows Server & Linux

> Déploiement et configuration d'une infrastructure d'entreprise complète en environnement virtualisé : Active Directory, GPO, services réseau Windows et Linux, jusqu'à l'interopérabilité entre les deux mondes.

##  Objectif

Reproduire, dans un environnement isolé, les briques fondamentales d'un système d'information de PME — pas seulement les installer, mais les faire fonctionner et interagir entre elles : un client Windows qui obtient une adresse d'un serveur DHCP Linux, un partage Samba accessible depuis l'explorateur Windows, des politiques de groupe qui produisent un résultat visible et vérifiable sur le poste client.

##  Environnement

Lab entièrement virtualisé (VMware), comprenant :
- 2 hôtes Windows (client + serveur, contrôleur de domaine `monprojet.local`)
- 2 serveurs Linux (Ubuntu Server)
- Équipements réseau simulés (MikroTik, pfSense) pour l'interconnexion

---

##  Windows — Active Directory, GPO & Services

### Structure Active Directory

Organisation en unités d'organisation (OU) dédiées, séparant ordinateurs et utilisateurs plutôt que de tout laisser dans les conteneurs par défaut :

![Structure AD - OU et objets](screenshots/ad-users-ou-structure.png)
*Console "Utilisateurs et ordinateurs Active Directory" : OU `Monprojet` avec sous-OU Ordinateur/Utilisateur, poste `pc-test` joint au domaine, comptes de service et utilisateur.*

![Confirmation de jonction au domaine](screenshots/domain-join-confirmation.png)
*Côté client : le poste `PC-Test` confirme son appartenance au domaine (`PC-Test.monprojet.local`) — la jonction a bien pris effet.*

### DHCP & IIS

![Étendue DHCP configurée](screenshots/dhcp-scope-windows.png)
*Serveur DHCP Windows avec plage d'adresses définie (192.168.23.11 – 192.168.23.30) pour la distribution automatique aux clients du domaine.*

![Site IIS en HTTPS](screenshots/iis-https-site.png)
*Site web personnalisé hébergé sur IIS, servi en HTTPS via certificat auto-signé — accès sécurisé confirmé par le cadenas du navigateur.*

### Stratégies de groupe (GPO) — de la configuration au résultat concret

La partie la plus démonstrative du lab : chaque GPO est vérifiée par son effet réel sur le poste client, pas seulement par sa configuration côté serveur.

![Déploiement logiciel via GPO](screenshots/gpo-software-deployment.png)
*Installation automatique de logiciels (7-Zip, Mozilla Firefox) assignée via GPO, sans intervention manuelle sur le poste client.*

![Scripts de connexion configurés](screenshots/gpo-logon-scripts.png)
*Scripts PowerShell exécutés à l'ouverture de session (création de dossier, déploiement BGInfo), configurés dans la stratégie de domaine par défaut.*

![Dossier des scripts sur le partage réseau](screenshots/gpo-scripts-folder.png)
*Les scripts eux-mêmes, centralisés sur un partage réseau (`Z:\Scripts`) pour être accessibles à tous les contrôleurs de domaine et postes du parc.*

**Résultat sur le poste client :**

![BGInfo actif sur le bureau](screenshots/bginfo-desktop.png)
*BGInfo déployé via script de connexion, affichant automatiquement les informations système (nom d'hôte, IP, mémoire) directement sur le fond d'écran — sans configuration manuelle par l'utilisateur.*

![Lecteur réseau déployé automatiquement](screenshots/gpo-network-drive.png)
*Le lecteur réseau `Partages (Z:)` apparaît automatiquement dans "Ce PC" à l'ouverture de session, déployé par GPO.*

![Dossier et fichiers déployés via GPO](screenshots/gpo-folder-deployment.png)
*Le dossier `C:\Outils` et son contenu (`test1`, `test2`) créés automatiquement sur le poste client par script de connexion — preuve que le déploiement fonctionne, pas seulement qu'il est configuré.*

![Restriction du panneau de configuration](screenshots/gpo-control-panel-blocked.png)
*Tentative d'accès au panneau de configuration depuis le poste client : bloquée par la GPO de restriction, avec message d'erreur explicite plutôt qu'un échec silencieux.*

![GPO liée à l'OU Utilisateur](screenshots/gpo-linked-ou.png)
*Vue de la console de gestion des stratégies de groupe confirmant le lien entre la GPO de restriction et l'OU cible.*

### Impression

![Gestion de l'impression](screenshots/print-management.png)
*Console de gestion de l'impression, avec l'imprimante déployée via le serveur d'impression du domaine.*

---

##  Linux — Services réseau, web, base de données et fichiers

### Réseau multi-interfaces

![Interfaces réseau du serveur Linux](screenshots/linux-network-interfaces.png)
*Serveur Ubuntu avec deux interfaces réseau distinctes (`ens33`, `ens37`) et table de routage associée — base de la segmentation entre réseaux LAN et WAN du lab.*

### DHCP Linux — interopérabilité avec un client Windows

![Bail DHCP obtenu depuis le serveur Linux](screenshots/linux-dhcp-lease-windows.png)
*Un client Windows obtient bien son adresse IP depuis le serveur DHCP Linux (`192.168.80.10`) — preuve que le service fonctionne au-delà d'un simple test en boucle locale.*

### DNS — résolution avec BIND

![Résolution DNS depuis Linux](screenshots/dns-resolution-linux.png)
*Résolution de `projet.local` via `nslookup` puis `dig` interrogeant directement le serveur BIND (`192.168.23.131`) — les deux commandes confirment la même réponse, avec le détail complet de la réponse DNS pour la seconde.*

![Résolution DNS depuis un client Windows](screenshots/dns-resolution-windows.png)
*Même zone interrogée depuis un client Windows via `Resolve-DnsName`, confirmant que le serveur BIND répond aussi bien aux clients Linux qu'aux clients Windows du domaine.*

### Base de données — MariaDB

![Connexion MariaDB réussie](screenshots/mariadb-connection.png)
*Connexion à MariaDB avec un compte applicatif dédié (`userdb`) et confirmation de la base `projetdb` créée — accès applicatif fonctionnel, pas seulement le service démarré.*

### Partage de fichiers — Samba, vu depuis Windows

![Accès à un partage Samba depuis l'explorateur Windows](screenshots/samba-share-from-windows.png)
*Partage Samba (`\\192.168.23.131\Partage\Test`) accédé directement depuis l'explorateur de fichiers Windows — l'interopérabilité Windows↔Linux qui manque souvent aux profils mono-environnement.*

### Serveur FTP

![Connexion FTP réussie via FileZilla](screenshots/ftp-filezilla-connection.png)
*Connexion SFTP au serveur établie et authentifiée avec succès (statut "Logged in", listing du répertoire distant confirmé).*

### Gestion des utilisateurs

![Utilisateurs et groupes Linux](screenshots/linux-user-management.png)
*Comptes utilisateurs créés (`/etc/passwd`) avec vérification de leurs groupes d'appartenance (`id`) — dont l'appartenance au groupe `sudo` pour les comptes à privilèges élevés.*

---

##  Remarque sécurité

Ce lab reste volontairement proche d'une configuration "fonctionnelle standard" plutôt que durcie — c'est un point d'amélioration identifié plutôt qu'un oubli. Pistes de durcissement envisagées pour une itération suivante :
- Restreindre l'accès FTP/SSH par pare-feu (UFW/iptables) et passer en clé SSH uniquement
- Auditer les permissions du partage Samba (accès anonyme vs authentifié)

##  Stack technique

`Windows Server 2022` · `Active Directory` · `GPO` · `DHCP` · `IIS` · `Ubuntu Server` · `Nginx` · `MariaDB` · `BIND` · `Samba` · `vsftpd` · `VMware`

---

*Lab réalisé en environnement virtualisé isolé, en complément du stage réalisé chez MUPECI.*
