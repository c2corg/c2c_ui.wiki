# 📋 Cahier des Charges : Migration du Forum Discourse (Camptocamp.org)

## 1. Contexte et Objectifs

Le forum de l'association Camptocamp.org repose aujourd'hui sur une instance **Discourse obsolète**, non maintenue à jour, hébergée sur l'infrastructure historique du site. Cette situation présente des risques croissants : failles de sécurité non corrigées, incompatibilité avec les versions récentes de Ruby/PostgreSQL/Redis exigées par Discourse, difficulté de maintenance, et absence de procédure de mise à jour fiable.

L'objectif de ce projet est de **migrer cette instance vers une version récente et supportée de Discourse**, hébergée selon les standards actuels (conteneurisation, CI/CD, sauvegardes fiables), tout en **préservant l'intégralité des données existantes** (utilisateurs, sujets, messages, catégories, permissions).

Objectifs secondaires :
- Améliorer la sécurité (mises à jour régulières possibles, isolation réseau).
- Faciliter la maintenance future par l'équipe technique/bénévole de l'association.
- Poser les bases d'une intégration cohérente avec le reste de l'infrastructure Camptocamp (SSO avec le compte camptocamp.org si existant).

La version actuellement en production n'est pas précisément connue mais est ancienne. **La cible est la dernière version stable de Discourse disponible au moment de la migration.**

## 2. Périmètre Technique (Scope)

Cible : migration d'une instance Discourse legacy vers une nouvelle instance Discourse à jour, avec reprise complète des données, sur une infrastructure conteneurisée et automatisée.

**Mode de déploiement et bascule :**
- Le prestataire déploie la nouvelle instance sur une **nouvelle VM dédiée en préproduction**, distincte de la VM de production actuelle.
- Cette préproduction est mise à disposition de la **communauté d'utilisateurs de Camptocamp** pour une phase de test et de validation (fonctionnement général, recherche, notifications, rendu des anciens sujets, etc.).
- La **bascule finale en production est réalisée par l'équipe Camptocamp elle-même**, une fois les tests communautaires validés — elle ne fait donc pas partie des livrables du prestataire, mais celui-ci doit fournir une **procédure de bascule documentée et actionnable** (DNS, redirection, dernière synchronisation des données entre l'ancienne instance et la préprod avant coupure, etc.).

### 2.1 Architecture & Réseau

