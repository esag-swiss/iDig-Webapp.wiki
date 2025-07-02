# Installation de iDig-webapp

## Introduction

L'installation de iDig-webapp n'est pas nécessaire, car la dernière version de l'application est déjà disponible en ligne à l'adresse suivante : [http://idig.archaiodata.com](http://idig.archaiodata.com). Vous pouvez y accéder directement sans configuration supplémentaire.

## Installation pour développement local

### Prérequis

- Node.js (version récente)
- Accès à un iDig-server configuré
- Droits d'administration sur le projet

### Étapes

1. Cloner le dépôt GitHub
2. Installer les dépendances `npm install`
3. Lancer avec `npm run dev` pour développement ou `npm run build` pour production

# Installation de iDig sur iPad

Vous devez disposer d’iOS 15 ou version ultérieure.

- https://itunes.apple.com/us/app/idig-archaeology/id953353960?mt=8

La version bêta d’iDig, compatible avec le code serveur, est disponible ici :

- https://testflight.apple.com/join/vwPDeAwQ

Sur la page http://idig.tips/ vous trouverez des vidéos explicatives et les ressources de base pour commencer à utiliser l’application.

# Installation de iDig-server

## Introduction

iDig est un système de documentation archéologique qui utilise un fichier de configuration `preferences.json` pour définir les projets. Ce fichier, fourni avec l'installation de l'application iPad, contient toutes les informations nécessaires pour structurer votre projet archéologique.

Pour plus d'informations détaillées, consultez : [https://www.idig.tips/](https://www.idig.tips/)

## Prérequis

1. **Téléchargement et installation de Go**

   - Télécharger Go depuis : https://go.dev/dl/
   - Suivre les instructions d'installation pour votre système d'exploitation

2. **Installation de Git**
   - Télécharger et installer Git depuis : https://git-scm.com/downloads

## Étapes d'installation

### 1. Télécharger le dépôt iDig-server

```bash
git clone https://github.com/ascsadl/idig-server
```

Placer le dépôt dans le dossier de votre choix.

### 2. Compilation du serveur iDig

Naviguer dans le dossier idig-server et exécuter :

```bash
go build
```

## Commandes iDig

### Créer un nouveau projet

Le nom doit correspondre exactement au champ "project" dans votre fichier `preferences.json` :

```bash
./idig-server create Agora
```

### Ajouter un utilisateur au projet

```bash
./idig-server adduser Agora george myPassw0rD
./idig-server adduser Amarynthos idig idig
```

## Gestion des utilisateurs et des droits utilisateur

Les droits des utilisateurs sont définis dans le fichier `users.txt` du serveur avec trois champs :
`nomUtilisateur : motDePasseHashé : secteursAutorisés`

### Description des champs :

- **nomUtilisateur** – nom de connexion de l'utilisateur
- **motDePasseHashé** – mot de passe encodé en bcrypt
- **sondagesAutorisés** – liste des sondages auxquels l'utilisateur peut écrire (séparés par des virgules)
  - Utiliser "\*" pour tous les sondages
  - Laisser vide pour un accès lecture seule

### Exemples de configuration :

```
# Accès en écriture aux sondages A, B, et C
test:$2a$xyz:A,B,C

# Accès en écriture à tous les sondages
test:$2a$xyz:*

# Accès en lecture seule à tous les sondages
test:$2a$xyz:

# Format hérité (accès en écriture implicite à tous les sondages)
test:$2a$xyz
```

### Comportement :

- Les clients en lecture seule peuvent continuer à synchroniser et recevoir les mises à jour
- Toute tentative de modification par un client en lecture seule retournera un code d'état "interdit" avec une liste des changements à annuler
- Le support complet nécessite des mises à jour correspondantes dans iDig et le client web

### Voir la liste des utilisateurs

```bash
./idig-server listusers Agora
```

### Démarrer le serveur

```bash
./idig-server start
```

## Intégration avec l'écosystème iDig

Une fois le serveur configuré et démarré, il peut être utilisé avec :

- **iDig iPad** : L'application principale pour la saisie de données sur le terrain
- **iDig-webapp** : Interface web pour la consultation et l'analyse des données
- **Synchronisation** : Les données sont synchronisées en temps réel entre tous les clients connectés

Le serveur expose également une API REST pour l'intégration avec l'application iDig, la Webapp ou d'autres outils qui d'analyse pourrait être développés.
