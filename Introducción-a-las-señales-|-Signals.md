Una signal o señal es un disparador que se llama automáticamente después de un evento que ocurre en nuestro ORM. Ej. crear un perfil justo después de que se crea un usuario.

Se pueden crear en el models.py de nuestra app.
Tipos de señales [[django](https://docs.djangoproject.com/en/4.1/topics/signals/)]:
* Justo antes de guardar una instancia
* Justo después de guardar una instancia
* Justo antes de eliminar una instancia
* Justo después de eliminar una instancia
## Definiendo una señal
1. Crear la señal. Utilizaremos un decorador para agregar la funcionalidad de se cree automáticamente la señal.
```python

```