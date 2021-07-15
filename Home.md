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