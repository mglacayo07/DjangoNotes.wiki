# Documentación de TDD
* Desarrollo guiado por pruebas [[aquí](https://es.wikipedia.org/wiki/Desarrollo_guiado_por_pruebas)]
* Introducción a las TDD en Python [[aquí](https://www.freecodecamp.org/news/learning-to-test-with-python-997ace2d8abe)]
* Beginning Test-Driven Development in Python [[aquí](https://code.tutsplus.com/tutorials/beginning-test-driven-development-in-python--net-30137)]
* TDD in Python in 5 minutes [[aquí](https://dzone.com/articles/tdd-python-5-minutes)]
## TDD -> Test Driven Development
![Captura de Pantalla 2022-08-25 a la(s) 15 58 00](https://user-images.githubusercontent.com/42071893/186767543-e08aa58e-d553-4a99-802d-53fe8540c1f2.png)
## Comandos para ejecutar nuestras pruebas
```python
    % python manage.py test messenger  # Ejecuta todas las pruebas de la app messenger
    % python manage.py test messenger.ThreadTestCase  # Ejecuta todas las pruebas de la app messenger que estén dentro de la clase ThreadTestCase 
    % python manage.py test messenger.ThreadTestCase.test_add_users_to_thread  # Ejecuta las pruebas de la función que esta dentro de la clase  ThreadTestCase
    
```
Pruebas:
```python
from django.test import TestCase
from django.contrib.auth.models import User
from .models import Thread, Message


class ThreadTestCase(TestCase):
    # Esta función inicializa la clase
    def setUp(self):
        self.user1 = User.objects.create_user('user1', None, 'test1234')
        self.user2 = User.objects.create_user('user2', None, 'test1234')

        self.thread = Thread.objects.create()

    def test_add_users_to_thread(self):
        self.thread.users.add(self.user1, self.user2)
        self.assertEqual(len(self.thread.users.all()), 2)

    def test_filter_thread_by_users(self):
        self.thread.users.add(self.user1, self.user2)
        threads = Thread.objects.filter(users=self.user1).filter(users=self.user2)
        self.assertEqual(self.thread, threads[0])

    def test_filter__non_existent_thread(self):
        threads = Thread.objects.filter(users=self.user1).filter(users=self.user2)
        self.assertEqual(len(threads), 0)

    def test_add_message_to_thread(self):
        self.thread.users.add(self.user1, self.user2)
        message1 = Message.objects.create(user=self.user1, content="Hola como estas?")
        message2 = Message.objects.create(user=self.user2, content="Hola, bien y tu que tal?")
        self.thread.messages.add(message1,message2)
        self.assertEqual(len(self.thread.messages.all()), 2)

        for message in self.thread.messages.all():
            print("({}): {}".format(message.user, message.content))

```
Siguiente parte [aquí](https://github.com/mglacayo07/DjangoNotes/wiki/TDD-(2)-Refatorizaci%C3%B3n)