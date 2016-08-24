## Subir cambios

### De la rama `master`
 ```
 $ git push heroku master
 ```

### De otro *branch*
 ```
 $ git push heroku nombreBranch:master
 ```

## Escalar un dyno
 ```
 $ heroku ps:scale web=1
 ```

## Abrir la aplicación en el navegador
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