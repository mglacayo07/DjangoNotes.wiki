# Tipos de Campos

Documentación oficial Django: [click aquí](https://docs.djangoproject.com/en/4.1/ref/models/fields/#model-field-types)
## Cadenas de Texto
* **CharField** &#8594; Para almacenar pequeños o medianos textos
* **TextField** &#8594; Para almacenar textos de longitud indeterminada
## Numericos
* **IntegerField** &#8594; Valores desde -2147483648 hasta 2147483647
* **PositiveIntegerField** &#8594; Valores desde 0 hasta 2147483647 
* **SmallIntegerField** Valores desde -32767 hasta 32767
* **PositiveSmallIntegerField** &#8594; Valores desde 0 hasta 32767
* **BigIntegerField** Valores desde -9223372036854775808 hasta 9223372036854775807
* **PositiveBigIntegerField** &#8594; Valores desde 0 hasta 9223372036854775807
## Decimales
* **FloatField** &#8594; float regresa una aproximación al número
* **DecimalField** &#8594; se utiliza cuando la precisión es muy importante (precios y pagos)
## Fechas
* **DateField** &#8594; almacena únicamente el día como en python datetime.date
* **TimeField** &#8594; almacena únicamente el horario como en python datetime.time
* **DateTimeField** &#8594; almacena fecha y hora como en python datetime.datetime
## Booleano
* **BinaryField** &#8594; Guarda información en binarios, pueden asignarse bytes, bytearray y memoryview
* **BooleanField** &#8594; Permite valores true/false

# Opciones de Campos
Documentación oficial Django: [click aquí](https://docs.djangoproject.com/en/4.1/ref/models/fields/#field-options)

En campos DateTimeField, DateTime o TimeField:
* **auto_now_add** &#8594; Guarda en el momento de la creación de la instancia del campo
* **auto_now** &#8594; Guarda en el momento de la última actualización de la instancia

### **Field.choices**
Es una opción que permite generar una lista desplegable de opciones si se le pasa una tupla de tuplas.
```
from django.db import models

class Student(models.Model):
    FRESHMAN = 'FR'
    SOPHOMORE = 'SO'
    JUNIOR = 'JR'
    SENIOR = 'SR'
    GRADUATE = 'GR'
    YEAR_IN_SCHOOL_CHOICES = [
        (FRESHMAN, 'Freshman'),
        (SOPHOMORE, 'Sophomore'),
        (JUNIOR, 'Junior'),
        (SENIOR, 'Senior'),
        (GRADUATE, 'Graduate'),
    ]
    year_in_school = models.CharField(
        max_length=2,
        choices=YEAR_IN_SCHOOL_CHOICES,
        default=FRESHMAN,
    )

    def is_upperclass(self):
        return self.year_in_school in {self.JUNIOR, self.SENIOR}
```

### **Field.editable**
Si el valor es falso no será visible ni en la vista administrativa ni en ningún otro formulario del modelo
### **Field.verbose_name** [más aquí](https://docs.djangoproject.com/en/4.1/topics/db/models/#verbose-field-names)
Sirve para colocar el nombre del campo a nivel usuario final, si no se declara se toma por defecto el nombre de la columna
### **Field.default**
Sirve para establecer un valor por defecto a un campo
### **Field.help_text**
Es un texto de ayuda que se puede proporcionar para saber como llenar un campo
### **Field.null**
Permite que se puedan tener valores vacíos como null en la base de datos, también permite estar vacio con ""
### **Field.blank**
Es un texto de ayuda que se puede proporcionar para saber como llenar un campo