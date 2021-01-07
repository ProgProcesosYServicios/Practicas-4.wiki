En esta práctica realizaremos un cliente de red (TCP) que sustituirá a nc pero, por simplicidad, será simplex, es decir sólo permitirá enviar, ignorando
los datos recibidos.

Para eso, necesitamos conocer el concepto de socket. Un socket es el extremo del canal de una comunicación entre dos programas ejecutándose sobre una red. Cuando desde un programa en Java nos conectamos con un servidor, creamos un socket con él, indicando la dirección del servidor (o su nombre)
y el número de puerto. Para eso se hace uso de la clase `java.net.Socket`.

1. Crea un nuevo proyecto y llámalo ClienteSimplex. Crea una clase con el mismo nombre.

2. En el main crea un socket y conéctalo con el localhost en el puerto 4567:

````
Socket socket;

   String hostname = "localhost";

   int port = 4567;

    try {
         socket = new Socket (hostname, port);
    }

    catch(UnknownHostException uhe) {
         System.err.println("No se pudo resolver " + hostname);
    return;

    }

    catch(IOException ioe) {

        System.err.println("Error de E/S al crear el socket: " +   ioe.getLocalizedMessage());

        return;

}

````
3. Lanza en un terminal el “servidor” con nc -1 4567

4. Ejecuta la práctica. Verás que nc termina: ha detectado la conexión y su cierre, por lo que él también finaliza.

5. Una vez que hemos creado la conexión, podemos obtener los datos del socket, en particular la IP y puerto origen que estamos utilizando con
**getLocalAddress()** y **getLocalPort()**. Muéstralos:

````
System.out.println("Conexión local: " + socket .getLocalAddress (). getHostName () + "-" + socket. getLocalPort());
````

6. Un socket tiene dos canales de comunicación, uno a través del que se envían datos, y otro a través del que se reciben. Ambos son streams de
bytes. Se consiguen con los métodos **getInputStream()** y el simétrico **getOutputStream()**. Construye un **PrintWriter **que envuelva el canal
de salida del socket: