Podemos ampliar/embellecer nuestro proyecto, usando nuevas tecnologías, que nos obliguen a aprender/investigar por nuestra cuenta, y así, pues ir desarrollando esa autonomía en el aprendizaje:

* Websocket
* Testing
* IA
* React Native: Pasar unas vistas a la versión mobile, por ejemplo a react native

## Websocket:

* En bases de datos NoSQL podemos tener listeners que permiten actualizar la UI automáticamente cuando cambian los datos.
* En bases de datos relacionales, esto no ocurre de forma nativa. 

Por ejemplo, supongamos que un admin inserta un nuevo producto en un CRUD del panel de administración. Si en ese momento hay 50 usuarios viendo el catálogo de productos:

* Con una base de datos NoSQL, gracias a los listeners, sí podrían ver los cambios inmediatamente.
* Con una base de datos relacional, no se actualizarán automáticamente sin algún mecanismo adicional.

**Solución con WebSockets**
* Se puede usar WebSockets para enviar cambios en tiempo real a los usuarios. Cada usuario mantiene un canal abierto.
* Problema: si hay 5000 usuarios, habría 5000 canales abiertos → no escalable.

Para mejorar la escalabilidad, pues tenemos que reducir canales, para ello:

**Propuesta escalable con websocket: Sistema híbrido escalable**
* abrir suscripciones solo para cambios relevantes, por ejemplo: cambio de precio o de stock
* Notificar solo a usuarios interesados, por ejemplo: Solo a los que están viendo el detalle del producto cuyo stock o precio cambió

Para mejorar escalabilidad, no solo tenemos que reducir canales, sino que tenemos que quitarle al backend toda esa procesamiento de canales, el backend no ha de ser el que establezca la conexión con 5000 canales con los clientes ni enviar manualmente los mensajes a cada uno. En su lugar, vamos a poner un intermediario (broker) a realizar esas gestiones, este señor se encargará de gestionar todo el tráfico, distribuyendo los eventos solo a los clientes suscritos, de forma eficiente y controlada. Para ello, usaremos el siguiente patrón:

**Patrón escalable con websocket: publisher → broker → subscriber, donde:
* El backend publica el evento de cambio, es decir, avisa al broker que algo ha cambiado (ej. stock o precio de un producto). 
* El broker (ej. Redis) distribuye el evento solo a los clientes suscritos
* Los clientes suscritos actualizan la UI automáticamente


**Ejemplo**
* Admin edita el stock o precio del producto con código 123.
* El backend publica un evento al broker (por ejemplo, Redis).
* El broker distribuye el evento solo a los clientes que están viendo los detalles del producto 123.
* Esos clientes actualizan la UI en tiempo real.


## Testing:

Podéis lanzar diferentes pruebas durante el ciclo de vida de vuestro proyecto:
* Pruebas unitarias con Jest complementado con React Testing Library (ya que Jest no sabe de DOM) => para testar una función, un hook, un componente aislado.
* Pruebas de integración con Jest complementado con React Testing Library => para probar la integración de varios componentes. Por ejemplo: interacción entre un componente y el context api.
* pruebas E2E (end-to-end) con Cypress => para probar un flujo completo de usuario. Por ejemplo: añadir un producto en un carrito, iniciar sesión, registrarse,...