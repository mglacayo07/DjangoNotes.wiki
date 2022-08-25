## Login
1. Crear nuestra nueva app registration.
```
python manage.py startapp registration
```
2. Crear el urls en _urls.py_ del proyecto
```python
from django.contrib import admin
from django.urls import path, include
#...

urlpatterns = [
    #...
    # Paths de Auth
    path('accounts/', include('django.contrib.auth.urls'))
]

```
Con esto tendremos disponibles nuevas urls
```
accounts/ login/ [name='login']
accounts/ logout/ [name='logout']
accounts/ password_change/ [name='password_change']
accounts/ password_change/done/ [name='password_change_done']
accounts/ password_reset/ [name='password_reset']
accounts/ password_reset/done/ [name='password_reset_done']
accounts/ reset/<uidb64>/<token>/ [name='password_reset_confirm']
accounts/ reset/done/ [name='password_reset_complete']
```
Pero para usar estas urls necesitamos crear sus _templates.html_
3. Crear registration/login.html
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Iniciar sesión{% endblock %}
{% block content %}
<style>.errorlist{color:red;}</style>
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto mb-5">
        <form action="" method="post">{% csrf_token %}
          <h3 class="mb-4">Iniciar sesión</h3>
          {% if form.non_field_errors %}
            <p style="color:red">Usuario o contraseña incorrectos, prueba de nuevo.</p>
          {% endif %}
          <p>
            <input type="text" name="username" autofocus maxlength="254" required
              id="id_username" class="form-control" placeholder="Nombre de usuario"/>
          </p>
          <p>
            <input type="password" name="password" required
              id="id_password" class="form-control" placeholder="Contraseña"/>
          </p>
          <p><input type="submit" class="btn btn-primary btn-block" value="Acceder"></p>
        </form>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```
4. Activar nuestra app en _settings.py_ **IMPORTANTE** debe activarse arriba de todo para darle prioridad
```python
INSTALLED_APPS = [
    'registration'
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'ckeditor',
    #...

]
```
5. Si queremos cambiar la redirección del login creamos un nuevo bloque de configuraciones al final de _setting.py_ como se muestra a continuación.
```python

# Auth redirects
LOGIN_REDIRECT_URL = 'home'  # home debe ser la pagina a la que deseamos ir después del login
```
## Logout
1. Donde queramos poner nuestro enlace de _Iniciar Sesión_ y el de _Cerrar Sesión_ ponemos el siguiente código
```jinja2
    {% if not request.user.is_authenticated %}
        <li class="nav-item">
            <a class="nav-link" href="{% url 'login' %}">Iniciar Sesión</a>
        </li>
    {% else %}
        <li class="nav-item">
            <a class="nav-link" href="{% url 'logout' %}">Cerrar Sesión</a>
        </li>
    {% endif %}
```
2. Redireccionamos el logout desde setting.py al igual que lo hicimos con login.
```python
# Auth redirects
LOGIN_REDIRECT_URL = 'home'
LOGOUT_REDIRECT_URL = 'login'
```