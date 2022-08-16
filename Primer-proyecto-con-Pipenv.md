# Primer proyecto con Pipenv
1. Crear entorno virtual instalando los paquetes necesarios que utilizaremos
```
   $ pipenv install django django-ckeditor Pillow pylint pylint-django
```
* django: el framework del curso.
* djangock: editor para editar campos de texto.
* Pillow: para gestionar imagenes.
* pylint: para mostrar los errores sin necesidad de ejecutar el código.
* pylint-django: para mostrar los errores en djangp sin necesidad de ejecutar el código.
2. Crear el proyecto en django
```
   $ pipenv run django-admin startproject webpersonal
```
3. Configurar nuestro interprete de python en el IDE que estemos utilizando.
4. Activar nuestro entorno virtual
```
   $ pipenv shell
```
5. Ejecutar nuestro proyecto y lo visualizaremos en [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
```
   $ python manage.py runserver
```
## Documentación adicional

django-admin and manage.py[click aquí](https://docs.djangoproject.com/en/dev/ref/django-admin/)<br>
Configuración base de un proyecto Django en Visual Studio Code [click aquí](https://gist.github.com/hcosta/6e4066ad1b938c888546c5f0a9616c48)

