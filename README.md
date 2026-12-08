# Exercice DevOps : un site, plusieurs serveurs web

| | |
|---|---|
| **Étudiante** | Mame Khady Laye Diaw |
| **Formation** | Licence 3 Génie logiciel, Institut Supérieur d'Informatique (ISI) |
| **Matière** | DevOps |
| **Enseignant** | M. Abdoulaye Ly |
| **Date** | Décembre 2026 |

## Énoncé

> Créer un site web qui affiche votre CV et vos réalisations.
> Faire de sorte que lorsqu'on lance un container qui sert du web (apache, nginx, iis ...) tournant sur différents ports on doit toujours servir le même site web, c'est-à-dire votre site personnel.
>
> *Indice : exploiter l'utilisation de l'option `-v` de docker.*

## Objectif

Créer un site personnel (CV + réalisations) et faire en sorte que **n'importe quel conteneur de serveur web** (Nginx, Apache, Caddy…), lancé sur **n'importe quel port**, serve toujours ce même site.

## Principe : le bind mount (`-v`)

Le site est stocké **une seule fois**, dans le dossier `site/` de la machine hôte.
Avec l'option `-v chemin_hote:chemin_conteneur`, Docker rend ce dossier visible à l'intérieur du conteneur, à l'endroit où le serveur cherche ses fichiers :

| Serveur | Image  | Dossier racine dans le conteneur |
|---------|--------|----------------------------------|
| Nginx   | nginx  | `/usr/share/nginx/html`          |
| Apache  | httpd  | `/usr/local/apache2/htdocs`      |
| Caddy   | caddy  | `/usr/share/caddy`               |
| IIS     | mcr.microsoft.com/windows/servercore/iis | `C:\inetpub\wwwroot` (conteneurs Windows uniquement) |

Le contenu n'est **pas copié** dans l'image : c'est le même dossier partagé. Une modification de `site/index.html` est donc visible immédiatement sur tous les ports, sans rebuild ni redémarrage.

L'option `:ro` (read-only) monte le dossier en lecture seule : le conteneur peut lire le site mais pas le modifier.

## Structure

```
cv-devops/
├── site/
│   ├── index.html
│   └── style.css
├── docker-compose.yml
└── README.md
```

## Prérequis

- Docker
- Docker Compose (inclus dans Docker Desktop, ou plugin `docker compose`)
- Ports 8081, 8082 et 8083 libres sur la machine

## Récupérer le projet

```bash
git clone https://github.com/L3-ISI/devops-cv-docker.git
cd devops-cv-docker
```

## Lancement avec `docker run`

Depuis le dossier du projet :

```bash
docker run -d --name cv-nginx  -p 8081:80 -v "$PWD/site":/usr/share/nginx/html:ro     nginx:alpine
docker run -d --name cv-apache -p 8082:80 -v "$PWD/site":/usr/local/apache2/htdocs:ro httpd:alpine
docker run -d --name cv-caddy  -p 8083:80 -v "$PWD/site":/usr/share/caddy:ro          caddy:alpine
```

On peut ajouter autant de conteneurs que voulu sur d'autres ports :

```bash
docker run -d --name cv-nginx2 -p 9000:80 -v "$PWD/site":/usr/share/nginx/html:ro nginx:alpine
```

## Lancement avec Docker Compose

```bash
docker compose up -d
```

## Vérification

- http://localhost:8081 (Nginx)
- http://localhost:8082 (Apache)
- http://localhost:8083 (Caddy)

Les trois affichent le même site. Le bas de la bannière indique le port utilisé.

En ligne de commande :

```bash
for p in 8081 8082 8083; do curl -s localhost:$p | md5sum; done
```

Les trois empreintes sont identiques : c'est bien le même fichier.

**Test du partage en direct :** modifier une ligne de `site/index.html`, puis rafraîchir les trois onglets. Le changement apparaît partout.

> `docker run` et `docker compose` sont deux façons d'obtenir le même résultat : utiliser l'une **ou** l'autre, pas les deux en même temps (voir « Erreurs courantes »).

## Erreurs courantes

**`Conflict. The container name "/cv-caddy" is already in use`**

Les conteneurs ont déjà été créés avec `docker run`, et `docker compose` essaie de recréer des conteneurs portant les mêmes noms (`container_name` dans `docker-compose.yml`). Docker refuse deux conteneurs du même nom. Supprimer les anciens, puis relancer :

```bash
docker rm -f cv-nginx cv-apache cv-caddy
docker compose up -d
```

Le dossier `site/` n'est pas touché : seuls les conteneurs sont supprimés.

**`Bind for 0.0.0.0:8081 failed: port is already allocated`**

Le port est déjà utilisé par un autre programme ou conteneur. Changer le port de gauche (côté machine) dans `-p`, par exemple `-p 9081:80`, ou dans la section `ports` du `docker-compose.yml`.

## Arrêt et nettoyage

```bash
docker rm -f cv-nginx cv-apache cv-caddy   # si lancés avec docker run
docker compose down                        # si lancés avec compose
```
