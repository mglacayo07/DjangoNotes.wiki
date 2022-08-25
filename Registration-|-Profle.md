## Profile
1. Crear un modelo en la app de registration para relacionar el usuario de django con un profile en relación uno a uno.
```python
from django.db import models
from django.contrib.auth.models import User


class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    avatar = models.ImageField(upload_to='profiles', null=True, blank=True)
    bio = models.TextField(null=True,blank=True)
    link = models.URLField(max_length=200,null=True,blank=True)

```
2. Como utilizamos ImageField tenemos que instalar pillow. Y configurarlo en el servidor en _settings.py_ y después importarlo en _urls.py_
<br>_settings.py_
```python
# Media Files
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
``` 
_urls.py_
```python
#...
from django.conf import settings

urlpatterns = [
    #...
]

#...

if settings.DEBUG:
    from django.conf.urls.static import static
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
3. Creamos un TemplateView en la app registration para editar el perfil en _views.py_
```python
#...
from django.views.generic.base import TemplateView
from django.utils.decorators import method_decorator
from django.contrib.auth.decorators import login_required
#...

#...

@method_decorator(login_required, name='dispatch')
class ProfileUpdate(TemplateView):
    template_name = 'registration/profile_form.html'
```
4. Creamos el template profile_form.html
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Perfil{% endblock %}
{% block content %}
<main role="main">
  <div class="container">
    <div class="row mt-3 mb-5">
      <div class="col-md-9 mx-auto">
          <h3>Perfil</h3>
            <form action="" method="post">{% csrf_token %}
                {{ form.as_p }}
                <div class="text-center">
                    <input type="submit" class="btn btn-primary btn-block" value="Actualizar" />
                </div>
            </form>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```
5. Configuramos la url en _views.py_ de la app
```python
from django.urls import path
from .views import SingUpView, ProfileUpdate

urlpatterns = [
    path('signup/', SingUpView.as_view(), name="signup"),
    path('profile/', ProfileUpdate.as_view(), name="profile")
]
```
6. Si teniamos configurado el _LOGIN_REDIRECT_URL_ podemos comentarlo para que al iniciar sesión nos envie a 'profile' 
7. Agregamos la liga a nuestro perfil en donde lo queramos
```python
    <li class="nav-item">
        <a class="nav-link" href="{% url 'profile' %}">Perfil</a>
    </li>
```