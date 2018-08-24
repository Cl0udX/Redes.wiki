# En que consiste la arquitectura  de cliente servidor<br>
***

### ¿Que es?<br>
Cliente servidor es una Arquitectura que nace en los años 90 como un requerimiento de competitividad en el desarrollo de los sistemas de información<br>

Cliente/Servidor divide:<br>
* cliente: generalmente una PC con una interfaz
* Un servidor: es en donde se encuentra la base de datos y/o las aplicaciones
El cliente y el servidor se conectan a través de una red (canal de comunicaciones) lo cual hace que la comunicación de los equipos a través de esta debe garantiza<br>

Se puede hacer la analogía de una lampara y la red de energía, donde la lampara hace de cliente y la red de energía hace de servidor<br>

Un sistema cliente/servidor suele ejecutarse en al menos dos equipos distintos, uno que hace de cliente y otro que funciona como servidor, donde generalmente el equipo que opera como servidor es visto como una maquina mas “poderosa”, es decir, con mayores recursos de hardware para poder atenderlas solicitudes de los clientes y estos se ven como equipos “livianos” que solo necesitan hacer solicitudes. <br>
Ellos Corren en hardware y software adecuados a sus funciones. No obstante, debe tenerse en cuenta que esta arquitectura es un concepto de software.<br>
# Proceso cliente<br>
***

El proceso cliente interactua con el usuariom actuando como front-end, y se encarga de enviar un mensaje al servidor solicitándole que realice una tarea. <br><br>
Sus responsabilidades incluyen:<br>
* Manejo de la interfaz de usuario
* Validación de los datos
* Despacho de solicitudes a los servidores
* Interfaz entre el usuario y la aplicación
* Manejo de recursos locales en la estación de usuario
Ademas es un proceso activo porque es el encargado de iniciar la ejecucucion de todo el proceso de prestación del servicio; se ejecuta cuando el usuario requiere solicitar que se ejecute un porceso, razón por la cual tiene todas las características necesarias para establecer una interfaz con el usuario. <br>

### Proceso servidor<br>
***

Cualquier nodo que tenga uno o mas recuersos que puedan ser compartidos o que realicen un proceso especifico con datos enviados por el cliente, Generalmente se ejecuta en bakGround (sin necesidad de establecer una intefaz directa con el usuario) <br>
<br>
Responsabilidades:<br>
* Recepcion de solicitudes
* Ejecucion de solicitudes
* Despacho de solicitudes 
* Manejo de la lógica de negocio común
* back-end para tareas que resultan comunes para aplicaciones similares 
### Tipos de arquitecturas cliente/servidor<br>
***

