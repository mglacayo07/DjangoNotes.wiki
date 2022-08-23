## Ordenación
Si queremos poder ordenar los campos de una tabla en la base de datos podemos crear un nuevo campo que se llama _order_ y de acuerdo al valor de esta columna se ordenara la información.

En models.py de la app 
```python
class Page(models.Model):
    title = models.CharField(verbose_name="Título", max_length=200)
    content = models.TextField(verbose_name="Contenido")
    order = models.SmallIntegerField(verbose_name="Orden", default=0)
    created = models.DateTimeField(auto_now_add=True,verbose_name="Fecha de creación")
    updated = models.DateTimeField(auto_now=True,verbose_name="Fecha de actualización")

    class Meta:
        verbose_name = "Página"
        verbose_name_plural = "Páginas"
        ordering = ["order"]

    def __str__(self):
        return self.title
```

En admin.py de la app
```python
from django.contrib import admin
from .models import Page

class PageAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')
    list_display = ('title', 'order')


admin.site.register(Page, PageAdmin)
```

## Edición directa de páginas

Django maneja datos de la sección activa por medio de un manejador de conextos que se encuentra en _setting.py_
```python
   'context_processors': [
      #...
      'django.contrib.auth.context_processors.auth',
      #...
   ],
```
Con este conocimiento podemos utilizar en la vista la siguiente condición para mostrar algo cuando el usuario ese identificado.
```jinja2
   {% if user.is_authenticated %}
      <p><a href="#">Editar</a></p>
   {% endif %}
```
Para re dirigir a una página administrativa utilizamos una sintaxis especial de url para redirigir a la vista administrativa. 
Documentación oficial de Django [click aquí](https://docs.djangoproject.com/en/4.1/ref/contrib/admin/#reversing-admin-urls)
```jinja2
   {% if user.is_authenticated %}
      <p><a href="{% url 'admin:pages_page_change' page.id %}">Editar</a></p>
   {% endif %}
```