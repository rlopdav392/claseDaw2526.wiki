# Validación token en las rutas protegidas
A la hora de proteger las rutas, no vale, con leer que en localtorage existe un token: Un atacante podría introducir manualmente cualquier valor en localStorage y, si la aplicación solo comprueba su existencia, la ruta quedaría “abierta” en el frontend aunque el usuario no estuviera autenticado de verdad.
Entonces opciones:
* *** Opción 1: leer el token y validarlo en backend**
En la ruta protegida hay que leer el token de localstorage y a continuación ir a backend y validarlo allí en backend, que quiere decir validar un token en backend? pues que el token tenga una estructura válida, que tiene una firma válida, y que no haya caducado.

* *** Opción 2: usar un estado global con Context API**

En lugar de consultar directamente localStorage en cada ruta protegida, puede usarse un estado global compartido mediante Context API.

Cuando el usuario hace login, logout o se recarga la página, la aplicación puede comprobar el token en backend y, con el resultado, actualizar un estado global con información como:

isAuthenticated
user
role

Después, las rutas protegidas consultan ese estado global para decidir si deben mostrar la vista o redirigir al login.

Aquí os paso un ejemplo con la implementación de la opción 2:

* [Rutas protegidas](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/utils/ProtectedRoutes.jsx)
* [Contexto autenticación](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/context_providers/AuthProvider.jsx)

# Login y su contexto de autenticación
Cuando un usuario inicia sesión, el backend debe devolver la información necesaria para identificarlo y mantener su sesión.

Esa respuesta puede incluir:

un token de autenticación,
y datos del usuario, como por ejemplo:
nombre,
email,
rol.

En algunos casos, parte de esa información puede ir codificada dentro del propio token, como ocurre con los JWT.

¿Cómo se gestiona esto desde el frontend?

El frontend necesita mantener esa información para saber:

si el usuario está autenticado,
quién es,
y qué permisos o rol tiene.

Si se está trabajando con tokens almacenados en cliente, una posibilidad es guardarlos en localStorage para que la sesión persista tras un refresco de página. Sin embargo, localStorage no debe considerarse una fuente segura de verdad, sino solo un mecanismo de persistencia.

Por eso, es aconsejable acompañar ese almacenamiento con un Contexto de Autenticación mediante Context API.

¿Qué se guarda en el contexto?

El contexto puede mantener en estados globales información como:

token
user
role
isAuthenticated
isLoading

Además, puede centralizar métodos relacionados con la autenticación, por ejemplo:

login
logout
validateToken
refreshAuth
¿Qué ventajas tiene usar un contexto?
1. Centralización de la lógica de autenticación

Toda la lógica relacionada con el acceso del usuario queda reunida en un único lugar, en vez de repartirla entre múltiples componentes.

2. Acceso sencillo al estado del usuario

Cualquier componente del árbol puede consultar fácilmente si el usuario está autenticado, quién es y qué rol tiene.

3. Mejor organización del código

Las rutas protegidas, menús, cabeceras o paneles privados pueden reutilizar el mismo estado global sin duplicar lógica.

4. Menor dependencia directa de localStorage

Los componentes no tienen que estar leyendo continuamente localStorage, sino que trabajan con un estado React ya preparado para renderizar la interfaz.

Entonces, la idea, cuando el usuario se logee, guardar la información del mismo en un contexto, pero también en localstorage, porque en ambos sitios? localstorage nos da persistencia frente a refrescos y el estado global nos da, lo que ya hemos dicho, acceso directo al estado del usuario, centralización de código y evitar leer localstorage en cada componente.

Aquí un ejemplo: 
* [login](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/Pages/Login.jsx)
* [Contexto autenticación](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/context_providers/AuthProvider.jsx)