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