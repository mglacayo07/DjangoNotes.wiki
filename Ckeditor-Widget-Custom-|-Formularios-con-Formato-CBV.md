## Ckeditor Widget Custom
Para agregar el formato de Ckeditor
1. Crear forms.py dentro de nuestra app
```python
from django import forms
from .models import Page


class PageForm(forms.ModelForm):

    class Meta:
        model = Page
        fields = ['title','content','order']
        widgets = {
            'title': forms.TextInput(attrs={'class':'form-control','placeholder':'Título'}),
            'content': forms.Textarea(attrs={'class':'form-control'}),
            'order': forms.NumberInput(attrs={'class':'form-control'}),
        }
        labels = {
            'title': '',
            'content':'',
            'order':'',
        }
```
2. En nuestras CBV establecer como el _form_class_ con nuestro fomulario
```python
class PageCreate(CreateView):
    model = Page
    form_class = PageForm
    success_url = reverse_lazy('pages:pages')
```
## Ckeditor widgets sin renderizar bien el width
1. Para hacer responsivo el widget de editor de texto agregamos el siguiente directorio a nuesta aplicación
* app/static/pages/css/custom_ckeditor.css
```css
.django-ckeditor-widget, .cke_editor_id_content {
    width: 100% !important;
    max-width: 821px !important;
}
```
2. Extenemos en nuestro template de la aplicación
```jinja2
{% load static %}
<script type="text/javascript" src="{% static "ckeditor/ckeditor-init.js" %}"></script>
<script type="text/javascript" src="{% static "ckeditor/ckeditor/ckeditor.js" %}"></script>
<link href="{% static 'app/css/custom_ckeditor.css' %}" rel="stylesheet">

```
3. Si queremos extender la propiedad a la vista administrativa debemos poner el siguiente código dentro del _admin.py_ de nuestra aplicación.
```python
from django.contrib import admin
from .models import Page


# Register your models here.
class PageAdmin(admin.ModelAdmin):
    list_display = ('title', 'order')

    class Media:
        css = {
            'all': ('pages/css/custom_ckeditor.css',)
        }


admin.site.register(Page, PageAdmin)

```