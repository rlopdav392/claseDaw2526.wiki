# Normativa del proyecto

## Requisitos:

* **Funcionalidades** - La aplicación desarrollada debe incluir los siguientes elementos:

  1. Autenticación y roles:
     - Debe existir un sistema de login y registro de usuarios.Importante hacer validación de formularios.
     - Diferentes roles (por ejemplo: Admin, Usuario, Cliente, Empleado) con vistas y funcionalidades restringidas según rol.

  2. Vistas estáticas:
     - Páginas con información fija que no dependa de la base de datos.
     - Ejemplos: página de inicio, contacto, información legal, política de privacidad.

  3. Vistas dinámicas:
     - Páginas que muestren información proveniente del backend y que contenga diferentes filtrados y paginación si es el caso.
     - Ejemplos: listados de productos, reservas, citas, proyectos, tareas, historiales de clientes.

  4. Vistas CRUD (CRUD = Crear, Leer, Actualizar y Eliminar registros):
     - Se debe permitir el mantenimiento de los datos mostrados en las vistas dinámicas.
     - Ejemplos: gestión de usuarios, productos, reservas, clientes, cursos, proyectos.

* **Ejemplos de proyectos que cumplen los criterios**

  1. Páginas de gestión para un negocio específico:
     - Aplicaciones diseñadas para un sector concreto, que incluyen roles, vistas dinámicas y CRUD:
     - Ejemplo: gestión de un hospital o clínica, de una escuela o universidad, de una biblioteca, de un gimnasio,..

  2. Páginas de gestión general que pueden adaptarse a distintos ámbitos:
     - Gestión de proyectos tipo Jira
     - Gestión de inventario/almacén
     - Gestión CRM (Customer Relationship Management)

  3. Páginas de ventas - E-commerce

* **Tecnologías:**

  1. Tema prototipado: se ha de implementar un prototipo, con que sea en fidelidad alta es suficiente, y con que tenga interacciones entre las diferentes vistas es suficiente.
  2. Tema maquetación CSS: se puede usar tanto CSS, como SASS, como Tailwind con librerías de componentes como shadcn, total libertad. Ha de ser responsive (media querys) y accesible (rem, contraste frente/fondo, alt,..)
  3. Tema lógica frontend: la aplicación ha de estar implementada en alguna tecnología frontend como React, Angular, Vue..., total libertad.
  4. Tema lógica backend: se ha de usar lo dado en el módulo de backend con la tecnología que decidáis.
  5. Tema base de datos: se ha de usar una base de datos relacional
  6. Tema despliegue: se ha de usar lo dado en el módulo de despliegue con la tecnología que decidáis.

## Anteproyecto:  

* Su elaboración ha de ser en GitHub, puede ser en una base de datos/repositorio externa como Notion y Drive y adjuntar el enlace a GitHub

* **Apartados:**
  1. Autor del proyecto
  2. Título y temática
  3. Objetivos/descripción
  4. Funcionalidades: aquí ya hay que hacer un análisis previo donde de alguna forma se vea que cubre los requisitos mínimos (roles permitidos con sus vistas, especificando vistas estáticas, dinámicas y vistas CRUD de mantenimiento)
  5. Arquitectura / tecnología usada en frontend, backend y despliegue:
     - Ejemplo: pues en frontend usaré Next, TypeScript, Tailwind, shadcn, Lucide, en backend Node.js y base de datos usaré PostgreSQL desde Supabase y Prisma como ORM, y para despliegue usaré un solo Docker, ya que estoy usando Next.
     - Este apartado irá actualizándose durante todo el ciclo de vida del proyecto, metiendo todas las librerías y tecnologías que se vayan usando (ejemplo: Redux Toolkit, React Query, Toast,...)
  6. Esquema entidad-relación de la base de datos, puede ir también con una explicación textual tanto de las entidades que allí aparecen como de las relaciones de las mismas.

## Revisión (checkpoint): 

