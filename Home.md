Welcome to the X-Car-Multifunciones wiki!

“X” es  un  carrito  con  la  capacidad  de  ser  utilizado para    múltiples    propósitosya    que    incorpora 
tecnología que    es fácilmente programable y modificable.  Se  gestiona por  medio  de  un  circuito controlador primario que obedece las instrucciones que se le manden por medio de un microordenador el   cual   puede   estar   conectado   a   una   red   de dispositivos móviles o a internet.

Funciones
Avanzar hacia adelante
Avanzar hacia atrás
Girar izquierda
Girar derecha
Seguidor de línea
Streaming del recorrido en tiempo real
Actuar en modo autónomo (ruta precargada)

Tecnología
Utiliza un  microordenador  Raspberry  PI  2  el  cual  contiene  toda  la  lógica  de programación
para activar o desactivar puertos que contienen sensores o motores.

Se  han  programado  librerías a  nivel  de  sistema  operativo  RASPBIAN con  la  finalidad  que  puedan 
utilizarse  desde  cualquier ubicación donde  se  invoquen,  al  igual  que  una fácil
exportación de binarios en caso sea necesaria una migración o replicación a otros dispositivos basados en UNIX.

Utiliza sensores infrarrojos CNY70
Se ha programado para que sea capaz de grabar video, tomar fotografías y transmitir el video en 
tiempo real (Streaming) con una calidad de 8 Megapíxeles.

Para   controlar   las   instrucciones   desde   sistema   operativo   Windows   se   ha   programado 
una aplicación en Java 8 y en Shell Script utilizando un intérprete de comandos Bash

Bondades
1) Permite activarse en modo autónomo de dos maneras:
Seguidor de línea

Ejecución de recorrido en base a archivo: Esta
funcionalidad permite cargar un archivo con una sintaxis definida la cual contiene los pasos que debe realizar el carrito 
para qué al momento que se le dé la orden sea ejecutado en forma autónoma

2)El carrito puede ser  controlado remotamente desde un dispositivo con sistema operativo Android,  Windows  o  cualquier  Unix  que  tenga  acceso  a  conexión  inalámbrica,  esto permite y demuestra que hoy en día la interoperabilidad es necesaria y que en la medida de lo posible es necesario que distintos sistemas puedan comunicarse sin inconvenientes y 
transparentes para el usuario final.

3)El carrito “X”  puede ser maniobrado presionando las teclas de una computadora, tanto las flechas como las teclas i,j,k y l. 

4) “X” puede  ser  controlado  simultáneamente  por múltiples dispositivos,  esto  significa  que puede  estar  conect
ado  a  una  laptop  para  mandar  instrucciones,  en  un  celular Android viendo  el  recorrido  en  tiempo  real,  y  en  una Tablet, por  ejemplo,  tomar fotografías o grabar video todo al mismo tiempo

5) La información se transfiere con un protocolo seguro de encriptado, utilizando SSH y llaves de 2048
lo que hace que solo dispositivos autorizados puedan acceder.

6) Se utiliza conexión inalámbrica Wi- Fi lo cual permite tener una mayor distancia de control y recorrido respecto a 
BT.

Observaciones:
Se está mejorando  el  aspecto  de “X” ,  esto  es  respecto  a  la  estética,  lo  que involucra  que 
los sensores no se vean tan rústicos, que tenga un caparazón desmontable, etc.

Se estátrabajando para que el seguidor de línea sea másrápido puesto que primero se ha desarrollado para que tenga 
precisión y luego velocidad.

Se  ha una construido una aplicación para plataforma Android la cual aún no ha liberado porque esta en fase de pruebas, por ejemplo tiene parametros estáticos como dirección ip, usuario, contraseña y puerto los cuales han servido unicamente para para pruebas funcionales; dicha aplicación se ha desarrollado para mas comodidad del usuario final 




Contacto:
Erick J. Pineda Amézquita
systemsolutions.x@gmail.com
epineda@iotdreamsolutions.com.gt