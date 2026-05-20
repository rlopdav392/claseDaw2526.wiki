# Requisitos

## Criterios generales - requisitos mínimos:

1. **Autenticación y roles:**  
   - Debe existir un sistema de login y registro de usuarios
   - Importante hacer validación de formularios.
   - Diferentes roles (por ejemplo: Admin, Usuario, Cliente, Empleado) con vistas y funcionalidades restringidas según rol.

2. **Vistas estáticas:**  
   - Páginas con información fija que no dependa de la base de datos.
   - Ejemplos: página de inicio, contacto, información legal, política de privacidad.

3. **Vistas dinámicas:**  
   - Páginas que muestren información proveniente del backend y que contenga diferentes filtrados y paginación si es el caso.
   - Ejemplos: listados de productos, reservas, citas, proyectos, tareas, historiales de clientes.

4. **Vistas CRUD (CRUD = Crear, Leer, Actualizar y Eliminar registros):**  
   - Se debe permitir el mantenimiento de los datos mostrados en las vistas dinámicas.
   - Ejemplos: gestión de usuarios, productos, reservas, clientes, cursos, proyectos.


##  Ejemplos de proyectos que cumplen esos requisitos mínimos:

1. **Páginas de gestión para un negocio específico:**  
   - Aplicaciones diseñadas para un sector concreto, que incluyen roles, vistas dinámicas y CRUD:
   - Ejemplo: gestión de un hospital o clínica, de una escuela o universidad, de una biblioteca, de un gimnasio,..**

2. **Páginas de gestión general que pueden adaptarse a distintos ámbitos:**  
   - Gestión de proyectos tipo Jira
   - Gestión de inventario/almacén 
   - Gestión CRM (Customer Relationship Management)

3. **E-commerce**

4. **Plataforma de videojuegos**
    - Videojuego
    - perfil de usuario que contendrá entre otros, históricos de partidas jugadas.
    - crud de admin donde gestionará tanto los users como toda la parametrización del juego.


##  Criterios particulares a nivel de cada módulo:

1. **Diseño de interfaces web: prototipado**  
   Se ha de implementar un prototipo, con que sea en fidelidad alta es suficiente, y con que tenga interacciones entre las diferentes vistas es suficiente.

2. **Diseño de interfaces web: maquetación CSS**  
   Se puede usar tanto CSS, como SASS, como Tailwind con librerías de componentes como shadcn, total libertad.  
   Ha de ser responsive (media querys) y accesible (rem, contraste frente/fondo, alt,..)

3. **Entorno cliente: lógica frontend:**  
   La aplicación ha de estar implementada en alguna tecnología frontend como React, Angular, Vue..., total libertad.

4. **Entorno Servidor:**  
   Se ha de usar lo dado en el módulo de backend con la tecnología que decidáis. (bbdd ha de ser relacional)

6. **Despliegue:**  
   Se ha de usar lo dado en el módulo de despliegue con la tecnología que decidáis.


# Anteproyecto

Su elaboración ha de ser en GitHub.

  1. Autor del proyecto
  2. Título y temática
  3. Objetivos/descripción
  4. Funcionalidades: aquí ya hay que hacer un análisis previo donde de alguna forma se vea que cubre los requisitos mínimos (roles permitidos con sus vistas, especificando vistas estáticas, dinámicas y vistas CRUD de mantenimiento)
  5. Arquitectura / tecnología usada en frontend, backend y despliegue:
     - Ejemplo: pues en frontend usaré Next, TypeScript, Tailwind, shadcn, Lucide, en backend Node.js y base de datos usaré PostgreSQL desde Supabase y Prisma como ORM, y para despliegue usaré un solo Docker, ya que estoy usando Next.
     - Este apartado irá actualizándose durante todo el ciclo de vida del proyecto, metiendo todas las librerías y tecnologías que se vayan usando (ejemplo: Redux Toolkit, React Query, Toast,...)
  6. Esquema entidad-relación de la base de datos, puede ir también con una explicación textual tanto de las entidades que allí aparecen como de las relaciones de las mismas.

# Revisión (checkpoint)

