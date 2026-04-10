# Validación token en las rutas protegidas
A la hora de proteger las rutas, no vale, con leer que en localtorage existe un token: Un atacante podría introducir manualmente cualquier valor en localStorage y, si la aplicación solo comprueba su existencia, la ruta quedaría “abierta” en el frontend aunque el usuario no estuviera autenticado de verdad.
Entonces opciones:
*** Opción 1: leer el token y validarlo en backend**
En la ruta protegida hay que leer el token de localstorage y a continuación ir a backend y validarlo allí en backend, que quiere decir validar un token en backend? pues que el token tenga una estructura válida, que tiene una firma válida, y que no haya caducado.

*** Opción 2: usar un estado global con Context API**

En lugar de consultar directamente localStorage en cada ruta protegida, puede usarse un estado global compartido mediante Context API.

Cuando el usuario hace login, logout o se recarga la página, la aplicación puede comprobar el token en backend y, con el resultado, actualizar un estado global con información como:

isAuthenticated
user
role

Después, las rutas protegidas consultan ese estado global para decidir si deben mostrar la vista o redirigir al login.

Aquí os paso un ejemplo con la implementación de la opción 2:

* [Rutas protegidas](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/utils/ProtectedRoutes.jsx)
* [Contexto autenticación](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/context_providers/AuthProvider.jsx)

