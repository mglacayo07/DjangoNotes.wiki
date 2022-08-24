## DeleteView
Documentación Django para el CBV de DeleteView [click aquí](https://docs.djangoproject.com/en/4.1/ref/class-based-views/generic-editing/#django.views.generic.edit.DeleteView)
1. Crear la vista
```python
from django.views.generic.edit import DeleteView
from django.urls import reverse_lazy

from .models import Page


class PageDelete(DeleteView):
    model = Page
    success_url = reverse_lazy('pages:pages')

```
2. Crear el url
```python
from django.urls import path
from .views import PageListView, PageDetailView, PageCreate, PageUpdate, PageDelete

pages_patterns = ([
    path('', PageListView.as_view(), name='pages'),
    path('<int:pk>/<slug:page_slug>/', PageDetailView.as_view(), name='page'),
    path('create/',PageCreate.as_view(), name='create'),
    path('update/<int:pk>',PageUpdate.as_view(), name='update'),
    path('delete/<int:pk>',PageDelete.as_view(), name='delete'),
], 'pages')
```
3. Crear el template con el _nombreModelo_confirm_dete.html_ en nuestro ejemplo se llama page_confirm_delete.html
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Borrar página{% endblock %}
{% block content %}
{% include 'pages/includes/pages_menu.html'%}
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto">
        <div>
            <form action="" method="post">{% csrf_token %}
                <p>¿Estás seguro de que quieres borrar "{{ page }}"?</p>
                <input type="submit" value="Sí, borrar la página" />
            </form>
        </div>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```