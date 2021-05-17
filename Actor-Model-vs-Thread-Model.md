## Actor Model

Un actor es un proceso con una dirección, esta dirección es a la que se envía el mensaje al actor que puede tener una o varias direcciones asociadas o bien se puede asignar una única dirección a varios actores (Onsurbe, 2021).

Los actores reaccionan a los mensajes como los objetos a los métodos invocados. Su diferencia es que en vez de producir múltiples hilos de salida en un actor causando problemas internos, los actores se ejecutan independientemente de los emisores del mensaje, reaccionando a cada uno de los mensajes secuencialmente, uno a la vez (Alonso, 2015).

Mientras cada actor procesa mensajes secuencialmente cada actor diferente trabaja concurrentemente con cada uno para que el actor de sistema pueda procesar muchos mensajes simultáneamente a nivel del hardware.

## Diferencias

Su diferencia es que en vez de producir múltiples hilos de salida en un actor causando problemas internos, los actores se ejecutan independientemente de los emisores del mensaje, reaccionando a cada uno de los mensajes secuencialmente, uno a la vez (Onsurbe, 2021).

Los threads comparten una memoria, por lo cual cuando hay un proceso de varios hilos todos comparten una misma memoria y si uno falla todo el proceso falla. En cambio, los actores tienen una memoria propia, por lo cual permite continuar con su ejecución así se halla encontrado algún error.  (Alonso, 2015)

Si dos o más hilos están listos para ejecutarse, pueden tener la misma prioridad, sin embargo, los actores pueden delegar acciones a sus actores hijos para que se ejecuten uno a uno y si existe algún tipo de error esta acción pasa a ser resuelta al actor supervisor. (Difference in definition of Actors vs Threads?, 2017)

Los actores poseen una cola de mensajes en estado compartido que ayuda a evitar problemas de deadlocks.
Los actores utilizan menos recursos que los threads.

## Bibliografía 

Alonso, J. S. (2015, 26 octubre). Introducción a Akka para Java con ejemplos. Adictos al trabajo. https://www.adictosaltrabajo.com/2015/10/26/introduccion-a-akka-para-java-con-ejemplos/

Difference in definition of Actors vs Threads? (2017, 12 noviembre). Stack Overflow. https://stackoverflow.com/questions/47248820/difference-in-definition-of-actors-vs-threads#:%7E:text=Actors%20are%20at%20a%20higher,about%20how%20Actor%20uses%20Threads.

Onsurbe, J. (2021, 9 marzo). ¿Qué son los sistemas de actores? Una breve aproximación. BBVA Next Technologies. https://www.bbvanexttechnologies.com/blogs/que-son-los-sistemas-de-actores-una-breve-aproximacion/

