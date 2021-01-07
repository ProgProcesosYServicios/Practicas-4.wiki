En la práctica anterior cualquier cosa escrita desde nc era ignorada por nuestro cliente en Java, porque no leiamos del socket en ningún momento.
Para resolver esto, necesitamos una hebra que lea del socket continuamente incluso aunque la hebra principal esté bloqueada leyendo de la entrada
estándar. Crearemos una clase nueva que implemente el interfaz **Runnable ** y que reciba en el constructor el **InputStream ** del socket. Leerá de él contínuamente y escribirá aquello que reciba.

1. Haz una copia del proyecto de la práctica Cámbiale el nombre y ponle **ClienteFullDuplex**. Cambia también el nombre de la clase
principal.

2. Crea una nueva clase que implemente el interfaz Runnable. Ponle como nombre **RecibeYEscribe**.

3. Añade un atributo de la clase **BufferedReader**. Crea el constructor que reciba como parámetro un **InputStream **y cree el **BufferedReader**
a partir de él:

````
class RecibeYEscribe implements Runnable {

    RecibeYEscribe (InputStream is) {
        _reader = new BufferedReader(new InputStreamReader(is));
    }

    BufferedReader _ reader;

} // class RecibeYEscribe

````

4. Crea el método **run()** y lee contínuamente del **BufferedReader** , escribiendo todas las líneas. Si hay algún problema de lectura, o se detecta
el final de la entrada (**readLine()** devuelve **null**) termina la hebra:

````
public void run() {

    String leido;

    while(true) {
        try {
            leido = _reader.readLine();
          } catch (IOException e) {
              break;
          }
         if (leido == null) {
              // EOF.
              break;
         }
         System.out.println(leido);
     } // while

    System.out.println("[Fin de la hebra de entrada]");

} // run

````
5. Modifica el programa principal para crear una instancia de la hebra, pasarle el stream de entrada del socket y lanzarla.

````
RecibeYEscribe rye;
     try {

        rye = new RecibeYEscribe(socket.getInputStream ());

     } catch (IOException e) {

     System.err.println("No pude conseguir el canal de lectura del socket.");

     return;
    }

new Thread (rye).start();
````
6. Ejecuta el programa y pruébalo.

7. Cierra **nc**. De nuevo, comprueba que aunque la hebra de lectura termina, el cliente no termina hasta que no se escriben dos líneas. ¿Por qué?

8. Como antes, el problema está en que el canal de salida tiene latencia detectando que no se ha podido enviar la última línea, y nos obliga a
dar dos vueltas. Modifica la hebra para que cierre el canal de entrada cuando detecte el EOF:

````
public void run() {
     // ....
     while(true) {

     } // while
     try {
          _reader.close();
     }catch (IOException e){
     }
         System.out.println("[Fin de la hebra de entrada]");
      } // run
````

9. Prueba la práctica y comprueba que ahora solo hay que escribir una línea, necesaria para salir del scanner.