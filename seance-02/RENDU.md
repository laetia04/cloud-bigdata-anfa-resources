# Rendu - Séance 2

**Nom et prénom :** LABAH Seli Saphira Afi Laetitia
**Identifiant GitHub :** laetia04


## Résumé de la séance

Au cours de cette séance, j'ai conteneurisé une application PySpark qui analyse le référentiel d'Anfa : écriture d'un `Dockerfile`, construction de l'image `anfa-analyse:v1` (≈ 1,17 Go), puis exécution du conteneur qui produit les statistiques attendues (12 lignes de bus, 60 arrêts uniques, 100 bus dont 93 actifs, top 3 des lignes les plus longues, tarif moyen par type).

J'ai ensuite mis en place un `.dockerignore` et observé le mécanisme de cache de Docker : une reconstruction sans modification se fait en quelques secondes grâce aux couches marquées `CACHED`. J'ai compris pourquoi l'ordre des instructions est important — placer `COPY . .` après le `pip install` protège l'étape coûteuse d'installation de PySpark (300+ Mo) lorsqu'on ne modifie que le code.

Enfin, j'ai orchestré une stack à 3 services avec Docker Compose (MinIO + Jupyter + mon image custom). J'ai rechargé le référentiel dans le bucket `anfa-raw` de MinIO, puis créé un notebook Jupyter (`exploration_minio.ipynb`) qui lit les CSV directement depuis MinIO via `boto3` et `pandas`.

Ce que j'ai retenu : la différence entre une image (modèle figé) et un conteneur (instance en exécution), le rôle des *namespaces* (isolation) et des *cgroups* (limitation de ressources), le fonctionnement du réseau Compose (les services se joignent par leur nom, pas par `localhost`), et les bonnes pratiques d'optimisation d'image (image de base légère, ordre des instructions, utilisateur non-root).

## Difficultés rencontrées

- **Montage de volume sous Windows/PowerShell.** La syntaxe du PDF (`$(pwd)/../data`) ne fonctionne pas sous PowerShell. J'ai dû l'adapter en utilisant une variable construite avec `Resolve-Path` (`$dataPath = (Resolve-Path ..\data).Path`), puis l'injecter avec `${dataPath}`. J'ai aussi constaté que le chemin interne attendu par le script était `/data/referentiel` (et non `/app/data`).
- **Téléchargement de l'image Jupyter interrompu.** L'image `jupyter/scipy-notebook` (~1,5 Go) a coupé une première fois avec une erreur réseau (`EOF`). Il a suffi de relancer `docker compose up` : Docker a repris les couches déjà téléchargées.
- **Conflit de nom de conteneur.** Un conteneur `anfa-minio` resté orphelin d'une tentative précédente bloquait le relancement (`Conflict. The container name "/anfa-minio" is already in use`). Résolu avec `docker rm -f anfa-minio`.
- **Bucket MinIO vide.** Le volume MinIO étant reparti de zéro, le bucket `anfa-raw` n'existait plus. J'ai recréé le bucket et la clé applicative (`anfa-app-key`) via `mc` à l'intérieur du conteneur, puis rechargé les 4 CSV avec le script `upload_referentiel.py` de la séance 1.

---

## Exercices d'application

### Exercice 1 : QCM conceptuel

**1.1 → C.** Un conteneur partage le noyau de la machine hôte ; c'est ce qui le rend plus léger et plus rapide qu'une VM, laquelle embarque son propre noyau.

**1.2 → B.** L'image est un modèle figé en lecture seule (le « plan ») tandis que le conteneur est une instance vivante créée à partir de cette image.

**1.3 → B.** Les *namespaces* isolent ce que voit un conteneur (processus, réseau, système de fichiers), lui donnant l'illusion d'être seul sur la machine.

**1.4 → A.** Les *cgroups* (control groups) limitent et comptabilisent les ressources (CPU, mémoire) qu'un conteneur peut consommer.

**1.5 → B.** Sous macOS le noyau n'est pas Linux ; Docker Desktop exécute donc les conteneurs dans une machine virtuelle Linux légère et invisible.

**1.6 → B.** DotCloud est la société à l'origine de Docker, qui l'a créé puis open-sourcé en 2013 avant de se renommer Docker Inc.

**1.7 → C.** Docker n'a pas inventé les primitives d'isolation (déjà présentes dans LXC) mais a apporté un format d'image portable, une CLI simple et un registre public, en s'appuyant sur les mêmes mécanismes du noyau.

**1.8 → B.** OCI = Open Container Initiative, la norme ouverte qui standardise le format des images et le runtime pour assurer l'interopérabilité entre outils.

### Exercice 2 : Lecture et analyse d'un Dockerfile

