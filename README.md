# TP : Mise en place du protocole SSH

**Établissement :** École Supérieure Polytechnique de Dakar (ESP)  
**Formation :** L3 GLSI-A  
**Matière :** Services Réseaux Avancés  
**Enseignant :** Dr GUEYE  
**Année universitaire :** 2026/2027  

## Introduction

L'objectif de ce TP est de comprendre le fonctionnement du protocole SSH et de mettre en place une connexion sécurisée entre plusieurs machines. Nous allons également utiliser les clés SSH et les tunnels SSH.

## Environnement de travail

Pour réaliser ce TP, nous avons utilisé VirtualBox avec deux machines virtuelles Linux et une machine physique Windows.

| Machine | Utilisateur | Adresse IP Host-Only |
|---|---|---|
| Windows | user | 192.168.56.1 |
| Ubuntu | mld | 192.168.56.101 |
| Lubuntu | client | 192.168.56.102 |

Les machines virtuelles disposent de deux interfaces réseau :

- NAT : pour accéder à Internet.
- Host-Only : pour permettre la communication entre les machines.

# Partie 1 : Installation de SSH

## 1.1. Vérification de la configuration réseau

Sur Ubuntu, nous utilisons la commande suivante pour afficher les interfaces réseau et leurs adresses IP.

```bash
ip -br a
```

![Configuration réseau](captures/capture_01.png)

## 1.2. Test de connectivité

Depuis Windows, nous vérifions si Ubuntu est accessible sur le réseau.

```bash
ping 192.168.56.101
```

![Test de connectivité](captures/capture_02.png)

Les quatre paquets ont été reçus sans aucune perte.

## 1.3. Installation du serveur SSH

Sur Ubuntu, les commandes d'installation et de démarrage du serveur SSH sont les suivantes :

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

Dans notre environnement, SSH utilise également le mécanisme d'activation par socket.

```bash
systemctl status ssh.socket
```

![État du serveur SSH](captures/capture_03.png)

Le socket SSH est actif et attend les connexions entrantes.

## 1.4. Vérification du port 22

```bash
sudo ss -lntp | grep ':22'
```

![Vérification du port 22](captures/capture_04.png)

Le port TCP 22 est bien en écoute.

# Partie 2 : Connexion SSH depuis le client

Depuis Windows, nous exécutons la commande suivante :

```bash
ssh mld@192.168.56.101
```

Lors de la première connexion, nous acceptons la clé d'hôte du serveur, puis nous saisissons le mot de passe du compte mld.

Pour vérifier que nous sommes bien connectés à Ubuntu, nous utilisons les commandes suivantes :

```bash
whoami
hostname
echo $SSH_CONNECTION
```

![Connexion SSH réussie](captures/capture_05.png)

Nous sommes connectés à Ubuntu depuis Windows et pouvons exécuter des commandes à distance.

# Partie 3 : Configuration des clés SSH

## 3.1. Génération de la paire de clés

Sur Ubuntu, nous générons une paire de clés avec l'algorithme ED25519.

```bash
ssh-keygen -t ed25519
```

Nous avons choisi le nom id_ed25519_tp pour la clé.

![Génération des clés SSH](captures/capture_06.png)

## 3.2. Vérification de la présence des clés

```bash
ls -l ~/.ssh/
```

![Présence des clés SSH](captures/capture_07.png)

Deux fichiers ont été générés :

- id_ed25519_tp : la clé privée.
- id_ed25519_tp.pub : la clé publique.

La clé privée doit rester confidentielle.

## 3.3. Affichage de la clé publique

```bash
cat ~/.ssh/id_ed25519_tp.pub
```

![Contenu de la clé publique](captures/capture_08.png)

## 3.4. Préparation de la deuxième machine Linux

Nous utilisons Lubuntu comme deuxième machine virtuelle.

![Machines virtuelles](captures/capture_09.png)

Nous configurons sa deuxième carte réseau en mode Host-Only.

![Configuration réseau de Lubuntu](captures/capture_10.png)

Nous vérifions ensuite son adresse IP.

```bash
ip -br a
```

![Adresse IP de Lubuntu](captures/capture_11.png)

## 3.5. Test de communication entre les deux machines

Depuis Lubuntu :

```bash
ping -c 4 192.168.56.101
```

![Communication entre Ubuntu et Lubuntu](captures/capture_12.png)

Les deux machines communiquent correctement.

## 3.6. Installation de SSH sur Lubuntu

Nous installons le serveur SSH sur Lubuntu pour permettre la réception de connexions depuis Ubuntu.

```bash
sudo apt install openssh-server
systemctl status ssh.socket
sudo ss -lntp | grep ':22'
```

![Serveur SSH sur Lubuntu](captures/capture_13.png)

## 3.7. Transfert de la clé publique

Depuis Ubuntu, nous transférons la clé publique vers Lubuntu avec SCP.

```bash
scp ~/.ssh/id_ed25519_tp.pub client@192.168.56.102:/home/client/
```

![Transfert de la clé publique](captures/capture_14.png)

## 3.8. Vérification de la clé publique sur Lubuntu

```bash
ls -l /home/client/
cat /home/client/id_ed25519_tp.pub
```

![Vérification de la clé publique](captures/capture_15.png)

La clé publique a bien été reçue sur Lubuntu.

## 3.9. Configuration du fichier authorized_keys

Sur Lubuntu, nous ajoutons la clé publique dans le fichier authorized_keys.

```bash
cat ~/id_ed25519_tp.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ls -l ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys
```