## Aquitectura de dos niveles<br>
Es aquella arquitectura en la cual el proceso cliente se comunica  directamente con el proceso servidor y consta de dos computadores: un cliente y un servidor <br>
![](https://img-17.ccm2.net/wVmG6UkxgLC05NB5PHyFf3kHZ28=/9aae3b19862c41ddb63c96e94e46fc3a/ccm-encyclopedia/cs-images-2-tier.gif)<br>
Los tres computadores básicos de una aplicaciones: Presentacion, Procedimiento y Datos. Generalmente se dividen entre dos entidades software o niveles:<br>
* Codigo Cliente de la Aplicación
* Servidor de Base de Datos
La presentación es manipulada exlucsivamente por el cliente, el procedimiento se divide entre cliente servidor y los datos se almecenan y acceden atraves del servidor.<br><br>
## Arquitectura de tres niveles <br>
Esta arquitectura introduce un agente entre el cliente y servidor y se divide en tres capas las cuales se encuentran lógicamente separadas en entidades distintas.<br>
* La capa de Presentacion
* La capa de Funcionalidad
* La capa de lógica de los datos
![](https://img-17.ccm2.net/1NlxP-sRCWV1jOXtG8xvg_sOv6Q=/2c874a5c0b8a42a49b41fd6e5b385c33/ccm-encyclopedia/cs-images-3-tier.gif) <br>
El agente funciona como monitor de tansacciones limitando el numero de solicitudes sumultaneas a un servidor,traslada silicitudes a los servidores, recolecta resultados y retrona la respuesta al cliente. <br><br>
 Ventajas: <br><br>
El cliente no requiere entenderel  idioma del servidor.
Los cambios en la estructura del back-end de datos NO afectan la presentación de los clientes<br><br>
## Arquitectura en N-niveles<br>
En la arquitectura de n niveles, la inteccion ya no se da entre un único cliente y un único servidor; en este caso , los servidores, los cuales pueden ser contactados directamente por el cliente o ateaves de otro servidor que funciona como intermediario y que al momento de solicitar el servicio se convierte en cliente del segundo servidor <br>
### ¿Que es un puerto?
***

Un puerto es un numero , entre 0 y 65.536, que permite identificar a un proceso en un computador. Por ejemplo, el proceso encargador de atender las solicitudes ftp utiliza el puerto 21, mientras que el preceso de telnet utiliza el puerto 23, y ambos pueden estar habilitados de forma simultanea en un mismo computador.
Se puede pensar en los puertos como en un enchufe para el cual se conectan con los procesos correspondientes, para empezar la trasmisión de datos.<br>
![](https://github.com/Cl0udX/Redes/blob/master/WhatsApp%20Image%202018-08-23%20at%203.13.48%20PM.jpeg?raw=true)<br>
Existen 2 esquemas de asignación de puertos<br>
## Asignación universal<br>
Donde se maneja un rango de números fijos asociados a los procesos más utilizados y se recomiendo no utilizarlos para ejecución de aplicaciones o procesos diferentes alas que tiene asignados Por ejemplo: TCP/IP reserva los primeros 1024 puertos para sus protocolos especificos.<br><br>

## Asignación dinámica<br>
Donde el emisor solicita al receptor que le asigne un número de puerto por medio del cual se pueda establecer la comunicación deseada y se utiliza una autoridad central (en el sistema operativo servidor) que se encarga de asignar puertos a los procesos, verificando previamente que dichos puertos no estén siendo ocupado por otros procesos<br><br>

### ¿Que es un socket?<br>
![](http://vteforte.tripod.com/Image11.gif)<br>
Un socket es un  “conector de red”. Es el extremo de un enlace de comunicación de dos-vias entre dos programas que se ejecutan en la red. Se asocia con un numero de puerto, para que el protocolo de transporte(TCP o UDP) pueda identificar la aplicación a la cual se están enviando los datos.<br>
Retomando la analogía de la red eléctrica en una casa, un socket es similar a un conector eléctrico. Hay distintos conectores en la red eléctrica que tienen una forma estándar de entregar la energía; cualquier elemento que cumpla con esa forma estándar, puede  enchufarse al conector y enviar o recibir  información.<br><br>
Una aplicación crea un socket al especificar tres elementos:<br>
* La dirección IP del equipo
* El puerto que la aplicación este utilizando
* El tipo de servicio (TCP ó UDP) utilizado por la aplicación
Despues de esto la aplicación puede utilizar el sockt para enviar datos a aplicaciones remotas utilizando un esquema orientada a conexión, para enviar datos de forma confiables.<br>
En el lado del servidor: El servidro se ejecuta en un computador especifico y tiene un socket enlazado a un puerto. El servidor solo espera, escuchado el socket, hasta que el cliente realice una solicitud de conexión.<br>
En el lado del cliente: El cliente conoce el nombre de host de la maquina en la cual se esta ejecutando el servidor, y el numero de puerto en el cual se encuentra conectado el servidor. Para realizar la solicitud de conexión, el cliente trata de “ reunirse” con el servidor utilizando el nombre del computador donde esté se está ejecutando y el numero de puerto.<br>


