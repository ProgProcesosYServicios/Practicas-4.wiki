En esta práctica vamos a hacer una ventana de chat gráfica. La ventana cuenta con dos controles: un **JTextArea** que mostrará el texto
del chat, y un **JTextField** donde el usuario escribirá lo que quiere enviar.
Ambos están colocados gracias a un **BorderLayout**.

![chat](https://github.com/ProgProcesosYServicios/Practicas-4/blob/master/img/chat.png)

1. Crea un proyecto nuevo y llámalo Chat.

2. Crea una nueva clase con ese mismo nombre, que herede de JFranme. De esa forma será en sí misma una ventana y será algo más cómodo
de programar.

3. Añade un atributo **JTextArea _taChat** para la zona del chat, y un **JTextField _tfEntradaUsuario** para la entrada de usuario.

4. Crea un método privado **inicializarVentana()** que construya la ventana y la muestre. Haz que el área de texto no sea editable, ajuste las
líneas y esté incluído en un panel deslizable, y que cuando se pulse intro en el cuadro de texto (que debe comenzar con el foco) llame a un
método protegido de la clase de nombre **onTextoEscrito()**.

````
protected void inicializarVentana() {

setSize(300, 420);

    _taChat = new JTextArea();
    _taChat.setEditable (false);
    _taChat.setLineWrap (true);
    _taChat .setWrapStyleWord (true);

    JScrollPane scrollPane = new JScrollPane(_taChat);

    _tfEntradaUsuario = new JTextField ();

    setLayout (new BorderLayout ());
    add(scrollPane, BorderLayout .CENTER);
    add( _tfEntradaUsuario, BorderLayout .SOUTH);

    _tfEntradaUsuario.addActionListener {

        new ActionListener() {
         @Override
         public void actionPerformed(ActionEvent e) {
            onTextoEscrito();
         }
        }
    };

    setVisible(true);

     _tfEntradaUsuario.requestFocusInWindow ();
} // inicializarVentana

JTextArea  taChat;

JTextField  tfEntradaUsuario;

````
5. Crea el método anyadeTexto(String) que reciba como parámetro una
cadena y lo añada al área de texto de la ventana, desplazando la barra
de desplazamiento convenientemente.

````
protected void anyadeTexto(String texto) {
    _taChat.append(texto);
    _taChat.setCaretPosition(_taChat.getDocument (). getLength ());
} // anyadeTexto

````
6. Crea el método **onTextoEscrito()** que, de momento, se limite a copiar al área de texto del chat el texto escrito por el usuario, y a borrarlo.

````
protected void onTextoEscrito() {

    String textoUsuario =  _tfEntradaUsuario.getText ();

    if (textoUsuario l= null) {
        anyadeTexto("[|Yo] " + textoUsuario + "An");
        _tfEntradaUsuario.setText("");

    }

} // onTezxtoEscrito
````

7. Crea el constructor de la clase que, de momento, llame únicamente a **inicializarVentana()** . Crea el método **main ()** que cree una instancia
de la clase.

8. Prueba lo que llevas por el momento. Comprueba que si escribes algo, aparecerá automáticamente en la parte del chat.

9. Añade a la clase un parámetro de tipo **String** que guarde el “nombre del usuario” de la aplicación.

10. Añade un atributo **PrintWriter** que guardará el canal de salida del socket que nos conecta con el servidor y llámalo **_canalSalida**.

11. Modifica el constructor de la clase para que reciba un Socket (ya conectado) y una cadena con el “nombre del usuario” del chat actual.
Guarda el nombre en el atributo que acabas de crear, y extrae del socket su canal de salida y guárdalo también.

````
public Chat(Socket socket, String nombreUsuario) (
super(nombreUsuario + " — Ventana de chat");

_nombreUsuario = nombreUsuario;

inicializarVentana();

try (

_canalSalida = new PrintWriter(socket.getOutputStream ());

y catch (IOException e) (
anyadeTexto(" [Error de conexión]");
return;

)

y // Constructor
````

12. Modifica el programa principal para que, antes de crear la ventana, se cree el socket conectándose con el servidor. Cablea el nombre del host
y el número de puerto, o extráelo de los parámetros a la aplicación. El nombre del usuario extráelo de esos mismos parámetros. Pasa a la
ventana de chat los argumentos que solicita.

````
public static void main(String[] args) {

     Socket socket;
     String hostname;
     String nombreUsuario;
     int port;

    if (args.length < 3) {
        System.err.println("Faltan parámetros: " + "<host> <puerto> <nombre>" );
        return;
    }

    hostname = args|0];
    try {
        port = Integer.parselnt(args][1]);
    }
    catch(NumberFormatException e) {
       System.err.println("Puerto inválido");
       return;
    }

     nombreUsuario = args ]|2];
     try {
        socket = new Socket(hostname, port);
     }
     catch(UnknownHostException uhe) {
         System.err.println("No se pudo resolver " + hostname);
         return;
     }
     catch(IOException ioe) {
         System.err.println("Error de E/S al crear el socket: " + ioe.getLocalizedMessage());
         return;
       }

     new Chat(socket, nombreUsuario);
  }
