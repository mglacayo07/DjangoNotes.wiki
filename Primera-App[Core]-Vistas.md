## Apps 
Django organiza el código por apps para reutilizar el código. Cada app realiza funcionalidades especificas.

Las apps activas se encuentran definidas en el archivo _settings.py_ en la variable _INSTALLED_APPS_

```python 
#...
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
#...
```
Las apps no necesariamente deben utilizar una base de datos.

Comando para crear una app
```
   $ python manage.py startapp nombreDeLaApp
```
## Jerarquia de una APP
```
appName/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```
