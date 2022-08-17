## Modelo-Vista-Template

Enviar la lista de una base de datos a la vista. Aquí se ejemplificará unicamente como se vería el código en _views.py_ yn en el html

* views.py
```python
from django.shortcuts import render
from .models import Project


# Create your views here.
def portfolio(request):
    kw = {'projects': Project.objects.all()}  # Devuelve toda la lista de proyectos
    return render(request, "portfolio/portfolio.html",kw)

```
*portfolio.html
```jinja2
{% extends 'core/base.html' %}

{% block title %}Portafolio | {% endblock %}

{% block background %}{% load static %}{% static 'core/img/portfolio-bg.jpg' %}{% endblock %}

{% block headercontent %}
    <h1>Portafolio</h1>
    <span class="subheading">Curriculo</span>
{% endblock %}

{% block content %}
    {% for project in projects %}
	      <!-- Proyecto -->
	      <div class="row project">
	      	<div class="col-lg-3 col-md-4 offset-lg-1">
			      <img class="img-fluid" src="{{ project.image.url }}" alt="">
	      	</div>
	        <div class="col-lg-7 col-md-8">
	      		<h2 class="section-heading title">{{ project.title }}</h2>
	          <p>{{ project.decription }}</p>
	          <p><a href="http://google.com">Más información</a></p>
	      	</div>
	      </div>
    {% endfor %}
{% endblock %}
```