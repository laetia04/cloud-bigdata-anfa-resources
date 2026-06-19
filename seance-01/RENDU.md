# Rendu Séance 1

**Nom et prénom :** LABAH Seli Saphira Afi Laetitia
**Identifiant GitHub :** laetia04

## Résumé de la séance

Cette séance avait pour but de poser la première brique de la plateforme de données d'Anfa : un service de stockage objet local. J'ai déployé **MinIO** (compatible avec l'API Amazon S3) à l'aide de Docker, créé un bucket `anfa-raw`, généré une paire de clés applicatives, puis écrit un script Python (avec `boto3`) qui dépose le référentiel d'Anfa — lignes, arrêts, bus et tarifs — dans ce bucket. L'intérêt : tout interagit avec le stockage objet par programmation, et comme MinIO parle le langage S3, ce code fonctionnerait quasiment tel quel sur un vrai AWS S3.

## Étapes principales

1. Vérification de l'environnement (Docker, Docker Compose, Git) et connexion à GitHub.
2. Fork du dépôt du cours, clonage en local, et création de la branche de travail `seance-01`.
3. Téléchargement de l'image MinIO et lancement du conteneur `anfa-minio` (ports 9000 pour l'API, 9001 pour la console web).
4. Administration via le client `mc` depuis l'intérieur du conteneur : création de l'alias `local`, du bucket `anfa-raw`, et d'une paire de clés applicatives (`anfa-app-key`).
5. Mise en place d'un environnement virtuel Python et installation de `boto3`.
6. Écriture et exécution du script `upload_referentiel.py`, qui a uploadé les 4 fichiers CSV sous le préfixe `referentiel/`.
7. Vérification visuelle dans la console MinIO et création du fichier `docker-compose.yml`.

## Capture d'écran

![Bucket anfa-raw contenant les 4 fichiers CSV du référentiel](captures/bucket-anfa-raw.png)

## Difficultés rencontrées

