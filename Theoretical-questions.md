# ¿Qué tipo de bucles hay en JS?
Los bucles ofrecen una forma rápida y sencilla de hacer algo repetidamente. Este capítulo de la Guía de JavaScript presenta las diferentes declaraciones de iteración disponibles para JavaScript. Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces.  
Las declaraciones para bucles más comunes en JavaScript son:  
### Declaración for:  
Un ciclo for se repite hasta que una condición especificada se evalúe como false. El bucle for de JavaScript es similar al bucle for de Java y C. Una declaración for tiene el siguiente aspecto:  
  
![01](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/43523088-f4a6-4083-9c2c-762e61a375f8)

Cuando se ejecuta un bucle for, ocurre lo siguiente:
  1. Se ejecuta la expresión de iniciación expresiónInicial, si existe. Esta expresión normalmente inicia uno o más contadores de bucle, pero la sintaxis permite una expresión de cualquier grado de complejidad. Esta expresión también puede declarar variables.
  2. Se evalúa la expresión expresiónCondicional. Si el valor de expresiónCondicional es verdadero, se ejecutan las instrucciones del bucle. Si el valor de condición es falso, el bucle for termina. (Si la expresión condición se omite por completo, se supone que la condición es verdadera).
  3. Se ejecuta la instrucción. Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones.
  4. Si está presente, se ejecuta la expresión de actualización expresiónDeActualización.
  5. El control regresa al paso 2.  
  
  Aquí podremos ver un ejemplo simple:  
![04](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/b05aba74-31d5-4866-8301-7e302b8611f3)

  
### Declaración do...while:  
La instrucción do...while se repite hasta que una condición especificada se evalúe como falsa. Una declaración do...while tiene el siguiente aspecto:  
  
![02](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/9ee62d6a-09c7-44c6-9c32-d8d35865d211)

La expresión siempre se ejecuta una vez antes de que se verifique la condición. (Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones).  
Si condición es true, la declaración se ejecuta de nuevo. Al final de cada ejecución, se comprueba la condición. Cuando la condición es false, la ejecución se detiene y el control pasa a la declaración que sigue a do...while.  
  
  Aquí podemos ver un ejemplo del bucle do...while:  
  
![05](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/8b86752c-7125-4bd0-bdfb-e3dd2c5dc2e6)

### Declaración while:  
Una declaración while ejecuta sus instrucciones siempre que una condición especificada se evalúe como true. Una instrucción while tiene el siguiente aspecto:  
  
![03](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/eda14e87-bd09-4b83-861f-c45bd21123e4)

Si la condición se vuelve false, la instrucción dentro del bucle se deja de ejecutar y el control pasa a la instrucción que sigue al bucle.  
La prueba de condición ocurre antes de que se ejecute la expresión en el bucle. Si la condición devuelve true, se ejecuta la expresión y la condición se prueba de nuevo. Si la condición devuelve false, la ejecución se detiene y el control se pasa a la instrucción que sigue a while.  
Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones.  
  
  Aquí podemos ver un ejemplo del bucle while:  
  
![06](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/98c3e83e-ad1e-4312-895d-5d432a54caa0)

  
Otras declaraciones para bucles en JavaScript más avanzadas serían: labeled, break, continue, for...in, for...of.
  
***

# ¿Cuáles son las diferencias entre const, let y var?
En JavaScript, const, let y var son palabras clave utilizadas para declarar variables, pero tienen diferencias importantes en términos de su alcance, mutabilidad (alterable) y hoisting (término para describir que las declaraciones de variables y funciones son desplazadas a la parte superior del scope más cercano, scope global o de función).  
  
Una de las características que llegaron con ES6 es la adición de let y const, que se pueden utilizar para la declaración de variables. La pregunta es, ¿qué las hace diferentes del viejo var que hemos venido utilizando?  
  
