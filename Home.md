Welcome to the consulta-2bim-jjerazo3 wiki!

**Que es una interfaz**
Una interfaz () es sintácticamente similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo ({}). Esos métodos deben ser implementados por una clase para que se definan sus acciones.

Por lo tanto, una interfaz especifica qué se debe hacer, pero no cómo hacerlo. Una vez que se define una interfaz, cualquier cantidad de clases puede implementarla. Además, una clase puede implementar cualquier cantidad de interfaces.

Para implementar una interfaz, una clase debe proporcionar cuerpos (implementaciones) para los métodos descritos por la interfaz. Cada clase es libre de determinar los detalles de su propia implementación. Dos clases pueden implementar la misma interfaz de diferentes maneras, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código que tiene conocimiento de la interfaz puede usar objetos de cualquier clase, ya que la interfaz con esos objetos es la misma.

**Interface en el nuevo JDK**
JDK 8 agregó una función a interface que hizo un cambio significativo en sus capacidades. Antes de JDK 8, una interfaz no podía definir ninguna implementación de ningún tipo. Por lo tanto, antes de JDK 8, una interfaz podría definir solo el qué, pero no el cómo, como se acaba de describir.
Hoy, es posible agregar una implementación predeterminada a un método de interfaz. Además, ahora se admiten los métodos de interfaz estática y, a partir de JDK 9, una interfaz también puede incluir métodos privados. Por lo tanto, ahora es posible que la interfaz especifique algún comportamiento.

Sin embargo, tales métodos constituyen lo que son, en esencia, características de uso especial, y la intención original detrás de la interfaz aún permanece. Por lo tanto, como regla general, con frecuencia creará y utilizará interfaces en las que no se utilizarán estas nuevas funciones. Por esta razón, comenzaremos discutiendo la interfaz en su forma tradicional. Las nuevas funciones de la interfaz se describen más adelante.

**¿Por qué se requiere una interfaz?**

Para comprender mejor el concepto de la interfaz Java, veamos un ejemplo. La clase “Reproductor multimedia” tiene dos subclases: reproductor de CD y reproductor de DVD. Cada uno tiene su método de implementación único para reproducir música.

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/a80605b182303f92374087ab1d1bb1a93c637d01/image.png)

Otra clase, “Combo drive”, hereda tanto CD como DVD (ver imagen a continuación). ¿Qué método de juego debería heredar? Esto puede causar serios problemas de diseño. Y, por lo tanto, Java no permite herencia múltiple.

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/f96bad7c9cc68b139262db8cb0e66d24d9553bd2/a32_2.jpg)

Ahora tomemos otro ejemplo de Dog.

Supongamos que tiene un requisito en el que la clase “perro” hereda la clase “animal” y “mascota” (ver imagen a continuación). Pero no puedes extender dos clases en Java. Entonces, ¿qué harías? La solución es Interface.

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/f96bad7c9cc68b139262db8cb0e66d24d9553bd2/a32_3.jpg)

El libro de reglas de la interfaz dice:

- Una interfaz es una clase 100% abstracta y solo tiene métodos abstractos.
- La clase puede implementar cualquier cantidad de interfaces.
Class Dog puede extenderse a la clase “Animal” e implementar la interfaz como “Pet”.

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/f96bad7c9cc68b139262db8cb0e66d24d9553bd2/a32_4.jpg)

**Diferencia entre clase e interfaz**

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/206a633acba2b41e8474290ffdf456eaa5daa4b5/Image%2015-7-21%20at%2012.07.jpg)

**Resumen**
- La clase que implementa la interfaz necesita proporcionar funcionalidad para los métodos declarados en la interfaz
- Todos los métodos en una interfaz son implícitamente públicos y abstractos
- Una interfaz no puede ser instanciada
- Una referencia de interfaz puede señalar objetos de sus clases de implementación
- Una interfaz puede extenderse desde una o varias interfaces. Una clase puede extender solo una clase pero implementar cualquier    cantidad de interfaces

