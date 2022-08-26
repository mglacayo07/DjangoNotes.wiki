¿Qué es una petición asíncrona?<br>
_Un usuario navega por una página web y hace click en un enlace a una sección de la propia página, lo que implica una petición al servidor para devolverle la nueva página_
* **Forma síncrona:** el servidor y el cliente se encuentran sincronizados, el tiempo que tarde en contestar el servidor se verá reflejado en el cliente, quedando éste en la espera.
* **Forma asíncrona:** el servidor y el cliente no se encuentran sincronizados, el cliente maneja la petición y la respuesta en segundo plano, pudiendo llevar a cabo otras acciones.
## Campos de un mensaje
* **Hilo:** Lo enviaremos en el PATH de la petición con una <pk>
* **Usuario:** Lo encontraremos implícito en el objeto request.
* **Contenido:** Lo capturaremos de un widget textarea y lo enviaremos a través de un prámetro GET a la vista.
## Comencemos..
1. Crearemos la vista devolviendo un formato json
```python
#...
from django.http import Http404, JsonResponse

#...

def add_message(request,pk):
    json_response = {'created': False}
    return JsonResponse(json_response)
```
2. Crearemos el url
```python
from django.urls import path
from .views import ThreadList, ThreadDetail, add_message

messenger_patterns = ([
    path('', ThreadList.as_view(), name="list"),
    path('thread/<int:pk>/', ThreadDetail.as_view(), name="detail"),
    path('thread/<int:pk>/add/', add_message.as_view(), name="add"),
], "messenger")
```
3. Creamos la petición en JavaScript
```jinja2
          <script>
              var testBtn = document.getElementById("testBtn");
              testBtn.addEventListener("click", function () {
                  var content = "Esto es una prueba";
                  const url = "{% url 'messenger:add' thread.pk %}" + "?content="+content;
                  fetch(url).then(response => response.json()).then(function (data) {
                      alert(data.created);
                  })
              })
          </script>
```


Siguiente capítulo [click aquí](https://github.com/mglacayo07/DjangoNotes/wiki/Mensajes-as%C3%ADncronos-con-JS-(2)-Desarrollo)