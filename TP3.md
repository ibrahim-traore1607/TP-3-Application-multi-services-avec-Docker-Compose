# Compte rendu TP 3 — Application multi-services avec Docker Compose

**Cours :** Introduction au Cloud · L3 SI RIST & BDGL  
**Étudiant :** TRAORE IBRAHIM  
**Professeur :** Dr. Bakayoko

**Livrable :** commandes lancées, réponse de chaque commande, tableau de la partie 2, réponses aux questions, captures des pages web (console MinIO, liste et image servies par l'API).

> Invite hôte : `PS C:\Users\HP>`. Invite VM : `etudiant@ubuntu-srv:~/tp3$`.  
> Nom VirtualBox de la VM : `ubuntu-s` (nom d'hôte Linux : `ubuntu-srv`). Les commandes `VBoxManage` utilisent donc `ubuntu-s`.  
> Les sorties sont copiées telles qu'affichées par le terminal ; seules les pages web sont montrées en capture d'écran.

---

## Environnement

| Élément | Valeur |
| --- | --- |
| Hôte | Windows 11, PowerShell, utilisateur `HP` |
| Hyperviseur | Oracle VirtualBox (type 2) |
| VM | `ubuntu-s` : Ubuntu Server 26.04.1 LTS, noyau 7.0.0-43-generic, disque de 11,21 Go, RAM portée à 3 Go (réglage demandé par le sujet), utilisateur `etudiant` |
| Docker | Docker Engine et Docker Compose v2 (commande `docker compose`), installés au TP 2 |
| Registres | Docker Hub (`postgres`, `python`) et Chainguard (`cgr.dev/chainguard/minio`) |
| Redirections VirtualBox | `2222 → 22` (SSH), `5000 → 5000` (règle `api`, déjà présente), `9001 → 9001` (règle `minio`) |

### Architecture réalisée

| Service | Image | Port dans le conteneur | Port publié sur la VM | Accès depuis l'hôte | Volume |
| --- | --- | --- | --- | --- | --- |
| `api` | construite depuis `./api` (`python:3.12-slim`, Flask) | 5000 | 5000 | `http://127.0.0.1:5000` | aucun |
| `db` | `postgres:17` (version 17.12) | 5432 | **aucun** (interne) | non joignable | `db-data` |
| `minio` | `cgr.dev/chainguard/minio:latest` | 9000 (API S3), 9001 (console) | 9001 (console) | `http://127.0.0.1:9001` | `minio-data` |

Les trois services partagent le réseau privé `tp3_default` créé par Compose (`172.18.0.0/16`). Ils se joignent par leur **nom** (`db`, `minio`).

---

## Partie 0 — Préparer la VM

### 0.1 Redirections de ports, démarrage et connexion

**Commandes** (hôte)

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage modifyvm ubuntu-s --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-s --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-s --type headless
ssh -p 2222 etudiant@127.0.0.1
```

**Réponse**

```text
PS C:\Users\HP> $env:Path += ";C:\Program Files\Oracle\VirtualBox"
PS C:\Users\HP> VBoxManage modifyvm ubuntu-s --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
PS C:\Users\HP> VBoxManage modifyvm ubuntu-s --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage.exe: error: A NAT rule of this name already exists
VBoxManage.exe: error: Details: code E_INVALIDARG (0x80070057), component NATEngineWrap, interface INATEngine, callee IUnknown
VBoxManage.exe: error: Context: "AddRedirect(Bstr(strName).raw(), proto, Bstr(strHostIp).raw(), RTStrToUInt16(strHostPort), Bstr(strGuestIp).raw(), RTStrToUInt16(strGuestPort))" at line 2255 of file VBoxManageModifyVM.cpp
PS C:\Users\HP> VBoxManage startvm ubuntu-s --type headless
Waiting for VM "ubuntu-s" to power on...
VM "ubuntu-s" has been successfully started.
```

Message d'accueil de la VM après connexion :

```text
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-43-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of dim. 22 nov 2026 03:42:44 UTC

  System load:           1.24
  Usage of /:            89.3% of 11.21GB
  Memory usage:          11%
  Swap usage:            0%
  Processes:             143
  IPv4 address for enp0s3: 10.0.2.15
```

**Lecture.** La première commande ne renvoie rien *(sortie attendue)* : elle ajoute VirtualBox au `PATH` de la session PowerShell. La règle `minio` est créée sans message. La règle `api` renvoie l'erreur `A NAT rule of this name already exists` : elle existe déjà depuis le TP 2, l'erreur est donc **attendue** et sans conséquence (le sujet demande de l'ignorer). La VM démarre en **headless** (sans fenêtre) et on s'y connecte en SSH par la redirection `127.0.0.1:2222`. À noter : le disque est utilisé à 89,3 %, il faudra rester attentif à l'espace libre.

### 0.2 Nettoyer, préparer le dossier et récupérer les images

**Commandes** (VM)

```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

**Réponse** (`docker rm -f $(docker ps -aq) 2>/dev/null`)

```text
0e105f72893a
7ac2edc1852a
```

**Réponse** (`docker pull postgres:17`)

```text
17: Pulling from library/postgres
6f4b89dede4d: Pull complete
b1b95bb77635: Pull complete
218b760686a5: Pull complete
a65de9b2809c: Pull complete
0fdfcc5e9fe6: Pull complete
37fb86c2a767: Pull complete
7f9a65935ff8: Pull complete
ecba499b1c43: Pull complete
432ab7f977f9: Pull complete
6c3b5f763e06: Pull complete
7a12db1559c8: Pull complete
2e0e7f86c7d2: Pull complete
268b4af7faa5: Pull complete
4ba7eac3ea56: Download complete
089da9e59929: Download complete
Digest: sha256:223efeb196329b55b3b9a13db144956411dbc18e727e59f681c3e0aede6475cf
Status: Downloaded newer image for postgres:17
docker.io/library/postgres:17
```

**Réponse** (`docker pull cgr.dev/chainguard/minio:latest`)

```text
latest: Pulling from chainguard/minio
3aa7afce854a: Pull complete
420d2f285234: Pull complete
5243dc7e3601: Pull complete
91f8d1895212: Pull complete
82add6e1adac: Pull complete
7fd2c21ddda4: Pull complete
debbaf2ab1d5: Pull complete
bfed670eaace: Pull complete
5d8c85c13171: Pull complete
f4fa1d391506: Pull complete
dd7a1a274b9d: Pull complete
Digest: sha256:e9cf6b99c226e9539ed0f14b6f00e37b07da153c7ba1f4f8709c807574b471ec
Status: Downloaded newer image for cgr.dev/chainguard/minio:latest
cgr.dev/chainguard/minio:latest
```

**Lecture.** `docker ps -aq` liste les identifiants de **tous** les conteneurs (`-a`, avec `-q` pour n'afficher que les ID) ; `docker rm -f` les supprime, même s'ils tournent : les deux conteneurs du TP 2 (`0e105f72893a`, `7ac2edc1852a`) libèrent le port 5000. `cp -r` réutilise le code de l'API du TP 2 dans `~/tp3/api`. Chaque ligne `Pull complete` est une **couche** de l'image. L'image de MinIO vient du registre `cgr.dev` (Chainguard), car l'éditeur ne publie plus d'images communautaires.

---

## Partie 1 — Décrire et lancer l'application

### 1.1 Écrire le fichier Compose

**Commandes** (VM, dossier `~/tp3`)

```bash
nano docker-compose.yml
docker compose config -q
```

Contenu du fichier `docker-compose.yml` (état final, après la partie 4) :

```yaml
services:
  api:
    build: ./api
    ports: ["5000:5000"]
    environment:
      ETUDIANT: TRAORE IBRAHIM
      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: tp3admin
      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
      S3_BUCKET: fichiers
    depends_on:
      db:
        condition: service_healthy
      minio:
        condition: service_started

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  minio:
    image: cgr.dev/chainguard/minio:latest
    user: "0:0"
    command: ["server", "/data", "--console-address", ":9001"]
    environment:
      MINIO_ROOT_USER: tp3admin
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    ports: ["9001:9001"]
    volumes:
      - minio-data:/data

volumes:
  db-data:
  minio-data:
```

**Réponse** (`docker compose config -q`) *(sortie attendue)* : aucun message, le fichier est valide.

**Lecture.** Le fichier décrit **trois services**, **deux volumes nommés** et, implicitement, un **réseau** commun.

- `api` : `build: ./api` construit l'image depuis le Dockerfile du dossier ; `ports: ["5000:5000"]` publie le port (`hôte:conteneur`) ; les variables donnent l'adresse de la base (`@db:5432`) et du stockage (`http://minio:9000`) **par le nom du service**, pas par une IP.
- `db` : PostgreSQL crée au premier démarrage l'utilisateur `app`, sa base `app` et son mot de passe ; le volume `db-data` est monté dans `/var/lib/postgresql/data` ; le `healthcheck` lance `pg_isready` toutes les 5 s.
- `minio` : `command` lance le serveur sur `/data` avec la console sur le port 9001 ; `user: "0:0"` exécute le conteneur en root pour pouvoir écrire dans le volume. Seule la **console (9001)** est publiée, l'API S3 (9000) reste interne.

### 1.2 Lancer et observer

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 5 minio
curl -s http://localhost:5000
```

**Réponse** (`docker compose up -d --build`)

```text
[+] Building 84.1s (13/13) FINISHED
 => [internal] load local bake definitions                                         0.0s
 => => reading from stdin 477B                                                     0.0s
 => [internal] load build definition from Dockerfile                               0.1s
 => => transferring dockerfile: 195B                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                8.3s
 => [auth] library/python:pull token for registry-1.docker.io                      0.0s
 => [internal] load .dockerignore                                                  0.1s
 => => transferring context: 64B                                                   0.0s
 => [1/5] FROM docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d54…            12.8s
 => => resolve docker.io/library/python:3.12-slim@sha256:5e2bdb1b0d54…             0.1s
 => => sha256:05e0eee5572e… 248B / 248B                                            0.3s
 => => sha256:2dc99d2d0a39… 12.12MB / 12.12MB                                      9.2s
 => => sha256:68bced9e0afa… 1.29MB / 1.29MB                                        6.9s
 => => extracting sha256:68bced9e0afa…                                             0.8s
 => => extracting sha256:2dc99d2d0a39…                                             3.0s
 => => extracting sha256:05e0eee5572e…                                             0.1s
 => [internal] load build context                                                  0.1s
 => => transferring context: 863B                                                  0.0s
 => [2/5] WORKDIR /app                                                             0.4s
 => [3/5] COPY requirements.txt .                                                  0.2s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt                      56.7s
 => [5/5] COPY . .                                                                 0.4s
 => exporting to image                                                             3.3s
 => => exporting layers                                                            2.1s
 => => naming to docker.io/library/tp3-api:latest                                  0.0s
 => => unpacking to docker.io/library/tp3-api:latest                               0.9s
 => resolving provenance for metadata file                                         0.0s
[+] Running 7/7
 ✔ tp3-api                Built                                                    0.0s
 ✔ Network tp3_default    Created                                                  0.2s
 ✔ Volume tp3_db-data     Created                                                  0.0s
 ✔ Volume tp3_minio-data  Created                                                  0.0s
 ✔ Container tp3-db-1     Healthy                                                 14.0s
 ✔ Container tp3-minio-1  Started                                                  2.5s
 ✔ Container tp3-api-1    Started                                                 14.7s
```

**Réponse** (`docker compose ps`)

```text
NAME          IMAGE                             COMMAND                  SERVICE   CREATED         STATUS                   PORTS
tp3-api-1     tp3-api                           "python app.py"          api       4 minutes ago   Up 3 minutes             0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp
tp3-db-1      postgres:17                       "docker-entrypoint.s…"   db        4 minutes ago   Up 4 minutes (healthy)   5432/tcp
tp3-minio-1   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   minio     4 minutes ago   Up 4 minutes             0.0.0.0:9001->9001/tcp, [::]:9001->9001/tcp
```

**Réponse** (`docker compose logs --tail 5 minio`)

```text
minio-1  |
minio-1  | API: http://172.18.0.3:9000  http://127.0.0.1:9000
minio-1  | WebUI: http://172.18.0.3:9001 http://127.0.0.1:9001
minio-1  |
minio-1  | Docs: https://docs.min.io
```

**Réponse** (`curl -s http://localhost:5000`)

```text
{"conteneur":"7f0943a01eed","message":"API fil rouge","trinome":"TRAORE IBRAHIM - KOFFI BONI - DJ ANGORAN CHRISTIAN"}
```

**Lecture.** Le build suit les cinq instructions du Dockerfile ; l'étape la plus longue est `pip install` (**56,7 s**). Compose crée ensuite le réseau, les deux volumes et démarre les conteneurs. `tp3-db-1` devient **Healthy** après 14,0 s et `tp3-api-1` démarre **en dernier** (14,7 s) : il a attendu la base, comme l'impose `depends_on`. Dans `ps`, `0.0.0.0:5000->5000/tcp` signifie « port publié sur toutes les interfaces de la VM », alors que `db` affiche seulement `5432/tcp` : le port est **exposé dans le réseau Docker mais pas publié**. Les journaux de MinIO confirment que l'API S3 écoute sur le port 9000 et la console sur 9001. À ce stade, l'API qui répond est encore celle du TP 2 (champ `trinome`).

### 1.3 Réseau et résolution des noms

**Commandes** (VM, dossier `~/tp3`)

```bash
docker network ls | grep tp3
docker network inspect tp3_default --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
docker compose exec api python -c "import socket; print(socket.gethostbyname('db'), socket.gethostbyname('minio'))"
nc -zv localhost 5432
```

**Réponse**

```text
3131b6d5ee1e   tp3_default   bridge    local

tp3-db-1 172.18.0.2/16
tp3-api-1 172.18.0.4/16
tp3-minio-1 172.18.0.3/16

172.18.0.2 172.18.0.3

nc: connect to localhost (127.0.0.1) port 5432 (tcp) failed: Connection refused
```

**Lecture.** Compose a créé le réseau `tp3_default` de type `bridge`. Les trois conteneurs y ont chacun une IP du sous-réseau `172.18.0.0/16`. Depuis l'API, le nom `db` se résout en `172.18.0.2` et `minio` en `172.18.0.3` : c'est le **DNS interne de Docker**. Le test `nc` depuis la VM échoue (`Connection refused`) : la base n'est pas joignable de l'extérieur du réseau Docker.

### 1.4 Client psql et console MinIO

**Commandes** (VM, puis navigateur de l'hôte)

```bash
docker compose exec db psql -U app -d app -c "SELECT version();"
```

Console MinIO : `http://127.0.0.1:9001` (identifiant `tp3admin`).

**Réponse** (`SELECT version();`)

```text
                                                  version
----------------------------------------------------------------------------------------------------------
 PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
(1 row)
```

**Capture — console MinIO dans le navigateur de l'hôte**

![Console MinIO : aucun bucket n'existe encore](captures/web1_console_minio.png)

**Lecture.** La requête aboutit : la base répond avec l'utilisateur `app`, ce qui confirme que `POSTGRES_USER`, `POSTGRES_PASSWORD` et `POSTGRES_DB` ont été pris en compte (PostgreSQL **17.12**). La console MinIO s'ouvre grâce à la redirection VirtualBox `9001` : l'écran invite à « Create a Bucket », car **aucun bucket n'existe encore** ; c'est l'API qui créera le bucket `fichiers` en partie 3. L'affichage dans un *pager* (`(END)`) se quitte avec `q`.

### Réponses aux questions

**Q1. Quels sont les noms des trois conteneurs ? D'où vient le préfixe** `tp3` **?**

Les conteneurs s'appellent `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Le préfixe `tp3` est le **nom du projet Compose**, qui est par défaut le **nom du dossier** contenant `docker-compose.yml` (ici `~/tp3`). On retrouve le même préfixe sur le réseau (`tp3_default`) et sur les volumes (`tp3_db-data`, `tp3_minio-data`).

**Q2. Quelles adresses IP ont les trois services sur** `tp3_default` **? À quelle adresse** `db` **se résout-il depuis l'API ?**

| Service | Adresse IP |
| --- | --- |
| `db` | `172.18.0.2` |
| `minio` | `172.18.0.3` |
| `api` | `172.18.0.4` |

Depuis l'API, `db` **se résout en** `172.18.0.2` (et `minio` en `172.18.0.3`), grâce au DNS interne de Docker qui associe chaque nom de service à l'IP de son conteneur. On écrit donc `@db:5432` et non une IP, qui peut changer à chaque recréation.

**Q3. Le port 5432 est-il joignable depuis la VM ? Pourquoi ? Est-ce un bon choix de sécurité ? Lien avec les sous-réseaux privés du cloud.**

**Non** : `nc` répond `Connection refused`. Le service `db` n'a pas de section `ports:` : le port 5432 n'est **pas publié** sur la VM, il n'existe que dans le réseau privé Docker, où seuls `api` et `minio` peuvent l'atteindre. C'est un **bon choix de sécurité** : une base de données ne doit pas être exposée, chaque port ouvert étant une surface d'attaque ; seule l'API, qui contrôle les requêtes, y accède. C'est le même principe que les **sous-réseaux privés** d'un VPC dans le cloud : la base est placée dans un sous-réseau privé sans accès direct depuis Internet, et seule la couche applicative est exposée.

**Q4. À quoi servent le healthcheck de** `db` **et la condition** `service_healthy` **? Que pourrait-il se passer sans eux ?**

Le healthcheck exécute `pg_isready` toutes les 5 s et marque `db` comme *healthy* seulement quand PostgreSQL **accepte réellement des connexions**. La condition `service_healthy` fait attendre à Compose cet état **avant de démarrer** `api`. Sans eux, l'API démarrerait dès que le conteneur `db` est lancé, alors que PostgreSQL a besoin de plusieurs secondes pour s'initialiser (ici **14 s**) : elle tenterait de se connecter trop tôt, échouerait et s'arrêterait. Le build l'illustre : `db` est *Healthy* à 14,0 s et `api` démarre à 14,7 s.

---

## Partie 2 — Vérifier la persistance

### 2.1 Créer des données, `down`, relancer

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose exec db psql -U app -d app -c "CREATE TABLE test (msg TEXT); INSERT INTO test VALUES ('bonjour TP3');"
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
docker compose down
docker compose ps -a
docker volume ls | grep tp3
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

**Réponse**

```text
CREATE TABLE
INSERT 0 1

     msg
-------------
 bonjour TP3
(1 row)

 ✔ Container tp3-api-1    Removed
 ✔ Container tp3-minio-1  Removed
 ✔ Container tp3-db-1     Removed
 ✔ Network tp3_default    Removed

NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS

local     tp3_db-data
local     tp3_minio-data

 ✔ Network tp3_default    Created
 ✔ Container tp3-minio-1  Started
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-api-1    Started

     msg
-------------
 bonjour TP3
(1 row)
```

**Lecture.** `down` supprime les conteneurs **et le réseau**, mais pas les volumes : `ps -a` est vide, `volume ls` montre encore `tp3_db-data` et `tp3_minio-data`. Après `up -d`, les conteneurs sont **neufs** mais la ligne `bonjour TP3` est retrouvée : PostgreSQL a relu ses fichiers dans le volume.

### 2.2 Où est le volume, quelle place occupe-t-il ?

**Commandes** (VM, dossier `~/tp3`)

```bash
docker volume inspect tp3_db-data --format '{{.Mountpoint}}'
sudo du -sh $(docker volume inspect tp3_db-data --format '{{.Mountpoint}}')
docker system df -v | grep tp3
```

**Réponse**

```text
/var/lib/docker/volumes/tp3_db-data/_data

[sudo: authenticate] Password:
47M     /var/lib/docker/volumes/tp3_db-data/_data

tp3-api    latest    7fa0d4645fd6   About an hour ago   198MB   87.71MB   110MB   1
e567109e342e   tp3-api                           "python app.py"          0   229kB   3 minutes ago   Up 3 minutes             tp3-api-1
eee4bba11f99   postgres:17                       "docker-entrypoint.s…"   1   20.5kB  3 minutes ago   Up 3 minutes (healthy)   tp3-db-1
260f556e7689   cgr.dev/chainguard/minio:latest   "/usr/bin/minio serv…"   1   20.5kB  3 minutes ago   Up 3 minutes             tp3-minio-1
tp3_db-data      1   48.07MB
tp3_minio-data   1   29.59kB
```

**Lecture.** Un volume est un **dossier de la VM** géré par Docker : `/var/lib/docker/volumes/tp3_db-data/_data`, qui occupe **47 Mo**. `sudo` est nécessaire car `/var/lib/docker` n'est lisible que par root. `docker system df -v` donne la taille de l'image `tp3-api` (198 Mo) et des deux volumes (≈ 48 Mo pour la base, ≈ 30 ko pour MinIO, encore vide).

### 2.3 Supprimer aussi les volumes

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose down -v
docker compose up -d
docker compose exec db psql -U app -d app -c "SELECT * FROM test;"
```

**Réponse**

```text
 ✔ Container tp3-api-1    Removed
 ✔ Container tp3-minio-1  Removed
 ✔ Container tp3-db-1     Removed
 ✔ Volume tp3_minio-data  Removed
 ✔ Volume tp3_db-data     Removed
 ✔ Network tp3_default    Removed

 ✔ Network tp3_default    Created
 ✔ Volume tp3_db-data     Created
 ✔ Volume tp3_minio-data  Created
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-minio-1  Started
 ✔ Container tp3-api-1    Started

ERROR:  relation "test" does not exist
LINE 1: SELECT * FROM test;
                      ^
```

**Lecture.** Avec `-v`, les lignes `Volume … Removed` apparaissent : les volumes sont détruits puis recréés **vides**. L'erreur `relation "test" does not exist` n'est pas un bug : PostgreSQL a initialisé une base neuve, la table a disparu avec les données.

### Réponses aux questions

**Q1. Tableau : pour** `down` **puis** `down -v`**, qu'est-il arrivé aux conteneurs, au réseau, aux volumes et à la ligne** `bonjour TP3` **?**

| Élément | `docker compose down` | `docker compose down -v` |
| --- | --- | --- |
| Conteneurs | supprimés | supprimés |
| Réseau `tp3_default` | supprimé | supprimé |
| Volumes (`tp3_db-data`, `tp3_minio-data`) | **conservés** | **supprimés** |
| Ligne `bonjour TP3` | **conservée** (relue après `up -d`) | **perdue** (`relation "test" does not exist`) |

**Q2. Où se trouvent physiquement les données de PostgreSQL ? Quel est l'équivalent cloud d'un volume attaché à un serveur ?**

Les données sont dans le volume `tp3_db-data`, soit le dossier `/var/lib/docker/volumes/tp3_db-data/_data` **sur le disque de la VM** (47 Mo), monté dans le conteneur sur `/var/lib/postgresql/data`. L'équivalent cloud est le **stockage bloc** (cours) : un disque attaché à un serveur, par exemple **Amazon EBS** ou **Azure Managed Disks**, dont le cycle de vie est indépendant de celui de la machine.

**Q3. Pourquoi ne faut-il jamais lancer** `down -v` **sur un serveur de production sans sauvegarde ?**

Parce que `down -v` **supprime les volumes de façon immédiate et irréversible**, sans demander de confirmation : toute la base et tous les fichiers stockés disparaissent, comme la table `test` ici. En production, ce sont les données des utilisateurs ; sans sauvegarde récente, elles sont définitivement perdues.

---

## Partie 3 — Brancher l'API sur la base et le stockage

### 3.1 Nouvelle version de l'API (2.0)

**Commandes** (VM, dossier `~/tp3`)

```bash
nano api/requirements.txt
nano api/app.py
```

Contenu de `api/requirements.txt` :

```text
flask>=3,<4
psycopg[binary]>=3.2,<4
boto3>=1.34,<2
```

Contenu de `api/app.py` (version 2.0)

```python
import os
import time
import uuid

import boto3
import psycopg
from botocore.exceptions import ClientError
from flask import Flask, Response, jsonify, request

DATABASE_URL = os.environ["DATABASE_URL"]
BUCKET = os.environ.get("S3_BUCKET", "fichiers")

s3 = boto3.client(
    "s3",
    endpoint_url=os.environ["S3_ENDPOINT"],
    aws_access_key_id=os.environ["S3_ACCESS_KEY"],
    aws_secret_access_key=os.environ["S3_SECRET_KEY"],
    region_name="us-east-1",
)
app = Flask(__name__)


def connexion():
    return psycopg.connect(DATABASE_URL, autocommit=True)


def initialiser():
    """Crée la table et le bucket, en attendant que la base et le stockage répondent."""
    for _ in range(30):
        try:
            with connexion() as c:
                c.execute(
                    """CREATE TABLE IF NOT EXISTS fichiers (
                        id SERIAL PRIMARY KEY,
                        nom TEXT NOT NULL,
                        cle TEXT NOT NULL,
                        taille INTEGER NOT NULL,
                        depose_le TIMESTAMP DEFAULT now())"""
                )
            try:
                s3.head_bucket(Bucket=BUCKET)
            except ClientError:
                s3.create_bucket(Bucket=BUCKET)
            print("Base et stockage prêts", flush=True)
            return
        except Exception as erreur:
            print(f"En attente des services : {erreur}", flush=True)
            time.sleep(2)
    raise RuntimeError("Base ou stockage injoignable")


@app.get("/")
def accueil():
    return jsonify(message="API fil rouge", version="2.0",
                   etudiant=os.environ.get("ETUDIANT", "inconnu"))


@app.get("/sante")
def sante():
    with connexion() as c:
        c.execute("SELECT 1")
    s3.head_bucket(Bucket=BUCKET)
    return jsonify(base="ok", stockage="ok")


@app.post("/fichiers")
def deposer():
    fichier = request.files.get("fichier")
    if fichier is None or fichier.filename == "":
        return jsonify(erreur="champ 'fichier' manquant"), 400
    donnees = fichier.read()
    cle = f"{uuid.uuid4().hex}-{fichier.filename}"
    s3.put_object(Bucket=BUCKET, Key=cle, Body=donnees,
                  ContentType=fichier.mimetype or "application/octet-stream")
    with connexion() as c:
        ligne = c.execute(
            "INSERT INTO fichiers (nom, cle, taille) VALUES (%s, %s, %s) RETURNING id",
            (fichier.filename, cle, len(donnees)),
        ).fetchone()
    return jsonify(id=ligne[0], nom=fichier.filename, cle=cle, taille=len(donnees)), 201


@app.get("/fichiers")
def lister():
    with connexion() as c:
        lignes = c.execute(
            "SELECT id, nom, cle, taille, depose_le FROM fichiers ORDER BY id"
        ).fetchall()
    return jsonify([
        {"id": l[0], "nom": l[1], "cle": l[2], "taille": l[3],
         "depose_le": l[4].isoformat()}
        for l in lignes
    ])


@app.get("/fichiers/<int:ident>")
def telecharger(ident):
    with connexion() as c:
        ligne = c.execute("SELECT cle FROM fichiers WHERE id = %s", (ident,)).fetchone()
    if ligne is None:
        return jsonify(erreur="fichier introuvable"), 404
    objet = s3.get_object(Bucket=BUCKET, Key=ligne[0])
    return Response(objet["Body"].read(), mimetype=objet["ContentType"])


initialiser()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

| Méthode et route | Rôle |
| --- | --- |
| `GET /` | Informations sur l'API (version 2.0) |
| `GET /sante` | Vérifie la base (`SELECT 1`) et le stockage (`head_bucket`) |
| `POST /fichiers` | Reçoit un fichier (champ `fichier`), l'écrit dans le bucket, enregistre sa clé en base |
| `GET /fichiers` | Liste les fichiers déposés, depuis la base |
| `GET /fichiers/<id>` | Renvoie le contenu du fichier, lu dans le bucket |

**Lecture.** `psycopg[binary]` est le pilote PostgreSQL et `boto3` le client de l'API S3 (MinIO parle le même langage qu'Amazon S3). La fonction `initialiser()` crée la table et le bucket au démarrage, en **réessayant jusqu'à 30 fois** (toutes les 2 s) si la base ou le stockage ne répondent pas encore. `host="0.0.0.0"` est indispensable dans un conteneur : sur `127.0.0.1`, le port publié ne serait pas joignable. La configuration vient uniquement de **variables d'environnement** ; l'étudiant est identifié par `ETUDIANT`, d'où le champ `etudiant` de la réponse.

### 3.2 Reconstruire l'API et vérifier

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose up -d --build api
docker compose logs api | head -n 5
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
```

**Réponse**

```text
api-1  | Base et stockage prêts
api-1  |  * Serving Flask app 'app'
api-1  |  * Debug mode: off
api-1  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
api-1  |  * Running on all addresses (0.0.0.0)

{"etudiant":"TRAORE IBRAHIM","message":"API fil rouge","version":"2.0"}
{"base":"ok","stockage":"ok"}
```

**Lecture.** `Base et stockage prêts` est le message de `initialiser()` : la table et le bucket existent. L'avertissement en rouge n'est pas une erreur : Flask signale simplement que ce serveur est celui du développement. La version **2.0** confirme que la nouvelle image est en service, et `/sante` répond `ok` pour la base **et** le stockage.

### 3.3 Déposer, lister, télécharger

**Commandes** (VM, dossier `~/tp3`)

```bash
echo "Relevé de notes fictif" > releve.txt
curl -s -F "fichier=@releve.txt" http://localhost:5000/fichiers
curl -s -F "fichier=@/etc/hostname" http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers
curl -s http://localhost:5000/fichiers/1
curl -s -F "autre=@releve.txt" http://localhost:5000/fichiers
```

**Réponse**

```text
{"cle":"24ce58f4984349f789576b00154ce014-releve.txt","id":1,"nom":"releve.txt","taille":24}
{"cle":"b1dc5aa8b51248e5b4985d60b73d9e94-hostname","id":2,"nom":"hostname","taille":11}
[{"cle":"24ce58f4984349f789576b00154ce014-releve.txt","depose_le":"2026-11-22T04:44:32.938216","id":1,"nom":"releve.txt","taille":24},{"cle":"b1dc5aa8b51248e5b4985d60b73d9e94-hostname","depose_le":"2026-11-22T04:44:43.605490","id":2,"nom":"hostname","taille":11}]
Relevé de notes fictif
{"erreur":"champ 'fichier' manquant"}
```

**Lecture.** Chaque dépôt reçoit un `id` (colonne `SERIAL`) et une **clé unique** (identifiant aléatoire + nom d'origine). La liste vient de PostgreSQL ; le contenu du fichier 1 (`Relevé de notes fictif`) est relu **dans MinIO** : l'API a lu la clé dans la base, puis l'objet dans le bucket. L'envoi sous un mauvais nom de champ (`autre`) renvoie l'erreur prévue, code **400**.

### 3.4 Vérifier côté base, puis déposer une image depuis Windows

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose exec db psql -U app -d app -c "SELECT id, nom, cle, taille FROM fichiers;"
```

**Réponse**

```text
 id |    nom     |                       cle                        | taille
----+------------+--------------------------------------------------+--------
  1 | releve.txt | 24ce58f4984349f789576b00154ce014-releve.txt      |     24
  2 | hostname   | b1dc5aa8b51248e5b4985d60b73d9e94-hostname        |     11
(2 rows)
```

**Commande** (PowerShell, hôte Windows)

```powershell
curl.exe -F "fichier=@C:\Users\$env:USERNAME\Pictures\Saved Pictures\logo_ufhb.jpeg" http://127.0.0.1:5000/fichiers
```

**Réponse.** Le fichier est enregistré avec l'`id` **3** (nom `logo_ufhb.jpeg`, **10 512 octets**), comme le montre la liste ci-dessous.

**Capture — liste des fichiers, lue dans le navigateur (**`http://localhost:5000/fichiers`**)**

![Liste JSON des trois fichiers déposés](captures/web2_liste_fichiers_api.png)

**Capture — image servie par l'API (**`http://127.0.0.1:5000/fichiers/3`**)**

![Logo de l'Université Félix Houphouët-Boigny servi depuis le bucket](captures/web3_image_servie_par_api.png)

**Lecture.** Dans PostgreSQL, on ne voit que la **description** du fichier (nom, clé, taille) ; la colonne `cle` est le nom de l'objet dans le bucket `fichiers`. L'image est déposée depuis **PowerShell** et non depuis la VM, car le logo est sur le PC : on utilise `curl.exe` (le `curl` seul de PowerShell est un alias). Lancée par erreur dans la VM, la même commande renvoie `curl.exe: command not found`. Dans le navigateur, `/fichiers` affiche les trois fichiers et `/fichiers/3` affiche le **logo de l'Université**, lu par l'API dans le bucket.

### Réponses aux questions

**Q1. Pourquoi l'API ajoute-t-elle un identifiant aléatoire (**`uuid4`**) devant le nom du fichier ? Que se passerait-il si deux étudiants déposaient chacun** `photo.jpg` **?**

Un stockage objet est un espace **plat « clé → contenu »** : la clé identifie l'objet. Si la clé était simplement `photo.jpg`, le second dépôt **écraserait silencieusement** le premier : l'un des étudiants verrait la photo de l'autre, et la base aurait deux lignes pointant vers le même objet. Le préfixe aléatoire (`24ce58f4…-releve.txt`) rend chaque clé **unique** et difficile à deviner, tandis que le nom d'origine reste conservé dans la colonne `nom`.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO pour un même fichier ? Pourquoi ne pas stocker le fichier dans la base ?**

- **PostgreSQL** contient la **description** : une ligne `(id, nom, cle, taille, depose_le)`.
- **MinIO** contient le **contenu** (les octets), sous la clé `cle`.

Stocker les fichiers dans la base serait un mauvais choix : les gros objets alourdissent la base, ralentissent les requêtes et les sauvegardes, et le stockage d'une base (disque bloc) coûte plus cher qu'un stockage objet, conçu pour de très gros volumes, durable et bon marché. Règle d'or : **la base garde la clé, le stockage objet garde le fichier**.

**Q3. Quelles lignes changer pour utiliser Amazon S3 au lieu de MinIO ? Et dans le fichier Compose ?**

Le code reste presque identique, car MinIO et S3 parlent la même API.

- **Dans** `app.py` **:** retirer `endpoint_url=os.environ["S3_ENDPOINT"]` (boto3 vise alors AWS par défaut), remplacer `region_name="us-east-1"` par la **vraie région**, fournir les clés d'accès par variables d'environnement (ou mieux, par un rôle IAM). Hors `us-east-1`, `create_bucket` demande aussi une `CreateBucketConfiguration` avec la région.
- **Dans** `docker-compose.yml` **:** supprimer le service `minio`, son volume `minio-data` et la ligne `minio` de `depends_on` ; remplacer les variables `S3_`* du service `api` par celles d'AWS ; choisir un nom de bucket unique au monde.

**Q4. L'API attend la base et le stockage au démarrage (**`initialiser`**). Pourquoi est-ce nécessaire même avec** `depends_on` **?**

`depends_on` ne garantit que **l'ordre de lancement** des conteneurs. Pour `minio`, la condition est `service_started` : le processus est lancé, mais pas forcément prêt (l'image n'a pas de shell, donc pas de healthcheck possible). Même avec `service_healthy`, la base peut redémarrer ou être indisponible plus tard. Sans la boucle de réessai (30 essais, 2 s d'écart), l'appel à `initialiser()` ferait **planter l'API** dès qu'un service tarde à répondre. Cette robustesse est aussi indispensable dans le cloud, où les services peuvent être brièvement injoignables.

---

## Partie 4 — Sortir les secrets et nettoyer

### 4.1 Créer le fichier `.env` et l'exclure de Git

**Commandes** (VM, dossier `~/tp3`)

```bash
cat > .env <<'EOF'
POSTGRES_PASSWORD=app_mdp
MINIO_ROOT_PASSWORD=tp3-secret-123
EOF
chmod 600 .env
echo ".env" >> .gitignore
```

**Réponse**

```text
> POSTGRES_PASSWORD=app_mdp
> MINIO_ROOT_PASSWORD=tp3-secret-123
> EOF
```

*(*`chmod` *et* `echo` *n'affichent rien : sortie attendue.)*

**Lecture.** Compose lit automatiquement un fichier nommé `.env` placé dans le dossier du projet. `chmod 600` réserve la lecture et l'écriture à son propriétaire ; `>> .gitignore` ajoute la ligne **sans écraser** le fichier, pour que Git ne versionne jamais `.env`. Les valeurs restent **les mêmes qu'avant** : PostgreSQL ne lit `POSTGRES_PASSWORD` qu'à la création du volume.

### 4.2 Remplacer les mots de passe par des références, vérifier et relancer

**Commandes** (VM, dossier `~/tp3`)

```bash
nano docker-compose.yml
grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml
docker compose config | grep -n 'PASSWORD\|SECRET'
docker compose up -d && curl -s http://localhost:5000/sante
```

Remplacements faits dans `docker-compose.yml` (quatre endroits) :

| Ligne | Avant | Après |
| --- | --- | --- |
| 7 | `DATABASE_URL: postgresql://app:app_mdp@db:5432/app` | `DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app` |
| 10 | `S3_SECRET_KEY: tp3-secret-123` | `S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}` |
| 22 | `POSTGRES_PASSWORD: app_mdp` | `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` |
| 38 | `MINIO_ROOT_PASSWORD: tp3-secret-123` | `MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}` |

**Réponse** (`grep -n 'PASSWORD\|SECRET\|DATABASE_URL' docker-compose.yml`)

```text
7:      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@db:5432/app
10:      S3_SECRET_KEY: ${MINIO_ROOT_PASSWORD}
22:      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
38:      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
```

**Réponse** (`docker compose config | grep -n 'PASSWORD\|SECRET'`)

```text
20:      S3_SECRET_KEY: tp3-secret-123
31:      POSTGRES_PASSWORD: app_mdp
55:      MINIO_ROOT_PASSWORD: tp3-secret-123
```

**Réponse** (`docker compose up -d && curl -s http://localhost:5000/sante`)

```text
 ✔ Container tp3-minio-1  Running
 ✔ Container tp3-db-1     Healthy
 ✔ Container tp3-api-1    Running
{"base":"ok","stockage":"ok"}
```

**Lecture.** Le premier `grep` montre que les **quatre lignes** ne contiennent plus que des références `${…}` : plus aucun mot de passe écrit en clair dans le fichier (ni dans `DATABASE_URL`, ni dans `S3_SECRET_KEY`). `docker compose config` affiche la configuration **après substitution** : on y lit les vraies valeurs, preuve que Compose a bien lu le `.env`. `/sante` répond `ok` : l'application fonctionne comme avant. Si le `curl` enchaîné n'affiche rien juste après une recréation des conteneurs, l'API est encore en train de démarrer ; il suffit de relancer la commande quelques secondes plus tard.

### 4.3 Arrêter l'application en gardant les volumes

**Commandes** (VM, dossier `~/tp3`)

```bash
docker compose down
docker volume ls | grep tp3
```

**Réponse**

```text
 ✔ Container tp3-api-1    Removed
 ✔ Container tp3-db-1     Removed
 ✔ Container tp3-minio-1  Removed
 ✔ Network tp3_default    Removed

local     tp3_db-data
local     tp3_minio-data
```

**Lecture.** Les conteneurs et le réseau sont supprimés, mais les deux volumes sont conservés : les données de la base et de MinIO seront disponibles à la séance suivante.

### Réponses aux questions

**Q1. Que montre** `docker compose config` **à la place de** `${POSTGRES_PASSWORD}` **? Le secret a-t-il disparu de la machine ou seulement du dépôt Git ?**

Il affiche la **valeur réelle** (`POSTGRES_PASSWORD: app_mdp`, `MINIO_ROOT_PASSWORD: tp3-secret-123`) : Compose a substitué les références par le contenu du `.env`. Le secret n'a donc **pas disparu de la machine**, il a seulement **quitté le dépôt Git** : il reste dans le fichier `.env`, dans les variables d'environnement des conteneurs et dans la sortie de `config` (à ne pas coller telle quelle dans un document public).

**Q2. Deux solutions plus sûres qu'un fichier** `.env` **pour gérer des secrets dans le cloud.**

1. **Un gestionnaire de secrets managé** : AWS Secrets Manager, Azure Key Vault ou Google Secret Manager. Les secrets y sont chiffrés, l'accès est contrôlé par rôle et journalisé, et la rotation peut être automatique.
2. **Des identités managées** (rôles IAM, *managed identities*) : le service reçoit des identifiants temporaires du fournisseur cloud, donc **aucun mot de passe à stocker**.

---

## Conclusion — ce qu'il faut retenir du TP

Ce TP a montré qu'une application réelle se décrit comme un **ensemble de services** (API, base, stockage) dans **un seul fichier Compose**, lancé par une seule commande.

**Compose et réseau.** `docker compose up -d --build` a créé trois conteneurs (`tp3-api-1`, `tp3-db-1`, `tp3-minio-1`), un réseau privé `tp3_default` et deux volumes. Les services se joignent par leur **nom** grâce au DNS interne (`db` → `172.18.0.2`). Seuls l'API (5000) et la console MinIO (9001) sont publiés : la base reste privée (`nc` sur 5432 : `Connection refused`), comme dans un sous-réseau privé du cloud.

**Ordre de démarrage.** Le healthcheck et `service_healthy` ont fait attendre l'API jusqu'à ce que PostgreSQL soit prêt (14 s) ; la boucle de réessai de `initialiser()` ajoute une robustesse que `depends_on` seul ne garantit pas.

**Persistance.** `down` conserve les volumes (la ligne `bonjour TP3` survit), `down -v` les détruit définitivement (`relation "test" does not exist`). Les données de la base occupent 47 Mo sur le disque de la VM, l'équivalent d'un disque bloc dans le cloud.

**Base et stockage objet.** L'API 2.0 range le **fichier dans MinIO** et sa **description dans PostgreSQL** : la base garde la clé, le stockage garde le fichier. La clé contient un identifiant aléatoire pour éviter les écrasements. Le logo déposé depuis Windows a été relu dans le navigateur, preuve que tout le circuit client → API → base → stockage fonctionne. Comme MinIO parle l'API S3, passer à Amazon S3 revient surtout à changer l'adresse, la région et les clés.

**Secrets.** Les mots de passe ont été sortis du fichier Compose vers un `.env` protégé (`chmod 600`) et exclu de Git, **y compris dans** `DATABASE_URL` **et** `S3_SECRET_KEY`. Ils restent toutefois en clair sur la machine : en production, on passe par un gestionnaire de secrets ou des identités managées.

En une phrase : **un fichier Compose décrit l'application, un volume protège ses données, un stockage objet range ses fichiers, et le** `.env` **garde ses secrets hors du dépôt.**