**Principio de segregación de interfaces**
El principio de segregación de interfaces viene a decir que ninguna clase debería depender de métodos que no usa. Por tanto, cuando creemos interfaces que definan comportamientos, es importante estar seguros de que todas las clases que implementen esas interfaces vayan a necesitar y ser capaces de agregar comportamientos a todos los métodos. En caso contrario, es mejor tener varias interfaces más pequeñas.
Las interfaces nos ayudan a desacoplar módulos entre sí. Esto es así porque si tenemos una interfaz que explica el comportamiento que el módulo espera para comunicarse con otros módulos, nosotros siempre podremos crear una clase que lo implemente de modo que cumpla las condiciones.
El módulo que describe la interfaz no tiene que saber nada sobre nuestro código y, sin embargo, nosotros podemos trabajar con él sin problemas.

**El problema**
La problemática surge cuando esas interfaces intentan definir más cosas de las debidas, lo que se denominan fat interfaces.
Probablemente ocurrirá que las clases hijas acabarán por no usar muchos de esos métodos, y habrá que darles una implementación.
Muy habitual es lanzar una excepción, o simplemente no hacer nada.
Pero, al igual que vimos en algún ejemplo en el principio de sustitución de Liskov, esto es peligroso. Si lanzamos una excepción, es más que probable que el módulo que define esa interfaz use el método en algún momento, y esto hará fallar nuestro programa.
El resto de implementaciones “por defecto” que podamos dar, pueden generar efectos secundarios que no esperemos, y a los que sólo podemos responder conociendo el código fuente del módulo en cuestión, cosa que no nos interesa.

**Ejemplo**
Imagina que tienes una tienda de CDs de música, y que tienes modelados tus productos de esta manera:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.12.jpg)

El producto tiene una serie de propiedades que nuestra clase CD sobrescribirá de algún modo.
Pero ahora has decidido ampliar mercado, y empezar a vender DVDs también.
El problema es que para los DVDs necesitas almacenar también la clasificación por edades, porque tienes que asegurarte de que no vendes películas no adecuadas según la edad del cliente.
Lo más directo sería simplemente añadir la nueva propiedad a la interfaz:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.13.jpg)

¿Qué ocurre ahora con los CDs? Que se ven obligados a implementar recommendedAge, pero no van a saber qué hacer con ello, así que lanzarán una excepción:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.13%20(1).jpg)

Con todos los problemas asociados que hemos visto antes.
Además, se forma una dependencia muy fea, en la que cada vez que añadimos algo a Product, nos vemos obligados a modificar CD con cosas que no necesita.
Podríamos hacer algo tal que así:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.13%20(2).jpg)

Y hacer que nuestras clases extiendan de aquí.
Esto solucionaría el problema a corto plazo, pero hay algunas cosas que pueden seguir sin funcionar demasiado bien.
Por ejemplo, si hay otro producto que necesite categorización por edades, necesitaremos repetir parte de esta interfaz.
Además, esto no nos permitiría realizar operaciones comunes a productos que tengan esta característica.
La alternativa es segregar las interfaces, y que cada clase utilice las que necesite. Tendríamos por tanto una interfaz nueva:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.13%20(3).jpg)

Y ahora nuestra clase DVD implementará las dos interfaces:

![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-jjerazo3/blob/38f76df301035e98cc91263c63c35ac83bae2347/Image%2015-7-21%20at%2012.14.jpg)

La ventaja de esta solución es que ahora podemos tener código AgeAware, y todas las clases que implementen esta interfaz podrían participar en código común.

**Conclusión**
El principio de segregación de interfaces nos ayuda a no obligar a ninguna clase a implementar métodos que no utiliza. Esto nos evitará problemas que nos pueden llevar a errores inesperados y a dependencias no deseadas. Además nos ayuda a reutilizar código de forma más inteligente.


**Bibliografia**
https://guru99.es/java-interface/
https://devexperto.com/principio-de-segregacion-de-interfaces/
https://alexandrefreire.com/principios-solid/segregacion-interfaces/