````
13. Crea un nuevo método **enviarServidor()** que reciba una cadena y envíe al servidor a través del **PrintWriter** el texto recibido como parámetro, poniéndole delante el nombre del usuario:

````
protected void enviarServidor(String texto) {
    _canalSalida.println("[|" +  nombreUsuario + "| " + texto);
    _canalSalida.flush (); // Forzamos el envío.
} // enviarServidor
````
14. Modifica el método **onTextoEscrito()** para que llame al método anterior con el texto recibido en el cuadro de texto del usuario.
15. Ya que podemos enviar cosas al servidor, vamos a ser más educados. Modifica el constructor y añade al final del todo:

````
enviarServidor(" [CONECTADO] ">;
````

16. En inicializarVentana() añade un manejador para detectar el cierre de la ventana. Cuando ocurra, envía al servidor la cadena DESCONECTADO,
y cierra el canal de salida del socket:

````
add WindowListener(new WindowAdapter() {

   public void windowClosing(WindowEvent e) {
       enviarServidor(" [DESCONECTADO] ");
       _canalSalida.close ();
     }
   });
setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);
//...
````
17. Lanza un servidor con `nc -1 4567`.

18. Lanza la aplicación conectándote a ese puerto. Escribe cosas en el cuadro de texto y observa que salen en el servidor. Si escribes en el servidor,
el texto será ignorado por la ventana de chat.

19. Copia la clase RecibeYEscribe de la [Práctica 4.4:](https://github.com/ProgProcesosYServicios/Practicas-4/wiki/Pr%C3%A1ctica-4.4:-Servidor-Full-d%C3%BAplex) Modifícala para que en el constructor reciba, además del **InputStream** , un objeto de la clase Chat con la ventana del chat. Añade un atributo para guardar ese parámetro.

20. Modifica el método **run()** para que en lugar de escribir las líneas recibidas por la salida estándar se invoque a un método **onTextoRecibido()**
de la ventana. Modifica también el uso de **System.out** en el caso en el que se mostraba un aviso al detectar el cierre del canal de entrada
justo antes de terminar la hebra. Recuerda añadir un *\n* al final de cada línea que envíes.

21. En la clase Chat añade el método **onTextoRecibido()** que es llamado desde la hebra. Tiene que añadir el texto del parámetro al área de texto
de la ventana, pero teniendo en cuenta que puede venir de otra hebra, por lo que hay que pedir a Swing que lo haga cuando lo considere
oportuno.

````
public void onTextoRecibido(final String texto) (
   // No podemos llamar a Swing alegremente desde
   // otra hebra. Le pedimos que nos invoque más
   // adelante a través de un Runnable.
    SwingUtilities .invokeLater (new Runnable() {
    @Override
    public void run() (
       anyadeTexto(texto);
      }
   });
} // onTextReceived
````

22. Modifica el constructor de la clase Chat para que se cree un objeto de este tipo pasándole como parámetro el **InputStream** del socket y el
objeto actual. Lanza la hebra.

````
RecibeYEscribe rye;
try {
    rye = new RecibeYEscribe(socket.getInputStream(),this);
}
catch (IOException e) {
   anyadeTexto(" [Error de conexión]");
   return;
}
new Thread (rye).start();
enviarServidor(" [CONECTADO]|"); // Linea antigua

````
23. Lanza de nuevo el servidor y conéctate a él con el cliente. Escribe en ambos lados y comprueba que sale en el contrario.