## Template Tag {% url %}

Permite la referencia directa una view desde nuestros templates. Hay que poner todas nuestras url con este tag para que si cambiamos en el controlador el url sea detectado automáticamente por la vista. 

Código anterior:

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

Código utilizando el template tag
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
        <li><a href="{% url 'home' %}">Portada</a></li>
        <li><a href="{% url 'about' %}">Acerca de</a></li>
        <li><a href="{% url 'portfolio' %}">Portafolio</a></li>
        <li><a href="{% url 'contact' %}">Contacto</a></li>
    </ul>
    <!-- Cabecera y menu -->
    {% block content %}{% endblock %}
</body>
</html>
```

El cambio se hace escribiendo el tag url seguido del name que tenemos en nuestra lista de urlpatterns en urls.py
```python
urlpatterns = [
    path('',views.home, name="home"),
    path('about-me/',views.about, name="about"),
    path('portfolio/',views.portfolio, name="portfolio"),
    path('contact/',views.contact, name="contact"),
    path('admin/', admin.site.urls),
]
```