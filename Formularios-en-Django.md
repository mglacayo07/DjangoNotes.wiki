## Formularios en Django
Django también nos permite manejar los formularios de manera dinámica. Con los siguientes pasos podrás realizar un formulario creado por Django<br>
* Documentación oficial Django Formularios [click aquí](https://docs.djangoproject.com/en/4.1/topics/forms/)<br>
* Documentación oficial Django Campos para formularios [click aquí](https://docs.djangoproject.com/en/4.1/ref/forms/fields/#built-in-field-classes)
* Documentación oficial Django Renderizar fomularios de manera manual [click aquí](https://docs.djangoproject.com/en/4.1/topics/forms/#rendering-fields-manually)
## Crear Formulario con Django
1. Crear un fichero llamado _forms.py_ sobre el directorio de nuestra app.
2. Crear una clase con las información de nuestro formulario.
```python
from django import forms


class ContactForms(forms.Form):
    name = forms.CharField(label="Nombre", required=True)
    email = forms.EmailField(label="Correo electrónico", required=True)
    content = forms.CharField(label="Contenido", required=True)

```
3. Pasar el formulario a la vista. Para erro necesitamos instanciar la variable del formulario en _views.py_ y después en el _template.html_ 
```python
from django import forms


class ContactForms(forms.Form):
    name = forms.CharField(label="Nombre", required=True)
    email = forms.EmailField(label="Correo electrónico", required=True)
    content = forms.CharField(label="Contenido", required=True, widget=forms.Textarea)

```
```jinja2
<table>
     {{ contact_form.as_table }}
</table>

{% comment %}
     #Opcion 1: Como Parrafos
       contact_form.as_p
     #Opcion 2: Como Lista
       <ul>
          {{ contact_form.as_ul }}
       </ul>
     #Opcion 2: Como Tabla
{% endcomment %}
```
## Procesando y validación
1. Tenemos que poner nosotros el tag en el template de form y el input para el botón de submit
2. También es necesario utilizar el tag _{% csrf_token %}_ para que Django sepa que la petición es controlada y no es de una pagina externa.
```jinja2
{% if 'ok' in request.GET %}
    <p><b>Su mensaje se ha enviado correctamente, en breve nos pondremos en contacto con usted.</b></p>
{% endif %}
<form action="" method="POST">
    {% csrf_token %}
    <table>
        {{ contact_form.as_table }}
    </table>
    <input type="submit" value="Enviar">
</form>
```
3. Obtener la información en el controlador
```python
from django.shortcuts import render, redirect
from django.urls import reverse
from .forms import ContactForms


def contact(request):
    print("Tipo de petición: {}".format(request.method))
    kw = { 'contact_form': ContactForms()}
    if request.method == "POST":
        print("Entro por POST")
        kw['contact_form'] = ContactForms(data=request.POST)
        if kw['contact_form'].is_valid():
            name = request.POST.get('name','')
            email = request.POST.get('email', '')
            content = request.POST.get('content', '')
            # Suponemos que salio bien
            return redirect(reverse('contact')+'?ok')  # Eso es como hacer un {% url nombre %} para no tener el url fijo
    return render(request, "contact/contact.html",kw)
```
## Dando formato al formulario
Documentación oficial Django para renderizar fomularios de manera manual [click aquí](https://docs.djangoproject.com/en/4.1/topics/forms/#rendering-fields-manually)<br>
En _forms.py_
```python
from django import forms


class ContactForms(forms.Form):
    name = forms.CharField(label="Nombre", required=True, 
                           widget=forms.TextInput(
                               attrs={
                                   'class':'form-control',
                                   'placeholder':"Escribe tu nombre"
                               }
                           ),
                           min_length=3)
    email = forms.EmailField(label="Correo electrónico", required=True, 
                             widget=forms.EmailInput(
                                 attrs={
                                     'class':'form-control',
                                     'placeholder':"Escribe tu correo electrónico"
                                 }
                             ), 
                             max_length=100)
    content = forms.CharField(label="Contenido", required=True, 
                              widget=forms.Textarea(
                                  attrs={
                                      'class':'form-control',
                                      'rows':3,
                                      'placeholder':"Escribe tu mensaje"
                                  }
                              ), 
                              min_length=10, max_length=100)
```
En contact.html
```jinja2
<form method="POST" action="">
     {% csrf_token %}
     <div class="form-group">
          <label>Nombre *</label>
          <div class="input-group">
               {{ contact_form.name }}
          </div>
          {{ contact_form.name.errors }}
     </div>
     <div class="form-group">
          <label>Email *</label>
          <div class="input-group">
               {{ contact_form.email }}
          </div>
          {{ contact_form.email.errors }}
     </div>
     <div class="form-group">
          <label>Mensaje *</label>
          <div class="input-group">
               {{ contact_form.content }}
          </div>
               {{ contact_form.content.errors }}
     </div>
     <div class="text-center">
           <input type="submit" class="btn btn-primary btn-block py-2" value="Enviar">
     </div>
</form>
```