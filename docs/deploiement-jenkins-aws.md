# Déploiement CI/CD d'AffiliateLink avec Jenkins, Docker et AWS

Ce guide explique comment mettre en place un pipeline CI/CD qui, à chaque build :

1. récupère le code depuis GitHub ;
2. lance les tests Maven ;
3. construit le jar ;
4. construit l'image Docker et la pousse sur Docker Hub ;
5. déploie la nouvelle version sur un serveur AWS.

Jenkins et l'application tournent sur **deux instances EC2 séparées**.

> **Suite** : pour faire tourner ensuite la stack comme un **service systemd** sous un utilisateur dédié, puis derrière **Nginx**, voir [deploiement-systemd-nginx.md](deploiement-systemd-nginx.md).

---

## Sommaire

1. [Architecture](#1-architecture)
2. [Les fichiers du projet](#2-les-fichiers-du-projet)
3. [Prérequis](#3-prérequis)
4. [Créer les instances EC2](#4-créer-les-instances-ec2)
5. [Installer Docker sur les deux instances](#5-installer-docker-sur-les-deux-instances)
6. [Installer et lancer Jenkins](#6-installer-et-lancer-jenkins)
7. [Préparer l'instance de l'application](#7-préparer-linstance-de-lapplication)
8. [Autoriser Jenkins à se connecter en SSH à l'instance App](#8-autoriser-jenkins-à-se-connecter-en-ssh-à-linstance-app)
9. [Ajouter les credentials dans Jenkins](#9-ajouter-les-credentials-dans-jenkins)
10. [Configurer le Jenkinsfile et pousser le code](#10-configurer-le-jenkinsfile-et-pousser-le-code)
11. [Créer le job et lancer le pipeline](#11-créer-le-job-et-lancer-le-pipeline)
12. [Déclencher le pipeline à chaque push (webhook GitHub)](#12-déclencher-le-pipeline-à-chaque-push-webhook-github)
13. [Le Jenkinsfile expliqué](#13-le-jenkinsfile-expliqué)
14. [La commande docker run de Jenkins expliquée](#14-la-commande-docker-run-de-jenkins-expliquée)
15. [Développement local et `profiles` Docker Compose](#15-développement-local-et-profiles-docker-compose)
16. [Dépannage](#16-dépannage)
17. [Coûts AWS et bonnes pratiques](#17-coûts-aws-et-bonnes-pratiques)

---

## 1. Architecture

```
                   ┌──────────────┐
   git push ─────► │    GitHub    │
                   └──────┬───────┘
                          │ checkout (ou webhook)
                          ▼
         ┌──────────────────────────────────┐          ┌──────────────┐
         │      Instance EC2 « Jenkins »    │  push    │  Docker Hub  │
         │  tests Maven + build jar + image ├─────────►│  <user>/     │
         │  (Jenkins dans un conteneur)     │          │ affiliatelink│
         └────────────────┬─────────────────┘          └──────┬───────┘
                          │ SSH (copie compose + up)          │ pull
                          ▼                                   │
         ┌──────────────────────────────────┐                 │
         │       Instance EC2 « App »       │◄────────────────┘
         │  docker compose :                │
         │   - app       (port 8080)        │
         │   - postgres  (non exposé)       │
         │   - grafana   (port 3000)        │
         └──────────────────────────────────┘
```

Pourquoi deux instances ?

- **Isolation** : un build lourd (Maven, Testcontainers) ne ralentit pas l'application en production.
- **Sécurité** : Jenkins a accès au socket Docker et aux secrets. Il ne doit pas tourner à côté de l'app exposée sur Internet.
- **Indépendance** : on peut redémarrer, mettre à jour ou supprimer Jenkins sans toucher à l'app, et inversement.

---

## 2. Les fichiers du projet

| Fichier | Rôle |
|---|---|
| `Jenkinsfile` | Le pipeline CI/CD : checkout → test → build → image Docker → déploiement |
| `Dockerfile` | L'image de l'application : copie le jar de `target/` dans une image Java 17 |
| `jenkins/Dockerfile` | L'image de Jenkins : Jenkins officiel + client `docker` |
| `compose.yaml` | Compose de **développement local** (postgres, grafana et app optionnelle) |
| `deploy/compose.yaml` | Compose du **serveur de l'application** sur AWS (utilise l'image Docker Hub) |
| `.env` | Les secrets (base, JWT, admin…). **Jamais commité**, ignoré par `.gitignore` |

### `Dockerfile` (application)

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

L'image ne compile rien : elle copie le jar produit par Maven dans l'étape *Build* du pipeline. Une image `jre` (et non `jdk`) suffit pour exécuter un jar et elle est plus légère.

### `jenkins/Dockerfile`

```dockerfile
FROM jenkins/jenkins:lts

# Ajoute le client Docker (et buildx) pour que les pipelines puissent lancer docker build/push et Testcontainers.
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-buildx /usr/local/libexec/docker/cli-plugins/docker-buildx
```

L'image officielle `jenkins/jenkins:lts` contient Java (de quoi lancer `./mvnw`), Git et SSH, mais **pas** la commande `docker`. On la copie depuis l'image officielle `docker:cli`. Sans elle, les étapes `docker build`/`docker push` et les tests Testcontainers échoueraient.

### `deploy/compose.yaml` (serveur de l'application)

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  grafana-lgtm:
    image: grafana/otel-lgtm:latest
    ports:
      - "3000:3000"
    restart: unless-stopped

  app:
    image: ${DOCKERHUB_USER}/affiliatelink:latest
    env_file: .env
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB}
      MANAGEMENT_OTLP_METRICS_EXPORT_URL: http://grafana-lgtm:4318/v1/metrics
      MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT: http://grafana-lgtm:4318/v1/traces
      MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT: http://grafana-lgtm:4318/v1/logs
    ports:
      - "8080:8080"
    restart: unless-stopped
    depends_on:
      - postgres
      - grafana-lgtm

volumes:
  postgres_data:
```

Différences avec le `compose.yaml` local :

- **`image:` au lieu de `build:`** : le serveur n'a pas le code source. Il télécharge l'image construite par Jenkins depuis Docker Hub.
- **Pas de `profiles`** : sur le serveur, personne ne lance l'app depuis IntelliJ, donc l'app doit toujours démarrer (voir [section 15](#15-développement-local-et-profiles-docker-compose)).
- **Postgres n'a pas de `ports:`** : la base n'est joignable que par les autres conteneurs (l'app), jamais depuis Internet.
- **`restart: unless-stopped`** : les conteneurs redémarrent tout seuls après un crash ou un redémarrage de l'instance.
- **Variables `SPRING_DATASOURCE_URL` et `MANAGEMENT_...`** : dans `application.yaml`, la base et Grafana sont sur `localhost`. Dans un conteneur, `localhost` désigne le conteneur lui-même. Ces variables remplacent `localhost` par le nom des services (`postgres`, `grafana-lgtm`), que Docker Compose résout automatiquement sur son réseau interne.

---

## 3. Prérequis

- Un compte **AWS**.
- Un compte **Docker Hub** avec un **access token** : *Account Settings → Personal access tokens → Generate new token*, permission **Read & Write**. Copie-le tout de suite, il ne s'affiche qu'une fois.
- Le code sur un repo **GitHub**, avec `Jenkinsfile`, `Dockerfile`, `jenkins/` et `deploy/`.
- Si le repo est **privé** : un **Personal Access Token GitHub** (*Settings → Developer settings → Personal access tokens*), avec le droit de lire le repo.
- Vérifier avant tout `git add` que `.env` est bien dans `.gitignore`.

---

## 4. Créer les instances EC2

Toutes les étapes se font dans la console AWS, **dans la même région** (par exemple `eu-west-3` Paris) et le **même VPC** (le VPC par défaut convient).

### 4.1 Créer une paire de clés

*EC2 → Key Pairs → Create key pair* :

- Nom : `affiliatelink-key`
- Type : `ED25519`
- Format : `.pem`

Le fichier `affiliatelink-key.pem` est téléchargé. Garde-le précieusement : il sert à **toi** pour te connecter aux deux instances.

Sous Windows (Git Bash), restreins ses droits, sinon SSH le refuse :

```bash
chmod 400 affiliatelink-key.pem
```

### 4.2 Créer les Security Groups (pare-feu)

*EC2 → Security Groups → Create security group*. Crée d'abord celui de Jenkins, car celui de l'app y fait référence.

Les règles ci-dessous sont des **règles entrantes (Inbound rules)** : elles disent qui a le droit de se connecter **à** l'instance.

Les **règles sortantes (Outbound rules)** ne sont pas à modifier : laisse la règle par défaut *All traffic → 0.0.0.0/0*. Les instances en ont besoin pour aller sur Internet (GitHub, Docker Hub, Maven Central, mises à jour Ubuntu) et pour que Jenkins puisse se connecter en SSH à l'instance App.

> Un Security Group est *stateful* : quand une connexion entrante est autorisée, la réponse repart automatiquement, sans règle sortante. Et inversement, quand Jenkins ouvre une connexion SSH vers l'app, la réponse de l'app revient sans règle entrante sur `sg-jenkins`.

**`sg-jenkins`** (Inbound rules)

| Type | Port | Source | Pourquoi |
|---|---|---|---|
| SSH | 22 | My IP | Te connecter à l'instance |
| Custom TCP | 8080 | My IP | Ouvrir l'interface Jenkins |

**`sg-app`** (Inbound rules)

| Type | Port | Source | Pourquoi |
|---|---|---|---|
| SSH | 22 | My IP | Te connecter à l'instance |
| SSH | 22 | `sg-jenkins` | Jenkins déploie par SSH |
| Custom TCP | 8080 | 0.0.0.0/0 | L'application, ouverte à tous |
| Custom TCP | 3000 | My IP | Grafana, pour toi seulement |

> Mettre `sg-jenkins` comme source, au lieu d'une IP, autorise toutes les instances qui ont ce Security Group. Cela ne fonctionne qu'avec l'**IP privée** : c'est pour cela que Jenkins se connecte à l'app par son IP privée (voir [section 10](#10-configurer-le-jenkinsfile-et-pousser-le-code)).

### 4.3 Lancer l'instance Jenkins

*EC2 → Instances → Launch instances* :

- Nom : `jenkins`
- AMI : **Ubuntu Server 24.04 LTS**
- Type : **`t3.medium`** (2 vCPU, 4 Go de RAM). Maven, les tests et Testcontainers (qui lance un Postgres) ont besoin de mémoire ; avec 1 Go (`t2.micro`/`t3.micro`), le build plante ou tourne très lentement.
- Key pair : `affiliatelink-key`
- Network settings → *Select existing security group* : `sg-jenkins`
- Storage : **30 Go** (images Docker + cache Maven)

### 4.4 Lancer l'instance App

Même chose, avec :

- Nom : `app`
- Type : **`t3.medium`** (l'app + Postgres + Grafana LGTM, qui à lui seul utilise environ 1 Go). `t3.small` (2 Go) peut suffire sans Grafana.
- Security group : `sg-app`
- Storage : 20 Go

### 4.5 Associer une Elastic IP (recommandé)

L'IP publique d'une instance **change à chaque arrêt/redémarrage**. Pour garder une adresse fixe (URL de Jenkins, webhook GitHub, URL de l'app) :

*EC2 → Elastic IPs → Allocate Elastic IP address*, puis *Actions → Associate Elastic IP address* → choisir l'instance. Fais-le pour chacune des deux instances.

L'**IP privée**, elle, ne change pas tant que l'instance existe.

### 4.6 Noter les adresses

Dans *EC2 → Instances*, note pour chaque instance :

| | IP publique (Elastic IP) | IP privée |
|---|---|---|
| jenkins | `IP_JENKINS` | — |
| app | `IP_APP` | `IP_PRIVEE_APP` (ex. `172.31.x.x`) |

---

## 5. Installer Docker sur les deux instances

Connecte-toi à **chaque** instance :

```bash
ssh -i affiliatelink-key.pem ubuntu@IP_JENKINS     # puis la même chose avec IP_APP
```

Puis installe Docker :

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
exit
```

- Le script officiel `get.docker.com` installe Docker Engine et le plugin `docker compose`.
- `usermod -aG docker ubuntu` ajoute l'utilisateur `ubuntu` au groupe `docker` : il peut utiliser `docker` sans `sudo`. C'est **indispensable sur l'instance App**, car Jenkins y lance `docker compose` en tant que `ubuntu`.
- `exit` puis reconnexion : l'appartenance au groupe n'est prise en compte qu'à la connexion suivante.

Vérifie après reconnexion :

```bash
docker run --rm hello-world
docker compose version
```

---

## 6. Installer et lancer Jenkins

Sur l'**instance Jenkins** :

### 6.1 Construire l'image Jenkins

```bash
git clone https://github.com/<ton-user>/<ton-repo>.git
cd <ton-repo>/jenkins
docker build -t jenkins-docker .
```

(Repo privé : Git demande un nom d'utilisateur et, comme mot de passe, ton Personal Access Token GitHub.)

### 6.2 Lancer le conteneur Jenkins

```bash
docker run -d --name jenkins -u root -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --add-host=host.docker.internal:host-gateway \
  -e TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal \
  --restart unless-stopped jenkins-docker
```

Chaque option est expliquée en [section 14](#14-la-commande-docker-run-de-jenkins-expliquée).

### 6.3 Premier accès

1. Ouvre `http://IP_JENKINS:8080`.
2. Récupère le mot de passe initial :
   ```bash
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```
3. Choisis **Install suggested plugins**. Ils incluent Pipeline, Git, Credentials Binding (utilisé pour les secrets et la clé SSH) et JUnit.
4. Crée ton compte administrateur.
5. *Instance Configuration* : laisse `http://IP_JENKINS:8080/`.

---

## 7. Préparer l'instance de l'application

Sur l'**instance App** :

```bash
mkdir ~/affiliatelink && cd ~/affiliatelink
nano .env
```

Contenu de `.env`, avec les mêmes variables que ton `.env` local et des valeurs **de production** :

```dotenv
# Image Docker Hub utilisée par deploy/compose.yaml
DOCKERHUB_USER=ton-user-dockerhub

# Base de données
POSTGRES_DB=affiliatelink
POSTGRES_USER=affiliatelink
POSTGRES_PASSWORD=un-mot-de-passe-solide
POSTGRES_PORT=5432

# JWT (openssl rand -base64 32)
JWT_SECRET=...

# Compte administrateur initial
ADMIN_EMAIL=...
ADMIN_PASSWORD=...

# Hachage des IP de clics (openssl rand -base64 32)
IP_HASH_SECRET=...

# Mail
MAIL_HOST=...
MAIL_PORT=587
MAIL_USERNAME=...
MAIL_PASSWORD=...
APP_MAIL_FROM=...
```

Enregistre (`Ctrl+O`, `Entrée`, `Ctrl+X`), puis protège le fichier :

```bash
chmod 600 .env
```

Le fichier `compose.yaml` n'est **pas** à créer à la main : Jenkins le copie à chaque déploiement.

**Si ton dépôt Docker Hub est privé**, connecte une fois l'instance à Docker Hub, sinon `docker compose pull` sera refusé :

```bash
docker login -u ton-user-dockerhub      # mot de passe : ton access token Docker Hub
```

---

## 8. Autoriser Jenkins à se connecter en SSH à l'instance App

Jenkins a besoin de **sa propre** clé SSH pour déployer. On n'utilise pas ton fichier `.pem` personnel.

### Comment fonctionne une paire de clés SSH

Une paire de clés SSH a deux moitiés :

| Clé | Où elle doit être | Rôle |
|---|---|---|
| **Privée** (`jenkins_deploy`) | Chez **celui qui se connecte** (le client : Jenkins) | Prouver son identité. Elle est secrète et ne doit jamais circuler |
| **Publique** (`jenkins_deploy.pub`) | Sur **le serveur** auquel on se connecte (l'instance App), dans `~/.ssh/authorized_keys` | Vérifier cette preuve. Elle n'est pas secrète et peut être copiée partout |

Une analogie : la clé publique est une **serrure** que l'on installe sur la porte (l'instance App), et la clé privée est la **clé** que garde la personne qui veut entrer (Jenkins). On peut distribuer des serrures à tout le monde, mais la clé ne doit jamais quitter son propriétaire.

C'est exactement ce qu'a fait AWS avec `affiliatelink-key` :

1. AWS a généré la paire.
2. Il t'a donné la **clé privée** (`affiliatelink-key.pem`), à toi, celui qui se connecte.
3. Il a installé la **clé publique** sur les instances, dans `~/.ssh/authorized_keys`.

L'étape 8 reproduit la même chose, avec Jenkins dans le rôle du client :

```
Instance Jenkins                         Instance App
────────────────                         ────────────
ssh-keygen → jenkins_deploy (privée)     ~/.ssh/authorized_keys
             jenkins_deploy.pub ───────►   + jenkins_deploy.pub
                 (copie de la clé publique seulement)

ssh -i jenkins_deploy ubuntu@App ──────► l'App vérifie avec la clé publique ✔
```

### Pourquoi générer la clé sur Jenkins, et pas sur l'instance App ?

On peut créer une paire de clés sur n'importe quelle machine. Mais il vaut mieux la créer là où se trouve **celui qui se connecte** :

- **Générée sur Jenkins** : la clé privée naît là où elle sera utilisée et **n'est jamais transférée**. On ne copie vers l'App que la clé publique, qui n'est pas secrète.
- **Générée sur l'App** : il faudrait ensuite **transporter la clé privée** de l'App vers Jenkins (copier-coller, `scp`…), et elle resterait aussi sur l'App. C'est un secret qui circule, et une copie de trop.

### Pourquoi ne pas réutiliser `affiliatelink-key` ?

Techniquement, **ça marcherait** : la clé publique de `affiliatelink-key` est déjà installée sur l'instance App. Une clé dédiée à Jenkins sert à la **sécurité** :

1. **`affiliatelink-key` ouvre tes deux instances, en tant qu'administrateur** (avec `sudo`). Une fois collée dans Jenkins, quiconque obtient les credentials de Jenkins récupère les clés de toute ton infrastructure : quelqu'un qui devine ton mot de passe Jenkins, un plugin vulnérable, un Jenkinsfile malveillant qui affiche la clé… La clé `jenkins_deploy`, elle, n'ouvre **que** l'instance App.
2. **Tu peux la révoquer sans te bloquer toi-même.** Si Jenkins est compromis, tu supprimes la ligne `jenkins-deploy` de `~/.ssh/authorized_keys` sur l'App : Jenkins perd l'accès, toi tu le gardes. Avec `affiliatelink-key`, c'est impossible : la retirer te bloquerait aussi, et AWS ne permet pas de changer la paire de clés d'une instance déjà lancée.
3. **Ta clé personnelle reste sur ton PC.** Moins une clé est copiée à différents endroits, moins elle risque de fuir.
4. **Tu sais qui fait quoi.** Avec deux clés, les logs de connexion de l'App (`/var/log/auth.log`) distinguent tes connexions de celles de Jenkins.

Remarque : `affiliatelink-key.pem` est sur **ton PC**, pas sur l'instance Jenkins. Il faudrait de toute façon la copier dans Jenkins, donc la réutiliser ne fait presque gagner aucune étape.

> **Si tu veux quand même réutiliser `affiliatelink-key`** (acceptable pour un projet d'apprentissage, pas pour une vraie production) : saute les étapes 8.1 et 8.2. À l'étape 9.2, dans *Private Key*, colle tout le contenu de `affiliatelink-key.pem` (de `-----BEGIN` à `-----END ... KEY-----` inclus), avec `ubuntu` comme Username.

### 8.1 Générer la clé (instance Jenkins)

```bash
ssh-keygen -t ed25519 -f ~/jenkins_deploy -N "" -C "jenkins-deploy"
```

Cela crée deux fichiers :

- `~/jenkins_deploy` : la **clé privée**, qui ira dans Jenkins ;
- `~/jenkins_deploy.pub` : la **clé publique**, qui ira sur le serveur de l'app.

Affiche la clé publique et copie-la :

```bash
cat ~/jenkins_deploy.pub
```

### 8.2 Autoriser la clé (instance App)

```bash
echo "COLLE_ICI_LA_CLE_PUBLIQUE" >> ~/.ssh/authorized_keys
```

### 8.3 Tester la connexion (instance Jenkins)

```bash
ssh -i ~/jenkins_deploy ubuntu@IP_PRIVEE_APP "docker ps"
```

Si la liste des conteneurs s'affiche (même vide), la connexion SSH **et** l'accès à Docker fonctionnent.

---

## 9. Ajouter les credentials dans Jenkins

*Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials*

### 9.1 Docker Hub

| Champ | Valeur |
|---|---|
| Kind | Username with password |
| Username | ton nom d'utilisateur Docker Hub |
| Password | ton **access token** Docker Hub |
| ID | `dockerhub-credentials` |

### 9.2 Clé SSH de déploiement

| Champ | Valeur |
|---|---|
| Kind | SSH Username with private key |
| ID | `app-server-ssh` |
| Username | `ubuntu` |
| Private Key | *Enter directly* → colle le résultat de `cat ~/jenkins_deploy` (de `-----BEGIN` à `-----END ... KEY-----` inclus) |

Une fois la clé collée dans Jenkins, tu peux supprimer `~/jenkins_deploy` de l'instance.

### 9.3 GitHub (seulement si le repo est privé)

| Champ | Valeur |
|---|---|
| Kind | Username with password |
| Username | ton nom d'utilisateur GitHub |
| Password | ton Personal Access Token GitHub |
| ID | `github-credentials` |

> **Les ID doivent être écrits exactement ainsi** : le Jenkinsfile utilise `dockerhub-credentials` et `app-server-ssh`.

---

## 10. Configurer le Jenkinsfile et pousser le code

Dans le `Jenkinsfile`, remplace `IP_INSTANCE_APP` par l'**IP privée** de l'instance App :

```groovy
environment {
    IMAGE_NAME = 'affiliatelink'
    // Utilisateur et IP privée de l'instance de l'application (même VPC que Jenkins)
    APP_SERVER = 'ubuntu@172.31.x.x'
}
```

Pourquoi l'IP privée ?

- Le trafic reste à l'intérieur du réseau AWS (plus rapide et plus sûr).
- La règle `sg-jenkins` du Security Group de l'app fonctionne (voir [4.2](#42-créer-les-security-groups-pare-feu)).
- Elle ne change pas au redémarrage de l'instance.

Puis, depuis ton PC :

```bash
git status                 # vérifier que .env n'apparaît PAS
git add .
git commit -m "ci: pipeline Jenkins avec déploiement sur AWS"
git push
```

---

## 11. Créer le job et lancer le pipeline

### 11.1 Créer le job

*Jenkins → New Item* → nom `affiliatelink` → **Pipeline** → OK.

Section **Pipeline** :

| Champ | Valeur |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/<ton-user>/<ton-repo>.git` |
| Credentials | `github-credentials` si le repo est privé, sinon *none* |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

*Save*.

### 11.2 Lancer

1. **Build Now**.
2. Clique sur le build `#1` → **Console Output** pour suivre en direct.
3. Le premier build est long (plusieurs minutes) : Maven télécharge toutes les dépendances et Testcontainers télécharge l'image Postgres. Les suivants sont plus rapides.

### 11.3 Vérifier

- Dans Jenkins, les 5 étapes sont vertes : **Checkout → Test → Build → Docker build & push → Deploy**.
- L'onglet **Test Results** du build affiche les tests JUnit.
- Sur Docker Hub, l'image `<ton-user>/affiliatelink` a deux tags : le numéro du build et `latest`.
- Sur l'instance App :
  ```bash
  cd ~/affiliatelink
  docker compose ps                # les 3 conteneurs sont "running"
  docker compose logs -f app       # logs de démarrage Spring Boot
  ```
- L'application répond sur `http://IP_APP:8080` et Grafana sur `http://IP_APP:3000`.

---

## 12. Déclencher le pipeline à chaque push (webhook GitHub)

Sans webhook, il faut cliquer sur *Build Now* à chaque fois. Pour lancer le pipeline automatiquement à chaque `git push` :

1. **Dans le job Jenkins** : *Configure → Triggers* → coche **GitHub hook trigger for GITScm polling** → *Save*.
2. **Sur GitHub** : *repo → Settings → Webhooks → Add webhook* :
   - Payload URL : `http://IP_JENKINS:8080/github-webhook/` (le `/` final est obligatoire)
   - Content type : `application/json`
   - Événement : *Just the push event*
3. **Dans `sg-jenkins`** : GitHub doit pouvoir joindre le port 8080. Ajoute les plages d'IP des webhooks GitHub (liste `hooks` sur https://api.github.com/meta), ou, plus simple mais moins restrictif, ouvre 8080 à `0.0.0.0/0`. Jenkins reste protégé par son login.

Dans *Settings → Webhooks*, une coche verte indique que GitHub a bien joint Jenkins.

---

## 13. Le Jenkinsfile expliqué

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'affiliatelink'
        // Utilisateur et IP privée de l'instance de l'application (même VPC que Jenkins)
        APP_SERVER = 'ubuntu@IP_INSTANCE_APP'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw -B clean test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build') {
            steps {
                sh './mvnw -B package -DskipTests'
            }
        }

        stage('Docker build & push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t "$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER" -t "$DOCKER_USER/$IMAGE_NAME:latest" .
                        docker push "$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER"
                        docker push "$DOCKER_USER/$IMAGE_NAME:latest"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'app-server-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        SSH_OPTS="-i $SSH_KEY -o StrictHostKeyChecking=no"
                        ssh $SSH_OPTS "$APP_SERVER" "mkdir -p ~/affiliatelink"
                        scp $SSH_OPTS deploy/compose.yaml "$APP_SERVER:~/affiliatelink/compose.yaml"
                        ssh $SSH_OPTS "$APP_SERVER" "cd ~/affiliatelink && docker compose pull app && docker compose up -d"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
```

### En-tête

- **`agent any`** : le pipeline s'exécute sur n'importe quel exécuteur disponible, ici le Jenkins lui-même.
- **`environment`** : variables disponibles dans toutes les étapes. `IMAGE_NAME` est le nom de l'image Docker ; `APP_SERVER` est l'adresse SSH du serveur de l'app.

### Étape `Checkout`

**`checkout scm`** récupère le code du commit qui a déclenché le build, depuis le repo et la branche configurés dans le job. Il n'y a pas besoin de répéter l'URL du repo dans le Jenkinsfile.

### Étape `Test`

- **`chmod +x mvnw`** : rend le wrapper Maven exécutable. Sous Windows, Git n'enregistre pas toujours le droit d'exécution, et sans cette ligne on obtient `Permission denied`.
- **`./mvnw -B clean test`** : `mvnw` télécharge la bonne version de Maven, donc il n'y a rien à installer dans Jenkins. `-B` (*batch mode*) désactive les couleurs et l'interactivité, ce qui donne des logs lisibles. Les tests utilisant Testcontainers démarrent un Postgres jetable via Docker.
- **`post { always { junit ... } }`** : que les tests réussissent ou échouent, Jenkins lit les rapports XML de Surefire et affiche les résultats dans l'onglet *Test Results*. Si un test échoue, le build s'arrête ici : rien n'est construit ni déployé.

### Étape `Build`

**`./mvnw -B package -DskipTests`** produit le jar dans `target/`. Les tests viennent de passer, donc `-DskipTests` évite de les relancer.

### Étape `Docker build & push`

- **`withCredentials([usernamePassword(...)])`** : récupère le credential `dockerhub-credentials` et l'expose sous `DOCKER_USER` et `DOCKER_PASS`, **uniquement** dans ce bloc. Jenkins masque ces valeurs (`****`) dans les logs.
- **`echo "$DOCKER_PASS" | docker login ... --password-stdin`** : connexion à Docker Hub. Le token passe par l'entrée standard et non en argument, pour ne pas apparaître dans la liste des processus.
- **`docker build -t ...:$BUILD_NUMBER -t ...:latest .`** : construit l'image avec le `Dockerfile` à la racine et lui donne **deux tags** :
  - `$BUILD_NUMBER` (ex. `affiliatelink:12`) : une version fixe, qui permet de revenir en arrière ;
  - `latest` : la dernière version, celle que le serveur télécharge.
- **`docker push`** : envoie les deux tags sur Docker Hub. Le dépôt est créé automatiquement au premier push (public par défaut).
- **`'''` (triples apostrophes)** : c'est le shell, et non Groovy, qui remplace `$DOCKER_PASS`. C'est la méthode recommandée par Jenkins pour ne pas exposer les secrets.

### Étape `Deploy`

- **`withCredentials([sshUserPrivateKey(credentialsId: 'app-server-ssh', keyFileVariable: 'SSH_KEY')])`** : Jenkins écrit la clé privée dans un **fichier temporaire**, met son chemin dans `SSH_KEY`, et supprime le fichier à la fin du bloc. La clé n'apparaît jamais dans le Jenkinsfile ni dans les logs.
- **`SSH_OPTS="-i $SSH_KEY -o StrictHostKeyChecking=no"`** : options communes à `ssh` et `scp`.
  - `-i $SSH_KEY` : s'authentifier avec la clé de déploiement.
  - `-o StrictHostKeyChecking=no` : à la première connexion, SSH demande normalement de confirmer l'identité du serveur (`yes/no`). Personne ne peut répondre dans un pipeline, donc on accepte automatiquement. C'est simple, mais SSH ne vérifie plus que le serveur est bien le bon. Pour plus de sécurité, on peut enregistrer l'empreinte du serveur une fois pour toutes (voir [section 17](#17-coûts-aws-et-bonnes-pratiques)).
- **`ssh ... "mkdir -p ~/affiliatelink"`** : crée le dossier sur le serveur s'il n'existe pas. Avec `-p`, la commande ne fait pas d'erreur s'il existe déjà.
- **`scp ... deploy/compose.yaml "$APP_SERVER:~/affiliatelink/compose.yaml"`** : copie le compose de déploiement du repo vers le serveur. Une modification de `deploy/compose.yaml` dans Git arrive donc automatiquement en production au build suivant.
- **`ssh ... "cd ~/affiliatelink && docker compose pull app && docker compose up -d"`** : grâce à `&&`, chaque commande ne s'exécute que si la précédente a réussi.
  1. `cd ~/affiliatelink` : se place à côté de `compose.yaml` et `.env`.
  2. `docker compose pull app` : télécharge la nouvelle image `latest` de l'app (pas celles de postgres et grafana).
  3. `docker compose up -d` : Compose compare l'état actuel avec l'état voulu. Seul le conteneur `app` a une nouvelle image, donc **seul `app` est recréé**. Postgres et Grafana continuent de tourner, et les données sont conservées dans le volume `postgres_data`.
- **Pourquoi `.env` n'est pas copié** : il contient les secrets de production. Il est posé une seule fois à la main sur le serveur et ne passe jamais par GitHub ni par Jenkins.
- **En cas d'échec** (serveur injoignable, mauvaise clé, erreur Docker), le build passe au rouge et l'ancienne version de l'app continue de tourner.

### Bloc `post`

**`docker logout || true`** : à la fin du pipeline, qu'il ait réussi ou échoué, on se déconnecte de Docker Hub pour ne pas laisser d'identifiants sur la machine Jenkins. `|| true` évite qu'un logout raté (par exemple si le login n'a jamais eu lieu) fasse échouer le build.

---

## 14. La commande docker run de Jenkins expliquée

```bash
docker run -d --name jenkins -u root -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --add-host=host.docker.internal:host-gateway \
  -e TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal \
  --restart unless-stopped jenkins-docker
```

| Option | Rôle |
|---|---|
| `-d` | Lance le conteneur en arrière-plan |
| `--name jenkins` | Nom du conteneur, pour écrire `docker logs jenkins`, `docker stop jenkins`… |
| `-u root` | Exécute Jenkins en `root` dans le conteneur, nécessaire pour accéder au socket Docker. Acceptable sur une instance dédiée à Jenkins |
| `-p 8080:8080` | Port de l'instance → port du conteneur. Jenkins est accessible sur `http://IP_JENKINS:8080` |
| `-v jenkins_home:/var/jenkins_home` | Volume où Jenkins stocke tout (jobs, plugins, comptes, credentials, historique). Le conteneur peut être supprimé et recréé sans rien perdre |
| `-v /var/run/docker.sock:/var/run/docker.sock` | Donne à Jenkins l'accès au Docker de l'instance. `docker build`, `docker push` et les conteneurs Testcontainers s'exécutent sur le Docker de l'hôte, à côté de Jenkins (« Docker-outside-of-Docker ») |
| `--add-host=host.docker.internal:host-gateway` | Sur Linux, crée le nom `host.docker.internal` qui pointe vers l'instance elle-même (sur Docker Desktop, il existe déjà) |
| `-e TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal` | Le Postgres lancé par Testcontainers tourne sur l'hôte, pas dans Jenkins. Cette variable indique aux tests de le chercher sur l'hôte et non sur `localhost` (qui serait le conteneur Jenkins) |
| `--restart unless-stopped` | Redémarre Jenkins après un crash ou un redémarrage de l'instance, sauf s'il a été arrêté volontairement |
| `jenkins-docker` | L'image construite depuis `jenkins/Dockerfile` |

> Sous **PowerShell**, le caractère de continuation de ligne est le backtick `` ` `` et non `\`. Sinon, écris la commande sur une seule ligne.

---

## 15. Développement local et `profiles` Docker Compose

En local, le `compose.yaml` à la racine contient `postgres`, `grafana-lgtm` et un service `app` avec :

```yaml
  app:
    build: .
    profiles: ["app"]
```

### Ce que fait `profiles`

Un service **sans** `profiles` démarre toujours. Un service **avec** `profiles` ne démarre que si l'un de ses profils est activé :

```bash
docker compose up -d                  # postgres + grafana-lgtm seulement
docker compose --profile app up -d    # postgres + grafana-lgtm + app
docker compose up -d app              # nommer le service active aussi son profil
```

Le nom `"app"` est une simple étiquette. Il n'a **aucun lien** avec les profils Spring (`spring.profiles.active`).

### Pourquoi il est nécessaire en local

La dépendance `spring-boot-docker-compose` du `pom.xml` fait lancer `docker compose up` automatiquement par Spring Boot quand on démarre l'app depuis IntelliJ. Sans `profiles`, cette commande démarrerait aussi le conteneur `app`, ce qui provoquerait :

- deux applications sur le port 8080, dont l'une plante ;
- un échec complet si le jar n'existe pas encore (`COPY target/*.jar` dans le `Dockerfile`) ;
- le risque de tester une ancienne version sans s'en rendre compte.

Sur le serveur AWS, `deploy/compose.yaml` n'a **pas** de `profiles` : il n'y a pas d'IntelliJ, et l'app doit toujours démarrer.

### Tester l'image de l'app en local

```bash
./mvnw package -DskipTests
docker compose --profile app up --build
```

---

## 16. Dépannage

| Symptôme dans la console Jenkins | Cause probable | Solution |
|---|---|---|
| `Couldn't find any revision to build` | Branche inexistante sur GitHub ou mauvais *Branch Specifier* | Vérifier `*/main` et que le code est poussé |
| `Authentication failed` au checkout | Repo privé sans credential GitHub | Ajouter `github-credentials` dans le job ([9.3](#93-github-seulement-si-le-repo-est-privé)) |
| `./mvnw: Permission denied` | Droit d'exécution manquant | `chmod +x mvnw` (déjà dans le Jenkinsfile) |
| `Could not find a valid Docker environment` | Testcontainers ne joint pas Docker | Vérifier le montage `docker.sock`, `--add-host` et `TESTCONTAINERS_HOST_OVERRIDE` |
| Tests très lents ou `Killed` / `OutOfMemoryError` | Instance Jenkins trop petite | Passer à `t3.medium` (4 Go) ou plus |
| `Tests run: X, Failures: Y` | Un test échoue dans le code | Onglet *Test Results* du build |
| `docker: not found` | Jenkins lancé avec l'image officielle au lieu de `jenkins-docker` | Recréer le conteneur avec `jenkins-docker` |
| `unauthorized: incorrect username or password` | Mauvais credential Docker Hub | Vérifier l'ID `dockerhub-credentials` et utiliser un access token |
| `denied: requested access to the resource is denied` | Token sans droit d'écriture | Recréer le token en **Read & Write** |
| `Permission denied (publickey)` | Clé publique absente du serveur ou mauvais utilisateur | Vérifier `~/.ssh/authorized_keys` sur l'app et le Username `ubuntu` du credential |
| `Connection timed out` (étape Deploy) | Port 22 fermé pour Jenkins, ou IP publique utilisée | Règle SSH `sg-jenkins` dans `sg-app`, et IP **privée** dans `APP_SERVER` |
| `permission denied ... docker.sock` (étape Deploy) | `ubuntu` n'est pas dans le groupe `docker` sur l'app | `sudo usermod -aG docker ubuntu` sur l'instance App |
| `pull access denied` (étape Deploy) | Dépôt Docker Hub privé | `docker login` une fois sur l'instance App |
| L'app redémarre en boucle | Variable manquante dans `.env` ou base pas prête | `docker compose logs app` sur l'instance App |

Commandes utiles sur l'**instance App** :

```bash
cd ~/affiliatelink
docker compose ps                 # état des conteneurs
docker compose logs -f app        # logs de l'application
docker compose restart app        # redémarrer l'app
```

Sur l'**instance Jenkins** :

```bash
docker logs -f jenkins            # logs de Jenkins lui-même
```

### Revenir à une version précédente (rollback)

Chaque build pousse aussi un tag numéroté. Pour revenir au build 12, sur l'instance App :

```bash
cd ~/affiliatelink
docker pull ton-user/affiliatelink:12
docker tag ton-user/affiliatelink:12 ton-user/affiliatelink:latest
docker compose up -d app
```

---

## 17. Coûts AWS et bonnes pratiques

### Coûts

- `t3.medium` **n'est pas** dans l'offre gratuite. Deux instances qui tournent en continu coûtent quelques dizaines d'euros par mois.
- **Arrête les instances** quand tu ne t'en sers pas (*Instance state → Stop*). Une instance arrêtée ne facture que son disque.
- Une **Elastic IP** est facturée. Libère-la (*Release*) si tu supprimes l'instance.
- Configure une **alerte de budget** : *Billing → Budgets → Create budget*.

### Sécurité

- Ne commite **jamais** `.env`, ni les fichiers `.pem` ou les clés SSH.
- Limite SSH (22), Jenkins (8080) et Grafana (3000) à **ton IP** dans les Security Groups.
- Utilise des **tokens** (Docker Hub, GitHub) plutôt que tes mots de passe, et révoque-les s'ils fuient.
- Mets Jenkins et ses plugins à jour régulièrement (*Manage Jenkins → Plugins → Updates*). Pour mettre Jenkins lui-même à jour, reconstruis `jenkins-docker` et recrée le conteneur : les données restent dans le volume `jenkins_home`.
- Pour supprimer `StrictHostKeyChecking=no`, enregistre une fois l'empreinte du serveur dans le conteneur Jenkins :
  ```bash
  docker exec jenkins sh -c "mkdir -p /root/.ssh && ssh-keyscan IP_PRIVEE_APP >> /root/.ssh/known_hosts"
  ```
  puis retire `-o StrictHostKeyChecking=no` du Jenkinsfile.

### Pour aller plus loin

- **HTTPS** : un reverse proxy (Nginx ou Caddy) avec un certificat Let's Encrypt devant l'app, et un nom de domaine.
- **Healthcheck** dans `deploy/compose.yaml`, pour que l'app attende que Postgres soit prêt.
- **Test de fumée** après le déploiement : une étape qui appelle `http://IP_PRIVEE_APP:8080` et fait échouer le build si l'app ne répond pas.
