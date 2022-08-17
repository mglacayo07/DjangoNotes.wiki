## Herencia en plantillas
Django nos permite crear una plantilla base con el código que se estará repitiendo a lo largo de todo nuestro proyecto y heredar el template a otras plantillas.

1. Creemos una plantilla base en html5 base.html
2. Agregar el template tag _block_ para definir el bloque de código que será ingresado seguido del nombre de la variable que tendrá el contenido en nuestra base.html.
```jinja2 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}{% endblock %}Mi web personal</title>
</head>
<body>
    <!-- Cabecera y menu -->
    <h1>Mi web personal</h1>

    <ul>
        <li><a href="/">Portada</a></li>
        <li><a href="/about-me/">Acerca de</a></li>
        <li><a href="/portfolio/">Portafolio</a></li>
        <li><a href="/contact/">Contacto</a></li>
    </ul>
    <!-- Cabecera y menu -->
    {% block content %}{% endblock %}
</body>
</html>
```
3. Agregar el template tag _extends_ para heredar el código en el archivo html5 en el que se desea heredar el código base. De igual manera agregar el tag _block_ con el contenido que desea desplegar dentro de esa sección
```jinja2
{% extends 'core/base.html' %}
{% block title %}Acerca de | {% endblock %}

{% block content %}
<h2>Acerca de</h2>

<p>Me llamo Maria y soy programadora</p>
{% endblock %}

```