Dockerfile analysé :

```dockerfile
FROM python:3.11
WORKDIR /application
COPY . /application
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "main.py"]
```

**2.1 — Rôle de chaque instruction :**

- `FROM python:3.11` : définit l'image de base, ici une image Python 3.11 complète, point de départ de la construction.
- `WORKDIR /application` : définit le répertoire de travail dans le conteneur (et le crée s'il n'existe pas) ; les instructions suivantes s'y exécutent.
- `COPY . /application` : copie tout le contenu du contexte de build (le dossier courant) dans `/application` à l'intérieur de l'image.
- `RUN pip install -r requirements.txt` : exécute, au moment du build, l'installation des dépendances Python listées dans `requirements.txt`.
- `EXPOSE 5000` : documente que l'application écoute sur le port 5000 (information/métadonnée, ne publie pas réellement le port).
- `CMD ["python", "main.py"]` : définit la commande lancée par défaut au démarrage d'un conteneur issu de cette image.

**2.2 — `EXPOSE 5000` vs `-p 5000:5000` :**

`EXPOSE 5000` est purement déclaratif : il documente le port utilisé par le conteneur mais ne le rend pas accessible depuis l'hôte. `-p 5000:5000` (au `docker run`) effectue réellement la **publication** du port : il relie un port de la machine hôte à un port du conteneur, rendant l'application joignable depuis l'extérieur. En résumé : `EXPOSE` informe, `-p` connecte.

**2.3 — Deux problèmes selon les bonnes pratiques :**

- **Problème 1 — image de base trop lourde.** `python:3.11` est l'image complète (~1 Go). *Correction :* utiliser une image allégée comme `python:3.11-slim`, qui suffit pour la plupart des applications.
- **Problème 2 — mauvais ordre des instructions (cache).** `COPY . /application` est placé **avant** le `pip install`. Du coup, la moindre modification du code invalide le cache et relance l'installation complète des dépendances. *Correction :* copier d'abord `requirements.txt` seul, lancer `pip install`, puis copier le reste du code avec `COPY . .`.

