Un model manager es un gestor de modelos que nos permite crear nuestros propios filtros. En este caso utilizamos 2 test para crear nuestros filtros personalizados en el modelo `find` y `find_or_create`

tests.py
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

    def test_find_thread_with_cursom_manger(self):
        self.thread.users.add(self.user1, self.user2)
        thread = Thread.objects.find(self.user1, self.user2)
        self.assertEqual(self.thread, thread)

    def test_find_or_create_thread_witg_cursom_manger(self):
        self.thread.users.add(self.user1, self.user2)
        thread = Thread.objects.find_or_create(self.user1, self.user2)
        self.assertEqual(self.thread, thread)
        thread = Thread.objects.find_or_create(self.user1, self.user3)
        self.assertIsNotNone(thread)
```

Creando nuestros propio Model Manager
```python

# Nos ayudara a crear nuestros filtros personalizados
class ThreadManager(models.Manager):
    # En un Manager el self hace referencia al queryset Modelo.objects.all()
    def find(self, user1, user2):
        queryset = self.filter(users=user1).filter(users=user2)
        if len(queryset) > 0:
            return queryset[0]
        return None

    def find_or_create(self, user1, user2):
        thread = self.find(user1, user2)
        if thread is None:
            thread = Thread.objects.create()
            thread.users.add(user1, user2)
        return thread

class Thread(models.Model):
    users = models.ManyToManyField(User, related_name='thread')
    messages = models.ManyToManyField(Message)

    objects = ThreadManager()

```