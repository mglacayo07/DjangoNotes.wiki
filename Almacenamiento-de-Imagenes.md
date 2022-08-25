## Optimizando el almacenamiento del avatar.

Para optimizar el almacenamiento lo que hacemos en el siguiente código es realizar una función _custom_upload_to_ que recibe la instancia actual que se esta guardando y el nombre del archivo nuevo. Lo que hacemos es borrar la imagen vieja que se encontraba dada de alta y regresamos el nombre el url donde se guardara la nueva. Esta función la ponemos dentro del modelo de _Profile_ en el _ImageField_

```python
from django.db import models
from django.contrib.auth.models import User
from django.dispatch import receiver
from django.db.models.signals import post_save


def custom_upload_to(instance, filename):
    old_instance = Profile.objects.get(pk=instance.pk)
    old_instance.avatar.delete()
    return 'profiles/' + filename


class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    avatar = models.ImageField(upload_to=custom_upload_to, null=True, blank=True)
    bio = models.TextField(null=True,blank=True)
    link = models.URLField(max_length=200,null=True,blank=True)
```