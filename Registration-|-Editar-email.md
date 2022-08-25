1. Crear formulario en forms.py
```python
class EmailForm(forms.ModelForm):
    email = forms.EmailField(required=True, help_text="Requerido, 254 caracteres como máxico y debe ser valido")

    class Meta:
        model = User
        fields = ("email",)

    def clean_email(self):
        email = self.cleaned_data.get("email")
        # self.changed_data es una lista con los campos que fueron modificados
        if 'email' in self.changed_data:
            if User.objects.filter(email=email).exists():
                raise forms.ValidationError("El email ya está registrado, prueba con otro.")
        return email
```
2. Crear nuestra vista en views.py
```python
@method_decorator(login_required, name='dispatch')
class EmailUpdate(UpdateView):
    form_class = EmailForm
    success_url = reverse_lazy('profile')
    template_name = 'registration/profile_email_form.html'

    def get_object(self, queryset=None):
        # recuperar el objeto que se va a editar
        return self.request.user

    def get_form(self, form_class=None):
        form = super(EmailUpdate, self).get_form()
        # Modificar en tiempo real el formulario
        form.fields['email'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                             'placeholder': 'Email'})
        return form
```
3. Crear nuestro `profile_email_form.html`
```jinja2
{% extends 'core/base.html' %}
{% load static %}
{% block title %}Email{% endblock %}
{% block content %}
<style>.errorlist{color:red;} label{display: none}</style>
<main role="main">
  <div class="container">
    <div class="row mt-3">
      <div class="col-md-9 mx-auto mb-5">
        <form action="" method="post">{% csrf_token %}
          <h3 class="mb-4">Email</h3>
            {{ form.as_p }}
          <p><input type="submit" class="btn btn-primary btn-block" value="Actualizar"></p>
        </form>
      </div>
    </div>
  </div>
</main>
{% endblock %}
```
4. Crear nuestros endpoints en _urls.py
```python
from django.urls import path
from .views import EmailUpdate #...

urlpatterns = [
    #...
    path('profile/email/', EmailUpdate.as_view(), name="profile_email"),
]
```
5. Agregar la liga a nuestra vista desde donde queremos acceder a ella. En este caso desde _profile_form.html_
```jinja2
<p class="mt-3">Si deseas editar tu email haz click <a href="{% url 'profile_email' %}">aquí</a></p>
```