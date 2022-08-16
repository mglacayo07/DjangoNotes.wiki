## Jerarquía de Ficheros
![Jerarquía de Ficheros](https://github.com/mglacayo07/DjangoNotes/blob/main/img/jerarquia_de_ficheros.png)<br>
* **manage.py** &#8594; script que ayuda a gestionar todo el proyecto desde la terminal
* **webpersonal** &#8594; este subdirectorio contiene los scripts base del proyecto. Incluyen toda la configuración inicial y de despliegue
* **__init__.py** &#8594; Indica que la carpeta es un paquete
* **settings.py** &#8594; Contiene la configuración del proyecto
* **urls.py** &#8594; Es encargado de manjar las direcciones de la web
* **wsgi.py** &#8594; Es un script que contiene la información para desplegar el proyecto en producción. 

## settings.py
* **DEBUG** &#8594; Es la variable que indica si el proyecto esta en modo productivo o modo desarrollador.
* **LANGUAGE_CODE** &#8594; Indica el lenguaje del proyecto. Por defecto se encuentra en ingles('en-us') para cambiarlo a español basca con poner 'es'
* **DATABASES** &#8594; Diccionario para configurar la base de datos. Configuraciones de bases de datos [click aquí](https://docs.djangoproject.com/en/4.1/ref/settings/#databases)
## Configurar base de datos
Para ejecutar la base por default que tiene Django debemos ejecutar el siguiente comando
```
   $ python manage.py migrate
```
