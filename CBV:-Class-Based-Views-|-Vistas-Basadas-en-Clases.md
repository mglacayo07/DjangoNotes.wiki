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