- Cada 15 días o semanales, vosotros me decís,...

## Websocket(opcional):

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


## Testing (opcional):

Podéis lanzar diferentes pruebas durante el ciclo de vida de vuestro proyecto:
* Pruebas unitarias con Jest complementado con React Testing Library (ya que Jest no sabe de DOM) => para testar una función, un hook, un componente aislado.
* Pruebas de integración con Jest complementado con React Testing Library => para probar la integración de varios componentes. Por ejemplo: interacción entre un componente y el context api.
* pruebas E2E (end-to-end) con Cypress => para probar un flujo completo de usuario. Por ejemplo: añadir un producto en un carrito, iniciar sesión, registrarse,...

## Entrega de proyecto: 

1. Instalación: prerequisitos,...
2. Manual de usuario en formato video y en formato texto
3. Enlace a prototipado Figma en alta fidelidad
4. Documentación técnica: 
   1. Coger el apartado de arquitectura del anteproyecto, y documentar el uso de cada una de las librerías/tecnologías usadas en el proyecto (Ejemplo: se ha usado Redux Toolkit para gestionar el contexto de autenticación, de carrito y de la apertura y cierre de las modales, se ha usado React Query para el fetching data, Styled Components para botones reusables,...)
   2. Escalabilidad / reusabilidad: aquí explicar si se ha implementado algún patrón tal que permita escalar / reusar fácilmente el sistema, por ejemplo, tengo un custom hook para el fetching data que permite fácilmente añadir un nuevo componente que haga uso del mismo, tengo un botón reusable con diferentes variantes que permite fácilmente pintar botones en nuevas vistas customizando tanto el aspecto físico: colores, como la lógica, el handler de los botones; he usado variables de entorno en los endpoints, de cara a que si mañana cambia dominio de backend el cambio en el código es en un único fichero; he creado un componente para pintar rápidamente el label + input de los forms, que permita customizar tanto el estilo como la lógica,...
   3. Arquitectura de ficheros: explicar cómo se ha organizado el proyecto
   4. Y luego mencionar aquellas funcionalidades que veáis necesario explicar como se ha llevado a cabo desde el aspecto técnico, por ejemplo:
      * Centralización de los endpoints  
      * Niveles de persistencia implementados: por ejemplo, el carrito tiene tres niveles de persistencia: contexto, localStorage y backend, el token de usuario también, el fetching data solo es a nivel de base de datos para estar siempre actualizados  
      * Fetching data: tanto las vistas dinámicas como las vistas CRUD necesarias para el mantenimiento de las dinámicas, van siempre a base de datos para obtener la información, para filtrarla, para editarla,... para estar siempre actualizados  
      * Actualización en tiempo real de la base de datos: si se ha hecho uso de websockets o alguna otra tecnología como listeners, pero creo que en base de datos relacionales no hay ese mecanismo, aunque quizás haya algo parecido  
      * Autenticación: cómo se ha llevado la autenticación, ejemplo creación de un JWT (JSON Web Token) y su gestión luego desde frontend almacenándolo o en localstorage si estoy con react o en cookies si estoy con next,...
      * Gestión de imágenes: cómo gestionáis las imágenes, si usáis un cloud para ello o las almacenáis directamente en la base de datos
5. Bitácora del proyecto: aquí se ha de documentar el proceso, no el resultado, todas las incidencias que se han ido encontrando, cómo se han solucionado, o si no se han solucionado, cómo se ha quedado la cosa; así como también hay que documentar cómo se ha llevado a cabo la planificación y seguimiento del proyecto, si se ha hecho uso de algún aplicativo para la gestión de proyectos como Jira con su metodología ágil, y si se han ido cumpliendo los plazos preplanificados.
6. Mejoras / propuestas en una nueva versión a futuro: dejarlo abierto a nuevas funcionalidades.
7. Bibliografía: enlaces a documentación oficial de las tecnologías usadas

## Exposiciones: 

- Tiempo máximo de 10 minutos para la misma.

