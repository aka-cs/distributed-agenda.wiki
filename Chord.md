# Chord

La base de datos de la aplicación está construida sobre un DHT basado en chord, con algunos cambios para asegurar la estabilidad del anillo, y adaptado para la gestión de archivos, consistencia y replicación de los datos. 

Los cambios y adiciones, respecto a la implementación clásica, pueden resumirse en lo siguiente:

- Dada que la correctitud de chord se basa en la premisa de que cada nodo del anillo conozca a su sucesor, entonces la caída de cualquier nodo en el anillo provocaría la pérdida del sucesor para al menos un nodo, y por tanto la correctitud del modelo. Como solución, la versión implementada posee una cola con a lo sumo k sucesores conocidos del anillo (serían menos solo si el anillo posee menos de k nodos), donde k es un parámetro configurable. Esta cola está constantemente actualizando sus valores mediante una rutina en segundo plano, encargada de comprobar el estado de la cola y corregir los sucesores, de un modo semejante al que realiza la rutina FixFinger, propuesta en la implementación de chord original.

  Aclarar que esta rutina FixSuccessors es diferente de FixFinger, del mismo modo que la cola de sucesores no sustituye la finger table: en lo que la segunda se emplea para realizar las búsquedas, la primera se emplea para asegurar que cada nodo tiene una cierta cantidad de sustitutos viables para su sucesor actual en caso de fallo.

- Para asegurar la persistencia de los datos ante fallas, se realiza una replicación doble de los datos, de modo que estos siempre están en el nodo correspondiente y su sucesor. Así, en caso de fallas, el sucesor del nodo que falla es el encargado de absorber sus llaves, y replicarlas nuevamente para evitar la pérdida.

- Dado que es poco posible, pero posible, que ante algunos casos esquinados algunas llaves terminen localizándose en nodos incorrectos, o replicándose de más, el sistema posee una rutina FixStorage encargada de arreglar periódicamente las inconsistencias puntuales que pudieran haber en la base de datos.

- Posee dos formas de guardar los archivos: en memoria volátil (RAM) y persistente (Disco). Esta opción es configurable, y depende de la estructura Storage con la que se instancien los nodos.

- Posee una funcionalidad que permite bloquear un recurso particular del DHT por un nodo, impidiendo que otro nodo pueda acceder, borrar o modificar dicho recurso, hasta que el nodo que lo bloqueó lo libere. Esta funcionalidad es para facilitar funcionalidades más complejas de capas superiores de la aplicación.