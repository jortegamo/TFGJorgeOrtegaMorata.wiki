### Descripción
En este apartado se expondrán resúmenes de todo lo hablado y acordado en las reuniones.

### Reunión día 26/2/2015
En esta reunión se ha tratado de concretar los aspectos del **primer prototipo** de la aplicación.

Aspectos: 
* La aplicación proporcionará una herramienta para poder realizar grabaciones de _código+multimedia_. Donde multimedia será en un principio audio. Más adelante se podrá pensar en otras soluciones multimedia para la grabación.

* Estos **ítems** de _código+audio_ podrán ser editados en forma de respuesta (otro ítem).

* Durante la reproducción del ítem es necesario señalar de alguna forma las respuestas correspondientes a distintas **marcas de tiempo**. Para ello se ha acordado el uso de la biblioteca javascript **PopCorn.js**.

* Para generar el editor se parte de la biblioteca **Share.js** para **meteor**. Es necesario inspeccionar esta librería para poder acceder al momento en el que el código incluye el nuevo caracter introducido por el usuario. Esto nos permitirá almacenar "estados" en el proceso de edición que podremos **vincular** a una solución multimedia y con ayuda de **PopCorn** volcar ese estado en el editor durante la reproducción del ítem.

* La reproducción del ítem por **defecto** será siempre **la original**. Aunque se debe proporcionar al usuario alguna **herramienta** que permita reproducir todo el **hilo temporal** incluyendo las respuestas correspondientes al ítem original. Esto es importante y nos lleva a pensar que el usuario seguramente esté interesado en poder **integrar la respuesta** que más le convenza en su código. Por esto último es necesario pensar en **versiones de código**.