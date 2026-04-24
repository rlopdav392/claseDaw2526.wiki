# DISEÑO

#### Requerimientos
- Prototipado de fidelidad alta.  
- Al menos un **90% de semejanza** entre el prototipo y la maquetación final en CSS.  
- Diseño CSS **100% responsive**.  

**Se valorará positivamente el nivel de elaboración y coherencia del diseño trabajado (jerarquía visual, consistencia, componentes)**  

Todo el diseño de las vista ha de girar en BUENA EXPERIENCIA DE USUARIO, para ello, 
- Ha de existir total consistencia entre las vistas, han de ser accesibles y usables, para ello, 
- cada uno de los átomos que conforman las vistas han de estar elegidos minuciosamente, y con átomos me refiero a:
* los colores elegidos, el primario y su paleta , el secundario y su paleta si es que hay secundario, el color acento, los grises y su paleta, se puede hablar también de la psicología del color,  si hay varias colores, del método usado para su elección (rueda de colores: complementario, análogo, ..)
* la fuente tipográfica, si se ha usado, una o varias (pairing entre fuentes tipográficas),y si es sin serifa o con serifa,
* Los elementos usados para la representación de la información: tablas/listas, cards, rejillas, container o secciones, gráficos, menus laterales/superiores y/o hamburguesa y/o breadcrumb para la navegación, elementos de interacción/acción como puede ser botones, dropdown, checkbox, input
* la disposición de esos elementos en la vistas atendiendo a la jerarquía visual (tamaño, espaciado, color, sombra, tipografía, forma (redondeado/cuadrado).   

Es decir como se ha ido desde lo más sutil como es la definición de los átomos más simples como es el color, la tipografía, a luego más complejos como las moléculas de representación de información (cards, buttons,..) hasta el diseño de todo el ecosistema, donde se refleja ya toda la disposición de esas moléculas en las vistas atendiendo a un único fin, que es **UNA BUENA EXPERIENCIA DE USUARIO**


# DESARROLLO (frontend + backend) 

#### Requerimientos

El alumnado deberá desarrollar una aplicación web completa basada en un modelo de negocio elegido, garantizando que dicha aplicación cubra **todo el ciclo de vida funcional** del modelo de negocio seleccionado.Para ello, ha de hacer uso de vistas estáticas, dinámicas, cruds, roles/autenticación.

**Se valorará positivamente la complejidad del modelo implementado.**

#### Cobertura del modelo de negocio
La aplicación deberá ser coherente y consistente con el modelo de negocio planteado, incluyendo todos los procesos necesarios para su correcto funcionamiento.

- Se ha de representar el **flujo completo de operaciones** del sistema.
- Si no se cubre el ciclo de vida completo, el proyecto se considerará incompleto.

#### Sistema de autenticación y roles
La aplicación deberá implementar un sistema de autenticación con, al menos, los siguientes roles:

- Usuario Administrador
- Usuario Registrado
- Usuario Anónimo

#### Cada rol deberá disponer de permisos diferenciados y acceso a funcionalidades específicas. Vistas y funcionalidades por rol
- Usuario Administrador
Gestión completa de usuarios (CRUD: crear, leer, actualizar, eliminar).
Control general del sistema acorde al modelo de negocio.

- Usuario Registrado
Acceso a vista de perfil.
Consulta de históricos (pedidos, reservas, acciones, etc.).
Interacción activa con el sistema (según modelo de negocio).

- Usuario Anónimo / Registrado
Acceso a vistas públicas dinámicas.

#### Formularios e interacción con el usuario
La aplicación deberá incluir formularios que permitan la interacción completa con el sistema, garantizando la entrada y gestión de datos.
Se exige como mínimo:
- Formulario de registro de usuario
- Formulario de inicio de sesión (login)
- Formulario de edición de perfil
- Formularios asociados a las operaciones del modelo de negocio: creación y edición de entidades (productos, libros, pedidos, etc.), procesos propios del sistema (reservas, compras, solicitudes, etc.)

#### Autenticación y gestión de sesiones
El sistema deberá implementar un mecanismo de autenticación funcional que incluya:
- Inicio de sesión (login).
- Cierre de sesión (logout).
- Persistencia de sesión mediante token, cookies, localStorage o mecanismo equivalente.
- Control de acceso basado en roles:
  . Protección de rutas y vistas.
  . Validación en backend del token para autenticar al usuario, autorización según rol y verificación en cada operación sobre datos (identidad, permisos y rechazo de accesos no autorizados).

#### Ciclo de vida completo del sistema
El proyecto deberá reflejar de forma clara el ciclo de vida completo del modelo de negocio, incluyendo todas sus fases principales.
Ejemplo: Sistema de gestión de biblioteca. Un sistema correcto debería contemplar:
- Administrador: Alta y gestión de usuarios.
- Empleado (rol intermedio opcional): Gestión de libros, Gestión de reservas.
- Cliente (usuario registrado): Registro en el sistema, Reserva de libros, Consulta de histórico.
- Sistema: Control de fechas de devolución, Gestión de sanciones en caso de retraso.
- Usuarios (anónimos y registrados): Consulta de catálogo de libros, Navegación paginada, Vista detallada de cada libro.

#### Criterio de evaluación clave
Se evaluará especialmente:
- La integridad del flujo del negocio.
- La conexión entre roles, acciones y datos.
- La capacidad del sistema para representar un caso real completo.

#### Ejemplo de incumplimiento:
- Si el sistema permite registrar usuarios y mostrar libros, pero no contempla reservas, devoluciones o sanciones, no se considerará válido.



# DESPLIEGUE 
Ha de estar desplegado en producción haciendo uso de lo dado en clase.

---

# DOCUMENTACIÓN 

#### Anteproyecto
- Autor  
- Título  
- Temática  
- Objetivos  
- Arquitectura  
- Esquema E/R  

#### Documentación final
- Instalación  
- Vídeo-manual  
- Enlace a prototipado de alta fidelidad  
- Enlace URL de la aplicación  
- Documentación técnica (profundizar en arquitectura del anteproyecto)  
- Bitácora  
- Mejoras  
- Bibliografía  


# EXPOSICIÓN

Se ha de presentar el ciclo de vida del proyecto en orden  
Se ha de preparar la presentación en el soporte que veas adecuado: Prezi, Canva, etc.


#### Contenido de la exposición

- Contextualización del mismo: de donde surge la idea, responde a alguna necesidad,..
- Título, temática, descripción
- Arquitectura del mismo: que tecnologías se han usado para desarrollarlo.
- Prototipado/Diseño. enseñar las vistas principales, explicando los colores elegidos, el primario y su paleta , el secundario y su paleta si es que hay secundario, el color acento, los grises y su paleta, se puede hablar también de la psicología del color,  la fuente tipográfica (si se ha usado, una o varias (pairing entre fuentes tipográficas), y si es sin serifa o con serifa y porque), la disposición de los elementos en la home y defendiendo que existe una total consistencia, accesibildad y usabilidad en el diseño de todas vuestras vistas lo que repercute en una buena experiencia de usuario.
- Aplicación en producción: enseñar en producción y no en localhost, al menos el flujo de usuario correspondiente al grueso de vuestro modelo de negocio, por ejemplo, una biblioteca, habría que enseñar todo el flujo correspondiente a la reserva de un libro desde el rol cliente, luego la gestión desde el rol empleado y luego la gestión de usuarios desde el rol admin. Mostrar el responsive por lo menos de la vista principal.
- Difultades encontradas: Hablar de como se ha llevado a cabo el proceso de la aplicación, esto es, de dificultades que habéis encontrado y como las habéis solventado.
- Buenas prácticas de programación / librerías a reseñar: Citar alguna parte de vuestro código que os parece de relevancia, por ejemplo, porque haceis uso de alguna librería de gran complejidad, o porque habéis desarrollado un código bastante reusable y escalable, por ejemplo, para el fetching data en vez de llamarlo desde cada página que lo usa, habéis creado un custom hook para el fetching data, por ejemplo, para la gestión de errores, habéis creado un componente reusable que permite pintar siempre debajo de cada input del formulario los errores de validación, por ejemplo los endpoints, los habéis centralizado, de tal forma, que si el día de mañana cambie el dominio solo hay que tocar las variables de entorno.
- Versiones futuras: qué funcionalidades proponéis en una versión futura.
- Preguntas