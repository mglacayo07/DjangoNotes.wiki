## Update View
Documentación Django para el CBV de CreateView [click aquí](https://docs.djangoproject.com/en/4.1/ref/class-based-views/generic-editing/#django.views.generic.edit.UpdateView)

1. Crear la clase de la vista. En el campo fields se agregan los campos que podrán ser editados en la vista.
```python
from django.views.generic.edit import UpdateView
from .models import Page


class PageUpdate(UpdateView):
    model = Page
    fields = ['title', 'content', 'order']
    template_name_suffix = '_update_form'  #Si queremos que vaya a un formulario diferente al de creación.

    def get_success_url(self):
        return reverse_lazy('pages:update', args=[self.object.id])

```
*IMPORTANTE* Como en nuestro caso queremos volver al url de update y mostraremos la información nuevamente, es necesario recuperar el objeto que editamos. Para eso redefiniremos la funcion _get_success_url_
2. Crear el template que abrirá la vista con el prefijo de nombre que configuramos esn _template_name_suffix_ en nuestro caso sería _page_update_form.html_ 
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Actualizar página{% endblock %}
{% block content %}
{% include 'pages/includes/pages_menu.html'%}
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto">
        <div>
            {% if 'ok' in request.GET %}
                <p style="color: green">
                Página actualizada correctamente.
                <a href="{% url 'pages:page' page.id page.title|slugify %}">Haz click aquí para ver el resultado</a>.
                </p>
            {% endif %}
            <form action="" method="post">{% csrf_token %}
                <table>
                    {{ form.as_table }}
                </table>
                <br>
                <input type="submit" value="Actualizar página" />
            </form>
        </div>
      </div>
    </div>
  </div>
</main>
{% endblock %}
{% endblock %}
```
3. Crear el url en _urls.py_ de la app
```python3
from django.urls import path
from .views import PageListView, PageDetailView, PageCreate, PageUpdate

pages_patterns = ([
    path('', PageListView.as_view(), name='pages'),
    path('<int:pk>/<slug:page_slug>/', PageDetailView.as_view(), name='page'),
    path('create/',PageCreate.as_view(), name='create'),
    path('update/',PageUpdate.as_view(), name='update'),
], 'pages')
```