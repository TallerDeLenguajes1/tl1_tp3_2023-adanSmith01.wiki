La memoria está divida en dos partes: una estática y otra dinámica, **pero ¿qué diferencias se pueden encontrar en ambas?** 

La memoria estática es la parte de la memoria dedicada a realizar el almacenamiento de variables, de algunas estructuras de datos y de otros objetos que no necesitan (o deben) ser modificados en el tiempo de ejecución de un programa. Por el contrario, la memoria dinámica es otra parte de la memoria que realiza un manejo dinámico de ciertas variables de un programa. Este tipo de memoria solicita un espacio para la/s variable/s de un programa cuyo tamaño o valor puede variar en tiempo de ejecución y que, en comparación a la memoria estática, se pueden liberar de la memoria (esto último lo debe hacer el programador/a).

Para entender un poco más sobre estos dos tipos de memoria, aquí se muestran otras diferencias a tomar en cuenta:

🔴 **Memoria estática**: Es más veloz en el acceso a los datos.

🔴 **Memoria dinámica**: El acceso a la información es lento.

***

🔴 **Memoria dinámica**: Se reserva cuando se desconoce el tamaño de la variable a considerar.

🔴 **Memoria estática**: Se debe declarar previamente el tipo de dato de la variable para definir su reserva.

***

🔴 **Memoria estática**: Hablando de estructuras de datos dimensionales (como vectores, matrices, árboles), es más conveniente trabajar en esta memoria, debido a la ubicación fija de sus elementos.

🔴 **Memoria dinámica**: Esas mismas estructuras de datos, dependiendo de la implementación realizada, pueden ser fáciles o difíciles de manejar.

***
🔴 **Memoria estática**: La gran mayoría de objetos o variables estáticas (como algunas estructuras de datos) se ubican en el Segmento de Datos.

🔴 **Memoria dinámica**: Tiene dos espacios de trabajo. Por un lado, tiene una zona llamada HEAP, donde se encuentran reservadas las variables dinámicas, por otro lado, para almacenar las funciones y variables locales, tiene un segmento que se conoce como STACK (PILA).