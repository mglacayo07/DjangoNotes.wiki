## Cambiar titulo y subtitulo de la vista administrativa
Solo basta con agregar las siguientes lineas al final del archivo _urls.py_ que se encuentra sobre el fichero con el mismo nombre de nuestro proyecto
```python
# Custom titles for admin view
admin.site.site_header = "Proyecto - Web Personal"
admin.site.index_title = "Base de datos"
admin.site.site_title = "Django"
```
## Poner un logo en el panel de administrador.
Esto es más complejo por que conlleva sobre escribir los archivos templates de la administración.
1. Crear una carpeta sobre raiz llamada templates
2. En settings.py en la lista _TEMPLATES_ agregar en _DIRS_ lo siguiente
```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates/'],
         #...
    },
]
```
3. Crear una carpeta llamada static sobre la raiz del proyecto y agregar nuestra imagen que será el logo.
4. Configuramos los static manualmente dentro del proyecto en _settings.py_ debajo de la variable _STATIC_URL_
```python
#...
STATIC_URL = 'static/'
STATICFILES_DIRS = [
    BASE_DIR / 'static/'
]
#...
```
5. Dentro de la carpeta templates que agregamos en el punto 1 creamos una nueva capeta llamada admin
6. Dentro de esta nueva carpeta agregamos un archivo con nombre _base_site.html_ con el siguiente código
```jinja2
{% extends "admin/base.html" %}

{% load static %}

{% block title %}{{ title }} | {{ site_title|default:_('Django site admin') }}{% endblock %}

{% block extrastyle %}
    <style>
    #header { background: #dddddd}
    </style>
{% endblock %}

{% block branding %}
    <h1 id="site-name">
        <a href="{% url 'admin:index' %}">
            <img src="{% static 'logoprueba.png' %}" height="40px">
        </a>
    </h1>
{% endblock %}

{% block nav-global %}{% endblock %}
```