- **Hébergement :** Exoscale (maintien de l'existant si possible) ou prestataire équivalent.
- **Conteneurisation :** Déploiement via le **`discourse_docker`** officiel (`launcher`) ou intégration dans la stack Docker Compose existante de Camptocamp — *à trancher selon compatibilité avec l'infra cible*.
- **Composants requis par Discourse :**
  * PostgreSQL (version supportée par la nouvelle version de Discourse)
  * Redis
  * Un reverse-proxy / terminaison SSL (HAProxy déjà en place chez Camptocamp)
  * SMTP sortant (mails de notification, digests)
- **Réseau :** Instance accessible en interne via le réseau privé existant ; exposition uniquement via le reverse-proxy. Pas d'accès SSH direct exposé sur Internet.
- **Nom de domaine / sous-domaine :** Conservation de l'URL actuelle du forum (redirection le cas échéant).

### 2.2 Stratégie de Migration des Données

Point critique du projet : Discourse doit être migré **avec l'historique complet**, pas recréé vide.

- **Option A — Migration in-place (upgrade progressif) :** Mise à jour de l'instance actuelle version par version jusqu'à la cible, sur une copie de l'environnement, en suivant le chemin de mise à jour officiel de Discourse (souvent obligatoire de passer par des versions intermédiaires).
- **Option B — Export/Import :** Dump complet de la base PostgreSQL + des fichiers uploadés (avatars, pièces jointes, images) de l'instance actuelle, restauration sur la nouvelle instance à jour, puis migration de schéma via les outils de migration natifs de Discourse.
- Le prestataire devra recommander l'option la plus fiable selon l'écart de version constaté et **tester la procédure sur un environnement de Staging avant toute bascule en Production**.

**Éléments à préserver impérativement :**
1. Comptes utilisateurs, mots de passe (hash), emails, avatars.
2. Sujets, messages, pièces jointes, catégories, tags.
3. Droits et groupes (modérateurs, admins, groupes de catégories).
4. **Configuration SSO** : un SSO avec le compte principal camptocamp.org est en place sur l'instance actuelle et doit être repris à l'identique sur la nouvelle instance (aucune rupture de connexion pour les utilisateurs existants).
5. Paramètres et personnalisations (thème, plugins actifs, badges).

*[FIXME: lister précisément les plugins Discourse actuellement actifs sur l'instance — certains peuvent ne plus être maintenus sur la version cible]*

### 2.3 IaC & Déploiement

- **Provisioning :** Réutilisation de l'approche Ansible existante sur l'infra Camptocamp si possible, avec un **rôle Ansible dédié "Discourse"**.
- Le rôle doit permettre de déployer une instance Discourse de façon **reproductible** (rebuild complet possible en cas de besoin), en s'appuyant sur `discourse_docker` piloté par Ansible plutôt que sur une installation manuelle.
- **Versioning :** Le rôle doit accepter en variable la version de Discourse à déployer, pour permettre des mises à jour futures maîtrisées.

### 2.4 Sauvegardes & Anonymisation

- **Constat :** Les sauvegardes actuelles sont jugées insuffisantes ou non testées.
- Mise en place des **sauvegardes natives Discourse** (dump PostgreSQL + uploads), automatisées quotidiennement, avec rétention à définir, et **stockage externalisé** (S3/Object Storage Exoscale par exemple).
- **Procédure de restauration testée** : la sauvegarde doit être validée par un test de restauration complet sur l'environnement de Staging.
- **Anonymisation pour l'environnement de test :** si un jeu de données réaliste est nécessaire en Staging, prévoir un script d'anonymisation des emails et données personnelles avant import.

### 2.5 Monitoring & Maintenance

- Supervision de la disponibilité du service (HTTP check) et des ressources (disque, RAM, CPU) — intégration à la stack de monitoring existante (Prometheus/Grafana) si présente.
- Alertes sur : espace disque faible (Discourse est gourmand en stockage avec les uploads), expiration du certificat SSL, échec des jobs de sauvegarde.
- Mécanisme de mise à jour régulière de Discourse documenté (Discourse publie des correctifs de sécurité fréquents).

### 2.6 Secrets

- Gestion des secrets (mots de passe SMTP, clés SSO, clé de la base de données) via **Ansible Vault**, cohérent avec le reste de l'infrastructure Camptocamp.
- Aucun secret en clair dans le dépôt Git.

## 3. Livrables Attendus

1. **Instance Discourse migrée**, déployée et fonctionnelle sur la VM de préproduction, à jour, avec l'intégralité de l'historique du forum, prête pour les tests communautaires puis pour la bascule en production par Camptocamp.
2. **Code Ansible** : rôle "Discourse" structuré, idempotent, documenté, réutilisable pour les futures mises à jour.
3. **Scripts de Sauvegarde/Restauration** testés et documentés.
4. **Rapport de migration** : liste des plugins/thèmes migrés, écarts constatés, éléments non repris (le cas échéant) et justification.
5. **Documentation :**
   - Procédure de mise à jour de Discourse.
   - Procédure de sauvegarde/restauration.
   - Procédure de rollback en cas d'échec de bascule.
6. **Transfert de compétences :** session avec l'équipe technique/bénévole de l'association.

## 4. Hypothèses

- L'OS cible sera **Debian 13** ou **Ubuntu 24.04 LTS**, cohérent avec le reste de l'infrastructure Camptocamp.
- La bascule finale (DNS/production) étant réalisée par l'équipe Camptocamp, la durée de la coupure de service lors de cette étape est sous sa responsabilité ; le "Zero-Downtime" n'est pas requis côté prestataire.
- L'accès à l'instance actuelle (SSH, dump base de données, fichiers uploadés) sera fourni au prestataire.
- Une **phase de test communautaire** sur la préprod est prévue avant la bascule ; sa durée sera définie conjointement mais peut décaler le calendrier de mise en production.
- Les plugins tiers actuellement utilisés seront audités en début de mission ; ceux non compatibles avec la version cible seront signalés pour arbitrage (suppression ou équivalent).
- Le périmètre couvre la migration technique du forum ; il n'inclut pas de refonte graphique ni de modification fonctionnelle du forum, sauf demande explicite.

---

*Document basé sur la trame du [Cahier des charges infra 2026](https://github.com/c2corg/c2c_ui/wiki/Cahier-des-charges-infra-2026) du wiki c2corg/c2c_ui.*
