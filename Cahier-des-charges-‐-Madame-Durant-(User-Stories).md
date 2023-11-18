# Cahier des charges - Madame Durant (User Stories)

## Présentation du contexte de la problématique
### Cliente
Madame Géraldine Durant est une développeuse web full stack qui exerce en freelance depuis plus de 10 ans. 

Elle développe sur demande dans diverses technologies. Elle propose également la mise en production sur différents types d'hébergement et assure la maintenance lorsque le client le demande. 

Elle souhaite perdre moins de temps à se rendre sur chaque hébergeur pour s'assurer du bon fonctionnement des sites de ses clients.

### Métier et Besoin
L'outil vise à optimiser le temps de Madame Durant en centralisant la surveillance des sites de ses clients, lui permettant de mieux gérer la maintenance de ces sites.

## Parties prenantes au projet
### Cliente
* Madame Géraldine Durant, Développeuse Web

### Prestataires
* Équipe de développement de la Haute École EPHEC

## Objectif/justification du projet
Développer un outil de centralisation des sites des clients de Madame Durant pour lui permettre d'être plus efficace dans son travail de maintenance. 

L'outil lui permettra de consacrer plus de temps de travail sur le développement de sites pour d'autres clients potentiels.

## Profil des utilisateurs
* L'outil sera exclusivement utilisé par Madame Durant elle-même.

## Fonctionnalités
### Liste des sites
En tant que développeuse web, je veux via un dashboard, pouvoir consulter une liste contenant tous les sites de mes clients dans lequel chaque site est accompagné d'un indicateur d'état afin de savoir si il est en bon état de fonctionnement ou si il y a un problème sur lequel je dois travailler.

**Priorité** : Haute

### Indicateurs de performances
En tant que développeuse web, je veux via des indicateurs de performances, disposer d'indices si un site n'est pas en bon état de fonctionnement afin de savoir si le problème provient du chargement de la page, du code, du serveur ou encore de la connectivité IP.

**Priorité** : Moyenne

### Investigation d'un site
En tant que développeuse web, je veux via une interface en ligne de commande, pouvoir effectuer des investigations sur un site spécifique afin de voir l'état de ce site, les différents ports ouverts sur le serveur et le temps de chargement de la page d'accueil du site. Je veux pouvoir configurer individuellement chaque site afin d'avoir des tests à appliquer personnalisés et de déterminer quelles données doivent être conserver dans l'historique de performances et de disponibilités.

**Priorité** : Haute

### Système de notifications
En tant que développeuse web, je veux disposer d'un système de notifications sur mon poste de travail principal afin d'être notifiée si un des sites de mes clients rencontre un problème. Je veux être notifiée directement par SMS si le problème est considéré comme une urgence afin d'avoir un temps de réaction plus court pour gérer immédiatement l'urgence.

**Priorité** : Moyenne

## Exigences non fonctionnelles
* Une fois le produit développé, la cliente le prendra en charge pour s'occuper des maintenances et débogages éventuels.

* Les notifications peuvent être activées/désactivées le soir et le week-end en fonction des préférences de la cliente.

## Contraintes
* Les sites développés peuvent être différents (statiques, dynamiques, basés sur des CMS).

* Les tests réalisés peuvent être différents pour chaque site.

* L'investigation d'un site spécifique se fera via une interface en ligne de commande.

* Le produit sera développé en Python.

## Plan budgétaire
La facturation peut encore être discutée mais se trouve aux alentours de 35€ (HTVA) par heure de travail prestée.

Voici le nombre d'heures de travail estimées : 

* Analyse des besoins et conception : 95h
* Développement : 45h
* Tests et déploiement : 50h

En comptant ces 190 heures de travail estimées, le budget du projet devrait se trouver aux alentours de 6650€ (HTVA).

## Gestion du projet
### Modèle de développement
Ce projet sera mené via l'approche Agile avec des itérations hebdomadaires et des réunions de feedback avec la cliente seront organisées toutes les 2 semaines.

### Plan de projet
Le projet devant être fini pour mi-décembre, il durera 8 semaines et sera divisé en 3 phases : 

* Phase 1 (Semaines 1-2-3) : Analyse des besoins de la cliente et conception de l'outil.
* Phase 2 (Semaines 4-5-6) : Développement de l'outil.
* Phase 3 (Semaines 7-8) : Tests et déploiement de l'outil.

### MVP
Pour la première itération, l'outil sera déjà composé d'une première version basique du dashboard contenant quelques sites et leurs indicateurs d'état. Une première version de l'interface en ligne de commande est également disponible et permet de vérifier si le site est fonctionnel ou non.
