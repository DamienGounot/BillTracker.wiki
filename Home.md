# PROJECT REPORT

## Web design & Programming

```
GOUNOT Damien | Nacache Clara
gounot@et.esiea.fr | nacache@et.esiea.fr
```

## INDEX

## INDEX

- INDEX
   - Mise en ligne
   - Identifiants
   - Descriptif du projet
      - Légitimité
      - Étapes de conception
      - Réalisation
      - Déploiement
   - Difficultés rencontrées


### Mise en ligne

Le site est disponible à l’adresse suivante : https://damiengounot-billtracker.glitch.me/

### Identifiants

Un compte par défaut avec des informations pré-enregistrées (comptes,operations,etc...) existe, ses
identifiants sont les suivants :

- **Username** : root
- **Password** : root

### Descriptif du projet

Le projet _BillTracker_ consiste en une plateforme en ligne permettant de suivre l’état de ses comptes
bancaire, ainsi que d’effectuer des opérations basiques (versement, retraits, ajout et suppression de
comptes, etc...)

#### Légitimité

Le site est développé en HTML, CSS et Vue.js, le serveur Web est lui en node.js et Express.

Le site possède un système d’authentification (mot de passe et nom d’utilisateur seulement) ainsi
qu’un système d’enregistrement.

Toutes les actions utilisateurs sont de type CRUD avec le serveur.

#### Étapes de conception

#### Réalisation

Le développement à été scindé en différentes branches qui représentent les différentes
fonctionnalités (et Web Vue) de notre site, qui sont les suivantes :

```
➢ Login / Registration
```
Sur cette page l’utilisateur a la possibilité de se créer un compte, ou bien de se connecter. Si les deux
champs sont remplis (username et password) une requête est envoyée au serveur pour vérifier
qu’aucun compte ne possède le même username (s’il choisit de se créer un compte) une requête qui
va vérifier la validité de la combinaison username/password est quand à elle envoyée au serveur si
l’utilisateur souhaite se connecter.


```
➢ Historique des opérations
```
Il s’agit de la page d’accueil, elle recense l’intégralité des opérations que l’utilisateur à effectué sur
tout ses comptes, c’est la première page qu’il consulte lorsqu’il se connecte. Une requête est
évidement envoyé au serveur pour actualiser les données.

```
➢ Gestion des comptes (Ajout, Suppression)
```
Il s’agit de la page où l’utilisateur à la liste de tout ses comptes, et le solde de chacun d’entre eux. Il
peut créer un nouveau compte (une requête est envoyée afin de vérifier qu’un compte ne possède
pas le même nom) où de supprimer un compte parmi les siens.


```
➢ Ajout d’opération bancaire (Dépôt / Retrait)
```
Sur cette page l’utilisateur peut ajouter des opérations, il peut sélectionner un compte (parmi la liste
de tout ses comptes), définir un label d’opération, un type (dépôt ou retrait) ainsi qu’un montant
(limité à 1000$ maximum par opération). Une requête est évidement envoyé lorsqu’il souhaite
effectuer un retrait (afin de vérifier qu’il possède le montant requis).

```
➢ Page d’aide (F.A.Q)
```
Il s’agit d’une page statique qui recense les réponses à quelques questions de bases concernant

l’utilisation du site

#### Déploiement

Nous avons choisi de déployer le projet sur la plateforme https://glitch.com , pour cela il a fallu créer
un build de production, en ayant préalablement retirer toutes les dépendances à localhost.

### Difficultés rencontrées

Quelques notions de communication entre le client et le serveur ont étés complexes au début du
projet, mais basiquement, dès lors que nous avons été capable d’interagir entre le client et le serveur
( envoyer des données du client vers le serveur, les traiter coté serveur, puis envoyer une réponse en
fonction du traitement) le développement s’est passé sans accros.


