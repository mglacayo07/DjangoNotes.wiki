Una signal o señal es un disparador que se llama automáticamente después de un evento que ocurre en nuestro ORM. Ej. crear un perfil justo después de que se crea un usuario. Es decir, una señal configura un método que se ejecutara después de que algo ocurra con la instancia, la acción dependera del tipo de señal que estemos utilizando. 


Tipos de señales [[django](https://docs.djangoproject.com/en/4.1/topics/signals/)]:
* `pre_save` Justo antes de guardar una instancia 
* `post_save` Justo después de guardar una instancia 
* `pre_delete` Justo antes de eliminar una instancia 
* `post_delete` Justo después de eliminar una instancia 
## Definiendo una señal
Se pueden crear en el models.py de nuestra app. Para crear una señal utilizaremos un decorador para agregar la funcionalidad de se cree automáticamente la señal.
```python
from django.db import models
from django.contrib.auth.models import User
from django.dispatch import receiver
from django.db.models.signals import post_save


@receiver(post_save,sender=User)
def ensure_profile_exists(sender, instance, **kwargs):
    if kwargs.get('created', False):
        Profile.objects.get_or_create(user=instance)
        print("Se acaba de crear un usuario y su perfil enlazado")

```