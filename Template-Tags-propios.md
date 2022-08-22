Consume más recursos que un procesador de contextos ya que para cada template hace la recarga del dato.<br>
Página oficial de Template Tags [click aquí](https://docs.djangoproject.com/en/4.1/howto/custom-template-tags/)

1. Crear un paquete que se llame templatetags dentro de nuestra app. Debe tener su fichero __init.py__.
2. Crear un fichero con el nombre que queramos _nombreapp_extras.py_ ej: pages_extras.py
3. Crear una función que será nuestro template tag
```python
from django import template
from pages.models import Page


def get_page_list():
    pages = Page.objects.all()
    return pages
```
4. Registrar nuestro nuevo template tag en la libreria de templates
```python
from django import template
from pages.models import Page

register = template.Library()


@register.simple_tag
def get_page_list():
    pages = Page.objects.all()
    return pages
```
5. Reiniciar el servidor
6. Para utilizar los templat tags en la vista hay que cargarlos con _load_
```jinja2
   {% load pages_extras %}
   {% get_page_list as page_list%}
   {% for page in page_list %}
      <a href="{% url 'page' page.id page.title|slugify %}" class="link">{{page.title}}</a> {% if not forloop.last %}·{% endif %}
   {% endfor %}
```