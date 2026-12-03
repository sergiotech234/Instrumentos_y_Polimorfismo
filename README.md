Crea la clase Instrumento con el atributo nombre, un constructor y el método tocar(). 
• Guitarra y Bateria extienden Instrumento y sobrescriben tocar() con @Override. 
• Bateria tiene además un método propio golpearPlatillo().
• Crea un array de tipo Instrumento con una Guitarra, una Bateria y un Instrumento genérico, y llama a tocar() en cada elemento. 
• En el mismo recorrido, usa instanceof y casting (o pattern matching) para llamar a golpearPlatillo() solo en las baterías. 
• Intenta llamar a golpearPlatillo() directamente sobre un elemento del array sin casting, anota el error de compilación y explica en un comentario por qué el compilador no lo permite. Borra después la línea. 
• Escribe un método estático presentar(Instrumento i) y úsalo con los elementos de un ArrayList. 
• Convierte una Guitarra guardada en una variable Instrumento a Bateria con un casting directo y captura la ClassCastException que se produce. 
Clase de prueba: TestInstrumento.