*(Problème supplémentaire : le conteneur s'exécute en `root`, ce qui est déconseillé pour la sécurité.)*

**2.4 — Version corrigée :**

```dockerfile
# Image de base plus légère
FROM python:3.11-slim

WORKDIR /application

# Copier d'abord les dépendances pour profiter du cache Docker
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copier le code applicatif ensuite
COPY . .

# Créer et utiliser un utilisateur non-root
RUN useradd --create-home appuser
USER appuser

EXPOSE 5000
CMD ["python", "main.py"]
```

### Exercice 3 : Diagnostic

**3.1 — Le build qui échoue**

Dockerfile fautif :

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

**a. Cause précise.** L'instruction `RUN pip install -r requirements.txt` s'exécute **avant** `COPY . .`. À ce stade, le fichier `requirements.txt` n'a pas encore été copié dans l'image : il n'existe donc pas, d'où l'erreur `No such file or directory: 'requirements.txt'`.

**b. Correction.** Copier `requirements.txt` dans l'image avant de l'utiliser :

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

**c. Mauvaise compréhension illustrée.** Un Dockerfile se construit **instruction par instruction, dans l'ordre**, chaque étape produisant une couche. À un instant donné, le build n'a accès qu'aux fichiers déjà copiés dans l'image — le contexte de build (le dossier de l'hôte) n'est pas automatiquement disponible à l'intérieur. L'étudiant a supposé que les fichiers étaient « déjà là », ce qui révèle une confusion entre le contexte de build et le contenu de l'image en cours de construction.

**3.2 — Le conteneur qui ne voit pas l'autre**

`DATABASE_URL: "postgresql://user:password@localhost:5432/anfa"`

**a. Erreur.** À l'intérieur du conteneur `api`, `localhost` désigne le conteneur `api` lui-même, pas le conteneur `db`. La base PostgreSQL n'écoute donc pas à cette adresse, d'où le `connection refused`. Dans Docker Compose, les services communiquent par leur **nom de service**, grâce à la résolution DNS automatique du réseau interne.

**b. Correction.** Remplacer `localhost` par le nom du service de la base, c'est-à-dire `db` :

`DATABASE_URL: "postgresql://user:password@db:5432/anfa"`

### Exercice 4 : Optimisation d'image

Dockerfile analysé (image de 1,1 Go) :

```dockerfile
FROM ubuntu:22.04
RUN apt-get update
RUN apt-get install -y python3 python3-pip
RUN apt-get install -y curl wget git build-essential
COPY . /app
WORKDIR /app
RUN pip3 install -r requirements.txt
CMD ["python3", "downloader.py"]
```

**a. Au moins quatre problèmes :**

1. **Image de base inadaptée et lourde.** Partir d'`ubuntu:22.04` puis installer Python à la main est beaucoup plus volumineux que d'utiliser directement une image officielle `python:3.11-slim`.
2. **Dépendances inutiles.** `curl`, `wget`, `git` et surtout `build-essential` (plusieurs centaines de Mo) ne sont pas nécessaires pour une application qui n'utilise que la bibliothèque `requests` : elles gonflent inutilement l'image et augmentent la surface d'attaque.
3. **Couches `RUN` multiples et cache APT non nettoyé.** Les `apt-get` éclatés sur plusieurs `RUN` créent plusieurs couches, et le cache APT (`/var/lib/apt/lists/*`) n'est jamais supprimé. Il faut fusionner en un seul `RUN ... && ... && rm -rf /var/lib/apt/lists/*`.
4. **Mauvais ordre pour le cache.** `COPY . /app` avant `pip3 install` invalide le cache à chaque modification du code, relançant l'installation des dépendances. Il faut copier `requirements.txt` d'abord, installer, puis copier le reste.

*(Problèmes supplémentaires : exécution en `root` (sécurité) ; `apt-get update` isolé dans son propre `RUN`, un anti-pattern qui peut figer un index de paquets obsolète dans le cache.)*

### Exercice 5 : Mini-cas d'architecture

**a. Services à conteneuriser :**

- **`minio`** : stockage objet compatible S3 où le pipeline écrit les résultats agrégés et où Jupyter vient lire les données.
- **`pipeline`** : conteneur qui exécute le script Python (lecture du FTP, nettoyage, agrégation, écriture dans MinIO) ; il s'exécute puis s'arrête (tâche batch).
- **`jupyter`** : notebook interactif pour explorer les données stockées dans MinIO et produire des graphiques.

*(Le dépôt FTP est externe : on s'y connecte mais on ne le conteneurise pas. Si l'orchestration nocturne devait être gérée en interne, on pourrait ajouter un planificateur/cron, mais ce n'est pas indispensable.)*

**b. Restart policy du script qui lit le FTP :** `no`.

Le script est une tâche batch « one-shot » : il s'exécute une fois et se termine normalement. Avec `always` ou `unless-stopped`, Docker le relancerait en boucle dès qu'il se termine, ce qui n'a pas de sens pour un traitement ponctuel planifié de l'extérieur. *(`on-failure` serait défendable si l'on souhaitait une relance automatique en cas d'erreur transitoire, par exemple un FTP momentanément indisponible.)*

**c. Passer la date au script — deux mécanismes :**

- **Variable d'environnement** : passer la date via `-e PIPELINE_DATE=2026-06-20` (ou `environment:` dans Compose). Le script lit `os.environ["PIPELINE_DATE"]`.
- **Argument de commande** : surcharger la commande au lancement, par ex. `docker run image python downloader.py 2026-06-20`, la date étant lue comme argument du programme.

*Recommandation :* la **variable d'environnement**, car c'est l'approche la plus « Docker-native » (configuration séparée du code, façon 12-factor), facile à surcharger pour chaque rejeu et compatible avec une valeur par défaut (date du jour si non fournie).

**d. « Pourquoi ne pas juste mettre le script dans Jupyter ? »**

Parce que ce sont deux responsabilités très différentes. Jupyter est un service interactif qui tourne en continu pour l'exploration humaine ; le pipeline est une tâche automatisée, planifiée et reproductible qui doit pouvoir s'exécuter sans intervention et être rejouée à la demande. Les mélanger couple un service permanent à un traitement ponctuel, alourdit l'image Jupyter avec les dépendances du pipeline, et complique la planification, la reprise d'historique, les logs et la gestion des erreurs. Des conteneurs séparés respectent le principe de responsabilité unique et rendent l'ensemble plus simple à orchestrer et à maintenir.

**e. Squelette de `docker-compose.yml` :**

```yaml
services:
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio-data:/data

  pipeline:
    build: ./pipeline
    environment:
      PIPELINE_DATE: "${PIPELINE_DATE}"   # date à rejouer (vide = jour courant)
    depends_on:
      - minio
    restart: "no"                          # tâche batch one-shot

  jupyter:
    image: jupyter/scipy-notebook:latest
    ports:
      - "8888:8888"
    volumes:
      - ./notebooks:/home/jovyan/work
    depends_on:
      - minio

volumes:
  minio-data:
```

*Le réseau Compose implicite permet à `pipeline` et `jupyter` de joindre MinIO par le nom `minio`. Le volume nommé `minio-data` assure la persistance des résultats agrégés entre les exécutions, ce qui rend possible le rejeu et la reprise d'historique.*