A continuación, se detallan las diferencias principales entre ellas.  
### var:  
Antes de la llegada de ES6, las declaraciones var eran las que mandaban. Sin embargo, hay problemas asociados a las variables declaradas con var. Por eso fue necesario que surgieran nuevas formas de declarar variables. Vamos con las características principales de var:  
  1. Alcance:  
Tiene alcance de función. Esto significa que si declaras una variable con var dentro de una función, no es accesible fuera de esa función. Sin embargo, si se declara dentro de un bloque (por ejemplo, un bloque if), sigue siendo accesible fuera de ese bloque. Ejemplo:  
  
![07](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/8301f33b-1632-49bd-b604-f0cbb8c53080)  
  
  2. Hoisting:  
Las declaraciones de var se elevan (hoisted) al comienzo de su contexto de ejecución. Esto significa que puedes utilizar la variable antes de su declaración. Ejemplo:  
  
![08](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/f328cba3-2f3f-4664-8263-ea410ffeeb04)

  3. Reasignación y Redeclaración:  
Puedes reasignar y redeclarar variables declaradas con var dentro del mismo ámbito. Ejemplo:  
  
![09](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/23c57514-c278-4584-9b49-a406ff3a52f2)

  
### let:  
Ahora la más preferible para la declaración de variables. No es una sorpresa, ya que es una mejora de las declaraciones con var. Vamos con las características principales de let:  
  1. Alcance:  
Tiene alcance de bloque. Esto significa que una variable declarada con let solo es accesible dentro del bloque en el que se declaró. Ejemplo:  
  
![10](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/06b6d406-66ac-41e2-b599-8cbf64471e16)

  2. Hoisting:  
Las declaraciones de let también se elevan, pero no se inicializan. Esto significa que intentar acceder a la variable antes de su declaración resulta en un ReferenceError. Ejemplo:  
  
![11](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/36315a25-908c-4154-b7b4-3628ba1832fe)

  3. Reasignación y Redeclaración:  
Puedes reasignar una variable declarada con let, pero no puedes redeclararla en el mismo ámbito. Ejemplo:  
  
![12](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/6002e04c-c1dc-40de-8d79-112016f6b324)

  
### const:  
Las variables declaradas con const mantienen valores constantes. Las declaraciones const son muy similares a las declaraciones let. Vamos con las características principales de const:  
  1. Alcance:  
Al igual que let, tiene alcance de bloque. Ejemplo:  
  
![13](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/c4a578e3-31cc-4cff-a49e-7fca496fdb34)

  2. Hoisting:  
Las declaraciones de const también se elevan, pero no se inicializan. Intentar acceder a la variable antes de su declaración resulta en un ReferenceError. Ejemplo:  
  
![14](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/ce777f17-8499-4eec-a474-6fa2155d3aea)

  3. Reasignación y Redeclaración:  
No puedes reasignar ni redeclarar una variable declarada con const. Ejemplo:  
  
![15](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/4bfc5a3c-8866-4497-86f2-bd6110f7ff4a)

  4. Inmutabilidad:  
Aunque const previene la reasignación, no hace que los objetos sean inmutables. Puedes cambiar las propiedades de un objeto declarado con const. Ejemplo:  
  
![16](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/b25e0088-0e64-44aa-a549-d2a7032cd3ce)

  
En resumen, var tiene un alcance de función y permite redeclaración y reasignación, let tiene un alcance de bloque y permite reasignación pero no redeclaración, y const también tiene un alcance de bloque pero no permite ni reasignación ni redeclaración.
  
***

# ¿Qué es una función de flecha?
Una expresión de función flecha es una alternativa compacta a una expresión de función tradicional, pero es limitada y no se puede utilizar en todas las situaciones.  
Diferencias y limitaciones:  
- No tiene sus propios enlaces a this o super y no se debe usar como métodos.
- No tiene argumentos o palabras clave new.target.  
- No apta para los métodos call, apply y bind, que generalmente se basan en establecer un ámbito o alcance.  
- No se puede utilizar como constructor.  
- No se puede utilizar yield dentro de su cuerpo.  
  
Ejemplo junto con la función tradicional:  
  
