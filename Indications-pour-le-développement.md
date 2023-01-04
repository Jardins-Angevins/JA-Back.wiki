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