- Récupération de l'énoncé du TP : j'ai d'abord eu du mal à télécharger le PDF (problème de synchronisation côté Classroom puis WhatsApp).
- Confusion entre l'Invite de commandes (CMD) et PowerShell : la commande `ls` n'était pas reconnue, ce qui m'a fait comprendre que j'étais dans CMD. Je suis passée à PowerShell pour la suite.
- Adaptation de la commande `docker run` : la version du PDF est écrite pour Linux/Mac (avec des `\` en fin de ligne) ; il a fallu la réécrire sur une seule ligne pour Windows.



## Exercices d'application

### Exercice 1 : QCM conceptuel

**1.1 — Réponse : D (Open source obligatoire)**
L'open source ne fait pas partie des 5 caractéristiques essentielles du cloud selon le NIST ; un cloud peut tout à fait reposer sur des logiciels propriétaires.

**1.2 — Réponse : C (SaaS)**
Gmail est une application prête à l'emploi utilisée via le navigateur, sans rien installer ni administrer : c'est du Software as a Service.

**1.3 — Réponse : D (FaaS)**
Un déclenchement par événement, en quelques millisecondes et sans serveur permanent, correspond au modèle Function as a Service (serverless).

**1.4 — Réponse : C (Cloud hybride)**
Le cloud hybride permet de garder les données sensibles dans un environnement privé contrôlé tout en profitant de l'élasticité du cloud public pour les traitements non sensibles.

**1.5 — Réponse : B**
Le vendor lock-in est la situation où une entreprise ne peut plus changer de fournisseur sans coûts ou risques majeurs, à cause d'une forte dépendance technique.

**1.6 — Réponse : C**
Il est faux d'affirmer qu'un service open source est forcément moins performant qu'un service managé propriétaire ; beaucoup de services managés s'appuient justement sur des briques open source performantes.

### Exercice 2 : Classification de services

| Service | Modèle | Justification |
|---|---|---|
| Google Compute Engine (VM) | IaaS | On loue une machine virtuelle et on gère soi-même l'OS et les applications : c'est de l'infrastructure brute. |
| AWS Lambda | FaaS | On déploie des fonctions exécutées à la demande sur événement, sans gérer de serveur. |
| Snowflake (entrepôt de données) | SaaS | Entrepôt de données entièrement managé : on se connecte et on requête, sans gérer l'infrastructure. |
| Heroku | PaaS | On pousse son code applicatif et la plateforme gère le runtime, les serveurs et la mise à l'échelle. |
| Microsoft 365 (Word, Excel en ligne) | SaaS | Applications prêtes à l'emploi utilisées via le navigateur. |
| Databricks (Spark managé) | PaaS | Plateforme managée sur laquelle on construit et exécute ses traitements Spark ; le cluster est géré pour nous. |
| Microsoft Azure Functions | FaaS | Fonctions serverless déclenchées par événement, sans gestion de serveur. |
| Tableau Online | SaaS | Outil de visualisation hébergé, accessible via le navigateur sans installation. |

### Exercice 3 : Lecture et interprétation

#### 3.1 — Analyse de la commande `docker run`

- `-d` : lance le conteneur en arrière-plan (mode détaché), ce qui libère le terminal.
- `--name analyse-anfa` : donne au conteneur un nom lisible et fixe au lieu d'un nom aléatoire.
- `-p 8888:8888` : relie le port 8888 de l'hôte au port 8888 du conteneur, ce qui rend Jupyter accessible sur http://localhost:8888.
- `-v /home/koffi/notebooks:/notebooks` : monte le dossier `/home/koffi/notebooks` de l'hôte dans le conteneur (à `/notebooks`) ; les notebooks sont ainsi stockés sur la machine et persistent même si le conteneur est supprimé.
- `-e JUPYTER_TOKEN=anfa-token` : définit une variable d'environnement dans le conteneur, ici le jeton d'authentification de Jupyter.
- `jupyter/pyspark-notebook` : l'image Docker utilisée (un environnement Jupyter avec PySpark préinstallé).

**Commande entière :** elle lance en arrière-plan un conteneur nommé `analyse-anfa`, basé sur l'image `jupyter/pyspark-notebook`, accessible dans le navigateur sur http://localhost:8888 avec le jeton `anfa-token`. Le dossier de notebooks de l'hôte est monté dans le conteneur pour que le travail soit sauvegardé sur la machine et survive à la suppression du conteneur.

#### 3.2 — Lecture d'un docker-compose.yml

**a. Adresses d'accès depuis le navigateur de l'hôte :**
http://localhost:9000 (l'API S3, utilisée par les programmes) et http://localhost:9001 (la console web d'administration).

**b. Si on supprime le conteneur puis qu'on relance `docker compose up -d` :**
Les données ne sont pas perdues. Elles sont stockées dans le volume nommé `minio-data` (monté sur `/data`), qui possède son propre cycle de vie, indépendant du conteneur. Supprimer le conteneur ne supprime pas ce volume : au redémarrage, le nouveau conteneur remonte `minio-data` et retrouve toutes les données. Un volume nommé ne disparaît que si on le supprime explicitement (`docker volume rm`).

**c. Problème de sécurité à corriger pour la production :**
Les identifiants sont écrits en clair dans le fichier (`MINIO_ROOT_PASSWORD: secret`), et le mot de passe « secret » est trivial. En production, on ne stocke jamais de secrets en clair dans un fichier versionné : il faut utiliser un gestionnaire de secrets ou des variables d'environnement injectées de façon sécurisée.

### Exercice 4 : Diagnostic

**a. Cause précise de l'erreur :**
Le script utilise les identifiants root du serveur (`anfa-admin` / `anfa-password-2026`) comme clé d'accès S3, au lieu de la clé applicative. Or `anfa-admin` n'est pas une clé d'accès S3 valide : pour un accès programmatique, MinIO attend une access key (un compte de service), et celle créée via `mc` est `anfa-app-key`. Comme `anfa-admin` n'existe pas en tant que clé d'accès enregistrée, MinIO renvoie l'erreur `InvalidAccessKeyId`.

**b. Comment corriger le code :**
Remplacer les identifiants par la clé applicative créée avec `mc` :
- `aws_access_key_id="anfa-app-key"`
- `aws_secret_access_key="anfa-app-secret-2026"`

**c. Pourquoi MinIO refuse `anfa-admin` / `anfa-password-2026` ici, alors qu'ils marchent pour la console web :**
La console web authentifie l'utilisateur root pour l'administration, tandis que l'API S3 (l'opération PutObject) s'authentifie via des clés d'accès — des identifiants distincts, dédiés à l'accès programmatique. Le nom d'utilisateur root `anfa-admin` n'est pas une access key S3 valide, donc l'appel API est rejeté. C'est précisément la bonne pratique vue en partie 3.4 : on ne donne jamais les identifiants root à une application, on crée des clés applicatives dédiées et révocables.

### Exercice 5 : Mini-cas d'architecture

**a. Deux limites de l'architecture actuelle (PC du data scientist + CSV mensuel) :**
1. L'export CSV est mensuel : les prédictions reposent sur des données qui ont jusqu'à un mois de retard, ce qui rend impossible toute prédiction horaire ou quasi temps réel.
2. Tout repose sur un seul ordinateur portable : les résultats ne sont pas partageables avec les autres analystes, la machine est un point de défaillance unique, et sa puissance fixe ne peut pas absorber les pics de charge (vendredi soir, fêtes).

**b. Pour chaque besoin de la direction, une caractéristique du cloud (NIST) :**
- Prédictions quasi temps réel (chaque heure) → **Libre-service à la demande** : on peut provisionner et déclencher des ressources de calcul automatiquement, à la fréquence voulue, sans intervention manuelle.
- Tableau de bord partagé sans installation → **Accès réseau large** : le service est accessible via le réseau depuis n'importe quel appareil et navigateur standard.
- Augmenter la capacité lors des pics → **Élasticité rapide** : les ressources s'ajustent automatiquement à la hausse comme à la baisse selon la demande.
- Maîtriser les coûts → **Service mesuré (pay-as-you-go)** : on ne paie que la consommation réelle, ce qui évite de surdimensionner.
- Conserver les données clients dans un environnement contrôlé → ce besoin ne relève pas d'une des 5 caractéristiques du NIST, mais du **modèle de déploiement** (privé/hybride). Le signaler montre qu'on distingue bien caractéristiques et modèles de déploiement.

**c. Modèle de service pour chaque composant :**
- (i) Tableau de bord partagé → **SaaS** : un outil de BI hébergé (type Power BI / Tableau Online), accessible au navigateur, sans installation locale.
- (ii) Calcul des prédictions à l'heure → **FaaS** : des fonctions serverless déclenchées toutes les heures, sans serveur permanent et facturées à l'exécution (un PaaS de ML managé serait une alternative valable).
- (iii) Stockage des données clients → **IaaS** : un stockage objet (compatible S3) dans un environnement contrôlé, où l'on maîtrise la localisation et la sécurité des données.

**d. Modèle de déploiement recommandé : le cloud hybride.**
Les données clients sensibles restent dans un environnement privé et contrôlé pour respecter la conformité, tandis que les traitements analytiques et le calcul élastique s'exécutent dans le cloud public pour profiter de l'élasticité lors des pics et du paiement à l'usage. C'est le meilleur compromis entre conformité et souplesse.

**e. Trois stratégies pour limiter le vendor lock-in :**
1. Privilégier des outils open source / standards ouverts (MinIO compatible S3, Spark, Kafka) qui fonctionnent chez n'importe quel fournisseur, plutôt que des services propriétaires.
2. Conteneuriser les traitements (Docker / Kubernetes) pour pouvoir les déplacer d'un fournisseur à l'autre avec un minimum de modifications.
3. Conserver les données dans des formats ouverts (CSV, Parquet) et décrire l'infrastructure en code (Infrastructure as Code, ex. Terraform) pour pouvoir la reproduire ailleurs, en évitant les API propriétaires.