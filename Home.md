Wiki de preparaciones de clase

 ### ¿Que es una red?
***


![](https://miniman98.files.wordpress.com/2014/06/redinternet1.gif) <br>
Es un sistema de comunicacion que permite el intercambio de infromación entre un conjunto de dispositivos <strike>autonomos</strike> geograficamente dispuestos, sobre una base de datos de tiempo total o parcial
<br>Pueden compartir:<br>
* Info
* Data Base
* Data
* Chart
* Printer
* Oter harware resourse
* etc

### Elementos de una red
***

Se distingen en dos lineas, esta lo logico y lo fisico:<br>

1. En lo logico, se encuentran los softares basicos de comunicacion, el control y la administracion de la red
2. En lo fisico, estan los nodos que son todas las maquinas que se pueden conectar a una red. Y estan los enlaces que conectan esos computadoes (cables)

Caracteristicas de la red:
* Servidores
* Clientes
* Medios: forma de conexion de los equipos
* Datos compartidos
* Recursos

Las redes sirven para la optencion oportuna de los datos e informacion.

### Clasificacion e las redes
***
![](http://1.bp.blogspot.com/-RyELOeP3tMY/UmK24i_N0BI/AAAAAAAAABo/44UBcS1vT8c/s1600/SMR_RL01_R11_LAN_MAN_WAN.jpg)
![](https://raw.githubusercontent.com/urcuqui/WhiteHat/master/My%20courses/Networks/man.gif)
<br> Son clasificadas por la distancia entre los nodos.
* LAN: Local Area Network
* WAN: Wide Area Network
* MAN: Metropolitan Area Network<br>
Aunque se puede ver en las dos imágenes anteriores que existen además otras redes, en esta Wiki solo vamos a tomar estas 3 como las mas significativas, ya que son las que mas distancia pueden abarcar.<br>
1. LAN: son relativamente de buena calidad y son veloces
2. WAN: Los enlaces suelen ser proporcionados por un portador comun, son relativamente lentas y tienen errores
3. MAN: En tamaño esta en medio de la LAN y la WAN, entre 5 y 50 KM de diametro. Usan friba optica entre los enlaces que los conforman y usan tecnologias que permiten altas velocidades de intercambio de informacion como; Gigabyte, ATM, FDDI, Ethernet.<br>
### Estructura de una RED
***
<br>
En una red, las lineas de comunicacion enlazan los nodos creando un patron geometrico denominado TOPOLOGIA (Forma de configurar la RED) se refiere a la composicion o diseño de los equipos, cables y otros componente<br>
<br>
La compone:
<br>Hosts: Maquinas que se interconectan<br>
Sub RED de comunicacion: Interconecta los host, su mision es transportar mensajes entre ellos<br>
<br>

## Topologias Basicas

![](https://github.com/Cl0udX/Redes/blob/master/Opera%20Instant%C3%A1nea_2018-08-13_093058_plugsupport.weebly.com.png?raw=true)<br>
BUS:<br>
Una red en bus es aquella topología que se caracteriza por tener un único canal de comunicaciones (Se puede ver en la imagen) al cual se conectan los diferentes dispositivos. De esta forma todos los dispositivos comparten el mismo canal para comunicarse entre sí.<br>
En esta topologia si hay un error es muy dificil poder encontrarlo.<br>
ESTRELLA:<br>
Es una red de computadoras donde los nodos están conectados directamente a un punto central (conmutador, repetidor o concentrador). Los dispositivos no están directamente conectados entre sí, además de que no se permite tanto tráfico de información. Una red en estrella activa tiene un nodo central “activo” que normalmente tiene los medios para prevenir problemas relacionados con el eco, dando como ventaja que si algun nodo falla, la red no sufrira de ninguna anomalia 