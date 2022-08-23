## Formularios en Django
Django también nos permite manejar los formularios de manera dinámica. Con los siguientes pasos podrás realizar un formulario creado por Django<br>
* Documentación oficial Django Formularios [click aquí](https://docs.djangoproject.com/en/4.1/topics/forms/)<br>
* Documentación oficial Django Campos para formularios [click aquí](https://docs.djangoproject.com/en/4.1/ref/forms/fields/#built-in-field-classes)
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
