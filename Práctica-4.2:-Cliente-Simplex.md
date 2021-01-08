En esta práctica realizaremos un cliente de red (TCP) que sustituirá a **nc** pero, por simplicidad, será simplex, es decir sólo permitirá enviar, ignorando los datos recibidos.

Para eso, necesitamos conocer el concepto de socket. Un socket es el extremo del canal de una comunicación entre dos programas ejecutándose sobre una red. Cuando desde un programa en Java nos conectamos con un servidor, creamos un socket con él, indicando la dirección del servidor (o su nombre)
y el número de puerto. Para eso se hace uso de la clase **java.net.Socket**.

1. Crea un nuevo proyecto y llámalo **ClienteSimplex**. Crea una clase con el mismo nombre.

2. En el **main** crea un socket y conéctalo con el **localhost** en el puerto 4567:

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
3. Lanza en un terminal el “servidor” con `nc -1 4567`

4. Ejecuta la práctica. Verás que **nc** termina: ha detectado la conexión y su cierre, por lo que él también finaliza.

5. Una vez que hemos creado la conexión, podemos obtener los datos del socket, en particular la IP y puerto origen que estamos utilizando con
**getLocalAddress()** y **getLocalPort()**. Muéstralos:

````
System.out.println("Conexión local: " + socket .getLocalAddress (). getHostName () + "-" + socket. getLocalPort());
````

6. Un socket tiene dos canales de comunicación, uno a través del que se envían datos, y otro a través del que se reciben. Ambos son streams de
bytes. Se consiguen con los métodos **getInputStream()** y el simétrico **getOutputStream()**. Construye un **PrintWriter** que envuelva el canal
de salida del socket:

````
    PrintWriter out;

    try {
        out = new PrintWriter(socket.getOutputStream ());

    } catch (IOException e) (
        System.err.println("No pude conseguir el canal de escritura del socket.");

    return;

}
````
7. Usando un scanner, lee líneas del teclado y envíalas al servidor a través del socket. Recuerda llamar al método **flush()** del **PrintWriter** para
garantizar que se envía.

````
    Scanner scanner = new Scanner (System.in );

 While (scanner.hasNextLine()) {

     String s = scanner.nextlLine();
     out.println(s);
     out.flush (); // Forzamos el envío.

 }// while
````
8. Prueba el programa lanzando en un terminal el servidor con **nc** y el programa. Escribe en el programa en Java y observa cómo aparece lo
escrito en **nc** .

9. Usa **netstat -tpn** para comprobar que es visible el socket en los mismos puertos de los que informa el programa.

10. Cierra el programa en Java usando **Ctr-C**. Comprueba que **nc** se cierra también.

11. Repite la prueba, pero cerrando **nc ** con **Ctr-C** en lugar del programa en Java. ¿Se cierra el programa en Java”

12. En el código escrito no estamos detectando el cierre del canal de entrada. **PrintWriter** no genera excepciones ante problemas, y es necesario
comprobarlas manualmente. Modifica la condición del bucle para tenerlo en cuenta:

````
while (!out.checkError() && scanner.hasNextLine()) {
}
````
13. Cierra el socket una vez que salgas del bucle. Aprovecha, y cierra también el Scanner:
````
    try {
        out.close();
        socket .close ();
   }catch (IOException e) {
       scanner.close();
   }
````
Asegúrate de cerrarlo también si no se pudo crear el **PrintWriter**.

14. Lanza de nuevo el programa y cierra **nc**. El cliente en Java se cerrará tras introducir dos línea más después de que el servidor se haya cerrado.
¿Por qué?