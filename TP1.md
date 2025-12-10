# TP1 : Azure first steps



# I. Prérequis



## A. Choix de l'algorithme de chiffrement¶



## B. Génération de votre paire de clés

#### 🌞 Déterminer quel algorithme de chiffrement utiliser pour vos clés:

    PS C:\Users\kogay> ssh-keygen -t ed25519 -f C:\Users\kogay\.
    ssh/cloud_tp
    Generating public/private ed25519 key pair.
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in C:\Users\kogay\.ssh/cloud_tp
    Your public key has been saved in C:\Users\kogay\.ssh/cloud_tp.pub
    The key fingerprint is:
    SHA256:DTiKTGICgkXM7SVeyGJ9IOqjuDTt4ZXizzsneZymU0o amir@Kogaye
    The key's randomart image is:
    +--[ED25519 256]--+
    |+=++.o           |
    |+.=.* +.         |
    |+o.+ =o .        |
    |++ .o. . o       |
    | oo .   S .      |
    |o o  E..         |
    |oo +.o= .        |
    |..= =* *         |
    |.  +.=X          |
    +----[SHA256]-----+


#### Prouvez que la clé est bien là:

      Répertoire : C:\Users\kogay\.ssh


    Mode                 LastWriteTime         Length Name
    ----                 -------------         ------ ----
    -a----        30/10/2025     08:58            444 cloud_tp
    -a----        30/10/2025     08:58             94 cloud_tp.pub



## C. Agent SSH

#### 🌞 Configurer un agent SSH sur votre poste

    PS C:\Users\kogay\.ssh> ssh-agent
    PS C:\Users\kogay\.ssh> ssh-add C:\Users\kogay\.ssh\cloud_tp
    Enter passphrase for C:\Users\kogay\.ssh\cloud_tp:
    Identity added: C:\Users\kogay\.ssh\cloud_tp (amir@Kogaye)


# II. Spawn des VMs

## 1. Depuis la WebUI

#### 🌞 Connectez-vous en SSH à la VM pour preuve

    PS C:\Users\kogay> ssh azureuser@4.233.58.63
    azureuser@VM1:~$


## 2. az : a programmatic approach

#### 🌞 Créez une VM depuis le Azure CLI : azure1.tp1

    PS C:\Users\kogay> az vm create --resource-group VM1 --name azure2.tp1 --image Ubuntu2204 --admin-username kogaye --ssh-key-values "$env:USERPROFILE\.ssh\cloud_tp.pub" --size Standard_B1s --authentication-type ssh --nsg-rule NONE
    The default value of '--size' will be changed to 'Standard_D2s_v5' from 'Standard_DS1_v2' in a future release.
    Selecting "northeurope" may reduce your costs. The region you've selected may cost more for the same services. You can disable this message in the future with the command "az config set core.display_region_identified=false". Learn more at https://go.microsoft.com/fwlink/?linkid=222571

    {
    "fqdns": "",
    "id": "/subscriptions/9e33dd89-7ad3-4ab4-9639-f6f5e04a47c1/resourceGroups/VM1/providers/Microsoft.Compute/virtualMachines/azure2.tp1",
    "location": "francecentral",
    "macAddress": "00-22-48-39-42-CA",
    "powerState": "VM running",
    "privateIpAddress": "172.16.0.4",
    "publicIpAddress": "20.19.211.80",  
    "resourceGroup": "VM1"
    }


#### 🌞 Une fois connecté, prouvez la présence...


    PS C:\Users\kogay> az vm list

  
    
    "name": "azure1.tp1",
    "networkProfile": {
      "networkInterfaces": [
        {
          "deleteOption": "Detach",
          "id": "/subscriptions/9e33dd89-7ad3-4ab4-9639-f6f5e04a47c1/resourceGroups/VM1/providers/Microsoft.Network/networkInterfaces/azure1.tp1124",
          "resourceGroup": "VM1"
        }
      ]
    },
    "osProfile": 
      "adminUsername": "kogaye",
      "allowExtensionOperations": true,
      "computerName": "azure1.tp1",
      "linuxConfiguration": 
        "disablePasswordAuthentication": true,
        "patchSettings": {
          "assessmentMode": "ImageDefault",
          "patchMode": "ImageDefault"
        }


## 3. Spawn moar moar moaaar VMs

## A. Another VM another friend :d

#### 🌞 Créez une deuxième VM : azure2.tp1

   PS C:\Users\kogay> az vm create --resource-group VM1 --name azure2.tp1 --image Ubuntu2204 --admin-username kogaye --ssh-key-values "$env:USERPROFILE\.ssh\cloud_tp.pub" --size Standard_B1s --authentication-type ssh --nsg-rule NONE


#### 🌞 Affichez des infos au sujet de vos deux VMs


  
  ## B. Config SSH clien

  #### 🌞 Configuration SSH client pour les deux machines

```# Connexion locale
Host localhost
    HostName localhost
    User kogaye

# Connexion directe à la VM exposée (azure1.tp1)
Host azure1.tp1
    HostName 4.212.12.198
    User kogaye
    IdentityFile ~/.ssh/cloud_tp
    IdentitiesOnly yes

# Connexion à la VM interne (azure2.tp1) via rebond sur azure1.tp1
Host azure2.tp1
    HostName 20.19.211.80
    User kogaye
    IdentityFile ~/.ssh/cloud_tp
    IdentitiesOnly yes
    ProxyJump azure1.tp1
    
  ```




# III. Déployer et configurer un machin

## 1. Machine azure2.tp1

#### 🌞 Installer MySQL/MariaDB sur azure2.tp1


``` 
ssh az2 "sudo apt update && sudo apt install -y mariadb-server"
```


#### 🌞 Démarrer le service MySQL/MariaDB sur azure2.tp1


```
sudo systemctl start mariadb
```


#### 🌞 Ajouter un utilisateur dans la base de données pour que mon app puisse s'y connecter


```
CREATE DATABASE meow_database;
CREATE USER 'meow'@'%' IDENTIFIED BY 'meow';
GRANT ALL PRIVILEGES ON meow_database.* TO 'meow'@'%';
FLUSH PRIVILEGES;
EXIT;

```


#### 🌞 Gestion de users et de droits

```
# Création de l'utilisateur
sudo useradd -m -s /bin/bash webapp

# Attribution des droits sur le dossier
sudo chown -R webapp:webapp /opt/meow

# Suppression des droits pour les autres
sudo chmod -R o-rwx /opt/meow

# Vérification
ls -ld /opt/meow
```


#### 🌞 ouverture du port 80 dans le firewall

````
sudo ufw allow 80/tcp
sudo ufw reload
sudo ufw status
````
