## Descarga del proyecto
1. Clonar el repositorio
 ```
$ git clone https://github.com/BorderlandSoft/OlimpiColombia.git
```

1. Ir a la carpeta del proyecto
 ```
$ cd OlimpiColombia
```

1. Crear entorno virtual (Importante para Heroku)
 ```
$ virtualenv env
```

1. Activar el ambiente

 ### PowerShell o CMD

 ```
 > env\Scripts\activate
 ```

 ### Bash
 Si estás en Windows, reemplazar `bin` por `Scripts`

 ```
 $ . env/bin/activate
 ```

 En la terminal les debe aparecer `(env)` al lado izquierdo o superior de cada instrucción. Para salir del ambiente:
 ```
(env) $ deactivate
```

1. Instalar los paquetes en el ambiente
 ```
 $ pip install -r requirements.txt
 ```