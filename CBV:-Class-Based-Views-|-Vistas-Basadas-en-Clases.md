Usualmente trabajamos con FBV: Function Based Views o Vistas Basadas en Funciones
```python
def vista():

```
Ahora trabajaremos con CBV: Class Based Views o Vistas Basadas en Clases. 
```python
class Vista():

```
¿Qué diferencia hay? Para comenzar una clase es una estructura mucho más completa que una función.
* Sirven como molder
* Contienen atributos y métodos
* Permiten el uso de la herencia
* etc.

Su principal objetivo es ahorrar tiempo ya que podemos reutilizarlas y extenderlas.<br>
Documentación que será de ayuda [click aquí](https://ccbv.co.uk/)

* Templates Views [click aquí](https://docs.djangoproject.com/en/4.1/ref/class-based-views/base/#django.views.generic.base.TemplateView)
* List Views [click aquí](https://docs.djangoproject.com/en/4.1/ref/class-based-views/generic-display/#django.views.generic.list.ListView)

## Cambiar vistas de funciones a vistas de clases
### Vistas de funciones en views.py
```python
from django.shortcuts import render


def home(request):
    return render(request, "core/home.html")


def sample(request):
    return render(request, "core/sample.html")

````
### Vistas de clases en views.py
```python
class HomePageView(TemplateView):
    template_name = "core/home.html"


class SamplePageView(TemplateView):
    template_name = "core/sample.html"

```
En nuestro archivo _urls.py_ también cambia la manera de llamar las vistas
```python
from django.urls import path
from .views import HomePageView, SamplePageView


urlpatterns = [
    path('', HomePageView.as_view(), name="home"),
    path('sample/', SamplePageView.as_view(), name="sample"),
]
```
### Enviando contexto a la vista
En nuestro archivo _views.py_
```python
class HomePageView(TemplateView):
    template_name = "core/home.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = "Mi super Web Playground"
        return context
```

En nuestro archivo _template.html_
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Inicio{% endblock %}
{% block content %}
<div class="container">
  <div style="padding-top:50px; text-align:center;">
    <h1>{{ title }}</h1> <!-- ESTE ES EL CAMPO ENVIADO EN EL CONTEXTO -->
    <p class="lead">CBV, autenticación, registros, perfiles y más</p>
  </div>
</div>
{% endblock %}
```
También podemos sobre escribir la función de la respuesta de la clase para enviar nuestros contextos.
```python
class HomePageView(TemplateView):
    template_name = "core/home.html"

    # def get_context_data(self, **kwargs):
    #     context = super().get_context_data(**kwargs)
    #     context['title'] = "Mi super Web Playground"
    #     return context

    # Este metodo sobre escribe la respuesta de si misma
    def get(self,request, *args, **kwargs):
        kw = {
            'title': "Mi Super Web Playground"
        }
        return render(request,self.template_name, kw)
```
## ListView
Esta clase puede servir cuando se quiere regresar toda la información de un modelo.
1. Definimos nuestra CBV en views.py
```python
from .models import Page
from django.views.generic.list import ListView


class PageListView(ListView):
    model = Page
    paginate_by = 100
```
2. Cambiamos en _urlws.py_ la manera de llamar la vista
```python
from django.urls import path
from . import views
from .views import PageListView

urlpatterns = [
    path('', PageListView.as_view(), name='pages'),
    path('<int:page_id>/<slug:page_slug>/', views.page, name='page'),
]
```
3. **IMPORTANTE** debemos llamar nuestro archivo html con el formato _nombreDelModelo_list.html_ en el ejemplo de estos pasos se llama _page_list.html_
4. **IMPORTANTE** dentro de nuestro archivo html es necesario que el objeto que contiene la lista se llame _object_list_ o _page_list_. Así es como lo define Django a la hora de buscar el objeto en la vista.
```jinja2
    {% for page in page_list %}  <!-- {% comment %}{% for page in object_list %}{% endcomment %} -->
      <div class="row mt-3">
        <div class="col-md-9 mx-auto">
          <h2 class="mb-4">{{page.title}}</h2>
          <div>
            <p>{{page.content|striptags|safe|truncatechars:"200"}}</p>
            <p><a href="{% url 'page' page.id page.title|slugify %}">Leer más</a>
              <!--
              {% if request.user.is_staff %}
                | <a href="#">Editar</a>
                | <a href="#">Borrar</a>
              {% endif %}
              -->
            </p>
          </div>
        </div>
      </div>
    {% endfor %}
```
## DetailView
Esta clase la podemos utilizar para ver el detallado de un solo objeto de un modelo. Documentación oficial [aquí](https://docs.djangoproject.com/en/4.0/ref/class-based-views/generic-display/#django.views.generic.detail.DetailView).
1. Definir la clase de tipo Detail View _views.py_
```python
from .models import Page
from django.views.generic.detail import DetailView


class PageDetailView(DetailView):
    model = Page

```
2. Definir las urls correctiamente en _urls.py_
```python
from .views import PageListView, PageDetailView

urlpatterns = [
    path('', PageListView.as_view(), name='pages'),
    path('<int:pk>/<slug:page_slug>/', PageDetailView.as_view(), name='page'),
]
```
Es importante que en el parametro se envie la primary key o el slug. En este ejemplo se envia la primary key y debe llamarse tal cuan pk
3. **IMPORTANTE** El template que estará buscando el url será uno llamado _nombreDelModelo_detail.html_ en nuestro ejemplo se debe llamar _page_detail.html_
4. **IMPORTANTE** dentro de nuestro archivo html es necesario que el objeto que contiene la lista se llame como el modelo en nuestro ejemplo se llamaria _page_. Así es como lo define Django a la hora de buscar el objeto en la vista.
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}{{page.title}}{% endblock %}
{% block content %}
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto">
        <h2 class="section-heading mb-4">{{page.title}}</h2>
        <div>
          {{page.content|safe}}
          {% if request.user.is_staff %}
            <p><a href="#">Editar</a></p>
          {% endif %}
        </div>
      </div>
    </div>
  </div>
</main>
{% endblock %}
````