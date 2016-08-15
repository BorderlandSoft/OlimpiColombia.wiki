# PÁGINA EN CONSTRUCCIÓN

1. Descargar e instalar [Heroku Toolbelt](https://toolbelt.heroku.com/)

1. Iniciar sesión (Digitar dirección de e-mail y password)
 ```
 $ heroku login
 ```

4. Referenciar la aplicación de Heroku

 **Si no existe, se debe crear con un nombre único**
 ```
 $ heroku create nombreProyecto
 ```

 **Si ya existe, ejecutar**
 ```
 $ git remote add master git@heroku.com:nombreProyectoCreado.git
 ```