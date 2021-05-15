## Actor Model

Un actor es un proceso con una dirección, esta dirección es a la que se envía el mensaje al actor que puede tener una o varias direcciones asociadas o bien se puede asignar una única dirección a varios actores.

Los actores reaccionan a los mensajes como los objetos a los métodos invocados. Su diferencia es que en vez de producir múltiples hilos de salida en un actor causando problemas internos, los actores se ejecutan independientemente de los emisores del mensaje, reaccionando a cada uno de los mensajes secuencialmente, uno a la vez.

Mientras cada actor procesa mensajes secuencialmente cada actor diferente trabaja concurrentemente con cada uno para que el actor de sistema pueda procesar muchos mensajes simultáneamente a nivel del hardware.

## Diferencias

Su diferencia es que en vez de producir múltiples hilos de salida en un actor causando problemas internos, los actores se ejecutan independientemente de los emisores del mensaje, reaccionando a cada uno de los mensajes secuencialmente, uno a la vez.

Los threads comparten una memoria, por lo cual cuando hay un proceso de varios hilos todos comparten una misma memoria y si uno falla todo el proceso falla. En cambio, los actores tienen una memoria propia, por lo cual permite continuar con su ejecución así se halla encontrado algún error.

Si dos o más hilos están listos para ejecutarse, pueden tener la misma prioridad, sin embargo, los actores pueden delegar acciones a sus actores hijos para que se ejecuten uno a uno y si existe algún tipo de error esta acción pasa a ser resuelta al actor supervisor. 

Los actores poseen una cola de mensajes en estado compartido que ayuda a evitar problemas de deadlocks.
Los actores utilizan menos recursos que los threads.