Cada 15 días o semanales, vosotros me decís,...

# Documentación del proyecto

Al igual que el anteproyecto, se propone realizarlo en github, haciendo uso de distintas páginas wikipedia, con la idea de dejarlo todo centralizado, tanto código como documentación en un mismo repositorio.

**1. Enlace a url donde esté vuestro vídeo**

**2. Enlace a prototipado Figma en alta fidelidad y enlace a url pública donde está colgada vuestra aplicación**

**3. Documentación técnica - código** **(frontend + backend):**

   **3.1. Librerías usadas:** Coger el apartado de arquitectura del anteproyecto, y documentar el uso de cada una de las librerías/tecnologías usadas en el proyecto (Ejemplo: se ha usado Redux Toolkit para gestionar el contexto de autenticación, de carrito y de la apertura y cierre de las modales, se ha usado React Query para el fetching data, Styled Components para botones reusables,...) **AQUI PODÉIS DIVIDIRLO EN DOS SUBAPARTADOS, TECNOLOGÍAS BACKEND, TECNOLOGÍAS FRONTEND.**

   **3.2. Escalabilidad / reusabilidad (optativo):** aquí explicar si se ha implementado algún patrón tal que permita escalar / reusar fácilmente el sistema, por ejemplo, tengo un custom hook para el fetching data que permite fácilmente añadir un nuevo componente que haga uso del mismo, tengo un botón reusable con diferentes variantes que permite fácilmente pintar botones en nuevas vistas customizando tanto el aspecto físico: colores, como la lógica, el handler de los botones; he usado variables de entorno en los endpoints, de cara a que si mañana cambia dominio de backend el cambio en el código es en un único fichero; he creado un componente para pintar rápidamente el label + input de los forms, que permita customizar tanto el estilo como la lógica,...

   **3.3 Arquitectura de ficheros:** explicar cómo se ha organizado el proyecto **AQUI TAMBIÉN PODÉIS DIVIDIRLO EN DOS SUBAPARTADOS, TECNOLOGÍAS BACKEND, TECNOLOGÍAS FRONTEND.**

   **3.4. Funcionalidades a reseñar:** Y luego mencionar aquellas funcionalidades que veáis necesario explicar como se ha llevado a cabo desde el aspecto técnico, os pongo unos ejemplos, **algunos funcionalidades pueden ser puramente de frontend, otras backend y otras podéis explicar tanto como lo habéis llevado a cabo desde la parte backend como desde la parte frontend**

      * **Centralización de los endpoints (frontend)**
      * **Niveles de persistencia implementados (frontend)**: por ejemplo, el token de usuario si lleva persistencia en localstorage/Sesionstorage
      * **Fetching data (frontend + backend)**: que librería usáis para el fetching data y como la lleváis a cabo (axios con react query, asinc await,...) Si para ese fething data lleváis a cabo actualización en tiempo real, e incluso podéis explicar los distintos tipos de fetching data que tenéis en backend, unos con token bearer y otros sin token bearer
      * **Autenticación (frontend + backend)**: cómo se ha llevado la autenticación, ejemplo creación de un JWT (JSON Web Token) y su gestión luego desde frontend almacenándolo o en localstorage si estoy con react o en cookies si estoy con next,...
      * **Gestión de imágenes (backend)**: cómo gestionáis las imágenes, si usáis un cloud para ello o las almacenáis directamente en la base de datos
      * ...

**4. Bitácora del proyecto:** aquí se ha de documentar el proceso, no el resultado, todas las incidencias que se han ido encontrando, cómo se han solucionado, o si no se han solucionado, cómo se ha quedado la cosa; así como también hay que documentar cómo se ha llevado a cabo la planificación y seguimiento del proyecto, si se ha hecho uso de algún aplicativo para la gestión de proyectos como Jira con su metodología ágil, y si se han ido cumpliendo los plazos preplanificados.

**5. Mejoras / propuestas en una nueva versión a futuro:** dejarlo abierto a nuevas funcionalidades.

**6. Bibliografía:** enlaces a documentación oficial de las tecnologías usadas **(frontend + backend)**
