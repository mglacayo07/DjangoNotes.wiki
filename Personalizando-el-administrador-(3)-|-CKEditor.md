## CKEditor 
Es un editor de texto HTML/ WYSIWYG de código abierto que proporciona funciones de procesador de texto en páginas web, sin la necesidad de instalarlo como aplicación en la computadora del cliente.<br>
Documentación oficial ckeditor [click aquí](https://github.com/django-ckeditor/django-ckeditor)

## Como utilizar CKEditor en Django
1. instalar en nuestro ambiente el ckeditor
```
   pip install django-ckeditor
```
2. Agregamos en _setting.py__ en el apartado de INSTALLED_APPS el nuevo paquete
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    #...
    'ckeditor',
    #...
]
```
3. Ajustar nuestro modelo para que utilice el ckeditor dentro de nuestro panel administrativo. En _models.py_
```python
from django.db import models
from ckeditor.fields import RichTextField

class Page(models.Model):
    #...
    content = RichTextField(verbose_name="Contenido")
    #...
    created = models.DateTimeField(auto_now_add=True,verbose_name="Fecha de creación")
    updated = models.DateTimeField(auto_now=True,verbose_name="Fecha de actualización")

    class Meta:
        #...

    def __str__(self):
        #...
```
4. Hacemos las migraciones
```
   python manage.py makemigrations pages
   python manage.py migrate pages
```
Después de estos pasos podremos visualizar el editor en el panel administrativo.<br>
Si queremos personalizar un poco la barra del editor debemos redefinir el diccionario de parámetros en _settings.py__
```
# Ckeditor
CKEDITOR_CONFIGS = {
    'default':{
        'toolbar':'Basic'
    }
}
```
Con esa configuración podremos ver todo lo que ofrece ckeditor dentro de sus parámetros de configuración
```
# Ckeditor
CKEDITOR_CONFIGS = {
    'default': {
        'toolbar': 'Custom',
        'toolbar_Custom': [
            ['Bold', 'Italic', 'Underline'],
            ['NumberedList', 'BulletedList', '-', 'Outdent', 'Indent', '-', 'JustifyLeft', 'JustifyCenter', 'JustifyRight', 'JustifyBlock'],
            ['Link', 'Unlink'],
            ['RemoveFormat', 'Source']
        ]
    }
}
```
Para que Django interprete el código que guardamos dentro del contenido debemos indecar que es seguro, por lo que regresamos a nuetro template.html y ponemos _safe_
```
{{ page.content | safe }}
```