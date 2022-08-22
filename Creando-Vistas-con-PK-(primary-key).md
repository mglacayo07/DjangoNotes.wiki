## En urls.py
A continuación se pone la sintaxis para pasar el id por medio del url. En Django los parámetros que pasan por las url siempre son considerados strings por lo que debemos parsear a integer.
Para consultar más información [https://docs.djangoproject.com/en/4.1/topics/http/urls/#path-converters](https://docs.djangoproject.com/en/4.1/topics/http/urls/#path-converters)
```python
urlpatterns = [
    path('',views.blog,name="blog"),
    path('category/<int:category_id>/',views.category,name="category"),
]
```

## En views.py

```python
def category(request, category_id):
    kw = {'category': Category.objects.get(id=category_id)}
    return render(request,"blog/category.html", kw)
```

## Controlando errores en caso de que no exista la categoría
```python
def category(request, category_id):
    kw = {'category': get_object_or_404(Category, id=category_id)}
    return render(request,"blog/category.html", kw)
```

## Nombre generico en las relaciones many to many
```jinja
{% for post in category.post_set.all %}
   <p>Aquí hacer algo</p>
{% empty %}
   <p>No hay posts</p>
{% endfor %}
```
## Agregando nombre especifico a las relaciones Many to Many
Utilizamos la variable related_name
```python
    categories = models.ManyToManyField(Category, verbose_name="Categorias", related_name="get_posts")
```
```jinja
{% for post in category.get_posts.all %}
   <p>Aquí hacer algo</p>
{% empty %}
   <p>No hay posts</p>
{% endfor %}
```