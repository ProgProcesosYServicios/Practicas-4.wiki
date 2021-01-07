Antes de comenzar a realizar prácticas relacionadas con redes, vamos a familiarizarnos con la herramienta nc (NetCat) para tener una primera toma de contacto (desde el lado del usuario) con una aplicación de red muy básica que, además, nos servirá posteriormente para poner a prueba nuestros propios programas.

1. Abre un terminal y ejecuta nc en modo servidor sobre el puerto 4567

````$ nc -4l 4567````

Ten cuidado que es una "ele" (de listen), no un "uno"

2. En otro terminal, utiliza netstat para comprobar que hay un proceso a la escucha en ese puerto.

````# netstat -tnlp````

3. En ese mismo terminal, conectate con nc (en modo cliente) al mismo puerto:

````$ nc -4 localhost 4567````

4. Utiliza de nuevo netstat para ver la conexión creada:

````# netstat -tnp````

5. Escribe en cualquier de los dos terminales y observa cómo aparece en el opuesto. El envío se realiza a través de la conexión TCP creada entre ambos.

6. En cualquiera de los dos terminales pulsa Ctrl-C para detener la comunicación. Observa que en el otro terminal se cierra automáticamente nc: se ha detectado el cierre de la conexión.

Si el ordenador que estás usando tiene una IP visible en la red (no es una máquina virtual con la red configurada en modo NAT), puedes probar esta
misma práctica entre dos equipos diferentes, uno ejecutando el servidor y otro el cliente. Para eso, sustituye `localhost` por la IP del equipo servidor.

Vamos a repetir la misma práctica, pero usando UDP en lugar de TCP.

1. Lanza el servidor con `nc -4ul 4567`

2. Comprueba que el proceso está a la escucha con `netstat -unlp`.

3. Desde otro terminal lanza el cliente con `nc -4u localhost 4567` y escribe algo. Ve al otro terminal y haz lo mismo para comprobar la comunicación.

4. Pulsa Ctrl-C desde cualquiera de los dos terminales para cerrar el programa. Comprueba que en el otro extremo no ocurre lo mismo.