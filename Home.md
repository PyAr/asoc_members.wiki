# Bienvenido a la wiki de asoc_members

### Importar miembros de la planilla de miembros de Google Drive

#### Recuperar los datos de la planilla y volcarlos en un CSV.

1- Entramos en `cd scripts` y editamos `vim get_members.py`:

Editar el ID de la planilla en el archivo `get_members.py` y guardar:

> Por ejemplo: https://docs.google.com/spreadsheets/d/`1qpyC0XzvTcKT6EISywvqESX3A0MwQoFDE8p-Bll4hps`/edit#gid=0
> El ID de la planilla es `1qpyC0XzvTcKT6EISywvqESX3A0MwQoFDE8p-Bll4hps`.

2- Generamos el csv:

`python get_members.py`

#### Importar miembros

En el root del proyecto de django, ejecutar el command:

`python manage.py import_members ../scripts/ac_members.csv`

Si usa docker, el comando cambia al siguiente (parado en el root del repo, no del proyecto):

`docker-compose run --rm web python3 website/manage.py import_members scripts/ac_members.csv`


### Importar miembros en proceso de alta de la planilla de miembros de Google Drive

De modo similar a lo anterior, ejecutar:

`cd scripts`

`python get_wip_members.py`

`cd ..`

`docker-compose run --rm web python3 website/manage.py import_people scripts/ac_people.csv`
