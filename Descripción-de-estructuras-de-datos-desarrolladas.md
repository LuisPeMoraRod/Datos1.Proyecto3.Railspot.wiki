**Grafo principal **

La estructura de datos utilizada para el manejo y control de las rutas o conexiones entre estaciones fue un grafo. Los nodos o vértices del mismo son precisamente las estaciones, las cuales pueden tener un número indefinido de conexiones hacia otras estaciones. Cada una de estas conexiones son no dirigidas o bidireccionales; es decir, si existe una conexión que permita ir de una estación A a una estación B, entonces también deberá ser posible ir de B hacia A.

***

**Lista de usuarios registrados**

Para poder utilizar los diferentes servicios del servidor del REST API, primero se deberán registrar los usuarios que deseen utilizar la página web para comprar tiquetes o visualizar las rutas, o bien, los administradores que son capaces de crear y eliminar estaciones, además de crear, editar y eliminar conexiones. Estos usuarios se registran en el servidor y se guardan en una lista enlazada.

***

**Cola de tiquetes comprados**

Cada vez que se compra un tiquete, estos se agregan a una cola, la cual será accesada posteriormente cuando algún administrador ejecute una petición de los tiquetes activos. Estas peticiones requieren que los tiquetes de la cola sean filtrados en función de la fecha, estación por donde implique pasar o por usuario, para enviar una respuesta más organizada al administrador que haga la petición.