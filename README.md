# Instrumentos y polimorfismo

## Descripción
Ejercicio de Java para practicar herencia, polimorfismo, sobrescritura de métodos, `instanceof` y casting.

## Funcionamiento
- `Instrumento` contiene el atributo nombre y el método `tocar()`.
- `Guitarra` y `Bateria` heredan de `Instrumento` y sobrescriben `tocar()` mediante `@Override`.
- `Bateria` añade el método propio `golpearPlatillo()`.
- Se crea un array de tipo `Instrumento` con una guitarra, una batería y un instrumento genérico. Se recorre llamando a `tocar()` y utilizando `instanceof` y casting para ejecutar `golpearPlatillo()` únicamente en las baterías.
- Se incluye un comentario explicando por qué no se puede llamar directamente a `golpearPlatillo()` desde una referencia de tipo `Instrumento`: el compilador solo permite acceder a los métodos definidos en el tipo de la referencia.
- Se implementa el método estático `presentar(Instrumento i)` y se utiliza con elementos de un `ArrayList`.
- Se realiza un casting directo de una `Guitarra` a `Bateria` y se captura la `ClassCastException` que se produce.

## Prueba
La clase `TestInstrumento` comprueba el comportamiento de los instrumentos, el polimorfismo, el uso de `instanceof` y los errores de casting.

## Conceptos importantes
Herencia, polimorfismo, `@Override`, `instanceof`, casting, `ArrayList` y excepciones.

## Conclusión
El ejercicio permite comprender cómo trabajar con referencias de una clase padre, acceder a métodos específicos de las subclases y detectar conversiones de tipos incorrectas.
