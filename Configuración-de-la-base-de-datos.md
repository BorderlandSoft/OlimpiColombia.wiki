## Nueva base de datos
1. Crear las tablas de Django
 ```
 $ python manage.py migrate
 ```

1. Crear el super usuario del módulo de Administración, ingresar el nombre de usuario, la dirección de correo, la contraseñas y la confirmación de la contaseña
 ```
 $ python manage.py createsuperuser
 ```

## Actualizar el modelo de la base de datos
```
$ python manage.py makemigrations OlimpiColombiaSite
$ python manage.py migrate
```