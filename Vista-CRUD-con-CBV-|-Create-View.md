## Create View
Documentación Django para el CBV de CreateView [click aquí](https://docs.djangoproject.com/en/4.1/ref/class-based-views/generic-editing/#django.views.generic.edit.CreateView)
1. Crear la clase de la vista. En el campo fields se agregan los campos que podrán ser editados en la vista.
```python
from .models import Page
from django.views.generic.edit import CreateView


# Vista para crear un page
class PageCreate(CreateView):
    model = Page
    fields = ['title','content','order']  # campos que son editables

```
2. Crear el url hacia la vista.
```python
from django.urls import path
from .views import PageListView, PageDetailView, PageCreate

pages_patterns = ([
    path('', PageListView.as_view(), name='pages'),
    path('<int:pk>/<slug:page_slug>/', PageDetailView.as_view(), name='page'),
    path('create/',PageCreate.as_view(), name='create'),
], 'pages')
```
**IMPORTANTE** En el paso 2 modificamos nuestra lista _urlpatterns_ por una tupla, por lo que debemos cambiar en el fichero _urls.py_ del proyecto para poner en include la tupla y no el _'pages.urls'_ como se muestra a continuación:
```python
from django.contrib import admin
from django.urls import path, include
from pages.urls import pages_patterns

urlpatterns = [
    path('',include('core.urls')),
    path('pages/', include(pages_patterns)),
    path('admin/', admin.site.urls),
]
```
De igual manera todos nuestros _{% url 'pages' %}_ deben ser modificados por _{% url 'pages:pages' %}_
```jinja2
<a class="nav-link" href="{% url 'pages:pages' %}">Página</a>
```
3. Poner en nuestra vista en el respectivo _template.html_ el url de nuestra nueva vista basada en clases.
```jinja2
   <li class="nav-item">
      <a class="nav-link" href="{% url 'pages:create' %}"><i>Crear página</i></a>
   </li>
```
4. Crear el template que abrirá la vista con el formato de nombre _nombreDeModelo_form.html_ en nuestro ejemplo se llama _page_form.html_ y tendrá el siguiente código.
```jinja2
   <form action="" method="post">{% csrf_token %}
      <table>
         {{ form.as_table }}
      </table>
      <br>
      <input type="submit" value="Crear página" />
   </form>
```
5. Finalmente debemos decir el url en el que ira después de guardar la información. Esto lo hacemos con _reverse_lazy_
```python
from django.views.generic.edit import CreateView
from django.urls import reverse_lazy


class PageCreate(CreateView):
    model = Page
    fields = ['title','content','order']  # campos que son editables
    success_url = reverse_lazy('pages:pages')

```