## Panel Administrador

Para acceder al panel de admin debemos ir al url por defaul 'admin/' en modo debug: [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)

Nos solicitara un usuario y contraseña, para ello debemos crear el super usuario del sistema con el siguiente comando. En cuanto se ejecute el comando aparecerán las instrucciones para generarlo.

```terminal
   $ python manage.py createsuperuser
   Nombre de usuario (leave blank to use 'username'):
   Dirección de correo electrónico: username@gmail.com
   Password: 
   Password (again): 
   Esta contraseña es demasiado común.
   Bypass password validation and create user anyway? [y/N]: y
   Superuser created successfully.
```

Una vez que iniciamos sesión podremos ver las tablas de usuarios y grupos, pero no encontraremos las tablas que tienen que ver con nuestra app portfolio. Para poder visualizar nuestra base de datos de portfolio dentro de nuestro admin es necesario seguir los siguientes pasos.

1. Ir al fichero dentro de portfolio _admin.py_
2. Importar el modelo dentro del archivo y registrarlo. Se verá de la siguiente manera nuestro archivo
```python
from django.contrib import admin
from .models import Project

admin.site.register(Project)
```
Finalmente si recargamos nuestro panel administrador podremos visualizar nuestras tablas.