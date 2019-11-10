# Commandes d'execution des scripts sql

Date: 23-03-2018

### Creation du user(amtprojet1) et de la base de donnée(GestionDesCours) et des tables .

vous aurez besoin de votre mot de passe utilisateur postgres et du chemin vers le fichier *auseranddb.sql* à savoir `image/postgres/data`

```php
>psql -U postgres -a -f "chemin_vers_auseranddb.sql"
>psql -U amtprojet1 -d GestionDesCours -a -f "chemin_vers_btables.sql"
```

 
### Commandes utiles dans une ligne de commandes *SQL*

#### Se connecter à la base de donnée

sur windows:
` psql GestionDesCours amtprojet1`

`\connect GestionDesCours`

#### Afficher toutes les databases:

`\l`

#### Afficher toutes les relations: (tables)
`\dt`

#### Afficher les utilisateurs
`\du`

Les commandes pour les accès(CRUD) aux tables restent les mêmes(celles du language Sql).