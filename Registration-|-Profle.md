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
3. Creamos nuestro propio formulario en el forms.py de registration
```python
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User
from .models import Profile

#...


class ProfileForm(forms.ModelForm):
    class Meta:
        model = Profile
        fields = ['avatar','bio','link']
        widgets = {
            'avatar': forms.ClearableFileInput(attrs={'class':'form-control-file mt-3'}),
            'bio': forms.Textarea(attrs={'class': 'form-control mt-3', 'rows': 3, 'placeholder': 'Biografía'}),
            'link': forms.Textarea(attrs={'class': 'form-control mt-3', 'placeholder': 'Enlace'})
        }

```
4. Creamos un UpdateView en la app registration para editar el perfil en _views.py_
```python
#...
from django.views.generic.edit import UpdateView
from django.utils.decorators import method_decorator
from django.contrib.auth.decorators import login_required
from .models import Profile
#...

#...

@method_decorator(login_required, name='dispatch')
class ProfileUpdate(UpdateView):
    form_class = ProfileForm
    success_url = reverse_lazy('profile')
    template_name = 'registration/profile_form.html'

    def get_object(self, queryset=None):
        # recuperar el objeto que se va a editar
        profile, created = Profile.objects.get_or_create(user=self.request.user)
        return profile

```
5. Creamos el template profile_form.html
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Perfil{% endblock %}
{% block content %}
<style>.errorlist{color:red;} label{display:none}</style>
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto mb-5">
        <form action="" method="post" enctype="multipart/form-data">{% csrf_token %}
          <div class="row">
            <!-- Previa del avatar -->
            <div class="col-md-2">
              {% if request.user.profile.avatar %}
                <img src="{{request.user.profile.avatar.url}}" class="img-fluid">
                <p class="mt-1">¿Borrar? <input type="checkbox" id="avatar-clear" name="avatar-clear" /></p>
              {% else %}
                  <img src="{% static 'registration/img/no-avatar.jpg' %}" class="img-fluid">
              {% endif %}
            </div>
            <!-- Formulario -->
            <div class="col-md-10">
              <h3>Perfil</h3>
              <input type="file" name="avatar" class="form-control-file mt-3" id="id_avatar">
              {{ form.bio }}
              {{ form.link }}
              <input type="submit" class="btn btn-primary btn-block mt-3" value="Actualizar">
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```
**IMPORTANTE** debemos poner en nuestro form `enctype="multipart/form-data"` para que pueda aceptar la imagen de vuelta y se pueda visualizar
6. Agregamos a nuestra app la imagen que default en caso de que no haya una seleccionada en `registration/static/registration/img/no-avatar.png` descarga la imagen de [aquí](https://github.com/mglacayo07/DjangoNotes/blob/main/img/no-avatar.jpg)
7. Configuramos la url en _views.py_ de la app
```python
from django.urls import path
from .views import SingUpView, ProfileUpdate

urlpatterns = [
    path('signup/', SingUpView.as_view(), name="signup"),
    path('profile/', ProfileUpdate.as_view(), name="profile")
]
```
8. Si teniamos configurado el _LOGIN_REDIRECT_URL_ podemos comentarlo para que al iniciar sesión nos envie a 'profile' 
9. Agregamos la liga a nuestro perfil en donde lo queramos
```python
    <li class="nav-item">
        <a class="nav-link" href="{% url 'profile' %}">Perfil</a>
    </li>
```
10. Migramos el modelo 
```python
python manage.py makemigrations registration
python manage.py migrate registration
```
