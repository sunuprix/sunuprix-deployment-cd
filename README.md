# SunuPrix : déploiement continu sur Kubernetes

Dépôt du binôme **B4** (Kubernetes et CD) du projet SunuPrix : une application collaborative de suivi des prix des produits de consommation au Sénégal. Ce dépôt contient les manifests Kubernetes et le pipeline GitHub Actions qui déploie automatiquement l'application sur un cluster.

Les images Docker sont construites et publiées par les dépôts de CI (backend et frontend). Ce dépôt ne fait que **déployer**.

## Architecture

```
                    Navigateur
                        |
                        v
          Service frontend (NodePort 30080)
                        |
                 Deployment frontend  (2 réplicas, nginx, port 80)
                        |   BACKEND_URL=http://backend:8000
                        v
          Service backend (ClusterIP 8000)
                        |
                 Deployment backend   (2 réplicas, FastAPI, port 8000)
                        |   DATABASE_URL (postgresql+psycopg://...)
                        v
          Service postgres (ClusterIP 5432)
                        |
                 Deployment postgres  (1 réplica, stratégie Recreate)
                        |
                 PersistentVolumeClaim postgres-pvc (1 Gi)
```

| Composant | Image | Port | Sonde de santé |
|---|---|---|---|
| Backend | `dijachou/sunuprix-backend` | 8000 | `GET /health` |
| Frontend | `dijachou/sunuprix-frontend` | 80 | `GET /healthz` |
| Base de données | `postgres:16` | 5432 | `pg_isready` |

Choix principaux :

- **Rolling update sans indisponibilité** pour le backend et le frontend (`maxUnavailable: 0`, `maxSurge: 1`) : un nouveau pod doit être prêt avant qu'un ancien soit retiré.
- **PostgreSQL à 1 réplica avec la stratégie `Recreate`** : deux pods ne doivent jamais écrire dans le même volume.
- **Données persistantes** grâce au PVC : elles survivent à la suppression ou au redémarrage du pod.
- **Sondes de démarrage, de disponibilité et de vivacité** avec des délais d'attente explicites.
- **Configuration séparée du code** : paramètres non sensibles dans un ConfigMap, mots de passe et clé JWT dans un Secret.
- Les tables sont créées par le backend au démarrage ; un Job de seed remplit la base de démonstration.

## Structure du dépôt

```
.github/workflows/cd.yml     Pipeline de déploiement continu
k8s/
  namespace.yaml             Namespace sunuprix
  configmap.yaml             Paramètres non sensibles
  secret.yaml.example        Modèle du Secret (sans valeurs réelles)
  database-pvc.yaml          Volume persistant de PostgreSQL
  database-deployment.yaml   PostgreSQL
  database-service.yaml
  backend-deployment.yaml    Backend
  backend-service.yaml
  frontend-deployment.yaml   Frontend
  frontend-service.yaml
  jobs/seed-job.yaml         Job de données de démonstration (à lancer à la main)
```

Le Job de seed est dans un sous-dossier exprès : `kubectl apply -f k8s/` n'est pas récursif, donc il n'est pas relancé à chaque déploiement.

## Prérequis

- Docker Desktop
- `minikube` et `kubectl`
- Un compte Docker Hub accessible en lecture pour les images (publiques)

## Déploiement manuel

Une commande à la fois, depuis la racine du dépôt.

**1. Démarrer le cluster**

```
minikube start --driver=docker --cpus=2 --memory=3072
kubectl get nodes
```

**2. Créer le namespace**

```
kubectl apply -f k8s/namespace.yaml
```

