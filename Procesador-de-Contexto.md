Con ayuda del procesador de contexto podremos crear diccionarios desde una app que serán accesibles para todo el proyecto.

1. Crear un nuevo fichero dentro de la app llamado _processors.py_
2. Crear dentro del archivo nuestro diccionario de contextos.
```python
def ctx_dict(requests):  # Context diccionary
    ctx = {'test':'hola'}
    return ctx
```
3. Actualizar en _setting.py_ el arreglo de _context_processors_
```python
'context_processors': [
     'django.template.context_processors.debug',
     'django.template.context_processors.request',
     'django.contrib.auth.context_processors.auth',
     'django.contrib.messages.context_processors.messages',
     'app.processors.ctx_dict',
],
```
4. Desde cualquier template podremos acceder al diccionario y utilizar
```jinja2
{{ test }}
```