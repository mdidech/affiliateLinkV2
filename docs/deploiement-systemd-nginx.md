# AffiliateLink sur Ubuntu : service systemd puis Nginx

Ce guide part du déploiement déjà en place (voir [deploiement-jenkins-aws.md](deploiement-jenkins-aws.md)) :
Jenkins construit l'image, la pousse sur Docker Hub, et l'instance App fait tourner `app` + `postgres` + `grafana-lgtm` avec Docker Compose.

**On garde tout ça**, et on ajoute en deux phases :

| Phase | Objectif |
|---|---|
| **Phase 1** | L'application tourne **comme un service systemd**, sous un **utilisateur dédié**, qui démarre au boot et **redémarre tout seul** |
| **Phase 2** | **Nginx** en reverse proxy devant l'application (port 80, puis HTTPS) |

---

## Sommaire

- [Phase 1 : l'application comme service systemd](#phase-1--lapplication-comme-service-systemd)
  - [1.1 Ce qui change](#11-ce-qui-change)
  - [1.2 Les fichiers de la phase 1](#12-les-fichiers-de-la-phase-1)
  - [1.3 Créer l'utilisateur dédié](#13-créer-lutilisateur-dédié)
  - [1.4 Arrêter l'ancienne stack et déplacer les fichiers](#14-arrêter-lancienne-stack-et-déplacer-les-fichiers)
  - [1.5 Installer le service systemd](#15-installer-le-service-systemd)
  - [1.6 Pousser le nouveau Jenkinsfile et le Dockerfile](#16-pousser-le-nouveau-jenkinsfile-et-le-dockerfile)
  - [1.7 Vérifier](#17-vérifier)
  - [1.8 Commandes utiles](#18-commandes-utiles)
- [Phase 2 : Nginx en reverse proxy](#phase-2--nginx-en-reverse-proxy)
  - [2.1 Ce qui change](#21-ce-qui-change)
  - [2.2 Installer Nginx](#22-installer-nginx)
  - [2.3 Configurer le site](#23-configurer-le-site)
  - [2.4 Ne plus exposer l'application directement](#24-ne-plus-exposer-lapplication-directement)
  - [2.5 Ouvrir les bons ports dans AWS](#25-ouvrir-les-bons-ports-dans-aws)
  - [2.6 (Optionnel) HTTPS avec Let's Encrypt](#26-optionnel-https-avec-lets-encrypt)
- [Dépannage](#dépannage)

---

# Phase 1 : l'application comme service systemd

## 1.1 Ce qui change

```
AVANT                                         APRÈS (phase 1)
─────                                         ───────────────
~/affiliatelink  (utilisateur ubuntu)         /opt/affiliatelink  (utilisateur affiliatelink)
docker compose up -d lancé par Jenkins        service systemd "affiliatelink"
app dans le conteneur : root                  app dans le conteneur : utilisateur affiliatelink
```

- **Un service systemd** `affiliatelink` démarre et arrête la stack Docker Compose. On la gère comme n'importe quel service Linux : `systemctl start / stop / restart / status`, logs avec `journalctl`, démarrage au boot.
- **Un utilisateur dédié** `affiliatelink` sur le serveur : c'est lui qui lance la stack et qui possède les fichiers (`compose.yaml`, `.env`).
- **Dans le conteneur aussi**, l'application ne tourne plus en `root`, mais avec un utilisateur `affiliatelink` sans droits (modification du `Dockerfile`).
- **Redémarrage automatique à deux niveaux** :
  - si **un conteneur** plante (par exemple l'app), Docker le relance (`restart: unless-stopped` dans `deploy/compose.yaml`) ;
  - si **la stack entière** s'arrête, systemd la relance (`Restart=always`).
- **Jenkins** ne lance plus `docker compose` lui-même : il copie le nouveau `compose.yaml` puis fait `systemctl restart affiliatelink`.

**Ce qui ne change pas** : l'instance Jenkins, les étapes Checkout / Test / Build / Docker build & push, Docker Hub, `deploy/compose.yaml`, Postgres et Grafana en conteneurs, et **les données de la base**.

## 1.2 Les fichiers de la phase 1

> ⚠️ Ces fichiers ne sont **pas encore appliqués** dans le projet : le `Dockerfile` et le `Jenkinsfile` du repo sont toujours dans leur version de départ. Voici leur nouveau contenu, à reporter toi-même au moment de faire la phase 1 (voir [1.6](#16-pousser-le-nouveau-jenkinsfile-et-le-dockerfile) pour l'ordre).

### `Dockerfile` : l'app ne tourne plus en root dans le conteneur

Remplace tout le contenu du `Dockerfile` à la racine du projet par :

```dockerfile
FROM eclipse-temurin:17-jre

# Utilisateur dédié, sans droits root, pour exécuter l'application
RUN groupadd --system affiliatelink && useradd --system --gid affiliatelink --no-create-home affiliatelink

WORKDIR /app

COPY target/*.jar app.jar

# Dossier des logs (logging.file.name: logs/affilatelink.log), accessible en écriture par l'utilisateur
RUN mkdir logs && chown affiliatelink:affiliatelink logs

USER affiliatelink

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

| Ligne | Rôle |
|---|---|
| `groupadd` / `useradd --system` | Crée un utilisateur système `affiliatelink` dans l'image, sans dossier personnel |
| `mkdir logs && chown ...` | L'app écrit ses logs dans `logs/affilatelink.log`. Sans ce dossier à son nom, l'utilisateur n'aurait pas le droit de l'écrire |
| `USER affiliatelink` | Toutes les commandes suivantes, et surtout l'application, tournent avec cet utilisateur et non plus en `root` |

Si quelqu'un exploite une faille de l'application, il se retrouve avec un utilisateur sans droits dans le conteneur, et non `root`.

### `affiliatelink.service` : le service systemd

Ce fichier va **sur le serveur**, dans `/etc/systemd/system/affiliatelink.service` (étape [1.5](#15-installer-le-service-systemd)). Tu peux aussi en garder une copie dans le repo, par exemple `deploy/affiliatelink.service`.

```ini
[Unit]
Description=AffiliateLink (Docker Compose : app + postgres + grafana)
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target

[Service]
User=affiliatelink
Group=affiliatelink
SupplementaryGroups=docker
WorkingDirectory=/opt/affiliatelink
# Télécharge la dernière image de l'app. Le "-" : ne bloque pas le démarrage si Docker Hub est injoignable.
ExecStartPre=-/usr/bin/docker compose pull --quiet app
ExecStart=/usr/bin/docker compose up
ExecStop=/usr/bin/docker compose down
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
```

Ce fichier dit à **systemd**, le gestionnaire de services d'Ubuntu, comment démarrer, arrêter et surveiller la stack Docker (app, postgres et grafana). Une fois installé, on la gère comme n'importe quel service Linux, par exemple `nginx` ou `ssh`.

Il a trois sections : **`[Unit]`** (quoi et quand), **`[Service]`** (comment) et **`[Install]`** (au démarrage du serveur).

#### `[Unit]` : l'identité du service et ses dépendances

**`Description=...`**
Le nom lisible du service, affiché par `systemctl status affiliatelink` et dans les logs.

**`Requires=docker.service`**
Le service **a besoin** de Docker :

- quand on démarre `affiliatelink`, systemd démarre aussi Docker s'il ne tourne pas ;
- si Docker s'arrête, `affiliatelink` s'arrête aussi, puisqu'il ne peut pas fonctionner sans.

**`After=docker.service network-online.target`**
Fixe **l'ordre** de démarrage : `affiliatelink` démarre **après** Docker et après que le réseau soit vraiment prêt.

Attention, `Requires` ne fixe pas l'ordre à lui seul. Sans `After`, systemd pourrait démarrer les deux en même temps, et `docker compose` échouerait si Docker n'est pas encore prêt.

**`Wants=network-online.target`**
Demande à systemd d'attendre que le réseau soit configuré (adresse IP obtenue). C'est nécessaire pour l'étape `pull`, qui télécharge l'image depuis Docker Hub.

`Wants` est une version douce de `Requires` : si le réseau n'est pas prêt, le service démarre quand même.

#### `[Service]` : comment lancer et surveiller la stack

**`User=affiliatelink` / `Group=affiliatelink`**
Les commandes du service sont exécutées par l'**utilisateur dédié** `affiliatelink`, et non par `root` ou `ubuntu`. Les fichiers créés lui appartiennent, et il ne peut pas toucher aux fichiers des autres utilisateurs.

**`SupplementaryGroups=docker`**
Ajoute le groupe `docker` à l'utilisateur pendant l'exécution du service. Seuls `root` et les membres de ce groupe peuvent utiliser `/var/run/docker.sock`. Sans cette ligne, `docker compose` échouerait avec `permission denied ... docker.sock`.

**`WorkingDirectory=/opt/affiliatelink`**
Le dossier courant des commandes, comme si on faisait `cd /opt/affiliatelink` avant chacune. `docker compose` y trouve :

- `compose.yaml` : la description des conteneurs ;
- `.env` : les secrets (mot de passe de la base, JWT…).

**`ExecStartPre=-/usr/bin/docker compose pull --quiet app`**
Une commande exécutée **avant** chaque démarrage. Elle télécharge la dernière image `latest` de l'app depuis Docker Hub, ce qui garantit que le service démarre toujours avec la dernière version poussée par Jenkins.

- `--quiet` : n'affiche pas la barre de progression dans les logs.
- `app` : télécharge uniquement l'image de l'app, pas celles de postgres et grafana.
- **Le `-` juste après le `=`** dit à systemd : « si cette commande échoue, continue quand même ». Si Docker Hub est injoignable (pas d'Internet, panne), le service démarre avec l'image déjà présente sur le serveur. Sans le `-`, un problème réseau empêcherait l'app de démarrer.

**`ExecStart=/usr/bin/docker compose up`**
La commande principale, celle qui **fait tourner** la stack. Elle s'exécute **sans `-d`**, donc au premier plan, et c'est voulu :

- `docker compose up` reste actif tant que la stack tourne, ce qui permet à systemd de **surveiller** ce processus ;
- les logs de tous les conteneurs passent par ce processus, et systemd les enregistre. On peut donc les lire avec `journalctl -u affiliatelink`.

Avec `-d`, la commande se terminerait immédiatement. systemd croirait alors que le service s'est arrêté.

On écrit le chemin complet `/usr/bin/docker`, car systemd n'utilise pas forcément le même `PATH` que le terminal.

**`ExecStop=/usr/bin/docker compose down`**
La commande exécutée à l'**arrêt** du service (`systemctl stop` ou `restart`, arrêt du serveur). Elle arrête et supprime proprement les conteneurs et le réseau Docker de la stack.

Les **données de la base sont conservées**, car elles sont dans le volume `postgres_data`, et `down` sans `-v` ne supprime pas les volumes.

**`Restart=always`**
**Le redémarrage automatique.** Si le processus `docker compose up` s'arrête pour une raison autre qu'un `systemctl stop` (crash, erreur, processus tué), systemd le relance.

Seul un arrêt volontaire avec `systemctl stop` empêche le redémarrage.

**`RestartSec=10`**
Attend **10 secondes** avant de relancer. Sans ce délai, si le service plante immédiatement à chaque démarrage (par exemple avec un `.env` incorrect), systemd le relancerait en boucle très rapide, ce qui saturerait les logs et le CPU.

**`TimeoutStartSec=300`**
Laisse jusqu'à **5 minutes** au démarrage, à cause de `ExecStartPre` : le téléchargement d'une nouvelle image peut être long. Sans ce réglage, systemd abandonnerait après 90 secondes (valeur par défaut) et considérerait le démarrage comme un échec.

#### `[Install]` : le démarrage au boot

**`WantedBy=multi-user.target`**
`multi-user.target` est l'état « serveur démarré normalement » : réseau actif, utilisateurs pouvant se connecter. Cette ligne dit : « quand le serveur atteint cet état, démarre aussi `affiliatelink` ».

Elle ne prend effet qu'avec **`systemctl enable`**. `enable` crée un lien qui inscrit le service au démarrage, et `disable` le retire.

#### Le cycle de vie en pratique

| Situation | Ce qui se passe |
|---|---|
| `sudo systemctl start affiliatelink` | Attente de Docker et du réseau → `pull` de l'image de l'app → `docker compose up` |
| `sudo systemctl stop affiliatelink` | `docker compose down`. Pas de redémarrage automatique |
| `sudo systemctl restart affiliatelink` (fait par Jenkins à chaque déploiement) | `down` → `pull` de la nouvelle image → `up` : la nouvelle version tourne |
| Le conteneur **app** plante | Docker le relance (`restart: unless-stopped` dans `compose.yaml`). systemd ne voit rien : `compose up` continue de tourner |
| Le processus `docker compose up` s'arrête | systemd attend 10 s, puis relance tout (`Restart=always`) |
| Le serveur redémarre | Au boot, systemd démarre Docker puis `affiliatelink` (`WantedBy` + `enable`) |
| Docker Hub est en panne au démarrage | Le `pull` échoue, ce qui est ignoré grâce au `-`, et la stack démarre avec l'image existante |

> **Note de sécurité** : un membre du groupe `docker` peut piloter Docker, ce qui équivaut pratiquement à être `root` sur la machine. L'utilisateur dédié sert surtout à **séparer** l'application de ton compte `ubuntu` (fichiers, secrets, processus). La vraie barrière de sécurité est l'utilisateur **non-root dans le conteneur** (voir le `Dockerfile`).

### `Jenkinsfile` : la nouvelle étape Deploy

Dans le `Jenkinsfile`, remplace toute l'étape `stage('Deploy') { ... }` par :

```groovy
stage('Deploy') {
    steps {
        withCredentials([sshUserPrivateKey(credentialsId: 'app-server-ssh', keyFileVariable: 'SSH_KEY')]) {
            sh '''
                SSH_OPTS="-i $SSH_KEY -o StrictHostKeyChecking=no"
                scp $SSH_OPTS deploy/compose.yaml "$APP_SERVER:/tmp/compose.yaml"
                ssh $SSH_OPTS "$APP_SERVER" "sudo install -o affiliatelink -g affiliatelink -m 644 /tmp/compose.yaml /opt/affiliatelink/compose.yaml && sudo systemctl restart affiliatelink"
            '''
        }
    }
}
```

1. **`scp ... /tmp/compose.yaml`** : Jenkins se connecte toujours en `ubuntu`, qui n'a pas le droit d'écrire dans `/opt/affiliatelink`. Il dépose donc le fichier dans `/tmp`.
2. **`sudo install -o affiliatelink -g affiliatelink -m 644 ...`** : `install` copie le fichier à sa place **et** fixe en une fois son propriétaire (`affiliatelink`) et ses droits (`644` : lisible par tous, modifiable par le propriétaire).
3. **`sudo systemctl restart affiliatelink`** : systemd arrête la stack (`down`), télécharge la nouvelle image (`ExecStartPre`), puis la redémarre (`up`).

Sur EC2, l'utilisateur `ubuntu` a `sudo` sans mot de passe : ces commandes fonctionnent depuis Jenkins sans configuration supplémentaire.

> Un `restart` arrête **toute** la stack, Postgres compris, pendant quelques secondes. Pour un projet d'apprentissage, c'est acceptable.

## 1.3 Créer l'utilisateur dédié

Sur l'**instance App** :

```bash
sudo useradd --system --create-home --home-dir /opt/affiliatelink --shell /usr/sbin/nologin affiliatelink
sudo usermod -aG docker affiliatelink
```

| Option | Rôle |
|---|---|
| `--system` | Un compte de service, pas un compte humain |
| `--create-home --home-dir /opt/affiliatelink` | Crée son dossier, où iront `compose.yaml` et `.env` |
| `--shell /usr/sbin/nologin` | Personne ne peut se connecter avec ce compte |
| `usermod -aG docker` | L'ajoute au groupe `docker`, pour qu'il puisse utiliser Docker |

## 1.4 Arrêter l'ancienne stack et déplacer les fichiers

Toujours sur l'**instance App** :

```bash
# 1. Arrêter la stack lancée jusqu'ici par Jenkins (SANS -v : on garde les données)
cd ~/affiliatelink
docker compose down

# 2. Déplacer compose.yaml et .env vers le dossier de l'utilisateur dédié
sudo mv ~/affiliatelink/compose.yaml ~/affiliatelink/.env /opt/affiliatelink/

# 3. Donner les fichiers à l'utilisateur dédié et protéger les secrets
sudo chown affiliatelink:affiliatelink /opt/affiliatelink/compose.yaml /opt/affiliatelink/.env
sudo chmod 600 /opt/affiliatelink/.env

# 4. Supprimer l'ancien dossier, désormais vide
rmdir ~/affiliatelink
```

**Attention : n'utilise surtout pas `docker compose down -v`**. L'option `-v` supprime les volumes, donc **toutes les données de la base**.

**Les données sont conservées** : Docker Compose nomme le volume d'après le nom du dossier. `~/affiliatelink` et `/opt/affiliatelink` s'appellent tous les deux `affiliatelink`, donc le service retrouve le même volume `affiliatelink_postgres_data`. Vérifie-le :

```bash
docker volume ls | grep postgres_data
```

`chmod 600` sur `.env` : seul `affiliatelink` peut lire les secrets. Ton compte `ubuntu` ne peut plus le lire sans `sudo`.

**Si ton dépôt Docker Hub est privé**, connecte aussi l'utilisateur dédié à Docker Hub. Le `docker login` fait avec `ubuntu` ne compte pas pour lui :

```bash
sudo -H -u affiliatelink docker login -u ton-user-dockerhub
```

## 1.5 Installer le service systemd

Crée le fichier du service sur le serveur et colles-y le contenu de [`affiliatelink.service`](#affiliatelinkservice--le-service-systemd) (section 1.2) :

```bash
sudo nano /etc/systemd/system/affiliatelink.service
```

Puis active-le et démarre-le :

```bash
sudo systemctl daemon-reload                  # relire les fichiers de service
sudo systemctl enable --now affiliatelink     # démarrer maintenant + à chaque boot
sudo systemctl status affiliatelink           # doit afficher "active (running)"
```

> Après **toute modification** du fichier `.service`, relance `sudo systemctl daemon-reload` puis `sudo systemctl restart affiliatelink`.

## 1.6 Pousser le nouveau Jenkinsfile et le Dockerfile

Une fois le service en place sur le serveur (et **pas avant** : l'étape Deploy échouerait faute de `/opt/affiliatelink` et du service), sur ton PC :

1. Remplace le contenu du `Dockerfile` par la version de la [section 1.2](#dockerfile--lapp-ne-tourne-plus-en-root-dans-le-conteneur).
2. Dans le `Jenkinsfile`, remplace l'étape `Deploy` par la version de la [section 1.2](#jenkinsfile--la-nouvelle-étape-deploy).
3. Commit et push :

```bash
git add Dockerfile Jenkinsfile
git commit -m "deploy: run the stack as a systemd service under a dedicated user"
git push
```

Lance un build dans Jenkins (**Build Now**). L'étape **Deploy** copie le compose et fait `systemctl restart affiliatelink`. La nouvelle image, où l'app tourne en non-root, est alors utilisée.

## 1.7 Vérifier

Sur l'**instance App** :

```bash
sudo systemctl status affiliatelink                 # active (running)
docker compose -f /opt/affiliatelink/compose.yaml ps
docker exec $(docker ps -qf name=app) id            # uid=...(affiliatelink), plus root
```

L'application répond toujours sur `http://IP_APP:8080`.

**Tester le redémarrage automatique** :

```bash
# Crash de l'app : on tue Java dans le conteneur, Docker relance le conteneur
docker exec $(docker ps -qf name=app) kill 1
sleep 15 && docker ps                                # le conteneur app est revenu
# (Pas "docker kill" : Docker le considère comme un arrêt volontaire et ne relance pas)

# Arrêt de la stack : systemd la relance
sudo systemctl kill affiliatelink
sleep 20 && sudo systemctl status affiliatelink      # de nouveau active (running)

# Redémarrage du serveur : tout revient tout seul
sudo reboot
```

## 1.8 Commandes utiles

```bash
sudo systemctl status affiliatelink        # état du service
sudo journalctl -u affiliatelink -f        # logs en direct (de tous les conteneurs)
sudo systemctl restart affiliatelink       # redémarrer la stack
sudo systemctl stop affiliatelink          # arrêter la stack
sudo systemctl disable affiliatelink       # ne plus démarrer au boot

# Modifier les secrets
sudo nano /opt/affiliatelink/.env
sudo systemctl restart affiliatelink
```

---

# Phase 2 : Nginx en reverse proxy

À faire **une fois la phase 1 terminée et vérifiée**.

## 2.1 Ce qui change

```
AVANT (phase 1)                         APRÈS (phase 2)
───────────────                         ───────────────
Internet ──► :8080 app                  Internet ──► :80 / :443 Nginx ──► 127.0.0.1:8080 app
```

- **Nginx** est installé sur l'instance App (directement avec `apt`, pas en conteneur). Il reçoit les requêtes sur le port 80 (puis 443) et les transmet à l'application.
- **L'application n'est plus exposée sur Internet** : son port n'est publié que sur `127.0.0.1`, donc seul Nginx peut la joindre.
- Le service systemd de la phase 1 **ne change pas**.

Pourquoi un reverse proxy ?

- **Sécurité** : l'application n'est plus exposée directement à Internet.
- **HTTPS** : Nginx gère les certificats ; l'app reste en HTTP simple en interne.
- **URL propre** : `http://IP_APP/` au lieu de `http://IP_APP:8080`.
- **Fonctions en plus** : compression, limitation du débit, fichiers statiques, plusieurs applications sur un même serveur.

## 2.2 Installer Nginx

Sur l'**instance App** :

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl status nginx        # active (running), déjà activé au boot
```

Nginx est lui-même un service systemd.

## 2.3 Configurer le site

```bash
sudo nano /etc/nginx/sites-available/affiliatelink
```

```nginx
server {
    listen 80;
    server_name _;                 # ou ton nom de domaine

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

| Directive | Rôle |
|---|---|
| `listen 80` | Nginx écoute sur le port HTTP |
| `server_name _` | Répond pour n'importe quel nom ou IP. Remplace `_` par ton domaine si tu en as un |
| `proxy_pass http://127.0.0.1:8080` | Transmet chaque requête à l'application (le port publié par Docker) |
| `Host` | Transmet le nom de domaine demandé par le visiteur |
| `X-Real-IP` / `X-Forwarded-For` | Transmettent l'IP réelle du visiteur |
| `X-Forwarded-Proto` | Indique si le visiteur est en `http` ou `https` |

Active le site et retire le site par défaut :

```bash
sudo ln -s /etc/nginx/sites-available/affiliatelink /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t                    # vérifier la syntaxe
sudo systemctl reload nginx
```

- `sites-available` contient les configurations ; `sites-enabled` celles qui sont actives (lien symbolique).
- On retire `default`, qui affiche la page « Welcome to nginx ».
- `nginx -t` vérifie la configuration **avant** de la charger. En cas d'erreur, Nginx garde l'ancienne.

Teste depuis le serveur :

```bash
curl -i http://localhost/
```

## 2.4 Ne plus exposer l'application directement

Deux modifications à faire toi-même dans `deploy/compose.yaml`, service `app` (**sur ton PC**, dans le repo) :

```yaml
  app:
    image: ${DOCKERHUB_USER}/affiliatelink:latest
    env_file: .env
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB}
      MANAGEMENT_OTLP_METRICS_EXPORT_URL: http://grafana-lgtm:4318/v1/metrics
      MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT: http://grafana-lgtm:4318/v1/traces
      MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT: http://grafana-lgtm:4318/v1/logs
      SERVER_FORWARD_HEADERS_STRATEGY: native     # ← ajouté
    ports:
      - "127.0.0.1:8080:8080"                     # ← modifié (était "8080:8080")
```

- **`"127.0.0.1:8080:8080"`** : Docker ne publie plus le port de l'app que sur l'interface locale du serveur. Nginx, qui est sur le même serveur, peut la joindre ; Internet, non. Attention : Docker **contourne** le pare-feu `ufw` d'Ubuntu, donc le `127.0.0.1:` est la vraie protection, plus encore que le Security Group.
- **`SERVER_FORWARD_HEADERS_STRATEGY: native`** : derrière Nginx, toutes les requêtes arrivent du proxy. L'application hache l'IP des clics (`IP_HASH_SECRET`) : sans ce réglage, **tous les clics auraient la même IP**. Avec `native`, Tomcat lit l'en-tête `X-Forwarded-For` envoyé par Nginx et retrouve la vraie IP du visiteur. Tomcat ne fait confiance à cet en-tête que s'il vient d'une adresse interne (réseau Docker, `127.0.0.1`), donc un visiteur ne peut pas falsifier son IP.

Commit et push : Jenkins redéploie avec le nouveau compose.

```bash
git add deploy/compose.yaml
git commit -m "deploy: put the app behind Nginx"
git push
```

> **Ne fais cette étape qu'après 2.2 et 2.3.** Sinon, l'application ne serait plus joignable depuis Internet, et Nginx pas encore là pour prendre le relais.

## 2.5 Ouvrir les bons ports dans AWS

Dans les **Inbound rules** de `sg-app` :

| Type | Port | Source | Action |
|---|---|---|---|
| HTTP | 80 | 0.0.0.0/0 | **Ajouter** |
| HTTPS | 443 | 0.0.0.0/0 | **Ajouter** (si HTTPS, étape 2.6) |
| Custom TCP | 8080 | — | **Supprimer** : l'app n'est plus publiée qu'en local |
| SSH | 22 | My IP + `sg-jenkins` | Garder |
| Custom TCP | 3000 | My IP | Garder (Grafana) |

L'application répond maintenant sur `http://IP_APP/`.

## 2.6 (Optionnel) HTTPS avec Let's Encrypt

Il faut un **nom de domaine** qui pointe vers l'Elastic IP de l'instance App. Un domaine gratuit comme [DuckDNS](https://www.duckdns.org) suffit.

1. Dans `/etc/nginx/sites-available/affiliatelink`, remplace `server_name _;` par `server_name ton-domaine.duckdns.org;`, puis :
   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```
2. Installe Certbot et demande le certificat :
   ```bash
   sudo apt install -y certbot python3-certbot-nginx
   sudo certbot --nginx -d ton-domaine.duckdns.org
   ```

Certbot :

- obtient un certificat gratuit auprès de Let's Encrypt ;
- modifie la configuration Nginx pour écouter en HTTPS (443) et rediriger HTTP vers HTTPS ;
- met en place le **renouvellement automatique** (les certificats durent 90 jours).

Vérifier le renouvellement :

```bash
sudo certbot renew --dry-run
```

---

# Dépannage

### Phase 1

| Symptôme | Cause probable | Solution |
|---|---|---|
| `systemctl status` affiche `failed` | Erreur au démarrage de la stack | `sudo journalctl -u affiliatelink -n 100` |
| `permission denied ... docker.sock` | L'utilisateur n'est pas dans le groupe `docker` | `sudo usermod -aG docker affiliatelink` puis `restart` |
| `no configuration file provided` | `compose.yaml` absent de `/opt/affiliatelink` | Refaire l'étape 1.4 |
| `pull access denied` | Dépôt Docker Hub privé | `sudo -H -u affiliatelink docker login` |
| La base est vide après la migration | Volume différent, ou `down -v` utilisé | `docker volume ls` : vérifier `affiliatelink_postgres_data` |
| `AccessDeniedException` sur `logs/` dans les logs de l'app | Ancienne image sans le dossier `logs` à l'utilisateur | Vérifier que le nouveau `Dockerfile` est poussé et que Jenkins a reconstruit l'image |
| Jenkins : `sudo: a terminal is required` | L'utilisateur SSH n'a pas `sudo` sans mot de passe | Utiliser `ubuntu` (EC2) dans `APP_SERVER` |
| Jenkins : `Unit affiliatelink.service not found` | Service pas encore installé sur le serveur | Faire l'étape 1.5 avant de pousser le Jenkinsfile |

### Phase 2

| Symptôme | Cause probable | Solution |
|---|---|---|
| `502 Bad Gateway` | L'app est arrêtée ou en train de démarrer | `sudo systemctl status affiliatelink`, attendre la fin du démarrage |
| Page « Welcome to nginx » | Le site `default` est encore actif | `sudo rm /etc/nginx/sites-enabled/default && sudo systemctl reload nginx` |
| `nginx -t` en erreur | Faute de syntaxe (souvent un `;` manquant) | Corriger la ligne indiquée |
| Le site ne répond pas | Port 80 fermé dans AWS | Ajouter la règle HTTP 80 dans `sg-app` |
| L'app répond encore sur `:8080` depuis Internet | Ancien compose toujours déployé | Vérifier `"127.0.0.1:8080:8080"` dans `deploy/compose.yaml` et relancer un build |
| Tous les clics ont la même IP | En-têtes de proxy non lus | Vérifier `SERVER_FORWARD_HEADERS_STRATEGY: native` et les `proxy_set_header` |

### Fichiers à retenir (instance App)

| Fichier | Contenu |
|---|---|
| `/opt/affiliatelink/compose.yaml` | La stack (copiée par Jenkins à chaque déploiement) |
| `/opt/affiliatelink/.env` | Les secrets (droits `600`, propriétaire `affiliatelink`) |
| `/etc/systemd/system/affiliatelink.service` | Le service systemd (phase 1) |
| `/etc/nginx/sites-available/affiliatelink` | La configuration du reverse proxy (phase 2) |
