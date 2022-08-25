Documentación oficial de django [aquí](https://docs.djangoproject.com/en/4.1/topics/testing/overview/).

Para declarar las pruebas utilizamos el archivo _test.py_.<br>
En esta prueba crearemos un usuario 'test' y después en la función `test_profile_exists` buscaremos el perfil del usuario para saber que lo que hicimos en la lección anterior sí funciono y se crea automáticamente el perfil del usuario justo después de que este se crea.
1. Definimos nuestra clase de prueba:
```python
from django.test import TestCase
from .models import Profile
from django.contrib.auth.models import User


# Create your tests here.
class ProfileTestCase(TestCase):
    
    def setUp(self):
        User.objects.create_user('test','test@test.com','test1234')
        
    def test_profile_exists(self):
        exists = Profile.objects.filter(user__username='test').exists()
        self.assertEqual(exists,True)

````
2. Corremos nuestra prueba en terminal.
```terminal
% python manage.py test registration
Found 1 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
Se acaba de crear un usuario y su perfil enlazado
.
----------------------------------------------------------------------
Ran 1 test in 0.129s

OK
Destroying test database for alias 'default'...
```