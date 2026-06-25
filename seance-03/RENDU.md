# Rendu Séance 3

**Nom et prénom :** LABAH Seli Saphira Afi Laetitia
**Identifiant GitHub :** laetia04
**Date de soumission :** 25/06/2026

## Résumé de la séance

Au cours de cette séance, j'ai installé Kind et kubectl, puis créé un cluster Kubernetes local nommé `anfa` (dont le nœud est en réalité un conteneur Docker). J'ai créé un namespace dédié `anfa` pour isoler les ressources, puis déployé MinIO via 3 manifestes YAML appliqués dans l'ordre : un PersistentVolumeClaim (stockage), un Deployment (le pod et son cycle de vie) et un Service de type NodePort (exposition réseau). J'ai ensuite observé concrètement le self-healing (suppression manuelle d'un pod aussitôt recréé par le Deployment), testé le scaling de 1 à 3 replicas puis le retour à 1, et activé l'Ingress Controller nginx.

## Étapes principales

1. Installation de Kind et kubectl, création du cluster `anfa`.
2. Création du namespace `anfa` et configuration de kubectl pour l'utiliser par défaut.
3. Déploiement de MinIO via 3 manifestes YAML (PVC, Deployment, Service).
4. Observation du self-healing après suppression manuelle d'un pod.
5. Scaling du Deployment de 1 à 3 replicas, puis retour à 1.
6. Activation de l'Ingress Controller nginx.

## Captures d'écran

### Console MinIO accessible via port-forward
![Console MinIO](captures/console-minio.png)

### Self-healing observé
![Pod recréé](captures/self-healing.png)

### Scaling à 3 replicas
![3 replicas MinIO](captures/scaling-3-replicas.png)

## Réponses aux exercices d'application

### Exercice 1 : QCM conceptuel

**1.1 → B.** Kubernetes n'est pas un moteur de conteneurs : il orchestre des conteneurs sur un cluster de machines, en s'appuyant sur un *container runtime* (containerd, CRI-O…).

**1.2 → B.** `etcd` est la base de données clé-valeur qui stocke l'état complet et la configuration du cluster.

**1.3 → C.** Le *Scheduler* décide sur quel nœud placer chaque nouveau pod, selon les ressources disponibles et les contraintes.

**1.4 → C.** `kubectl` parle à l'API Server, qui est le point d'entrée unique du cluster ; tous les autres composants passent aussi par lui.

**1.5 → B.** Le Deployment constate que l'état observé (0 pod) ne correspond plus à l'état souhaité (1 replica) et recrée immédiatement un pod : c'est le self-healing.

**1.6 → B.** Le type `NodePort` expose le service sur un port de chaque nœud, ce qui permet un accès externe sans dépendre d'un load balancer cloud.

**1.7 → B.** La commande modifie l'état souhaité du Deployment à 5 replicas ; Kubernetes crée ou supprime des pods jusqu'à converger vers ce nombre.

**1.8 → B.** Un Namespace isole logiquement les ressources (par équipe, environnement ou application) au sein d'un même cluster.

**1.9 → B.** Avec Kind (« Kubernetes IN Docker »), chaque nœud du cluster est un conteneur Docker.

### Exercice 2 : Lecture et interprétation d'un manifeste

**2.1 — `selector.matchLabels` et son lien avec `template.metadata.labels`.**
`selector.matchLabels` indique quels pods le Deployment doit gérer, en les identifiant par leur label (`app: anfa-api`). `template.metadata.labels` applique ce même label aux pods créés par le Deployment. Les deux doivent correspondre : c'est ce qui permet au Deployment de « reconnaître » et piloter ses propres pods.

**2.2 — Nombre de pods et comportement en cas de panne.**
Le champ `replicas: 2` crée **2 pods**. Si l'un meurt, le Deployment détecte l'écart entre l'état souhaité (2) et l'état observé (1) et recrée automatiquement un pod pour revenir à 2 (self-healing).

**2.3 — Pourquoi `http://minio:9000` et non une IP.**
`minio` est le **nom du Service** MinIO. Kubernetes intègre un DNS interne (CoreDNS) qui résout les noms de services en adresses IP au sein du cluster. On utilise donc le nom plutôt qu'une IP, car l'IP d'un pod change à chaque recréation alors que le nom du Service, lui, reste stable.

**2.4 — Conséquence de l'absence de Service.**
Sans Service, les pods de l'API n'ont pas d'adresse réseau stable : ils ne sont joignables ni par les autres composants du cluster, ni depuis l'extérieur. Comme les IP des pods changent à chaque recréation, aucun client ne peut s'y connecter de façon fiable. L'API est donc « invisible » sur le réseau.

**2.5 — Service interne sur le port 80 vers le port 8000 du conteneur.**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: anfa-api
  namespace: anfa
spec:
  type: ClusterIP        # accessible uniquement à l'intérieur du cluster
  selector:
    app: anfa-api        # cible les pods du Deployment anfa-api
  ports:
    - port: 80           # port du service (interne au cluster)
      targetPort: 8000   # port du conteneur cible
```

### Exercice 3 : Diagnostic

**3.1 — Le pod qui ne démarre pas (`ImagePullBackOff`)**

a. **Signification.** `ImagePullBackOff` signifie que Kubernetes n'arrive pas à télécharger l'image du conteneur, et qu'il réessaie en espaçant progressivement les tentatives (back-off).

b. **Cause probable.** Le nom de l'image est mal orthographié : `minio/miniooo:latest` (trois « o ») au lieu de `minio/minio:latest`. L'image n'existe pas dans le registre, d'où l'échec du téléchargement.

c. **Commande de diagnostic.** `kubectl describe pod minio-7d9f8b6c5-x2k9p` : la section `Events` affiche le détail de l'erreur (par ex. `Failed to pull image ... not found`).

**3.2 — Le PVC qui ne se lie pas (`Pending`)**

a. **Signification.** Le statut `Pending` indique que la demande de stockage n'a pas encore trouvé de PersistentVolume capable de la satisfaire ; le PVC n'est pas encore `Bound`.

b. **Cause probable.** La demande de 500 Gi est démesurée pour un cluster Kind local : le provisioner local ne peut pas fournir un volume aussi grand sur la machine de l'étudiant. (À noter : avec le provisioner de Kind, un PVC peut aussi rester en `Pending` tant qu'aucun pod ne le réclame — mode `WaitForFirstConsumer`.)

c. **Commande de confirmation.** `kubectl describe pvc data-pvc` : la section `Events` précise pourquoi le volume n'est pas provisionné.

**3.3 — Le port-forward qui échoue**

a. **Pourquoi l'erreur.** Le `port-forward` exige un pod en cours d'exécution pour établir le tunnel. Or le pod cible est en `Pending` (pas encore démarré), donc il n'y a aucun conteneur vers lequel rediriger le trafic.

b. **Commande pour comprendre le `Pending`.** `kubectl describe pod <nom-du-pod>` (ou `kubectl get events`) : on y lit la raison du blocage (image en cours de téléchargement, PVC non lié, ressources insuffisantes, etc.).

c. **Ordre logique à respecter.** D'abord s'assurer que le pod est `Running` (`kubectl get pods`), que le Service existe et cible bien le pod, puis seulement lancer le `port-forward`.

### Exercice 4 : De Docker Compose à Kubernetes

**4.1 — Nombre de manifestes Kubernetes nécessaires.**
Trois manifestes distincts pour reproduire le service Compose unique :
- **PersistentVolumeClaim** : demande le stockage persistant (équivalent du volume nommé `minio-data`).
- **Deployment** : décrit le pod MinIO, son image, ses variables d'environnement et son cycle de vie (self-healing, scaling).
- **Service** : fournit une adresse réseau stable et expose les ports (9000 / 9001).

**4.2 — Volume Docker nommé vs PersistentVolumeClaim.**
Un volume Docker nommé est une simple zone de stockage gérée par Docker sur la machine hôte, créée implicitement. En Kubernetes, on sépare la **demande** de stockage (le PVC, qui exprime un besoin : taille, mode d'accès) de la **ressource** réelle (le PersistentVolume, provisionné automatiquement ou non). Cette abstraction rend le stockage portable et indépendant du nœud : le PVC peut être réattaché à un nouveau pod, éventuellement sur une autre machine.

**4.3 — Différence d'accès réseau.**
En Compose, le mappage `9001:9001` publie directement le port sur l'hôte, d'où l'accès via `localhost:9001`. Avec Kind, le nœud est un conteneur Docker et le NodePort n'est pas exposé sur l'hôte par défaut, d'où le recours au `kubectl port-forward`. Pour accéder directement à MinIO sur un port de l'hôte comme avec Compose, il faudrait configurer le cluster Kind avec un mappage de ports (`extraPortMappings` dans la configuration du cluster) reliant le port du nœud à un port de la machine.

**4.4 — Deux apports concrets de Kubernetes observés en TP.**
- **Le self-healing** : après suppression manuelle du pod MinIO, Kubernetes en a recréé un automatiquement, sans intervention. Docker Compose ne fait pas cela de lui-même.
- **Le scaling déclaratif** : une seule commande (`kubectl scale ... --replicas=3`) a porté le déploiement à 3 pods, Kubernetes convergeant tout seul vers l'état souhaité.

### Exercice 5 : Mini-cas d'architecture

**5.1 — Type d'objet Kubernetes pour chaque composant.**
- **`pipeline-anfa` → CronJob.** C'est une tâche planifiée récurrente (toutes les nuits à 2 h) qui s'exécute puis se termine ; le CronJob est précisément fait pour lancer un Job selon un planning de type cron.
- **`anfa-api` → Deployment.** C'est un service web sans état, toujours disponible et destiné à être scalé selon la charge : le Deployment gère replicas, self-healing et mises à jour progressives.
- **`anfa-dashboard` → Deployment.** Grafana est un service web consulté en journée ; un Deployment (avec un seul ou quelques replicas) suffit, avec self-healing en cas de panne.

**5.2 — Paramètres de l'Horizontal Pod Autoscaler pour `anfa-api`.**
- `minReplicas: 2` (assurer la disponibilité même en heures creuses, et éviter le point unique de défaillance).
- `maxReplicas: 10` (absorber les pics du matin et du soir à ~50 req/s).
- Métrique cible : utilisation CPU moyenne à **60 %**.
Justification : aux heures de pointe, la charge est environ 10× supérieure aux heures creuses ; l'HPA doit donc pouvoir monter rapidement en réponse à la hausse du CPU, tout en gardant un plancher de 2 pods pour la disponibilité. Le seuil de 60 % laisse une marge avant saturation, le temps que les nouveaux pods démarrent.

**5.3 — Type de Service pour `anfa-api`.**
**LoadBalancer.** L'API est consommée par des applications mobiles externes (hors du cluster) et doit être hautement disponible ; dans un cluster managé cloud, un Service de type LoadBalancer provisionne un équilibreur de charge public qui répartit le trafic entre les replicas. (`ClusterIP` resterait interne ; `NodePort` exposerait des ports bruts peu adaptés à un usage public en production.)

**5.4 — Gestion d'une mise à jour sans coupure.**
Par défaut, un Deployment effectue une mise à jour en **rolling update** : Kubernetes remplace les pods progressivement, quelques-uns à la fois (selon `maxUnavailable` et `maxSurge`). Il démarre de nouveaux pods avec la nouvelle version, attend qu'ils soient prêts (`readiness`), puis supprime les anciens. À tout instant, il reste suffisamment de pods opérationnels pour servir le trafic : il n'y a donc pas d'interruption de service. En cas de problème, un rollback vers la version précédente est possible.

**5.5 — Squelette de manifeste pour `anfa-api` (Deployment).**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: anfa-api
  namespace: anfa
  labels:
    app: anfa-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: anfa-api
  template:
    metadata:
      labels:
        app: anfa-api
    spec:
      containers:
        - name: api
          image: anfa/api:v1
          ports:
            - containerPort: 8000
          env:
            - name: MINIO_ENDPOINT
              value: "http://minio:9000"
```

## Difficultés rencontrées

- **PATH non mis à jour après l'installation via winget.** Après `winget install` de Kind et kubectl, les commandes n'étaient pas reconnues même après redémarrage du terminal. Les binaires étaient dans `...\WinGet\Packages\` ; il a fallu ajouter manuellement ces dossiers au PATH utilisateur.
- **PVC bloqué en `Pending`.** Le PVC `minio-pvc` restait en `Pending` après application. Ce n'était pas une erreur : avec le provisioner local de Kind (mode `WaitForFirstConsumer`), le volume n'est créé que lorsqu'un pod réclame le PVC. Le statut est passé à `Bound` dès le déploiement du pod MinIO.
- **`kubectl wait` en timeout pour l'Ingress Controller.** La commande d'attente est tombée en `timed out waiting for the condition` car le pod du controller téléchargeait encore son image (connexion lente). Il a suffi de relancer la commande `kubectl wait` jusqu'à ce que le pod passe en `Running`.