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