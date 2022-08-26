## Finalizando
En esta lección se hace que el chat del messenger se actualice automáticamente cuando enviemos el mensaje.
1. Crear el evento en el template.html 
```jinja2
<script>
var send = document.getElementById("testBtn");
send.addEventListener("click", function () {
   var content = encodeURI(document.getElementById("content").value);
   if (content.length > 0){
      const url = "{% url 'messenger:add' thread.pk %}" + "?content="+content;
      fetch(url, {'credentials':'include'}).then(response => response.json()).then(function (data) {
         // Si el mensaje se ha creado correctamente...
         if (data.created) {
            // Aquí iría el código de creación del mensaje dinámicamente
            var message = document.createElement('div');
            message.classList.add('mine','mb-3');
            message.innerHTML = '<small><i>Hace unos segundos</i></small><br>'+decodeURIComponent(content);
            document.getElementById("thread").appendChild(message);
            ScrollBottomInThread();
            document.getElementById("content").value = "";
            send.disabled = true;
         } else {
            // Si algo ha ido mal podemos debugear en la consola del inspector
            console.log("Algo ha fallado y el mensaje no se ha podido añadir.")
         }
      })
   }
})

<!-- #... -->


// Forzar el Scroll abajo del todoo
function ScrollBottomInThread(){
   var thread = document.getElementById("thread");
   thread.scrollTop = thread.scrollHeight;
}
ScrollBottomInThread();
<script>
```