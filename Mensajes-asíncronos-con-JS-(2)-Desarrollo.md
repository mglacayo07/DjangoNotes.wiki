## Continuemos
1. Modifiquemos nuestro template.html para darle formato al content y enviar los datos correctamente.
```jinja2
<textarea id="content" class="form-control mb-2" rows="2" placeholder="Escribe tu mensaje aquí"></textarea>
<button id="testBtn" class="btn btn-primary btn-sm btn-block" disabled>Petición asíncrona de prueba</button>
<script>
   var send = document.getElementById("testBtn");
   send.addEventListener("click", function () {
      var content = encodeURI(document.getElementById("content").value);
      if (content.length > 0){
         const url = "{% url 'messenger:add' thread.pk %}" + "?content="+content;
         fetch(url).then(response => response.json()).then(function (data) {
            alert(data.created);
         })
      }
   })

   // Evento que activa o desactiva el botón dependiendo si hay o no mensaje
   var content = document.getElementById("content");
   content.addEventListener("keyup", function () {
      if (!this.checkValidity() || !this.value){
         send.disabled = true;
      }else{
         send.disabled = false;
      }
   })
</script>
```
**IMPORTANTE** Para codificar el contenido para que se pueda enviar correctamente el parámetro sin importar los & o caracteres que llegaran a existir utilizamos `encodeURIComponent`
2. f


Siguiente capitulo [click aquí](https://github.com/mglacayo07/DjangoNotes/wiki/Mensajes-as%C3%ADncronos-con-JS-(3)-Detalles)