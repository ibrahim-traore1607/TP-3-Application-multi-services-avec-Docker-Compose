# TP 3 — Application multi-services avec Docker Compose


Travail pratique de la séance 4 du cours **Introduction au Cloud Computing** (Licence 3 — RIST / BDGL, UFR Mathématiques & Informatique).

| | |
| --- | --- |
| **Étudiant** | TRAORE IBRAHIM |
| **Professeur** | Dr. Bakayoko |
| **Compte rendu** | [`TP3.md`](TP3.md) |

---

## Ce que montre ce dépôt

- Décrire trois services, un réseau et deux volumes dans un fichier `docker-compose.yml`.
- Faire communiquer les services **par leur nom** (DNS interne de Docker) sur un réseau privé.
- Vérifier la **persistance** des données : `docker compose down` conserve les volumes, `down -v` les supprime.
- Séparer la **description** d'un fichier (PostgreSQL) de son **contenu** (MinIO) : *la base garde la clé, le stockage objet garde le fichier*.
- Sortir les mots de passe du fichier Compose grâce à un fichier `.env` exclu de Git.

## Architecture

```mermaid
flowchart LR
    C["Client<br/>navigateur ou curl"] -- "HTTP :5000" --> A["api<br/>Flask"]
    A -- "SQL :5432" --> D[("db<br/>PostgreSQL 17")]
    A -- "API S3 :9000" --> M[("minio<br/>stockage objet")]
    C -. "console :9001" .-> M
```

| Service | Image | Port publié | Données |
| --- | --- | --- | --- |
| `api` | construite depuis `./api` (Python 3.12, Flask) | `5000` | aucune (sans état) |
| `db` | `postgres:17` | **aucun** (réseau privé uniquement) | volume `db-data` |
| `minio` | `cgr.dev/chainguard/minio:latest` | `9001` (console web) | volume `minio-data` |

Seuls l'API (`5000`) et la console MinIO (`9001`) sont accessibles depuis la machine hôte. La base (`5432`) et l'API S3 (`9000`) restent dans le réseau privé `tp3_default`.

## Contenu du dépôt

```text
.
├── README.md              
├── TP3.md                 (commandes, réponses, questions)
├── captures/              captures des pages web (console MinIO, API)
├── docker-compose.yml     description des trois services, du réseau et des volumes
├── .gitignore             contient .env
└── api/
    ├── app.py             API Flask version 2.0
    ├── requirements.txt   flask, psycopg[binary], boto3
    └── Dockerfile         image de l'API
    
```

## Prérequis

- Docker et Docker Compose v2 (commande `docker compose`).
- Environ 1 Go d'espace disque libre pour les images (PostgreSQL, MinIO, Python).
- Si Docker tourne dans une VM VirtualBox en réseau NAT, des redirections de ports vers l'hôte : `5000 → 5000` (API) et `9001 → 9001` (console MinIO).

## Démarrage rapide

**1. Créer le fichier `.env`** (jamais versionné) à la racine du dépôt :

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=choisir_un_mot_de_passe
MINIO_ROOT_PASSWORD=choisir_un_autre_mot_de_passe
EOF
chmod 600 .env
```

**2. Lancer l'application :**

```bash
docker compose up -d --build
docker compose ps
```

Au premier lancement, la base devient *healthy* au bout d'une quinzaine de secondes, puis l'API démarre. L'API crée elle-même la table `fichiers` et le bucket `fichiers`.

**3. Vérifier :**

```bash
curl -s http://localhost:5000/sante
# {"base":"ok","stockage":"ok"}
```

Console MinIO : `http://127.0.0.1:9001` (identifiant `tp3admin`, mot de passe = `MINIO_ROOT_PASSWORD`).

> Après une recréation des conteneurs, l'API peut mettre quelques secondes à répondre : elle attend la base et le stockage (jusqu'à 30 essais, toutes les 2 s). Si `curl` n'affiche rien, relancez-le un peu plus tard.

## Utiliser l'API

| Méthode et route | Rôle |
| --- | --- |
| `GET /` | Informations sur l'API (version `2.0`) |
| `GET /sante` | Vérifie la base (`SELECT 1`) et le stockage (`head_bucket`) |
| `POST /fichiers` | Dépose un fichier (champ de formulaire `fichier`) : code `201`, ou `400` si le champ manque |
| `GET /fichiers` | Liste les fichiers déposés (lue dans PostgreSQL) |
| `GET /fichiers/<id>` | Télécharge le fichier (lu dans MinIO) ; `404` si l'identifiant n'existe pas |

Exemples :

```bash
# déposer un fichier
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers

# lister, puis relire le fichier numéro 1
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
```

Depuis **Windows (PowerShell)**, utiliser `curl.exe` (et non `curl`, qui est un alias de PowerShell) :

```powershell
curl.exe -F "fichier=@C:\chemin\vers\image.jpeg" http://127.0.0.1:5000/fichiers
```

Chaque fichier est rangé dans MinIO sous une clé unique (`<uuid>-<nom d'origine>`), pour que deux fichiers du même nom ne s'écrasent jamais.

## Commandes utiles

```bash
docker compose ps                         # état des services
docker compose logs api                   # journaux de l'API
docker network inspect tp3_default        # réseau privé et adresses IP
docker compose exec db psql -U app -d app -c "SELECT * FROM fichiers;"
```

## Arrêter et nettoyer

| Commande | Conteneurs | Réseau | Volumes (données) |
| --- | --- | --- | --- |
| `docker compose down` | supprimés | supprimé | **conservés** |
| `docker compose down -v` | supprimés | supprimé | **supprimés définitivement** |

> ⚠️ `down -v` efface la base et les fichiers : à réserver au nettoyage volontaire, jamais en production sans sauvegarde.

## Sécurité

- Les mots de passe sont lus depuis `.env`, **exclu de Git** (`.gitignore`) et protégé par `chmod 600`. Ne jamais le publier.
- La base n'est pas publiée sur la machine hôte : seul le réseau Docker y accède.
- Ce montage est conçu pour l'apprentissage. En production, on utiliserait un gestionnaire de secrets (AWS Secrets Manager, Azure Key Vault…), un serveur WSGI comme `gunicorn` à la place du serveur de développement de Flask, et des conteneurs sans droits root.

## Aller plus loin

Comme MinIO parle l'API S3, passer à Amazon S3 consiste surtout à changer l'adresse du service, la région et les clés d'accès. Le détail est expliqué dans [`TP3.md`](TP3.md), partie 3.

## Compte rendu

Le fichier [`TP3.md`](TP3.md) contient, pour chaque partie, les commandes lancées, la réponse du terminal, une lecture des résultats et les réponses aux questions du sujet.
