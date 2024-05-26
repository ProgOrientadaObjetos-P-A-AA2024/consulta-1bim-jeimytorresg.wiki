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
## Métodos get y set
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
## Listas en Python
Python utiliza listas, que son estructuras de datos flexibles y esenciales para administrar colecciones de elementos ordenados. Las hacen una herramienta esencial para la programación en Python debido a su flexibilidad y facilidad de uso.
### Declarar listas
~~~
lista1 = [] # lista vacia
lista2 = [1, 2, 3, 4] # lista con valores
~~~
Las listas en Python son heterogéneas, lo que significa que pueden almacenar elementos de diferentes tipos de datos en una misma lista.
~~~
lista = [1, "Arbol", True, [1,2,3]]
~~~
### Acceso a elementos
Para acceder a un elemento de una lista, debemos denotar entre corchetes el índice de su posición, comenzando desde 0.
~~~
lista = [1, 2, "Manzana"]
print(lista[2]) # El programa imprimirá "Manzana"
~~~
Podemos modificar el valor de un elemento de la lista usando su índice.
~~~
lista = [1, True, 3]
lista[1] = False
print(lista) # [1, False, 3]
~~~
### Agregar elementos
Para agregar elementos, podemos usar las funciones  `.append` y `.insert(indice, elemento).`
~~~
lista = ["Hola", "Adios"]
lista.append("Buenos Días") # ["Hola", "Adios", "Buenos Días"]
# Con la funcion append, los nuevos elementos se colocan al final de la lista

lista.insert(1, "Buenas Tardes") # ["Hola", "Buenas Tardes","Adios", "Buenos Días"]
# Con la función insert, se especifica en el primer parámetro la posición donde queremos colocar el nuevo elemento
# empezando desde 0, y en el otro parámetro se especifica el elemento que queremos insertar.
~~~
### Eliminar elemento
Se puede usar la función .remove(elemento)
~~~
lista = [1, 3, 5]
lista.remove(3) # [1, 5]
~~~
### Secciones de listas
Generalmente se usa la sintaxis `lista[inicio:fin:paso]`
- `inicio`: índice del elemento inicial a incluir en la sección. Por defecto, es 0.
- `fin`: índice del elemento final, que no se incluye en la lista.
- `paso`: cantidad de posiciones que se avanza para tomar los elementos. Por defecto, es 1.
~~~
lista = [1, 2, 3, 4, 5]
lista2 = lista[:] # Toma la lista de inicio a fin = [1, 2, 3, 4, 5]

lista3 = lista[:2] # Toma la lista desde el inicio hasta 2, que no se incluye = [1, 2]

lista4 = lista[::2] # Toma la lista cada dos elementos = [1, 3, 5]

lista5 = lista[::-1] Invierte la lista = [5, 4, 3, 2, 1]
~~~
### Dependencia por referencia de listas
A pesar de ser estructuras de datos independientes, las listas en Python pueden establecer relaciones de dependencia entre sí. Esto implica que el contenido de una lista pueden afectar el contenido o la situación de otra lista. 

En este método, las listas comparten referencias a los mismos elementos en la memoria en lugar de copias de ellos. Esto significa que otras listas con la misma referencia se ven directamente afectadas por cualquier cambio en una lista.
~~~
lista1 = [1, 2, 3]
lista2 = lista1 # Comparten la misma referencia

lista2[0] = 10
print(lista1) # Salida: [10, 2, 3]

lista1.append(4)
print(lista2) # Salida: [10, 2, 3, 4]
~~~
### Otras funciones importantes
- `len(lista)`: Devuelve la longitud de la lista.
- `min(lista)`: Devuelve el elemento mínimo de la lista.
- `max(lista)`: Devuelve el elemento máximo de la lista.
- `sum(lista)`: Devuelve la suma de los elementos de la lista (si son numéricos).
- `sorted(lista)`: Ordena la lista y devuelve una copia ordenada.
- `reversed(lista)`: Invierte el orden de los elementos de la lista.
## Tuplas en Python
Las tuplas en Python son estructuras de datos inmutables que permiten almacenar colecciones ordenadas de elementos. Son similares a las listas, pero a diferencia de estas, no se pueden modificar una vez creadas. Esta característica las hace útiles para almacenar datos que no deben cambiar durante la ejecución del programa.
### Declaración de tuplas
~~~
tupla = () # tupla vacia
tupla = (1, "Arbol", 3.1) 
~~~
### Acceso a elementos
De la misma manera, se accede a cada elemento de una tupla con el índice de la posición entre corchetes, comenzando desde 0.
~~~
tupla = (1, 2, 3)
print(tupla[0]) # Salida: 1
~~~
### Inmutabilidad
Las tuplas no se pueden modificar una vez creadas. Intentar cambiar un elemento de una tupla generará un error.
~~~
tupla = (10, 20, 30)
tupla[1] = 15  # "TypeError: cannot modify tuple object"
~~~
En las tuplas, no es posible el uso de funciones como `.append()`, `.insert()` o `.remove()`.
### Desempaquetado de tuplas
Los elementos de una tupla pueden ser asignado a diferentes variables de manera simultánea.
~~~
tupla = ("Juan", "Ruiz", 30)
nombre, apellido, edad = tupla
print(f"Nombre: {nombre}")  # Salida: Nombre: Juan
print(f"Apellido: {apellido}")  # Salida: Apellido: Ruiz
print(f"Edad: {edad}")  # Salida: Edad: 30
~~~
### Otras funciones importantes
- `len(tupla)`: Devuelve la longitud de la tupla.
- `min(tupla)`: Devuelve el elemento mínimo de la tupla.
- `max(tupla)`: Devuelve el elemento máximo de la tupla.
- `tuple()`: Convierte un iterable en una tupla.