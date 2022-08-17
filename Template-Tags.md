## Template Tags

El formato de las etiquetas es estar rodeada por {% esta %} estructura. La mayoría de las etiquetas aceptan argumentos y algunas requieren de etiquetas de inicio y de finalización


Documentación oficial de Django.
* Template Tags [click aquí](https://docs.djangoproject.com/en/4.1/topics/templates/#tags)
* Más tags [click aquí](https://docs.djangoproject.com/en/4.1/ref/templates/builtins/#ref-templates-builtins-tags)
* Crear tus propios tags [click aquí](https://docs.djangoproject.com/en/4.1/howto/custom-template-tags/#howto-writing-custom-template-tags)

## Algunos Tags
### block
Se utiliza en la herencia de templates para sustituir el bloque de código en el template que hereda el código base.
```jinja2 
{% block title %}My amazing site{% endblock %}
```
### comment
Desactiva todo el html que se encuentre dentro del tag.
```jinja2 
<p>Rendered text with {{ pub_date|date:"c" }}</p>
{% comment "Optional note" %}
    <p>Commented out text with {{ create_date|date:"c" }}</p>
{% endcomment %}
```
### extends
Permite la herencia de un template. Este tag se escribe en el archivo hijo.
```jinja2 
{% extends archivo.html%}
```
### if
Se utiliza para evaluar una variables. S
```jinja2 
{% if athlete_list %}
    Number of athletes: {{ athlete_list|length }}
{% elif athlete_in_locker_room_list %}
    Athletes should be out of the locker room soon!
{% else %}
    No athletes.
{% endif %}
```
### with
Almacena en caché una variable compleja con un nombre más simple. Se puede asignar más de una variable de contexto como en el 2do with
```jinja2 
{% with total=business.employees.count %}
    {{ total }} employee{{ total|pluralize }}
{% endwith %}

{% with alpha=1 beta=2 %}
    ...
{% endwith %}
```
### filter
Filtra el contenido
```jinja2 
{% filter force_escape|lower %}
    This text will be HTML-escaped, and will appear in all lowercase.
{% endfilter %}
```
### firstof
Permite ejecutar un bloque de código si después de comparar varias variables alguna de ellas concuerda con un valor.
```jinja2 
{% firstof var1 var2 var3 %}

## Equivalente a:

{% if var1 %}
    {{ var1 }}
{% elif var2 %}
    {{ var2 }}
{% elif var3 %}
    {{ var3 }}
{% endif %}

```

### for
Recorre los elementos de una lista
```jinja2 
{% for o in some_list %}
    <tr class="{% cycle 'row1' 'row2' %}">
        ...
    </tr>
{% endfor %}
```
### empty
Ayuda a desplegar un elemento en caso de que la vacía se encuentre vacía
```jinja2 
<ul>
{% for athlete in athlete_list %}
    <li>{{ athlete.name }}</li>
{% empty %}
    <li>Sorry, no athletes in this list.</li>
{% endfor %}
</ul>
```