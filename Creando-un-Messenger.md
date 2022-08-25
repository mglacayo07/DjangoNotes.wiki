## Messenser, Análisis y diseño.
1. Crear la app messenger
```

% python manage.py startapp messenger
```
2. Definir el modelo en _models.py_ de nuestra nueva app
```python
from django.db import models
from django.contrib.auth.models import User


class Message(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    content = models.TextField()
    created = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['created']


class Thread(models.Model):
    users = models.ManyToManyField(User, related_name='thread')
    content = models.ManyToManyField(Message)

```
3. Realizar las migraciones
```
python manage.py makemigrations messenger
python manage.py migrate messenger
```