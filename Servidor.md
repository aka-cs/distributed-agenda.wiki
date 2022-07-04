Los servidores se implementaron mediante el uso del lenguaje Go, para la comunicación con la aplicación se hace uso del formato Protocol Buffers y del protocolo GRPC para la definición de los remote procedure calls (RPCs) correspondientes a cada servidor. Cada servidor corre en su propia go-rutina y tiene un puerto asociado por el cual esperan que se establezca una conexión TCP. 

La aplicación cuenta con los siguientes servicios:

- `AuthServer` - probee la lógica para la autentificación de los usuarios, posee dos RPCs principales `Login` y `SignUp` los cuales se encargan de crear una cuenta y de hacer entrega a un usuario de un Json Web Token (JWT) con los datos correspondientes para que se autentifique con el resto de los servicios.
- `EventsServer` - contiene las RPCs necesarias para crear eventos y eliminarlos, maneja los eventos en grupos jerárquicos y no jerárquicos, y se encarga de la notificación de conflictos en las agendas. También posee RPCs para permitir a los usuarios en grupos no jerárquicos aceptar o rechazar un evento en el calendario de grupo.
- `GroupsServer` - define RPCs necesarias para la creación de grupos así como la gestión de los mismos.
- `HistoryServer` - se encarga de llevar un registro por cada usuario de los eventos acontencidos, de esta forma cuando un evento ocurre (sea la creación o modificación de un grupo o evento) el usuario pueda ser notificado de forma automática al mantenerse pidiendo de forma periódica su historial, para lo cual define las RPCs necesarias.
- `UserServer` - permite obtener la información básica correspondiente a un usuario y permite a un usuario modificar su información personal

En adición los servicios hacen uso de interceptores, los cuales se ocupan de interceptar los llamados a cada RPC para añadir una capa de logging y de seguridad en caso de ser necesario, mediante la revisión del JWT.

Para el manejo de los datos y la persistencia de los mismos, los servidores se comunican con una tabla de hash distribuida que se encarga de almacenar la información en el lugar correspondiente así como de extraerla y asegurar su debida replicación.