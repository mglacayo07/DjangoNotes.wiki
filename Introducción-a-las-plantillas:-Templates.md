## Plantillas/Templates
1. Se debe crear un directorio dentro de nuestra app para guardar nuestros templates, dentro de el nuevo directorio se debe crear nuevamente un directorio con el nombre de nuestra app. Dentro de este directorio será donde creemos nuestros templates.<br><br>
![Jerarquia con templates](https://github.com/mglacayo07/DjangoNotes/blob/main/img/templates.png)
2. Para que django tome las plantillas de nuestra app es necesario definir nuestra app en setting.py 
```python 
#...
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'core'
]
#...
```
3. Crear en nuestro archivo de urls.py de la app el endpoint de la vista
```python 
from django.shortcuts import render, HttpResponse


def home(request):
    return render(request, "core/home.html")
```
4. Exportar nuestra url en el archivo del fichero principal _urls.py_
```python 
from django.contrib import admin
from django.urls import path
from core import views as core_views

urlpatterns = [
    path('',core_views.home,name="home"),
    path('admin/', admin.site.urls),
]
```

## Organizando mejor nuestras urls

1. Crea un archivo llamado urls.py dentro de cada una de tus apps del proyecto
2. Escribe el siguiente código dentro del archivo urls.py
``` python
from django.urls import path
from . import views

urlpatterns = [
    path('',views.home,name="home"),
]
```
3. Finalmente exportamos nuestras urls de la app en el fichero principal del proyecto _urls.py_
``` python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('', include('core.urls')),
    path('admin/', admin.site.urls),
]
``` 