![17](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/a3f03467-d18d-4c5f-b1b4-0156ed49e539)

  
***

# ¿Qué es la deconstrucción de variables?
La deconstrucción de variables, también conocida como "desestructuración" o "destructuring" en inglés, es una técnica en programación que permite extraer valores de arrays, objetos u otras estructuras de datos y asignarlos a variables individuales de una manera más concisa y legible. Esta técnica es comúnmente utilizada en lenguajes como JavaScript, Python, Ruby, entre otros.  
  
- Deconstrucción de Arrays:  
En lugar de acceder a los elementos de un array mediante índices, se pueden asignar directamente a variables:  
  
![18](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/6d50a46a-c0f3-47ef-a184-5cdc8519efc3)

  
- Deconstrucción de Objetos:  
Permite extraer propiedades de un objeto y asignarlas a variables con el mismo nombre que las propiedades:  
  
![19](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/9f5f0181-0d5d-43c8-8a64-518d4ac033f5)

También es posible renombrar las variables al desestructurar:  
  
  
![20](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/c82e373a-da7f-4b1b-92ba-4b3a51d48daa)

***

# ¿Qué hace el operador de extensión en JS?
El operador de extensión (spread operator) en JavaScript se representa con tres puntos (...) y tiene múltiples usos versátiles, tanto en arreglos como en objetos. A continuación se describen sus usos principales:  
- Arreglos:  
  1. Crear copias de arreglos:  
  
  ![21](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/3e432f17-8625-4aea-93c8-358a573b3dac)
  
  2. Combinar arreglos:  
  
  ![22](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/3714021d-5996-47c7-bc29-f40b3730579e)

  3. Pasar elementos de un arreglo como argumentos a una función:  
  
  ![23](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/725f0e82-a99a-4d1a-bb65-77a8c385d754)

  
- Objetos:  
  1. Crear copias de objetos: 
  
  ![24](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/9c212ead-9fbb-4817-9127-382d001b3650)

  2. Combinar objetos:  
  
  ![25](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/06d42c7f-a2cd-4c92-b31c-c5e846c27130)

  3. Agregar o modificar propiedades:  
  
  ![26](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/b24947a0-9604-4d83-ae6f-6361e45f8e0e)
  
En resumen, el operador de extensión es una herramienta poderosa en JavaScript que facilita el trabajo con arreglos y objetos, permitiendo copiar, combinar y expandir sus elementos de manera concisa y eficiente.  
  
# ¿Qué es la programación orientada a objetos?
La programación orientada a objetos (POO) es un paradigma de programación que organiza el diseño del software en torno a objetos en lugar de funciones y lógica. Este enfoque facilita la creación de programas que son más fáciles de entender, mantener y escalar. Los principios fundamentales de la POO incluyen:  
  
- Objetos: Representan entidades con características y comportamientos. Cada objeto es una instancia de una clase.  
- Clases: Son moldes o plantillas que definen las características (atributos) y comportamientos (métodos) que los objetos de ese tipo tendrán. Una clase define la estructura y el comportamiento común de sus objetos.  
- Encapsulamiento: Es la técnica de esconder los detalles internos de los objetos y exponer solo lo necesario. Esto se logra mediante la definición de interfaces públicas y ocultando la implementación a través de miembros privados o protegidos.  
- Herencia: Permite crear nuevas clases basadas en clases existentes. La clase derivada (subclase) hereda atributos y métodos de la clase base (superclase) y puede agregar o sobrescribir los comportamientos existentes.  
- Polimorfismo: Permite que los objetos de diferentes clases sean tratados como objetos de una clase común. Es decir, una misma operación puede comportarse de manera diferente en distintos objetos.  
- Abstracción: Consiste en simplificar la complejidad al modelar clases basadas en las propiedades esenciales y comportamientos comunes, omitiendo los detalles específicos.
  
