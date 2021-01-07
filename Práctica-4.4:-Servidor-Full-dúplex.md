Para realizar un servidor necesitamos que la aplicación se quede escuchando en un puerto determinado a la espera de conexiones. Cuando llega
una conexión, se consigue un socket exactamente igual que el del cliente; la única diferencia es que se ha creado automáticamente al recibir la conexión,
en lugar de al conectarnos. Á partir de ese momento, es responsabilidad del protocolo de nivel superior saber qué papel juega cada uno.

1. Crea un nuevo proyecto y llámalo **ServidorFullDuplex**.

2. Para quedarnos escuchando en un puerto necesitamos un **ServerSocket** . En el constructor se le indica el número de puerto en el que queremos
que escuche. El constructor puede generar una excepción si el puerto ya está siendo usado por otra aplicación. Añade en el main una variable
de tipo **ServerSocket** y créalo para que escuche en el puerto 4567:

````
int port = 4567;
ServerSocket serverSocket;
try{
     serverSocket = new ServerSocket (port);
}catch (IOException e) {
    System.out.println("No pude escuchar en el puerto " + port);
    return;
}
````

3. Añade un sleep largo (por ejemplo 60 segundos) y ejecuta el programa, aunque de momento no haga nada.

4. Utiliza `netstat -tlpn` para comprobar que la creación del **ServerSocket**
deja ya el proceso a la escucha, bloqueando el puerto. No obstante, la
llegada de un cliente no hará que ese cliente sea atendido.

5. Una vez que el **ServerSocket** está escuchando, para atender a las posibles solicitudes que llegan se usa el método **accept ()** que, con la
llegada de un cliente, proporciona un Socket para comunicarnos con él. Elimina el **sleep()** y añade el código para aceptar la siguiente conexión:

````
// Esperamos al primer cliente.
try{
    socket = serverSocket.accept();
}
catch(IOException ioe){
    System.err.println("Error esperando clientes: " + ioe.getLocalizedMessage());
    return;
}
````
6. Llegados a este punto, ya tenemos un Socket con el que comunicarnos con el otro extremo, exactamente igual que hicimos en el lado del
cliente. Copia el código de la [Práctica 4.3: 
](https://github.com/ProgProcesosYServicios/Practicas-4/wiki/Pr%C3%A1ctica-4.3:-Cliente-Full-duplex) a partir de aquí, incluyendo la clase **RecibeYEscribe** .

7. Lanza el programa y pruébalo con **nc** o con el cliente de la  [Práctica 4.3: 
](https://github.com/ProgProcesosYServicios/Practicas-4/wiki/Pr%C3%A1ctica-4.3:-Cliente-Full-duplex) Escribe en un lado y verás que aparece en el otro, y viceversa.

8. Pulsa **Ctrl-C** en la aplicación del cliente. Comprueba que, como ocurría antes, en el servidor también tenemos que escribir algo para salir del
scanner antes de detectar el cierre del socket y terminar.
