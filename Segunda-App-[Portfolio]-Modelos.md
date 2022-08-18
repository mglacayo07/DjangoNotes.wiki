## Modelos
0. Accedemos a nuestro entorno virtual
```
   $ pipenv shell
```
1. Creamos una nueva app con el comando
```
   $ python manage.py startapp portfolio
```
2. Abrimos nuestro archivo models.py que es donde se definen las clases del modelo y se enlazan a la base de datos.
```python
from django.db import models


class Project(models.Model):
    title = models.CharField()  # Campo de caracteres
    decription = models.TextField()  # Campo de texto
    image = models.ImageField()  # Campo de imagenes
    created = models.DateTimeField(auto_now_add=True)  # Se ejecuna la primera vez que se crea
    updated = models.DateTimeField(auto_now=True)  # Se ejecuata cada que se actualiza una instancia
```
3. Agregamos al archivo de settings.py nuestra nueva app para poder utilizarla
``` python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'core',
    'portfolio',
]
```
4. Migramos nuestra app con los siguientes comandos
```python
   $ python manage.py makemigrations portfolio  # Indica que hay cambios en el modelo y hace que django cree un backup del modelo actual
   $ python manage.py migrate portfolio  # Aplica los cambios en la base de datos
```
## Media
Cuando la aplicación se encuentra en debug django no maneja bien los ficheros de la media, es por eso que la debemos configurar.Para guardar los archivos de una app dentro de un fichero de la misma app debemos hacer lo siguiente.
1. Crear el fichero media sobre la raiz del proyecto.
2. Crear un fichero dentro de media con el nombre de nuestro proyecto (portfolio).
3. Configurar en _settings.py_ la dirección de donde debe tomar la media. Agregar el siguiente código al final del archivo.
```python
# Media files
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media/'
```
3. En _urls.py_ debemos configurar que solo se utilice las variables previamente configurados unidamente en modo debug, por lo que agregamos el siguiente código al final del archivo.
```python
# ...
from django.conf import settings
# ...
if settings.DEBUG:
    from django.conf.urls.static import static
    urlpatterns += static(settings.MEDIA_URL,document_root=settings.MEDIA_ROOT)
```

## Created, Updated

Para hacer que created y updated puedan aparecer en la vista administrativa es necesario poner la siguiente configuración en el _admin.py_ de la app en cuestion.
```python
from django.contrib import admin
from .models import Project


class ProjectAdmin(admin.ModelAdmin):
    readonly_fields = ('created','updated')


admin.site.register(Project,ProjectAdmin)
```