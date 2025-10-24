**Gestión Conexión administrativa** 

**ASGBD**

Xavi Garcia Ferrando 2 ASIX

Profesor: Javi Beteta

5 ASIX/ASGBD

￿ Modificación fichero de configuración

Nos conectamos por ssh a nuestro servidor.

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.001.png)

Accedemos al fichero de configuración mysqld.cnf y establecemos que solo nos podemos conectar (por conexión administrativa) desde localhost (127.0.0.1) y por el puerto 33061.

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.002.png)

Editamos el fichero.

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.003.png)

Una vez hemos modificado la configuración debemos comprobar el fichero de configuración y en caso de no tener errores reiniciar el servicio para que tome los cambios realizados.

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.004.png)

Para realizar la conexión necesitamos crear un usuario con permiso para conectarse por conexión administrativa. Nos conectamos con a mysql con el ususario root (sudo mysql). 

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.005.png)

Ahora vamos a comprobar que podemos crear una conexión adminstrativa.

El sistema nos pedirá la contraseña de 'alumno' y nos debe dejar entrar al servidor pero en este caso utilizando un puerto distinto al de los clientes normales 33061.

![](Aspose.Words.6dc73c0a-2c06-4000-95b2-95377b7c2457.006.png)
Xavi Garcia Ferrando                                                                                                                                      5
