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

##Apagar el Dyno
Si la cuenta de Heroku es gratuita y la aplicación no se está utilizando, se recomienda bajar el dyno
 ```
 $ heroku ps:scale web=0
 ```

##Mostrar el log
```
$ heroku logs --tail
```