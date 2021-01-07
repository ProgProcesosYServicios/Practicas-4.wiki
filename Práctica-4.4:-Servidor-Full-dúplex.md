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
