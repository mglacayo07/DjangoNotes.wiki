## Template Tags como Filtros

Documentación oficial de Django [click aquí](https://docs.djangoproject.com/en/4.1/ref/templates/builtins/#built-in-filter-reference)

## length 
Regresa la longitud del valor.
```jinja2
{{ value|length }}  // ['a', 'b', 'c', 'd'] o "abcd" -> 4.
```
## length_is 
Regresa True si el argumento es de la longitud escrita.
```jinja2
{{ value|length_is:"4" }}  // ['a', 'b', 'c', 'd'] o "abcd" -> True.
```
## wordcount 
Regresa el número de palabras
```jinja2
{{ value|wordcount }}  // "Joel is a slug" -> 4.
```
## slugify 
Convierte a ASCII, elimina lo que no sea alfanumérico, _ o -, convierte a minúsculas 
```jinja2
{{ value|wordcount }}  // "Joel is a slug" -> "joel-is-a-slug".
```
## slice 
Funciona igual que python
```jinja2
{{ some_list|slice:":2" }}  // ['a', 'b', 'c'] -> ['a', 'b'].
```
## lower 
Convierte un string a minusculas
```jinja2
{{ value|lower }}  // Totally LOVING this Album! -> totally loving this album!.
```
## last 
Accedemos al último elemento de una lista
```jinja2
{{ lista|last }}  // [1,2,3,4] -> 4.
```
## truncatechars 
Se corta el string si el valor es mayor al número de caracteres especificado
```jinja2
{{ value|truncatechars:7 }}  // "Joel is a slug" -> "Joel i…".
```
## truncatechars_html
Iguarl que _truncatechars_ pero se respeta el código html
```jinja2
{{ value|truncatechars:7 }}  // "<p>Joel is a slug</p>" -> "<p>Joel i…</p>".
```
## truncatewords
Igual que _truncatechars_ pero cuenta las palabras completas
```jinja2
{{ value|truncatechars:7 }}  // "Joel is a slug" -> "Joel is …".
```
## yesno
Mapea el valor, True, False y uno opcional esicional None. Reeplazara la respuesta con el argumento proporcionado
```jinja2
{{ value|yesno:"yeah,no,maybe" }}
```