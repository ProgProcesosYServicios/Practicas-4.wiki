Vamos a completar la [Práctica 4.5: 
](https://github.com/ProgProcesosYServicios/Practicas-4/wiki/Pr%C3%A1ctica-4.5:-Ventana-de-Chat) añadiendo un servidor al que se puedan conectar un número indefinido de clientes y reenvíe los mensajes de cada uno
a todos los demás.

1. Crea un proyecto y denomínalo **SalaDeChat**.

2. En el programa principal, crea un **ServerSocket** para que escuche en mismo puerto que hayas utilizado antes, o que lo extraiga de los
parámetros.

````
public static void main(String[] args) (
   int port;

   if (args.length < 1) {
       System.err.println("Falta el número de puerto.");
       return;
    }
    try {
       ort = Integer.parselnt(args][0]);
   }
   catch (NumberFormatException e) {
      System.err.println ("Puerto inválido");
      return;
   }
   ServerSocket serverSocket;
   try {
      serverSocket = new ServerSocket (port);
   }
   catch (IOException e) {
      System.out.println("No pude escuchar en el puerto " + port);
      return;
   }
} // main
````

3. Añade una lista de **PrintWriters** . En ella guardaremos el canal de envío de cada uno de los sockets de los clientes que se hayan conectado
al servidor.
4. Inicia un bucle infinito en el que el programa acepte a un nuevo cliente a través del **ServerSocket**. Cuando llegue, construye un **PrintWriter**
a partir del stream de escritura, y añádelo a la lista anterior.

````
public static void main(String[] args) {
   while(true) {
      try {
         socket = serverSocket .accept ();
      }
      catch(IOException ioe) {
        System.err.println ("Error esperando clientes: " + ioe.getLocalizedMessage());
        return;
      }
      PrintWriter out;
      try {
         out = new PrintWriter(socket.getOutputStream ());
      } catch (IOException e) {
         System.err.println("No pude conseguir el canal de escritura del socket." );
         continue;
      }

      writers .add(out);

   }// while(true)
} // main
````

5. Haz una copia de la clase RecibeYEscribe de la [Práctica 4.3:](https://github.com/ProgProcesosYServicios/Practicas-4/wiki/Pr%C3%A1ctica-4.3:-Cliente-Full-duplex)

6. Para que el mensaje recibido de un cliente llegue a todos los demás, en lugar de escribir por la salida estándar cada línea recibida, tiene
que mandarla a todos los PrintWriter de la lista, salvo al asociado al mismo socket del que ha sido leído el mensaje. Modifica el construtor
para que reciba, además del **InputStream** , un **PrintWriter** y la lista de todos los **PrintWriters**. Añade los dos atributos para conservar
esos parámetros.

````
class RecibeYEscribe implements Runnable (
    RecibeYEscribe(InputStream is, PrintWriter pw,  List<PrintWriter> writers) {
       _reader = new BufferedReader(new InputStreamReader(is));
       _Ppw = pw,
       _writers = writers;

    } // Constructor

   //...

   BufferedReader reader;
   PrintWriter _pw;
   List<PrintWriter> writers;

  // class RecibeYEscribe
````
7. Modifica el método run() para que en lugar de enviar las líneas recibidas por la salida estándar, las envíe a todos los **PrintWriter** de la
lista del constructor salvo al **PrintWriter** del propio socket, también recibido en el constructor:

````
public void run() {

    String leido;
    while(true) {
       // ... Lectura del socket ...
       for (PrintWriter cliente : writers) {
          if (cliente != _pw) {
             cliente.println(leido);
             if (cliente.checkError()){
                 System.err.println("\t[Error en el último envío]");
             }
          }
          System.out.println (leido);
   } // while
} // run
````

8. Lanza el servidor y múltiples clientes. Escribe desde cualquier cliente y comprueba que llegan los mensajes a todos los demás.
9. Cierra alguno de los clientes y conecta otro. Envía algo desde el nuevo, y comprueba que llega a todos los demás.
10. Ve a la consola donde está lanzado el servidor. ¿Observas algo extraño? ¿Cómo lo resolverías?
11. ¿Ves algún problema en el código?

## Notas bibliográficas
[http://docs.oracle.com/javase/7/docs/api/java/net/Socket.html](http://docs.oracle.com/javase/7/docs/api/java/net/Socket.html)
[http://docs.oracle.com/javase/7/docs/api/java/net/ServerSocket.html](http://docs.oracle.com/javase/7/docs/api/java/net/ServerSocket.html)

## En el próximo capítulo...

En el capítulo siguiente realizaremos prácticas de red utilizando un protocolo estándar como HTTP. También usaremos brevemente la infraestructura
de criptografía de Java para encriptar un fichero.
