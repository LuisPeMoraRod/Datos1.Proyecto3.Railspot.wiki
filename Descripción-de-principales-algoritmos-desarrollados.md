**Obtención de ruta óptima mediante Dijkstra**

Cada vez que un usuario desee comprar un tiquete, deberá especificar la estación de salida y a la que desea llegar. Una vez definidos estos dos puntos, se envía la petición al REST API para que calcule la ruta más óptima para llegar al destino mediante el algoritmo voraz de Dijkstra, siendo esta ruta aquella que implique recorrer una menor distancia (lo que equivale a pagar menos dinero). La petición devuelve una lista con las estaciones por las que deberá pasar para llegar al destino recorriendo la menor distancia posible.

***

**Acceso al grafo principal**

Cada vez que el REST API obtiene una petición, se genera una instancia de la clase del servicio al cual se accede. Por lo tanto, hay muchas instancias que deberán de acceder al grafo que almacena la información del server. Se requiere que el grafo almacene la información de forma estática por lo que debería de tener una única instancia. Para solucionar el problema de las múltiples intancias de las clases del server con cada petición, se utilizó un patrón de diseño creacional de tipo Singleton para que cada vez que se necesite obtener una ruta o los tiquetes asociados a una estación, se acceda a una única instancia general.

***

**Autenticación de acceso**

Antes de que cualquier cliente HTTP pueda acceder a alguno de los servicios disponibles, la solicitud pasa por un filtro que se encarga de autenticar al cliente de manera que este deba tener las credenciales de algún usuario o administrador. Para esto, se debe añadir una sección adicional al payload de la solicitud en forma de headers. De esta forma, se usa el header de Authorization para que en su valor se agregue la contraseña asociada al usuario desde cuyo cliente se hace la solicitud y en el header From se incluya el id con el que se asocia dicho usuario. En el filtro se valida que el usuario ya haya sido registrado en la lista y luego, que su contraseña coincida con la que está registrada. En caso de que la autenticación tenga resultados positivos, se procede con la petición al servicio correspondiente; en caso contrario, el acceso al server se deniega y no se procede con la petición.

***

**Encriptación de contraseña**

Una vez que se reciben los datos para registrar a un nuevo usuario, se recupera la contraseña en su versión original para inmediatamente después encriptarla mediante el algoritmo MD5 Message-Digest, el cual genera un arreglo de 128 bits (16 bytes) de tipo hash a partir de un valor de tamaño variable. Este algoritmo funciona en un solo sentido, es decir, una vez encriptada la contraseña, no será posible recuperar su valor original. La contraseña encriptada es un arreglo de 32 caracteres en hexadecimal, el cual se usa en los procesos de autenticación al encriptar con el mismo algoritmo a la contraseña que se va a validar y luego comparar el resultado con el arreglo de caracteres ya registrado.