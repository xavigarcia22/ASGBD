**T02-NEV01 Práctica 1**

**Práctica 1. Instalación y configuración de MySQL Server**

Xavi Garcia Ferrando 2 ASIX/ASGBD Professor: Javier Beteta

8 ASIX/ASGBD

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.001.png)

Para realización de la práctica, preparamos este laboratorio con un ubuntu server y un cliente linux mint.

- Configuración red ubuntu server:

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.002.png)

- Configuración red cliente linux mint:

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.003.png)

Comprobamos que hay conectividad entre servidor y cliente realizando un ping entre maquinas.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.004.png)

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.005.png)

Una vez configurado nuestro escenario, iniciamos el servidor e instalamos mysql con la opción apt, luego comprobamos que el servicio esta activo.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.006.png)

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.007.png)

Comprobaremos que al servidor solo nos podemos conectar por la interfaz lo localhost y no por la red utilizando la IP del servidor. Es el funcionamiento standar por seguridad tras la instalación.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.008.png)

Instalamos el mysql-client en la maquina cliente linux mint.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.009.png)

Como las maquinas ya se ven entre si mediante ping, comprobamos que del cliente puede hacer ssh al servidor.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.010.png)

Una vez dentro del servidor mediante ssh, configuramos desde el cliente. Accedemos al fichero demonio de configuración de mysql y lo primero que haremos es abrir el servidor para que nos podamos conectar desde otras máquinas para ello realizaremos la modificación que vemos a coninuación. (bind-address)

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.011.png)

Aún así si intentamos conectar desde el cliente nos seguirá dando error, aunque MySQL está escuchando en todas las interfaces, el usuario root sólo tiene permisos para conectarse desde localhost.

Por defecto, la cuenta root se crea con 'root'@'localhost', lo que impide accesos remotos. Para ello, accedemos al servidor y creamos un usuario para la ip específica a la que va a conectarse.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.012.png)

Una vez creado, intentamos conectarnos de nuevo desde el cliente con las credenciales especificadas al crear el usuario.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.013.png)

Una vez en marcha, instalamos en el cliente mysql workbench.

![](Aspose.Words.9683918a-d28a-4362-aaad-f78ca2810aaf.014.png)
Xavi Garcia Ferrando                                                                                                                                       8
