# Personalizando el administrador

## Modificar nombre de la app en la vista de adminsitrador
1. Ir al fichero app.py dentro de nuestra app(portfolio)
2. Agregar la columna de nuestra clase verbose_name
```python
class PortfolioConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    verbose_name = "Portafolio"
    name = 'portfolio'

```
3. Después ir a settings.py de nuestra carpetra principal del proyecto y agregaremos dentro de nuestra lista de apps
```python
#...
INSTALLED_APPS = [
    #...
    'portfolio.apps.PortfolioConfig',
]
#...
```
## Modificar nombre del modelo en la vista de adminsitrador
1. Ir al fichero dentro de nuestra app (portfolio) y crear una subclase llamada Meta
2. Crear una subclase Meta con la información siguiente
```python
class Project(models.Model):
    title = models.CharField(max_length=200)  # Campo de caracteres
    decription = models.TextField()  # Campo de texto
    image = models.ImageField()  # Campo de imagenes
    created = models.DateTimeField(auto_now_add=True)  # Se ejecuna la primera vez que se crea
    updated = models.DateTimeField(auto_now=True)  # Se ejecuata cada que se actualiza una instancia

    class Meta:
        verbose_name = "proyecto"  # Nombre de la tabla
        verbose_name_plural = "proyectos"  # Nombre de la tabla en plural
        ordering = ["-created"]  # Columna por la cual se ordenara la información, el - indica que es al reves
```
3. Para mostrar el nombre del proyecto en la parte administrativa agregamos una funcion más a la clase del modelo
```python
class Project(models.Model):
    #...
    def __str__(self):
        return self.title
```
## Modificar nombre de las columnas en la vista de adminsitrador 
Solo es necesario agregar el campo _verbose_name_ en cada columna
```python
class Project(models.Model):
    title = models.CharField(max_length=200, verbose_name="Título")  # Campo de caracteres
    decription = models.TextField(verbose_name="Descripción")  # Campo de texto
    image = models.ImageField(verbose_name="Imagen")  # Campo de imagenes
    created = models.DateTimeField(auto_now_add=True,verbose_name="Fecha de creación")  # Se ejecuna la primera vez que se crea
    updated = models.DateTimeField(auto_now=True,verbose_name="Fecha de actualización")  # Se ejecuata cada que se actualiza una instancia
    #...
```
## Mostrar las columnas created y updated
No se muestran por estar utilizando las opciones de _auto_now_add_ y _auto_now_ para que no sean modificados, sin embargo podemos mostrarlos como solo lectura. Para ello hay que extender la configuración del administrador a nuesta app, para ello seguir los siguientes pasos.
1. Ir al archivo _admin.py_ dentro de nuestra app(portfolio) 
2. Crear una clase para extender las funcionalidades del panel admin. Por buenas practicas declaramos la clase con el la terminación Admin|
```python
from django.contrib import admin
from .models import Project


class ProjectAdmin(admin.ModelAdmin):
    readonly_fields = ('created','updated')


admin.site.register(Project,ProjectAdmin)
```
## Poner un directorio para las imagenes o media.
1. Crear. una carpeta llamada media e la raíz del proyecto
2. Ir a settings.py para definir los archivos media. Al final del archivo ponemos el siguiente código.
```python
# Media files
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```
3. Para tener una mejor organización modificaremos en models.py de la app el campo de image con _upload_to_. Con esto se creara un fichero llamado _projects_ dentro de la carpeta media que creamos en la instrucción anterior.
```python
    image = models.ImageField(verbose_name="Imagen", upload_to='projects')
```
4. Finalmente para poder desplegar correctamente la imagen agregaremos una confirguración extendida.
* Ir a urls.py dentro del fichero con el nombre del proyecto
* Importar los settings de la configuración de django. y agregar la configuración necesaria para que funcione solo en debug
 ```python
from django.conf import settings

#... Todo el código intermedio
#... Agregar al final del archivo

if settings.DEBUG:
    from django.conf.urls.static import static
    urlpatterns += static(settings.MEDIA_URL,document_root=settings.MEDIA_ROOT)

```