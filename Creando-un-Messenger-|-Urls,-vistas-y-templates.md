## Comandos terminal
Antes de comensar agregaremos unos mensajes para las pruebas desde la terminal.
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