**3. Créer le Secret** (jamais commité ; utiliser des valeurs alphanumériques, les caractères spéciaux cassent l'URL de connexion à la base)

```
kubectl create secret generic sunuprix-secrets -n sunuprix \
  --from-literal=POSTGRES_PASSWORD=VOTRE_MOT_DE_PASSE \
  --from-literal=JWT_SECRET=VOTRE_CLE_JWT
```

**4. Appliquer les manifests**

```
kubectl apply -f k8s/
kubectl get pods -n sunuprix -w
```

Attendre que tous les pods soient `1/1 Running`.

**5. Remplir la base de démonstration (une seule fois)**

```
kubectl apply -f k8s/jobs/seed-job.yaml
kubectl logs job/seed-demo -n sunuprix
```

Pour le relancer : `kubectl delete job seed-demo -n sunuprix` puis le réappliquer.

**6. Ouvrir l'application**

```
minikube service frontend -n sunuprix --url
```

Laisser la fenêtre ouverte et coller l'adresse affichée dans le navigateur.

Exemple de résultat attendu :

```
$ kubectl get pods -n sunuprix
NAME                        READY   STATUS      RESTARTS   AGE
backend-8669d68779-pcdv4    1/1     Running     0          56m
backend-8669d68779-tv6xj    1/1     Running     0          56m
frontend-fd6576596-srppb    1/1     Running     0          66m
frontend-fd6576596-z9zrx    1/1     Running     0          66m
postgres-74b58c8784-bswjg   1/1     Running     0          14s
seed-demo-h8mf2             0/1     Completed   0          55m
```

## CI/CD : GitHub Actions

**Pourquoi GitHub Actions ?** Un seul outil pour les trois dépôts, intégré à GitHub (aucun serveur à maintenir, contrairement à Jenkins), pipelines versionnés dans chaque dépôt, secrets chiffrés, et compatible avec un runner auto-hébergé pour déployer sur notre cluster local.

### Pipeline de déploiement continu

Le workflow `.github/workflows/cd.yml` se déclenche sur :

| Événement | Job exécuté | Où |
|---|---|---|
| Pull request | `validate` : vérifie la syntaxe YAML de tous les manifests | Serveurs GitHub |
| Push sur `main` | `deploy` | Runner auto-hébergé |
| Lancement manuel (`workflow_dispatch`) | `deploy`, avec `backend_tag` et `frontend_tag` facultatifs | Runner auto-hébergé |
| Signal `repository_dispatch` (`image-published`) envoyé par la CI | `deploy` : met à jour l'image concernée | Runner auto-hébergé |

Le job `deploy` ne s'exécute **jamais sur une pull request** : un runner auto-hébergé exécute du code sur la machine qui l'héberge, et une pull request peut venir d'un fork.

Étapes du job `deploy` :

1. Valider le signal reçu de la CI (`repository_dispatch`) : service parmi `backend` ou `frontend`, tag de 7 caractères hexadécimaux
2. Vérifier le cluster (`kubectl get nodes`)
3. Appliquer le namespace puis `k8s/` (push sur `main` ou lancement manuel sans tag)
4. Si un tag est fourni (signal ou lancement manuel), mettre à jour l'image avec `kubectl set image` : rolling update
5. Attendre le déploiement de PostgreSQL, du backend et du frontend (`kubectl rollout status`, timeout 300 s)
6. Tester la santé du backend et du frontend
7. Afficher l'état final des pods, Services et volumes

Les tests de santé s'exécutent depuis l'intérieur du cluster :

```
kubectl exec deploy/backend -n sunuprix -- python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=5).read())"
kubectl exec deploy/frontend -n sunuprix -- wget -qO- http://127.0.0.1:80/healthz
```

Réponses attendues : `{"status":"ok","service":"sunuprix-backend"}` pour le backend et `ok` pour le frontend. Si l'un des tests échoue, le workflow devient rouge.

### Liaison avec les CI

Après avoir publié une image sur Docker Hub, la CI du backend ou du frontend envoie un signal à ce dépôt :

```
POST /repos/sunuprix/sunuprix-deployment-cd/dispatches
{"event_type":"image-published","client_payload":{"service":"backend","tag":"0e3daf6"}}
```

L'authentification utilise un jeton GitHub à portée limitée (ce dépôt uniquement), stocké comme secret `DEPLOY_DISPATCH_TOKEN` dans les deux dépôts de CI. Le signal vient d'un autre dépôt : le workflow le valide strictement avant de l'utiliser.

### Lancer un déploiement avec des tags précis

Onglet **Actions**, workflow **CD - Deploiement Kubernetes**, **Run workflow**, puis renseigner `backend_tag` et/ou `frontend_tag` (les 7 premiers caractères du commit, visibles dans l'onglet Tags de chaque image sur Docker Hub). Laisser vide conserve les tags des manifests.

### Runner auto-hébergé

Le runner s'exécute sur la machine qui héberge le cluster minikube, avec le même compte Windows (c'est ce compte qui a accès au `kubeconfig`).

- Installation : Settings, Actions, Runners, New self-hosted runner, Windows.
- Étiquettes par défaut : `self-hosted`, `Windows`, `X64`.
- Lancement : `.\run.cmd` dans le dossier du runner ; la fenêtre doit rester ouverte.
- Docker Desktop et minikube doivent tourner avant de lancer un déploiement.

## Démonstrations

### Persistance des données

Les données survivent au redémarrage de la base :

```
kubectl exec -n sunuprix deploy/postgres -- psql -U sunuprix -d sunuprix -c "SELECT count(*) FROM price_records"
kubectl rollout restart deployment/postgres -n sunuprix
kubectl rollout status deployment/postgres -n sunuprix
kubectl exec -n sunuprix deploy/postgres -- psql -U sunuprix -d sunuprix -c "SELECT count(*) FROM price_records"
```

Le nombre de lignes est identique avant et après. Les pods du backend restent à `RESTARTS 0` : ils se reconnectent seuls au nouveau pod.

### Auto-réparation

```
kubectl delete pod NOM_D_UN_POD_BACKEND -n sunuprix
kubectl get pods -n sunuprix -w
```

Kubernetes remplace aussitôt le pod supprimé, et l'application continue de répondre grâce au second réplica.

### Rolling update

```
kubectl get pods -n sunuprix -w
```

Dans une autre fenêtre, lancer le workflow avec un nouveau `backend_tag` (ou exécuter `kubectl set image deployment/backend backend=dijachou/sunuprix-backend:TAG -n sunuprix`). Les pods sont remplacés un par un, sans interruption de service.

Exemple observé : passage du backend de `382fe00` à `30528f6`. Chaque nouveau pod devient `1/1 Running` avant que l'ancien passe en `Terminating` : il reste toujours au moins un backend prêt. Le retour arrière est possible avec `kubectl rollout undo deployment/backend -n sunuprix`.

## Problèmes rencontrés

**1. PostgreSQL redémarré en boucle.** Les sondes initiales étaient trop strictes pour le temps de démarrage de la base (échecs de sonde puis redémarrage du conteneur). Corrigé avec une `startupProbe`, des `timeoutSeconds` explicites, un `terminationGracePeriodSeconds` de 60 s et un `PGDATA` placé dans un sous-dossier du volume.

**2. Backend en `CrashLoopBackOff` : `password authentication failed`.** PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la première initialisation du volume : le Secret avait été recréé avec une autre valeur alors que le volume existait déjà. Un test `psql -h 127.0.0.1` répondait pourtant `1 row`, car les connexions locales de l'image sont de confiance ; seul un test via le Service (`-h postgres`) reproduisait l'erreur. Correction : recréer le Secret (valeurs alphanumériques), supprimer le Deployment `postgres` et le PVC, réappliquer les manifests, puis redémarrer le backend. Leçon : ne jamais changer le Secret sans repartir d'un volume neuf.

**3. Signal CI → CD sans effet.** Le CD attendait un événement `deploy` avec les champs `image` et `image_tag`, alors que les CI envoyaient `image-published` avec `service` et `tag` : aucun déploiement ne démarrait. Corrigé en alignant le workflow sur le format des CI.

## Limites connues

- **Base de données à un seul réplica** : pas de haute disponibilité ni de sauvegarde automatique.
- **Cluster local** : le déploiement dépend d'une machine allumée avec Docker, minikube et le runner actifs ; pas d'URL publique.
- **Photos envoyées par les utilisateurs** : écrites dans `/tmp/uploads`, un stockage éphémère perdu à chaque redémarrage du pod et non partagé entre les réplicas.
- **Secret créé à la main** sur le cluster : il n'est pas géré par le pipeline.
- **Pas de supervision** ni de journaux centralisés, seulement les sondes de santé (perspective : Prometheus et Grafana).
- **Dérive entre manifests et cluster** : après un déploiement par signal ou par tag, le cluster peut tourner avec un tag différent de celui écrit dans les manifests, car la CI ne met pas le dépôt à jour (perspective : approche GitOps).

## Sécurité

- Aucun mot de passe ni clé n'est dans le dépôt : seul `k8s/secret.yaml.example` est suivi, avec des valeurs fictives.
- Le job `deploy` ne tourne jamais sur une pull request.
- Le signal reçu de la CI est validé strictement (liste fermée de services, tag de 7 caractères hexadécimaux) et passe par des variables d'environnement, jamais directement dans une commande.
- Le jeton de liaison a une portée limitée à ce dépôt ; le jeton d'enregistrement du runner ne doit jamais être partagé ni commité.

## Liens du projet

- Backend : https://github.com/sunuprix/sunuprix-backend-ci
- Frontend : https://github.com/sunuprix/sunuprix-frontend-ci
- Déploiement : https://github.com/sunuprix/sunuprix-deployment-cd
- Image backend : https://hub.docker.com/r/dijachou/sunuprix-backend
- Image frontend : https://hub.docker.com/r/dijachou/sunuprix-frontend
- Tableau Trello : https://trello.com/b/EIsQVfoG/sunuprix-projet-devops-l3-big-data
