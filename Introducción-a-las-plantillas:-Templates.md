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

