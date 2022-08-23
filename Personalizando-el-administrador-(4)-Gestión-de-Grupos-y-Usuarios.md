## Gestión de Grupos y usuarios
En Django cuando se crea el modelo se crean automaticamente 4 tipos de permisos por cada vista.
* Can add -> Pueden agregar un nuevo registro
* Can change -> Pueden editar un registro
* Can delete -> Pueden borrar un registro
* Can view -> Pueden ver la información sin realizar ninguna de las acciones anteriores.

Los permisos se pueden manejar creando grupos específicos.

![Grupo en Django](https://github.com/mglacayo07/DjangoNotes/blob/main/img/grupos_django.png)

Los permisos no solo se pueden asignar por grupo a un usuario si no que pueden darse permisos específicos a un usuario.

![Asignación de permisos](https://github.com/mglacayo07/DjangoNotes/blob/main/img/permisos_usuario.png)

Se pueden manejar permisos por campos extendiendo en tiempo de ejecución el readonly_fields en el _admin.py_ de una app. Ej:
```python
from django.contrib import admin
from .models import Link


class LinkAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')

    ## Extiende en tiempo de ejecución
    def get_readonly_fields(self, request, obj=None):
        if request.user.groups.filter(name="Personal").exists():
            return {'key','name'}
        else:
            return {'created', 'updated'}

admin.site.register(Link, LinkAdmin)
```

Documentación oficial Django [click aquí](https://docs.djangoproject.com/en/4.1/ref/contrib/admin/#modeladmin-methods)