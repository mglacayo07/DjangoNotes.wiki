1. Creamos en nuestra app registration el fichero forms.py
```python
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User


class UserCreationFormWithEmail(UserCreationForm):
    email = forms.EmailField(required=True, help_text="Requerido, 254 caracteres como máxico y debe ser valido")
    
    class Meta:
        model = User
        fields = ("username", "email", "password1", "password2")
```

2. Importamos en views.py 
```python
#from django.contrib.auth.forms import UserCreationForm
from .forms import UserCreationFormWithEmail
from django.views.generic import CreateView
from django.urls import reverse_lazy
from django import forms

class SingUpView(CreateView):
    form_class = UserCreationFormWithEmail
    #success_url = reverse_lazy('login')
    template_name = 'registration/singup.html'

    def get_success_url(self):
        return reverse_lazy('login') + '?register'

    def get_form(self, form_class=None):
        form = super(SingUpView, self).get_form()
        # Modificar en tiempo real el formulario
        form.fields['username'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Nombre de usuario'})
        form.fields['email'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Email'})
        form.fields['password1'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Contraseña'})
        form.fields['password2'].widget = forms.TextInput(attrs={'class': 'form-control mb-2',
                                                                'placeholder': 'Confirmación de contraseña'})

        return form
```
## Validando que el email sea único
Podemos agregar una validación especifica de campo. En _forms.py_ creamos el metodo validador. **IMPORTANTE**Debe se definido por la palabra clean_nombreDelCampo
```python
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User


class UserCreationFormWithEmail(UserCreationForm):
    email = forms.EmailField(required=True, help_text="Requerido, 254 caracteres como máxico y debe ser valido")

    class Meta:
        model = User
        fields = ("username", "email", "password1", "password2")

    def clean_email(self):
        email = self.cleaned_data.get("email")
        if User.objects.filter(email=email).exists():
            raise forms.ValidationError("El email ya está registrado, prueba con otro.")
        return email

```