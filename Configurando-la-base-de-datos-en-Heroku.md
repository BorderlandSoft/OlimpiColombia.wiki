Agregar complemento a Heroku 
```
$ heroku addons:add heroku-postgresql
```

De la misma manera que la página [[Configuración de la base de datos]], solo que precede de `heroku run`

## Nueva base de datos
```
$ heroku run python manage.py migrate
```

### Crear Super usuario especificando
#### El usuario, correo y contraseña
```
$ heroku run python manage.py createsuperuser
```

#### Solo la contraseña
```
$ heroku run python manage.py createsuperuser --username borderlandsoftadmin --email admin@borderlandsoft.com
```



## Actualizar el modelo de la base de datos
Como el archivo de migración se subió del repositorio, solo es necesario el comando `migate`
```
$ heroku run python manage.py migrate
```

## Reiniciar las migraciones
```
$ heroku pg:reset DATABASE
$ heroku run python manage.py migrate --fake OlimpiColombiaSite zero
$ heroku run python manage.py migrate
```