### Beneficios de la POO:  
- Modularidad: Cada objeto funciona como un módulo independiente, facilitando el mantenimiento y actualización del código.  
- Reutilización de código: Las clases y objetos pueden ser reutilizados en diferentes programas.  
- Facilidad para el modelado: Facilita la representación de conceptos del mundo real en el software.  
- Mantenimiento: Hace que el software sea más fácil de modificar y extender sin afectar otras partes del sistema.  

### Desventajas de la POO:  
- Complejidad: Para pequeños programas, puede añadir complejidad innecesaria.  
- Sobrecarga de memoria: La creación de muchos objetos puede consumir más memoria.  
  
En resumen, la POO es una poderosa técnica de programación que permite organizar y estructurar el código de manera que sea más natural de entender y gestionar, especialmente en sistemas grandes y complejos.  
  
# ¿Qué es una promesa en JS?
En JavaScript, una promesa (Promise) es un objeto que representa la eventual finalización (o falla) de una operación asíncrona y su valor resultante. Es una forma de manejar operaciones asincrónicas de manera más manejable y legible en comparación con las tradicionales devoluciones de llamadas (callbacks).  
  
### Estados de una Promesa:  
- Pendiente (Pending): Es el estado inicial. La operación asíncrona no ha terminado.  
- Cumplida (Fulfilled): La operación asíncrona se ha completado exitosamente. Se dispone de un valor resultante.  
- Rechazada (Rejected): La operación asíncrona ha fallado. Se dispone de un motivo (error).  
  
### Métodos principales:  
- then(onFulfilled, onRejected): Define manejadores para el caso en que la promesa se cumpla o se rechace.  
- catch(onRejected): Define un manejador solo para el caso en que la promesa se rechace.  
- finally(onFinally): Define un manejador que se ejecuta cuando la promesa se completa, sin importar si se cumplió o se rechazó.  
  
En el siguiente ejemplo, setTimeout simula una operación asíncrona. Dependiendo del valor de success, se llama a resolve o reject para indicar si la operación fue exitosa o fallida, respectivamente. Los métodos then y catch se utilizan para manejar estos resultados.  
  
![27](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/6a1a64ad-4d2a-4b87-b19e-0af0dcd8bc57)

### Beneficios de las Promesas:  
- Legibilidad y Mantenimiento: El código es más fácil de leer y mantener en comparación con las devoluciones de llamadas anidadas (callback hell).  
- Composición: Las promesas permiten encadenar múltiples operaciones asíncronas de manera más limpia.  
- Error Handling: Facilita el manejo de errores en operaciones asíncronas.  

# ¿Qué hacen async y await por nosotros?
En JavaScript, las palabras clave async y await se utilizan para manejar operaciones asíncronas de una manera más clara y estructurada, evitando la complejidad y el anidamiento profundo de las promesas (a menudo llamado "callback hell" o "promise hell").  
  
### async:  
- La palabra clave async se usa para declarar una función asíncrona.  
- Una función asíncrona devuelve una promesa automáticamente. Esta promesa se resolverá con el valor devuelto por la función o se rechazará si se lanza una excepción.  
  
![28](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/5850f8b6-7929-4d47-8963-04d36de323bd)

### await:  
- La palabra clave await solo puede usarse dentro de funciones declaradas con async.  
- await se utiliza para pausar la ejecución de una función asíncrona hasta que una promesa se resuelva o rechace.  
- Hace que el código asíncrono se vea y se comporte más como código sincrónico, mejorando la legibilidad y la mantenibilidad.  
  
![29](https://github.com/Butxer93/Eighth-Checkpoint/assets/151557284/3b55a5e2-67e3-4c8b-b825-a14fdd0214dc)

### Ventajas de async y await:  
- Legibilidad: El código asíncrono se puede escribir de manera más lineal y estructurada, similar al código sincrónico.  
- Manejo de errores: El manejo de errores se puede realizar fácilmente con try/catch, en lugar de usar .catch en promesas.  
- Flujo de control: Facilita la comprensión del flujo de control en las operaciones asíncronas, evitando la anidación profunda de promesas.  