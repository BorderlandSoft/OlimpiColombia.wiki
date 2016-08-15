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

5. Subir cambios de la rama `master`
 ```
 $ git push heroku master
 ```

6. Escalar un dyno
 ```
 $ heroku ps:scale web=1
 ```

7. Abrir la aplicación en el navegador
 ```
 $ heroku open
 ```

**Consejo:** Si la cuenta de Heroku es gratuita y la aplicación no se está utilizando, se recomienda bajar el dyno
 ```
 $ heroku ps:scale web=0
 ```