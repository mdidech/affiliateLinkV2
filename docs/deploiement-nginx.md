# Mettre AffiliateLink derrière Nginx (reverse proxy)

Ce guide part du déploiement déjà en place, décrit dans [deploiement-jenkins-aws.md](deploiement-jenkins-aws.md) :

- Jenkins construit l'image, la pousse sur Docker Hub, puis déploie sur l'instance App ;
- sur l'instance App, Docker Compose fait tourner `app`, `postgres` et `grafana-lgtm` depuis `~/affiliatelink`.

**On garde tout ça tel quel**, sans service systemd pour l'application, et on ajoute **Nginx** devant : il reçoit les requêtes sur le port 80 (puis 443 en HTTPS) et les transmet à l'application.

---

## Sommaire

1. [Architecture](#1-architecture)
2. [Pourquoi un reverse proxy ?](#2-pourquoi-un-reverse-proxy-)
3. [Installer Nginx](#3-installer-nginx)
4. [Configurer le site](#4-configurer-le-site)
5. [Ne plus exposer l'application directement](#5-ne-plus-exposer-lapplication-directement)
6. [Ouvrir les bons ports dans AWS](#6-ouvrir-les-bons-ports-dans-aws)
7. [HTTPS](#7-https)
   - [Option A : domaine DuckDNS + Let's Encrypt](#option-a--domaine-duckdns--lets-encrypt) (recommandé)
   - [Option B : certificat auto-signé](#option-b--certificat-auto-signé-ip-seule-sans-domaine) (IP seule)
8. [Vérifier](#8-vérifier)
9. [Commandes utiles](#9-commandes-utiles)
10. [Dépannage](#10-dépannage)

---

## 1. Architecture

```
AVANT                                    APRÈS
─────                                    ─────
Internet ──► :8080 app (conteneur)       Internet ──► :80 / :443 Nginx ──► 127.0.0.1:8080 app (conteneur)
```

```
Instance App
┌──────────────────────────────────────────────────────────────┐
│  Nginx (installé avec apt)                                   │
│    :80 / :443  ◄──────────── Internet                        │
│        │                                                     │
│        ▼ proxy_pass                                          │
│  127.0.0.1:8080                                              │
│        │                                                     │
│  Docker Compose (~/affiliatelink)                            │
│    ├── app          (port publié seulement sur 127.0.0.1)    │
│    ├── postgres     (non exposé)                             │
│    └── grafana-lgtm (:3000)                                  │
└──────────────────────────────────────────────────────────────┘
```

- **Nginx** est installé **directement sur l'instance** avec `apt`, pas dans un conteneur. Il démarre tout seul au boot.
- **L'application** continue de tourner dans son conteneur, lancé par Docker Compose. Son port n'est plus publié que sur `127.0.0.1` : seul Nginx peut la joindre.
- **Le redémarrage automatique** reste assuré par Docker : `restart: unless-stopped` relance un conteneur qui plante, et Docker relance les conteneurs au reboot du serveur.
- **Le pipeline Jenkins** ne change pas.

---

## 2. Pourquoi un reverse proxy ?

- **Sécurité** : l'application n'est plus exposée directement à Internet. Seul Nginx l'est.
- **HTTPS** : Nginx gère les certificats. L'application reste en HTTP simple en interne, sur la même machine, où le trafic ne peut pas être intercepté.
- **URL propre** : `http://IP_APP/` au lieu de `http://IP_APP:8080`.
- **Fonctions en plus** : compression, limitation du débit, taille maximale des requêtes, plusieurs applications sur un même serveur.

---

## 3. Installer Nginx

Sur l'**instance App** :

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl status nginx        # doit afficher "active (running)"
```

Nginx est installé comme un service système : il est déjà **activé au démarrage** du serveur.

À ce stade, `http://localhost/` sur le serveur affiche la page « Welcome to nginx ». L'application, elle, est toujours joignable sur `:8080` : rien n'est cassé.

---

## 4. Configurer le site

### 4.1 Créer la configuration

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
| `server { ... }` | Un « site » : la configuration d'un nom de domaine ou d'une adresse |
| `listen 80` | Nginx écoute sur le port HTTP |
| `server_name _` | Répond pour n'importe quel nom ou IP. Remplace `_` par ton domaine si tu en as un |
| `location / { ... }` | S'applique à toutes les URL (tout ce qui commence par `/`) |
| `proxy_pass http://127.0.0.1:8080` | Transmet chaque requête à l'application, via le port publié par Docker |
| `proxy_set_header Host $host` | Transmet le nom de domaine demandé par le visiteur, au lieu de `127.0.0.1` |
| `X-Real-IP` / `X-Forwarded-For` | Transmettent l'IP réelle du visiteur. Sans eux, l'application ne verrait que l'IP de Nginx |
| `X-Forwarded-Proto $scheme` | Indique si le visiteur est en `http` ou `https`. Spring peut alors générer les bonnes URL |

### 4.2 Activer le site

```bash
sudo ln -s /etc/nginx/sites-available/affiliatelink /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t                    # vérifier la syntaxe
sudo systemctl reload nginx
```

- **`sites-available`** contient toutes les configurations ; **`sites-enabled`** contient celles qui sont actives, sous forme de lien symbolique. Pour désactiver un site, il suffit de supprimer son lien.
- **On retire `default`**, le site qui affiche la page « Welcome to nginx ».
- **`nginx -t`** vérifie la configuration **avant** de la charger. En cas d'erreur, il indique le fichier et la ligne, et Nginx continue avec l'ancienne configuration.
- **`reload`** recharge la configuration sans couper les connexions en cours, contrairement à `restart`.

### 4.3 Tester depuis le serveur

```bash
curl -i http://localhost/
```

Tu dois obtenir une réponse de **l'application** (n'importe quel code HTTP, même `401` ou `404`), et non la page de Nginx. Un `502 Bad Gateway` veut dire que Nginx n'arrive pas à joindre l'application sur `127.0.0.1:8080` (voir [Dépannage](#10-dépannage)).

---

## 5. Ne plus exposer l'application directement

Nginx fonctionne, mais l'application est toujours joignable directement sur `:8080` depuis Internet, ce qui permet de contourner Nginx. On la ferme.

### 5.1 Modifier `deploy/compose.yaml`

Sur **ton PC**, dans le repo, deux modifications dans le service `app` :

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
    restart: unless-stopped
    depends_on:
      - postgres
      - grafana-lgtm
```

**`"127.0.0.1:8080:8080"`**

- Avant, `"8080:8080"` publiait le port sur **toutes** les interfaces du serveur, donc sur Internet.
- Maintenant, Docker ne le publie que sur l'interface locale `127.0.0.1`. Nginx, qui est sur le même serveur, peut joindre l'application ; Internet, non.
- C'est la **vraie protection** : Docker contourne le pare-feu `ufw` d'Ubuntu en écrivant ses propres règles réseau. Ouvrir ou fermer un port avec `ufw` n'a donc aucun effet sur un port publié par Docker.

**`SERVER_FORWARD_HEADERS_STRATEGY: native`**

- Derrière Nginx, toutes les requêtes arrivent du proxy. Sans ce réglage, l'application verrait la même IP pour tous les visiteurs.
- C'est important pour AffiliateLink : l'application hache l'IP des clics (`IP_HASH_SECRET`). Sans ce réglage, **tous les clics auraient la même IP**.
- Avec `native`, Tomcat lit l'en-tête `X-Forwarded-For` envoyé par Nginx et retrouve la vraie IP du visiteur. Spring Boot transforme automatiquement la variable `SERVER_FORWARD_HEADERS_STRATEGY` en propriété `server.forward-headers-strategy` : `application.yaml` ne change pas.
- Tomcat ne fait confiance à cet en-tête que s'il vient d'une **adresse interne** (réseau Docker, `127.0.0.1`). Un visiteur ne peut donc pas falsifier son IP en envoyant lui-même un faux `X-Forwarded-For`.

### 5.2 Déployer

```bash
git add deploy/compose.yaml
git commit -m "deploy: put the app behind Nginx"
git push
```

Lance un build dans Jenkins. L'étape **Deploy** ne change pas : elle copie le nouveau `compose.yaml` dans `~/affiliatelink` puis lance `docker compose up -d`. Compose voit que la configuration du service `app` a changé (port et variable) et **recrée uniquement ce conteneur**. Postgres et Grafana continuent de tourner.

> **Fais cette étape seulement après les sections 3 et 4.** Sinon, l'application ne serait plus joignable depuis Internet, et Nginx pas encore là pour prendre le relais.

---

## 6. Ouvrir les bons ports dans AWS

Dans les **Inbound rules** du Security Group de l'instance App (`sg-app`) :

| Type | Port | Source | Action |
|---|---|---|---|
| HTTP | 80 | 0.0.0.0/0 | **Ajouter** |
| HTTPS | 443 | 0.0.0.0/0 | **Ajouter** (si HTTPS, section 7) |
| Custom TCP | 8080 | — | **Supprimer** : l'application n'est plus publiée qu'en local |
| SSH | 22 | My IP + `sg-jenkins` | Garder |
| Custom TCP | 3000 | My IP | Garder (Grafana) |

L'application répond maintenant sur **`http://IP_APP/`**, sans `:8080`.

---

## 7. HTTPS

HTTPS chiffre le trafic entre le visiteur et Nginx : mots de passe, tokens JWT et tokens API des annonceurs ne circulent plus en clair sur Internet. Pour une vraie mise en ligne, il est **indispensable**.

Nginx s'occupe du chiffrement (« terminaison TLS ») ; l'application, elle, ne change pas et reste en HTTP sur `127.0.0.1:8080` :

```
Visiteur ──HTTPS (chiffré)──► Nginx :443 ──HTTP (local)──► app 127.0.0.1:8080
```

### 7.1 Choisir une option

Un certificat reconnu par les navigateurs (Let's Encrypt) se délivre pour un **nom de domaine**, pas pour une simple IP. Deux options :

| | **Option A : domaine DuckDNS + Let's Encrypt** (recommandé) | **Option B : certificat auto-signé** |
|---|-------------------------------------------------------------|---|
| Il faut | Un nom de domaine gratuit (DuckDNS)                         | Rien, l'IP suffit |
| URL | `https://affiliatelinkv2.duckdns.org/`                      | `https://IP_APP/` |
| Navigateur | Cadenas, aucun avertissement                                | **Avertissement** « connexion non sécurisée » |
| Trafic chiffré | Oui                                                         | Oui |
| Identité du serveur garantie | Oui                                                         | Non : le client ne peut pas vérifier qu'il parle au bon serveur |
| Renouvellement | Automatique (Certbot)                                       | Manuel (à la date choisie) |
| Usage | Mise en ligne réelle                                        | Apprentissage, tests |

> Le nom DNS public fourni par AWS (`ec2-xx-xx-xx-xx.eu-west-3.compute.amazonaws.com`) **ne fonctionne pas** avec Let's Encrypt : il refuse ces noms. Il faut un domaine à toi, d'où DuckDNS.

Dans les deux cas, ouvre d'abord le port **443** dans `sg-app` (section 6), et garde le port **80** ouvert : il sert à la redirection vers HTTPS et, pour l'option A, à la vérification de Let's Encrypt.

---

### Option A : domaine DuckDNS + Let's Encrypt

#### 7.2 Créer le domaine gratuit sur DuckDNS

1. Va sur [https://www.duckdns.org](https://www.duckdns.org) et connecte-toi (avec GitHub, Google…).
2. Dans **sub domain**, choisis un nom, par exemple `affiliatelink`, puis **add domain**. Ton domaine sera `affiliatelinkv2.duckdns.org`.
3. Dans la colonne **current ip** de ce domaine, mets l'**Elastic IP** de l'instance App, puis **update ip**.

Utilise bien l'**Elastic IP** : une IP publique ordinaire change à chaque arrêt de l'instance, et le domaine ne pointerait plus vers ton serveur.

Vérifie depuis ton PC (la propagation peut prendre une à deux minutes) :

```bash
nslookup affiliatelinkv2.duckdns.org      # doit afficher l'Elastic IP de l'instance App
```

#### 7.3 Déclarer le domaine dans Nginx

Sur l'**instance App**, dans `/etc/nginx/sites-available/affiliatelink`, remplace :

```nginx
    server_name _;
```

par :

```nginx
    server_name affiliatelinkv2.duckdns.org;
```

Puis :

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Certbot utilise cette ligne pour savoir **quel bloc `server` modifier** : elle doit contenir exactement le domaine demandé.

Vérifie que le site répond en HTTP par le domaine, depuis ton PC :

```bash
curl -i http://affiliatelinkv2.duckdns.org/api/offers
```

Si ça ne répond pas, inutile d'aller plus loin : Let's Encrypt n'y arrivera pas non plus (voir [Dépannage](#10-dépannage)).

#### 7.4 Installer Certbot et obtenir le certificat

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d affiliatelinkv2.duckdns.org
```

- `certbot` : l'outil officiel qui demande les certificats à Let's Encrypt.
- `python3-certbot-nginx` : son extension Nginx, qui modifie la configuration à ta place.

Certbot pose quelques questions :

1. **Une adresse email** : pour les alertes d'expiration si le renouvellement échoue.
2. **Les conditions d'utilisation** de Let's Encrypt : réponds `Y`.
3. **Partager ton email avec l'EFF** : facultatif, `N` convient.

Puis il :

1. **prouve que tu contrôles le domaine** : Let's Encrypt appelle `http://affiliatelinkv2.duckdns.org/.well-known/acme-challenge/...` sur le port 80, et Certbot fait répondre Nginx ;
2. **obtient le certificat** et le range dans `/etc/letsencrypt/live/affiliatelinkv2.duckdns.org/` ;
3. **modifie la configuration Nginx** : écoute en HTTPS sur 443 et redirection de HTTP vers HTTPS ;
4. **recharge Nginx**.

À la fin, il affiche `Successfully deployed certificate`.

#### 7.5 Ce que Certbot a changé dans Nginx

Affiche la configuration :

```bash
sudo cat /etc/nginx/sites-available/affiliatelink
```

Elle ressemble maintenant à ceci (les lignes ajoutées portent le commentaire `# managed by Certbot`) :

```nginx
server {
    server_name affiliatelinkv2.duckdns.org;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/affiliatelinkv2.duckdns.org/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/affiliatelinkv2.duckdns.org/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = affiliatelinkv2.duckdns.org) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name affiliatelinkv2.duckdns.org;
    return 404; # managed by Certbot
}
```

| Ligne | Rôle |
|---|---|
| `listen 443 ssl` | Le site écoute maintenant en HTTPS (port 443) au lieu de HTTP |
| `ssl_certificate .../fullchain.pem` | Le certificat public, avec la chaîne de Let's Encrypt, envoyé aux navigateurs |
| `ssl_certificate_key .../privkey.pem` | La clé privée du certificat. Elle reste sur le serveur et ne doit jamais être partagée |
| `include .../options-ssl-nginx.conf` | Réglages TLS recommandés par Certbot (versions du protocole, algorithmes de chiffrement) |
| `ssl_dhparam` | Paramètres pour l'échange de clés |
| Second bloc `server` (port 80) | Toute requête en `http://` reçoit une redirection **301** vers la même URL en `https://` |

Les `proxy_set_header` sont conservés. `X-Forwarded-Proto $scheme` vaut maintenant `https` : grâce à `SERVER_FORWARD_HEADERS_STRATEGY: native`, Spring sait que le visiteur est en HTTPS, même si Nginx lui parle en HTTP.

#### 7.6 Vérifier et tester le renouvellement

Depuis ton PC :

```bash
curl -i https://affiliatelinkv2.duckdns.org/api/offers     # répond en HTTPS
curl -I http://affiliatelinkv2.duckdns.org/api/offers      # 301 vers https://
```

Dans le navigateur, `https://affiliatelinkv2.duckdns.org/` affiche le **cadenas**, sans avertissement.

Sur l'**instance App** :

```bash
sudo certbot certificates                    # domaine, chemin et date d'expiration
sudo certbot renew --dry-run                 # simule un renouvellement
systemctl list-timers | grep certbot         # la tâche de renouvellement automatique
```

Les certificats Let's Encrypt durent **90 jours**. Une tâche planifiée (`certbot.timer`) installée avec Certbot vérifie deux fois par jour et renouvelle le certificat **30 jours avant** son expiration, puis recharge Nginx. Il n'y a rien à faire à la main.

---

### Option B : certificat auto-signé (IP seule, sans domaine)

Le trafic est chiffré, mais le certificat n'est signé par aucune autorité reconnue : navigateurs et clients HTTP affichent un **avertissement**. À réserver à l'apprentissage et aux tests.

#### 7.7 Générer le certificat

Sur l'**instance App**, remplace `IP_APP` par l'Elastic IP de l'instance :

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/affiliatelink.key \
  -out /etc/nginx/ssl/affiliatelink.crt \
  -subj "/CN=IP_APP" \
  -addext "subjectAltName=IP:IP_APP"
sudo chmod 600 /etc/nginx/ssl/affiliatelink.key
```

| Option | Rôle |
|---|---|
| `req -x509` | Crée directement un certificat (et non une demande de certificat à envoyer à une autorité) |
| `-nodes` | La clé privée n'est pas protégée par un mot de passe, sinon Nginx le demanderait à chaque démarrage |
| `-days 365` | Valable un an : il faudra le régénérer ensuite |
| `-newkey rsa:2048` | Génère en même temps une nouvelle clé RSA de 2048 bits |
| `-keyout` / `-out` | Où écrire la clé privée et le certificat |
| `-subj "/CN=IP_APP"` | Le nom du certificat, sans poser de questions |
| `-addext "subjectAltName=IP:IP_APP"` | L'adresse pour laquelle le certificat est valable. Les clients modernes vérifient ce champ, pas le `CN` |
| `chmod 600` | Seul `root` peut lire la clé privée |

#### 7.8 Configurer Nginx en HTTPS

Remplace tout le contenu de `/etc/nginx/sites-available/affiliatelink` par :

```nginx
# HTTP : redirige tout vers HTTPS
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

# HTTPS
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/affiliatelink.crt;
    ssl_certificate_key /etc/nginx/ssl/affiliatelink.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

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
| Premier bloc, `return 301 https://$host$request_uri` | Toute requête `http://` est redirigée vers la même URL en `https://` |
| `listen 443 ssl` | Écoute en HTTPS |
| `ssl_certificate` / `ssl_certificate_key` | Le certificat et sa clé privée générés à l'étape 7.7 |
| `ssl_protocols TLSv1.2 TLSv1.3` | N'accepte que les versions récentes et sûres du protocole |
| `location /` | Identique à avant : transmet à l'application |

Puis :

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### 7.9 Tester

Depuis ton PC :

```bash
curl -i  https://IP_APP/api/offers       # échoue : "SSL certificate problem: self-signed certificate"
curl -ik https://IP_APP/api/offers       # -k : ignore la vérification du certificat → répond
curl -I  http://IP_APP/api/offers        # 301 vers https://
```

- **Navigateur** : il affiche « Votre connexion n'est pas privée ». Clique sur *Paramètres avancés → Continuer vers le site*.
- **Postman** : *Settings → General* → désactive **SSL certificate verification**.

C'est normal : le certificat est auto-signé, donc personne ne peut vérifier qu'il appartient bien à ton serveur. Pour un site sans avertissement, passe à l'option A.

---

## 8. Vérifier

| Test | Résultat attendu |
|---|---|
| `http://IP_APP/` (ou `https://ton-domaine/`) dans le navigateur | L'application répond |
| `http://IP_APP:8080/` depuis ton PC | **Ne répond pas** (délai dépassé) : l'application n'est plus exposée |
| `curl -i http://127.0.0.1:8080/` sur le serveur | L'application répond (accès local) |
| `docker compose ps` dans `~/affiliatelink` | Port de `app` affiché `127.0.0.1:8080->8080/tcp` |
| `sudo systemctl status nginx` | `active (running)` |

Pour vérifier que Nginx voit bien la vraie IP du visiteur (celle qu'il transmet à l'application), regarde ses logs après une visite depuis ton navigateur :

```bash
sudo tail -n 5 /var/log/nginx/access.log      # ton IP publique en début de ligne
```

---

## 9. Commandes utiles

### Nginx (sur l'instance App)

```bash
sudo nginx -t                              # vérifier la configuration
sudo systemctl reload nginx                # recharger la configuration
sudo systemctl status nginx                # état
sudo tail -f /var/log/nginx/access.log     # requêtes reçues
sudo tail -f /var/log/nginx/error.log      # erreurs (dont les 502)
```

### Application (sur l'instance App)

```bash
cd ~/affiliatelink
docker compose ps                          # état des conteneurs
docker compose logs -f app                 # logs de l'application
docker compose restart app                 # redémarrer l'application
```

### Certificat HTTPS

```bash
sudo certbot certificates                  # certificats installés et date d'expiration
sudo certbot renew --dry-run               # tester le renouvellement
```

---

## 10. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `502 Bad Gateway` | L'application est arrêtée, en train de démarrer, ou pas publiée sur `127.0.0.1:8080` | `docker compose ps` dans `~/affiliatelink`, puis `docker compose logs app` ; vérifier le `ports:` du service `app` |
| Page « Welcome to nginx » | Le site `default` est encore actif | `sudo rm /etc/nginx/sites-enabled/default && sudo systemctl reload nginx` |
| `nginx -t` en erreur | Faute de syntaxe (souvent un `;` manquant) | Corriger la ligne indiquée |
| Le site ne répond pas du tout | Port 80 fermé dans AWS | Ajouter la règle HTTP 80 dans `sg-app` |
| L'application répond encore sur `:8080` depuis Internet | Ancien `compose.yaml` toujours déployé | Vérifier `"127.0.0.1:8080:8080"` dans `deploy/compose.yaml`, pousser, relancer un build |
| Tous les clics ont la même IP | En-têtes de proxy non lus | Vérifier `SERVER_FORWARD_HEADERS_STRATEGY: native` et les `proxy_set_header` |
| Certbot : `Challenge failed` / `Timeout during connect` | Le domaine ne pointe pas vers le serveur, ou le port 80 est fermé | `ping ton-domaine` doit donner l'Elastic IP ; ouvrir le port 80 |
| Certbot : `Could not automatically find a matching server block` | `server_name` différent du domaine demandé | Mettre exactement le domaine dans `server_name`, puis `reload` |
| Le site HTTPS ne répond pas (délai dépassé) | Port 443 fermé dans AWS | Ajouter la règle HTTPS 443 dans `sg-app` |
| `nslookup` du domaine ne donne pas l'Elastic IP | IP pas encore mise à jour sur DuckDNS | Mettre l'Elastic IP dans **current ip** sur duckdns.org, attendre 1 à 2 min |
| Certbot : `too many certificates already issued` | Limite de Let's Encrypt atteinte (trop de demandes pour le même domaine) | Attendre (la limite est hebdomadaire) ; tester avec `--dry-run` avant de redemander |
| `SSL certificate problem: self-signed certificate` (option B) | Normal avec un certificat auto-signé | `curl -k`, ou désactiver la vérification SSL dans Postman |
| `no subject alternative name matches` (option B) | Certificat généré pour une autre IP | Régénérer avec la bonne IP dans `-subj` et `subjectAltName` (étape 7.7) |
| Navigateur : boucle de redirections | La redirection HTTP → HTTPS est aussi dans le bloc HTTPS | Le `return 301` ne doit être que dans le bloc `listen 80` |
| `413 Request Entity Too Large` | Requête plus grosse que la limite de Nginx (1 Mo par défaut) | Ajouter `client_max_body_size 10M;` dans le bloc `server` |

### Fichiers à retenir (instance App)

| Fichier | Contenu |
|---|---|
| `/etc/nginx/sites-available/affiliatelink` | La configuration du reverse proxy |
| `/etc/nginx/sites-enabled/affiliatelink` | Lien qui active le site |
| `/var/log/nginx/access.log` / `error.log` | Logs de Nginx |
| `/etc/letsencrypt/live/<domaine>/` | Certificat HTTPS Let's Encrypt, géré et renouvelé par Certbot (option A) |
| `/etc/nginx/ssl/affiliatelink.crt` / `.key` | Certificat auto-signé et sa clé privée (option B) |
| `~/affiliatelink/compose.yaml` | La stack (copiée par Jenkins à chaque déploiement) |
| `~/affiliatelink/.env` | Les secrets de l'application |
