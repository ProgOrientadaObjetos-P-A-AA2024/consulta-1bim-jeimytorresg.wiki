# Manejo de clases, constructores y uso de estructuras de datos (listas y tuplas) en Python
## Manejo de clases
Las clases son un componente esencial de la programación orientada a objetos (POO) ya que permiten la creación de objetos reutilizables con características y comportamientos definidos. Para escribir código Python organizado, escalable y mantenible, es esencial dominar el manejo de clases.
### Crear una clase
La sintaxis es la siguiente:

~~~
class NombreClase: 
     # Atributos
     atributo1 = valor1
# Métodos (funciones)
def metodo1(self, argumentos):
    # Instrucciones del método
    pass
def metodo2(self):
    # Instrucciones del método
    pass
~~~
donde 
- `class` es una palabra reservada que indica la definición de una clase.
- `NombreClase` es el nombre de la clase que se está definiendo en este ejemplo.
- `atributo1` es un ejemplo de atributo, que son variables que almacenan datos relacionados con los objetos de la clase.
- `metodo1 y metodo2` son métodos de la clase que definen el comportamiento de los objetos y sus atributos.
- `self` es un parámetro especial para referirse al objeto actual dentro de un método.

### Instanciar un objeto
La sintaxis es la siguiente:

~~~
objeto1 = NombreClase(argumento1, argumento2) # Si el constructor espera parámetros
objeto2 = NombreClase() # Si el constructor no espera ningún parámetro
~~~
donde 
- `objeto1` es la variable donde se almacena la referencia al objeto creado.
- `NombreClase` es el nombre de la clase.
- `argumento1 y argumento2` son los parámetros que espera el constructor (si es que los requiere).

### Acceso a atributos y métodos
Para acceder a los atributos de un objeto y/o invocar un método de una clase, se debe usar la notación de punto, y dentro de los paréntesis los parámetros necesarios.
~~~
# Acceso a atributos
objeto1.atributo1 = nuevo_valor
valor_atributo = objeto1.atributo2

# Invocación de métodos
objeto1.metodo1(parametro1, parametro2)
objeto2.metodo2()
~~~ 
## Constructores en Python
### Sintaxis básica
~~~
class NombreDeLaClase:
  def __init__(self, parametro1, parametro2, ...):
    # Instrucciones de inicialización
    pass
~~~ 
donde 
- `__init__` es la palabra reservada para indicar que este método es el método constructor

### Existen varios tipos de constructores:

- Constructor por defecto: se utiliza cuando no se requieren valores iniciales para los atributos y no tiene parámetros.
- Constructor con parámetros: permite especificar valores iniciales para los atributos al crear un objeto.
- Constructor de copia: se utiliza para crear un objeto nuevo a partir de otro objeto existente.

### Diferencias entre los métodos `__init__` y otros:

- Al crear un nuevo objeto, el método `__init__` se llama automáticamente, mientras que otros métodos deben invocarse explícitamente.
- Retorno: A diferencia de otros métodos, el método `__init__` no devuelve valores.
- Uso: Los objetos se inicializan y configuran mediante el método `__init__`, mientras que otros métodos implementan la funcionalidad del objeto.
### Métodos Get y Set (Obtener y Establecer)
Estos métodos actúan como intermediarios para acceder o actualizar los atributos, permitiendo mayor control sobre la lógica de acceso.
~~~
class Persona:
  def __init__(self, nombre, edad):
    self.nombre = nombre
    self._edad = edad

  def obtenerEdad(self):
    return self._edad

  def establecerEdad(self, edadNueva):
    self._edad = edadNueva

  def obtenerNombre(self):
    return self.nombre

  def establecerNombre(self, n):
    self.nombre = n


# Uso correcto
persona1 = Persona("Juan", 30)
print(persona1.obtener_edad())  # Acceso correcto al atributo mediante método "get"
persona1.establecer_edad(25)
print(persona1.obtener_edad())  # Se ha actualizado la edad correctamente

~~~
## Importar clases de otros proyectos en Python
1. Importación desde el mismo directorio
~~~
from nombre_archivo import nombre_clase
~~~
Ejemplo:
~~~
# archivo1.py
class MiClase:
  # ...

# archivo2.py
from archivo1 import MiClase

# Usar la clase MiClase
objeto_miclase = MiClase()
~~~
2. Importación desde otro directorio
~~~
# paquete/proyecto1/archivo1.py
class MiClase:
  # ...

# archivo2.py
from paquete.proyecto1 import archivo1
objeto_miclase = archivo1.MiClase()
~~~
