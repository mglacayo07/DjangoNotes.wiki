## Decorador dentro de Mixin
```python
from django.contrib.admin.views.decorators import staff_member_required
from django.utils.decorators import method_decorator

class StaffRequiredMixin(object):
    """
    Este mixin requerirá que el usuario sea miembro del staff
    """
    @method_decorator(staff_member_required)
    def dispatch(self,request, *args, **kwargs):
        return super(StaffRequiredMixin,self).dispatch(request,*args,**kwargs)

```
## Decorador directo en la clase. []()
En estos casos es necesario especificar en que método se solicitará el decorador
```python
@method_decorator(staff_member_required, name="dispatch")
class PageCreate(CreateView):
    #...
```
## login_required [django](https://docs.djangoproject.com/en/4.1/topics/auth/default/#the-login-required-decorator)
Para comprobar que un usuario esta identificado

## permission_required [django](https://docs.djangoproject.com/en/4.1/topics/auth/default/#the-permission-required-decorator)
Para comprobar que un usuario esta identificado y tiene el permiso

## Decorando directo la urlpatterns [django](https://docs.djangoproject.com/en/4.1/topics/class-based-views/intro/#decorating-class-based-views)
```python
from django.contrib.auth.decorators import login_required, permission_required
from django.views.generic import TemplateView

from .views import VoteView

urlpatterns = [
    path('about/', login_required(TemplateView.as_view(template_name="secret.html"))),
    path('vote/', permission_required('polls.can_vote')(VoteView.as_view())),
]
```