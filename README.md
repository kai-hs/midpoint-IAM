# MidPoint IAM Project – Zimbawe Solutions

## Équipe 
HUIS Océane
RAJAMOHAN Yanuga
DEL GIUDICE Fabio
JUDE NIXON Emlie

## Contexte
Dans un contexte de transformation numérique, Zimbawe Solutions souhaite sécuriser et moderniser la gestion de ses identités numériques.  
La multiplication des comptes utilisateurs et des applications métiers entraîne une gestion manuelle chronophage, des erreurs humaines, des difficultés de traçabilité et des risques accrus en matière de sécurité.

Afin de répondre à ces enjeux, le projet consiste à déployer une solution IAM basée sur MidPoint, plateforme open source de gestion des identités développée par Evolveum.

## Objectifs du Projet
L’objectif principal est de centraliser, automatiser et sécuriser la gestion des identités et des accès au sein du système d’information.

Les objectifs spécifiques sont les suivants

- Centralisation des comptes utilisateurs  
- Automatisation du provisioning et du déprovisioning  
- Mise en place d’un modèle RBAC basé sur des rôles métiers  
- Synchronisation automatique avec les systèmes cibles  
- Amélioration de la traçabilité et de la conformité  

## Architecture Technique
La solution repose sur MidPoint comme moteur central de gouvernance des identités.

Les systèmes connectés sont
- LDAP pour l’annuaire d’entreprise  
- Odoo pour la gestion ERP  
- PostgreSQL comme base de données  

Le fonctionnement global est le suivant

- Création ou modification d’un utilisateur dans MidPoint  
- Application automatique des rôles et des politiques d’accès  
- Provisioning automatique vers LDAP, Odoo et PostgreSQL  
- Synchronisation continue des données  


## Méthodologie
Le projet est mené selon une approche Agile Scrum avec des sprints courts, un backlog évolutif et des points d’avancement réguliers.

## Résultat Attendu
À l’issue du projet, Zimbawe Solutions disposera d’une plateforme IAM centralisée permettant un provisioning automatisé et sécurisé, un meilleur contrôle des accès et une architecture évolutive adaptée aux besoins futurs.