## Comandos terminal
Antes de comenzar agregaremos unos mensajes para las pruebas desde la terminal.
```shell
% python manage.py shell

Python 3.8.9 (default, May 17 2022, 12:55:41) 
[Clang 13.1.6 (clang-1316.0.21.2.5)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from django.contrib.auth.models import User
>>> from messenger.models import Thread, Message
>>> maria = User.objects.get(username="adminDjango")
>>> test1 = User.objects.get(username="Test001")
>>> thread = Thread.objects.find_or_create(maria,test1)
>>> thread.messages.add(Message.objects.create(user=maria, content="Buenos dias"))
Thread object (1) pre_add {1}
Thread object (1) post_add {1}
>>> thread.messages.add(Message.objects.create(user=test1, content="Buenos días, ¿como estas?"))
Thread object (1) pre_add {2}
Thread object (1) post_add {2}
>>> thread.messages.add(Message.objects.create(user=maria, content="Bien bien, estudiando Django"))
Thread object (1) pre_add {3}
Thread object (1) post_add {3}
>>> thread.messages.add(Message.objects.create(user=test1, content="Super!"))
Thread object (1) pre_add {4}
Thread object (1) post_add {4}
>>> 
```
1. Creamos nuestras vistas en `views.py`
```python
from django.contrib.auth.decorators import login_required
from django.utils.decorators import method_decorator
from django.views.generic.detail import DetailView
from django.views.generic import TemplateView
from django.http import Http404
from .models import Thread


@method_decorator(login_required, name="dispatch")
class ThreadList(TemplateView):
    template_name = "messenger/thread_list.html"


@method_decorator(login_required, name="dispatch")
class ThreadDetail(DetailView):
    model = Thread

    def get_object(self, queryset=None):
        obj = super(ThreadDetail, self).get_object()
        if self.request.user not in obj.users.all():
            raise Http404()
        return obj
```
2. Creamos nuestras urls en `urls.py` de la app y las importamos en `settings.py` del proyecto
```python
from django.urls import path
from .views import ThreadList, ThreadDetail

messenger_patterns = ([
    path('', ThreadList.as_view(), name="list"),
    path('thread/<int:pk>/', ThreadDetail.as_view(), name="detail"),
], "messenger")
```
```python
#.. 
from messenger.urls import messenger_patterns

urlpatterns = [
   #...
    # Paths de messenger
    path('messenger/', include(messenger_patterns)),
]

#...
```
3. Creamos nuestros templates/messenger y ponemos los templates [thread_detail.html](https://github.com/mglacayo07/DjangoNotes/blob/main/jinja/messenger/v.1/thread_detail.html) y [thread_list.html](https://github.com/mglacayo07/DjangoNotes/blob/main/jinja/messenger/v.1/thread_list.html)
