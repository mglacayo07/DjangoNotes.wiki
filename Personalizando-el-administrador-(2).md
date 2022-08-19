## En admin.py de la app
```python
class TablaAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')
    list_display = ('title', 'author', 'published')
    ordering = ('author', 'published')  ## ('author',)
    search_fields = ('title','content','author__username')
    date_hierarchy = 'published'
    list_filter = ('author__username','categories__name')
```
* **list_display** &#8594; Campos que queremos mostrar en la tabla de datos que se visualiza en el _/admin/_<br>
* **ordering** &#8594; Cómo queremos que se ordenen los campos. Podemos ordenar por más de 1 campo a la vez
* **search_fields** &#8594; Esto habilita un buscador, podemos poner varios campos para que busque en varios campos a la vez. Cuando queremos buscar sobre un campo con relación debemos utilizar doble guion bajo para especificar que campo de la relación es el que queremos utilizar para la busqueda<br>
* **date_hierarchy** &#8594; Nos ayuda a agrupar las fechas de una tabla. Al agrupar las fechas de una tabla nos sirven como filtros automáticos <br>
* **list_filter** &#8594; Crea una lista de filtros agrupados por algún campo en especifico. Esta opción se recomienda para los campos que son de relación<br>

Podemos crear nuestros propios campos definiendo funciones para que se agreguen dentro de la tabla
```python
class TablaAdmin(admin.ModelAdmin):
    readonly_fields = ('created', 'updated')
    list_display = ('title', 'author', 'published')
    ordering = ('author', 'published')  ## ('author',)
    search_fields = ('title','content','author__username')
    date_hierarchy = 'published'
    list_filter = ('author__username','categories__name')

    def post_categories(self,obj):
        # si queremos regresar html podemos vititar el siguiente URL
        # tml: https://stackoverflow.com/questions/47953705/how-do-i-use-allow-tags-in-django-2-0-admin
        return ", ".join(c.name for c in obj.categories.all().order_by("name"))
    post_categories.short_description = "Categorias"

```
![Imagen del Admin](https://github.com/mglacayo07/DjangoNotes/blob/main/img/personalizar_administracio%CC%81n2.png)
