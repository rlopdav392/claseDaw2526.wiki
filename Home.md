# Normativa del proyecto

## Requisitos:

* Funcionalidades - La aplicación desarrollada debe incluir los siguientes elementos:
 1. Autenticación y roles:
   * Debe existir un sistema de login y registro de usuarios.
   * Diferentes roles (por ejemplo: Admin, Usuario, Cliente, Empleado) con vistas y funcionalidades restringidas según rol.
 2. Vistas estáticas:
  * Páginas con información fija que no dependa de la base de datos.
  * Ejemplos: página de inicio, contacto, información legal, política de privacidad.
 3. Vistas dinámicas:
  * Páginas que muestren información proveniente del backend.
  * Ejemplos: listados de productos, reservas, citas, proyectos, tareas, historiales de clientes.

 4. Vistas CRUD: (CRUD = Crear, Leer, Actualizar y Eliminar registros.)
  * Se debe permitir el mantenimiento de los datos mostrados en las vistas dinámicas.
  * Ejemplos: gestión de usuarios, productos, reservas, clientes, cursos, proyectos.

* Ejemplos de proyectos que cumplen los criterios
 1. Páginas de gestión para un negocio específico:
   * Aplicaciones diseñadas para un sector concreto, que incluyen roles, vistas dinámicas y CRUD:
   * Ejemplo: gestión de un hospital o clínica, de una escuela o universidad, de una biblioteca, de un gimnasio,..
 2. Páginas de gestión general que pueden adaptarse a distintos ámbitos:
   * Gestión de proyectos tipo Jira
   * Gestión de inventario/almacen
   * Gestión CRM (Customer Relationship Management)
 3. Páginas de ventas - E-commerce

* Tecnologías:
 1. Tema prototipado:se ha de implementar un prototipo,con que sea en fidelidad alta es suficiente, y con que tenga interacciones entre las diferentes vistas es suficiente.
 2. Tema maquetación CSS: se puede usar tanto css, como sass, como tailwind con librerias de componentes como shadcn, total libertad.
 3. Tema lógica frontend: La aplicación ha de estar implementada en alguna tecnología frontend como react, angular, vue,... , total libertad.
 4. Tema lógica backend: tengo que preguntar si es posible usar cualquiera como nodejs de next o hay que usar si o si laravel..
 5. Tema base de datos: se ha de usar una base de datos relacional, por ejemplo postegresql (supabase) con prisma como ORM
 5. Tema despliegue: pues no vale, vercel, ha de ser un docker que vosotros tengáis que configurar.
 

## Anteproyecto:  
 * Su elaboración ha de ser en github, puede ser en una base de datos/repositorio externa como notion y drive y adjuntar el enlace a github
 * Apartados:
  1. Autor del proyecto
  2. Título y temática
  3. Objetivos/descripción
  4. Funcionalidades: Aquí ya ha que hacer un análisis previo donde de alguna forma se vea que cubre los requisitos mínimos (roles permitidos con sus vistas, especificando vistas estáticas, dinámicas y vistas crud de mantenimiento)
  5. Arquitectura / tecnología usada en frontend, backend y despliegue:
     Ejemplo: pues en frontend usaré next, typescript, tailwind, shadcn, lucide, en backend nodejs y base de datos usaré postgresql desde supabase y prisma como orm, y para despliegue usaré un solo docker,ya que estoy usando next.
Este apartado irá actualizándose durante todo el ciclo de vida del proyecto, metiendo todas las librerías y tecnologías que se vayan usando (ejemplo: redux toolkit, react query, toast,...)
  6. Esquema entidad relación de la base de datos, puede ir también con una explicación textual tanto de las entidades que allí aparecen como de las relaciones de las mismas.
 

## Revisión (checkpoint): 
  - Se definirán unas fechas para las revisiones, cada 15 días o semanales, vosotros me decís,...

## Entrega de proyecto: 
  1. Instalación: prerequisitos,...
  2. Manual de usuario en formato video y en formato texto
  3. Enlace a prototipado figma en alta fidelidad
  4. Documentación técnica: 
       4.1  Coger el apartado de arquitectura del anteproyecto, y documentar el uso de cada una de las librerías/tecnologías usadas en el proyecto (Ejemplo: se ha usado redux toolkit para gestionar el contexto de autenticación, de carrito y de la apertura y cierre de las modales, se ha usado react query para el fetching data, styled componentes para botones reusables,...)
      4.2  Escalabilidad / reusabilidad: Aquí explicar si se ha implementando algún patrón tal que permita escalar / reusar fácilmente el sistem, por ejemplo, tengo un custom hook para el fetching data que permite fácilmente, añadir un nuevo componente que hago uso del mismo, tengo un button reusable con diferentes variantes que permite fácilmente pintar botones en nuevas vistas customizando tanto el aspecto físico: colores, como la lógico el handler de los botones, he usado variables de entorno en los endpoitns, de cara a que si mañana cambia dominio de backend el cambio en el código es en un único fichero, he creando un componente para pintar rápidamente el label + input de los forms, que permita customizar tanto el estilo como la lógica,...
      4.3 Arquitectura de ficheros: explicar como se ha organizado el proyecto
      4.4 Y luego explicar aquellas funcionalidades que veáis necesario explicar como se ha llevado a cabo desde el aspecto técnico, por ejemplo:
           > Centralización de los endpoints
           > Niveles de persistencia implementados: por ejemplo, el carrito tiene un nivel de persistencia tanto desde localstorage como desde backend, el token de usuario también, el fetching data solo es a nivel de base de datos para estar siempre actualizados
           > Fetching data: tanto las vistas dinámicas como las vistas crud necesarias para el mantenimiento de las dinámicas, van siempre a base de datos para obtener la información, para filtrarla, para editarla,... para estar siempre actualizados,...
           > Actualización en tiempo real de la base de datos: si se ha hecho uso de websockets o alguna otra tecnología como listeners, pero crea que en base de datos relacionales, pues no se si hay ese mecanismo, pero quizás hay algo parecido,..
           > Autenticación: como se ha llevado la autenticación, con creación de token desde backend y su gestión desde frontend en localstorage y en contexto
           > Gestión de imágenes: cómo gestionáis las imágenes, si usáis un cloud para ello o las almacenáis directamente en la base de datos
  5. Bitacora del proyecto: Aquí se ha de documentar el proceso, no el resultado, todas las incidencias que se han ido encontrado, como se han solucionado, o sino se han solucionado pues como se ha quedado la cosa, así como también hay que documentar como se ha llevado a cabo la planificación y seguimiento del proyecto, si se ha hecho usado de algún aplicativo para la gestión de proyectos como jira con su metodología agil, y si se han ido cumpliendo los plazos preplanificados.
 6. Mejoras / propuestas en una nueva versión a futuro: Dejarlo abierto a nuevas funcionalidades pues como pasa en las películas...
 7. Bibliografía: enlaces a documentación oficial de las tecnologías usadas

## Exposiciones: 
 > Se definirá una fecha para las exposiciones, con un tiempo máximo de 15 minutos para la misma.
