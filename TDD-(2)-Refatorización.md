Si agregamos un nuevo test al anterior encontraremos un hueco de seguridad, los usuarios que no se encuentran dentro del thred de la conversación pueden agregar mensajes, esto lo comprobamos con el siguiente test.
```python
from django.test import TestCase
from django.contrib.auth.models import User
from .models import Thread, Message


class ThreadTestCase(TestCase):
    # Esta función inicializa la clase
    def setUp(self):
        self.user1 = User.objects.create_user('user1', None, 'test1234')
        self.user2 = User.objects.create_user('user2', None, 'test1234')
        self.user3 = User.objects.create_user('user3', None, 'test1234')

        self.thread = Thread.objects.create()

    def test_add_message_from_user_not_in_thread(self):
        self.thread.users.add(self.user1, self.user2)
        message1 = Message.objects.create(user=self.user1, content="Hola como estas?")
        message2 = Message.objects.create(user=self.user2, content="Hola, bien y tu que tal?")
        message3 = Message.objects.create(user=self.user3, content="soy un espia muahaha")
        self.thread.messages.add(message1, message2, message3)
        self.assertEqual(len(self.thread.messages.all()), 2)

        for message in self.thread.messages.all():
            print("({}): {}".format(message.user, message.content))
```
Refactorizando sería cambiar nuestro error para que funcione nuestro test correctamente. Realizando los siguientes cambios logramos hacer que nuestro test funcione correctamente.
## m2m_changed[¶](https://docs.djangoproject.com/en/4.1/ref/signals/#m2m-changed)
Dentro de nuestro models.py agregaremos una señal ([signal](https://github.com/mglacayo07/DjangoNotes/wiki/Introducci%C3%B3n-a-las-se%C3%B1ales-%7C-Signals)) para que antes de que se agregue un mensaje a nuestro thred se valide que el usuario que esta ingresando el mensaje pertenezca al thread.
```python
from django.db import models
from django.contrib.auth.models import User
from django.db.models.signals import m2m_changed #many to many changes


class Message(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    content = models.TextField()
    created = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['created']


class Thread(models.Model):
    users = models.ManyToManyField(User, related_name='thread')
    messages = models.ManyToManyField(Message)


def messages_changed(sender,**kwargs):
    instance = kwargs.pop("instance", None)
    action = kwargs.pop("action", None)
    pk_set = kwargs.pop("pk_set", None)
    print(instance, action, pk_set)

    false_pk_set = set()
    if action is "pre_add":
        for msg_pk in pk_set:
            msg = Message.objects.get(pk=msg_pk)
            if msg.user not in instance.users.all():
                print("Ups, ({}) no forma parte del hilo".format(msg.user))
                false_pk_set.add(msg_pk)
    # Buscar los mensajes de false_pk_set que si están en el pk_set y los borramos de pk_set
    pk_set.difference_update(false_pk_set)

m2m_changed.connect(messages_changed, sender=Thread.messages.through)
```