![Configuration des clés autorisées](captures/capture_16.png)

Ce fichier contient les clés publiques autorisées à se connecter au compte utilisateur.

## 3.10. Connexion SSH sans mot de passe

Depuis Ubuntu, nous exécutons :

```bash
ssh -i ~/.ssh/id_ed25519_tp client@192.168.56.102
```

![Connexion sans mot de passe](captures/capture_17a.png)

Nous vérifions ensuite la connexion.

```bash
whoami
hostname
echo $SSH_CONNECTION
```

![Authentification par clé](captures/capture_17.png)

La connexion d'Ubuntu vers Lubuntu a réussi sans saisir le mot de passe du compte distant.

# Partie 4 : Tunnel SSH en ligne de commande

Un tunnel SSH permet de faire transiter les données d'un autre service à travers une connexion SSH sécurisée.

## 4.1. Installation du serveur Web Apache2

Sur Ubuntu :

```bash
sudo apt update
sudo apt install apache2 -y
systemctl status apache2 --no-pager
sudo ss -lntp | grep ':80'
```

![Installation et vérification d'Apache2](captures/capture_18.png)

Apache2 est actif et écoute sur le port 80.

## 4.2. Création du tunnel SSH pour HTTP

Depuis Lubuntu :

```bash
ssh -L 1024:localhost:80 mld@192.168.56.101
```

![Création du tunnel SSH](captures/capture_19.png)

Cette commande permet de rediriger les connexions du port local 1024 vers le port 80 du serveur Ubuntu à travers SSH.

## 4.3. Vérification du tunnel HTTP

Dans un autre terminal local de Lubuntu :

```bash
curl -I http://127.0.0.1:1024
```

![Vérification du tunnel HTTP](captures/capture_20.png)

Le serveur retourne HTTP/1.1 200 OK, ce qui confirme le bon fonctionnement du tunnel.

## 4.4. Test avec un navigateur

L'installation de Firefox sur Lubuntu ayant rencontré des difficultés, nous avons effectué le test graphique depuis Windows.

Nous avons créé un tunnel SSH depuis Windows avec la même commande :

```bash
ssh -L 1024:localhost:80 mld@192.168.56.101
```

Puis nous avons accédé à l'adresse suivante dans le navigateur :

```text
http://localhost:1024
```

![Page Apache2](captures/capture_21.png)

La page par défaut d'Apache2 s'affiche correctement.

## 4.5. Installation du serveur MariaDB

Sur Ubuntu :

```bash
sudo apt install mariadb-server -y
systemctl status mariadb --no-pager
sudo ss -lntp | grep ':3306'
```

![Installation de MariaDB](captures/capture_22.png)

MariaDB est actif et écoute sur le port 3306 de l'adresse locale 127.0.0.1.

## 4.6. Création d'une base de données

Pour tester le tunnel SSH, nous créons une base de données appelée tp_ssh.

```bash
sudo mariadb
```

```sql
CREATE DATABASE tp_ssh;
SHOW DATABASES;
```

![Création de la base de données](captures/capture_23.png)

## 4.7. Création et remplissage d'une table

```sql
USE tp_ssh;

CREATE TABLE etudiants (
    id INT PRIMARY KEY,
    nom VARCHAR(50),
    filiere VARCHAR(20)
);

INSERT INTO etudiants VALUES
(1, 'Diop', 'GLSI'),
(2, 'Fall', 'GLSI'),
(3, 'Ndiaye', 'GLSI');

SELECT * FROM etudiants;
```

![Création et remplissage de la table](captures/capture_24.png)

## 4.8. Configuration des droits d'accès

Nous créons un utilisateur MariaDB nommé client_ssh avec un mot de passe, puis nous lui donnons le droit de consulter la base tp_ssh.

```sql
GRANT SELECT ON tp_ssh.* TO 'client_ssh'@'127.0.0.1';

SHOW GRANTS FOR 'client_ssh'@'127.0.0.1';
```

![Configuration des droits](captures/capture_25.png)

L'empreinte du mot de passe a été masquée pour des raisons de sécurité.

## 4.9. Installation du client MariaDB sur Lubuntu

```bash
sudo apt install mariadb-client -y
mariadb --version
```

![Client MariaDB](captures/capture_26.png)

## 4.10. Création du tunnel SSH pour MariaDB

Depuis Lubuntu :

```bash
ssh -o ExitOnForwardFailure=yes -L 3307:127.0.0.1:3306 mld@192.168.56.101
```

![Tunnel SSH pour MariaDB](captures/capture_27.png)

Le port local 3307 est redirigé vers le port 3306 du serveur Ubuntu.

## 4.11. Test d'accès à la base de données

Dans un autre terminal local de Lubuntu :

```bash
ss -lntp | grep ':3307'
```

Nous nous connectons ensuite à MariaDB à travers le tunnel.

```bash
mariadb -h 127.0.0.1 -P 3307 -u client_ssh -p tp_ssh
```

Après authentification, nous exécutons la requête suivante :

```sql
SELECT * FROM etudiants;
```

![Test final du tunnel SSH](captures/capture_28.png)

Les trois enregistrements de la table etudiants sont affichés. Le tunnel SSH fonctionne correctement.

# Conclusion

Ce TP nous a permis de mettre en place le protocole SSH, de réaliser une connexion distante par mot de passe et par clé cryptographique, et de transférer un fichier avec SCP.

Nous avons également réussi à accéder à un serveur Web Apache2 et à une base de données MariaDB à travers des tunnels SSH.
