## Liste de commandes utiles

### Installation projet
> ```bash
> cp default-config.toml config.toml # à modifier après
> cd scrapping && python3 image_tela_botanica.py && cd ..
> docker-compose build
> ```


### Lancement projet
> ```bash
> docker-compose up -d database
> state=1
> while [[ "$state" != 0 ]]
> do
>     docker-compose exec database cqlsh -e 'describe cluster' > /dev/null 
>     state=$?
> done
> docker-compose up -d web
> ```
> _La partie centrale permet d'attendre que cassandra soit complètement prêt et pas seulement lancer comme le fait `depends_on`_

### Peuplement BDD
> ```bash
> docker-compose exec web python3 faker.py
> ```

### Lancement tests
> _On supposera que le projet est déjà lancer et que la base de données est vide_
> ```bash
> docker-compose exec web python3 faker.py
> docker-compose exec web python3 -m unittest $(find tests -name Test*.py)
> ```

### Passage sous podman
_Le projet est conçu pour fonctionner avec docker et docker-compose, mais il peut fonctionner avec podman en rootless!_

🇦 ▶️ 🇿 
```bash
# Récupération projet
git clone https://github.com/Jardins-Angevins/JA-Back.git
cd JA-Back/
cp default-config.toml config.toml

# Gestion réseau
podman network create backend

# Récupération image
podman pull docker.io/library/cassandra:4.1
podman pull docker.io/library/python:3.10-bullseye

# Lancement conteneur BDD
podman container run --name ja-database --network backend --detach cassandra:4.1
podman ps
  state=1
  while [[ "$state" != 0 ]]
  do
     podman container exec ja-database cqlsh -e 'describe cluster' 2> /dev/null
     state=$?
  done
podman ps

# Création keyspace BDD
podman container exec -it ja-database cqlsh
  CREATE KEYSPACE "JardinsAngevins" WITH replication = {'class': 'SimpleStrategy'};
  exit;

# Lancementconteneur WEB
podman tag docker.io/library/python:3.10-bullseye python:3.10-bullseye
podman image build \
   --label ja-web \
   --build-arg UID=$(id -u) \
   --build-arg GID=$(id -g) \

podman container run \
  -p 8000:8000 \
  --name ja-web \
  --network backend \
  --volume .:/var/Jardins-Angevins \
  --env CQLENG_ALLOW_SCHEMA_MANAGEMENT=1 \
  --detach \
 ja-web python3 main.py
podman ps
```
#### Problèmes connus
> ⚠️ Éditer le fichier de configuration après l'avoir copier pour l'adapter à votre contexte

> ⚠️ Dans certains contexte rootless podman peut poser soucis à l'étape de création du user interne : Mathias
> 
> pour corriger ce soucis vous devez soit retirer cette protection suplémentaire
> soit construire l'image ailleurs et l'importer ensuite via par exemple docker image save|load

> ⚠️ Pensez dans le cas où vous n'utilisez `docker-compose` à adapter l'adresse de la base de données de `database` à `ja-database`