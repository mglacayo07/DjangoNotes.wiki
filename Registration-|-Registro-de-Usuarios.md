## Registro de Usuarios
1. Dar de alta nuestra URL en _urls.py_ del proyecto
```python
from django.contrib import admin
from django.urls import path, include
#...

urlpatterns = [
    #...
    # Paths de Auth
    path('accounts/', include('django.contrib.auth.urls')),
    path('accounts/', include('registration.urls')),
]
```
No importa que el path tenga el mismo nombre, solo de aumentan las urls.
2. Crear la vista para el registro de usuarios en views.py
```python
from django.contrib.auth.forms import UserCreationForm
from django.views.generic import CreateView
from django.urls import reverse_lazy
from django import forms

class SingUpView(CreateView):
    form_class = UserCreationForm
    #success_url = reverse_lazy('login')
    template_name = 'registration/singup.html'

    def get_success_url(self):
        return reverse_lazy('login') + '?register'

    def get_form(self, form_class=None):
        form = super(SingUpView, self).get_form()
        # Modificar en tiempo real el formulario
        form.fields['username'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Nombre de usuario'})
        form.fields['password1'].widget = forms.PasswordInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Contraseña'})
        form.fields['password2'].widget = forms.PasswordInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Confirmación de contraseña'})

        return form
```
3. Crear el template de singup.html
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Registro{% endblock %}
{% block content %}
<style>.errorlist{color:red;} label{display: none}</style>
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto mb-5">
        <form action="" method="post">{% csrf_token %}
          <h3 class="mb-4">Registro</h3>
            {{ form.as_p }}
          <p><input type="submit" class="btn btn-primary btn-block" value="Confirmar"></p>
        </form>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```
4. Creamos el fichero urls.py en nuestra app y agregamos el siguiente código
```python
from django.urls import path
from .views import SingUpView

urlpatterns = [
    path('signup/', SingUpView.as_view(), name="signup")
]
```