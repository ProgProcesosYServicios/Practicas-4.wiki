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