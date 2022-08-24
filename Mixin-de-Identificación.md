Documentación oficial Django [click aquí](https://docs.djangoproject.com/en/4.1/topics/class-based-views/mixins/)
Mixin es la implementación de una o varias funcionalidades para una clase. Podemos crearla una vez y heredar el comportamiento. 
1. Crear nuestra clase Mixin. Esta clase revisa si el usuario que esta accediendo esta dentro del staff de administradores y si no lo esta lo redirige al inicio de sesión
```python
from django.urls import reverse_lazy
from django.shortcuts import redirect


class StaffRequiredMixin(object):
    """
    Este mixin requerirá que el usuario sea miembro del staff
    """
    def dispatch(self,request, *args, **kwargs):
        if not request.user.is_staff:
            return redirect(reverse_lazy('admin:login'))
        return super(StaffRequiredMixin,self).dispatch(request,*args,**kwargs)

```
2. Heredar la clase Mixin. Como la clase que hicimos revisa si eres administrador la heredaremos en nuestras clases CRUD del movelo Pages
```python

class PageCreate(StaffRequiredMixin,CreateView):
    #...


class PageUpdate(StaffRequiredMixin,CreateView):
    #...


class PageDelete(StaffRequiredMixin,CreateView):
    #...

```
