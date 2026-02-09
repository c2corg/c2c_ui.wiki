# 📋 Cahier des Charges : Automatisation Infrastructure Camptocamp (Phase 1)

## 1. Contexte et Objectifs

Camptocamp souhaite moderniser l'infrastructure de son site web. L'objectif principal est de fiabiliser les déploiements via une CI/CD, et faciliter la maintenance et l'onboarding des développeurs. L'amélioration de la sécurité réseau de la plateforme est un objectif secondaire.

L'infrastructure actuelle est la suivante:

<img width="649" height="658" alt="image" src="https://github.com/user-attachments/assets/291db1f2-858d-4011-9b4b-fb35ca003ecf" />

## 2. Périmètre Technique (Scope)

Cible : Automatisation de la création d'un environnement complet camptocamp. Création d'un environnement de Test (Staging) et de Prod a partir de la même base.

### 2.1 Architecture & Réseau

* **Cloud Provider :** Exoscale (Maintien de l'existant si possible).
* **Topologie :** Réseau privé unique (pour la Phase 1).
* **Point d'entrée (Bridge/Orchestrator) :** Mise en place d'une VM pivot qui aura deux rôles :
    1. **Self-Hosted GitHub Runner :** Pour exécuter les pipelines CI/CD.
    2. **Serveur VPN Wireguard :** Pour permettre aux développeurs de se connecter de manière sécurisée au réseau privé pour des tâches ad-hoc (debug, extraction de données) sans exposer le SSH des serveurs applicatifs sur Internet. [NB: optionnel en phase 1 ?]


* **Composants Infra :** Gestion via Ansible des dernières versions stables (LTS) de :
    -   Docker & Docker Compose
    -   HAProxy
    -   Varnish
    -   PostgreSQL
    -   Redis
    -   Elasticsearch
    -   Discourse

* Utilisation de la couche Docker Compose existante comme base de travail.

### 2.2 IaC

Provisioning : Création manuelle des VMs (Terraform exclu de la phase 1). Ansible prend le relais dès que la VM a une IP.

Pour garantir la lisibilité et la séparation des cycles de vie, le plan est de diviser le code Ansible en **3 Playbooks distincts** :

1. **Playbook "Infra" :** Configuration des composants de bas niveau et routage (HAProxy, Varnish, configurations système de base, utilisateurs OS).
2. **Playbook "DB" (Databases) :**
    * Gestion de PostgreSQL, Redis, Elasticsearch.
    * Utilisation de conteneurs Docker avec **volumes persistants**.
    * Chaque type de base de données doit être défini dans un **Rôle Ansible** distinct.

3. **Playbook "App" (Applicatif) :**
    * Déploiement des briques applicatives : UI, API, Tracking, Discourse.
    * Chaque application est un **Rôle Ansible** distinct.
    * **Versioning Dynamique :** Ce playbook doit accepter en variable d'entrée (input vars) la version de l'image Docker à déployer, pour être piloté par la CI/CD.

*[FIXME: vérifier la complétude. où est le serveur d'images ?]*

Les playbooks devront être suffisemment flexibles pour permettre le partage de VMs entre plusieurs tâches en test.


### 2.3 Orchestration & CI/CD

* **Outil :** GitHub Actions avec **Self-Hosted Runner** (sur la VM Bridge).
* **Workflow de déploiement :**
    * Déclenchement automatique sur l'environnement de Test à chaque push ou merge.
    * La CI de l'API (ou UI) déclenche le *Playbook App* en passant la version spécifique à déployer.
    * Le Runner exécute Ansible qui se connecte aux VMs cibles via le réseau privé.

* **Mises à jour système :** Prévoir un mécanisme (playbook dédié ou tâche planifiée) pour assurer que les OS et paquets système restent à jour.

### 2.4 Gestion des Données & Backups

* **Constat :** Les backups actuels sont jugés fragiles et l'environnement de test a besoin de données réalistes.
* **Scripts d'Anonymisation :** Le prestataire doit fournir des scripts (exécutables via Ansible ou sur la VM Bridge) pour :
    1. Dumper la base PostgreSQL et l'index Elasticsearch de Production.
    2. **Anonymiser** ces données (suppression des données personnelles utilisateurs).
    3. Les restaurer sur l'environnement de Test.


* **Accessibilité :** Ces scripts doivent être utilisables par les développeurs connectés via Wireguard pour récupérer des dumps locaux si nécessaire.

### 2.5 Monitoring & Maintenance

* **Monitoring :** Stack **Prometheus + Grafana** (via Docker Compose) avec agents **Node Exporter** (OS) et **cAdvisor** (Docker) sur chaque nœud. Alertes typiques comme disque plein, expiration des certificats. Usage de Grafana Cloud Free Tier possible.
* **Gestion Disque :** Rotation des logs Docker et tâche Cron de nettoyage (`docker system prune`) obligatoires.

### 2.6 Secrets

* **Gestion des Secrets :** Utilisation d'**Ansible Vault** stocké dans le dépôt Git.
* La clé de déchiffrement est stockée dans les **GitHub Secrets** (`secrets.ANSIBLE_VAULT_PASS`).
* Le Runner génère le fichier de mot de passe temporaire pour Ansible et le supprime immédiatement après exécution (nettoyage inconditionnel).


## 3. Livrables Attendus

1. **Code Ansible :** Dépôt structuré (3 Playbooks, Rôles séparés), idempotent, linté.
2. **Configuration Wireguard :** Setup du serveur VPN et documentation client pour les développeurs.
3. **Scripts de Données :** Scripts de Backup/Anonymisation/Restore testés et documentés.
4. **Pipeline GitHub Actions :** Workflows complets intégrant le Self-Hosted Runner.
5. **Documentation :**
    * Schéma d'architecture.
    * Guide : "Comment ajouter un nouveau service/rôle".
    * Guide : "Comment se connecter au VPN et effectuer un extract de données".
    * Procédure de "Disaster Recovery" (comment redéployer si tout casse).

6. **Transfert de compétences :** Session de formation avec l'équipe technique.

## 4. Hypothèses

* L'OS cible sera **Debian 13** ou **Ubuntu 24.04 LTS**.
* Le clustering complexe d'Elasticsearch est hors périmètre pour la phase 1 (instance simple ou cluster basique via Docker).
* Les comptes partenaires (ex: Suunto) et accès aux buckets S3 externes nécessaires aux extracts sont disponibles et seront fournis au prestataire.
* Le "Zero-Downtime Deployment" n'est pas requis pour la Phase 1 (une coupure de service brève est acceptée lors des déploiements).
* Migration des Données : Ce CdC couvre l'infrastructure. La stratégie de migration des données (Dump/Restore de la base de Prod vers Test) est considérée comme une tâche distincte ou doit être scriptée sommairement par le prestataire (à confirmer).
