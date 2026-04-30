**1. DESPLIEGUE:**

si  desplegáis frontend en  Vercel , teniendo backend en  AWS , para  solucionar el conflicto entre frontend en https y backend en http, una solución es usar vercel como proxy mediante rewrites, para ello, os paso el json que tendríais que poner en la  raíz de vuestro proyecto frontend:

vercel.json:

{
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "http://13.60.43.206/api/:path*"
    }
  ]
}

Y habría que definir la siguiente variable de entorno en vercel:

VITE_API_BASE_URL=/api

**2. COMUNICACIÓN ENTRE BACKEND Y FRONTEND**

Importante, podéis usar el lenguaje que queráis para implementarlos, pero lo que sí es necesario, que estén desplegados en diferentes servicios, de tal forma que backend proporcione endpoints para ser consumidos por vuestro frontend.

Sigo..., entonces a la hora de que el frontend consuma esos endpoints, es necesario que hagáis uso de variables de entorno, mirad, os paso el ejemplo del TFG de Javier:

* [Define las variables de entorno](https://github.com/jponper533/TFG/blob/main/frontend/.env.development)
* [Define todos los endpoints de backend en un único fichero, haciendo uso de esas variables de entorno](https://github.com/jponper533/TFG/blob/main/frontend/endpoints.js)
* [y luego pues lo consumo en las páginas dinámicas que hacen fetching data](https://github.com/jponper533/TFG/blob/main/frontend/src/pages/home.jsx)


**3. FETCHING DATA:**

Acordaos de la seguridad a implementar en el fetching data, quiero decir, hay dos tipos de fetching data:

* Tipo 1: sin token, pido datos a backend que no requieren de pasarle el token, en el caso de javier, listado de noticias, son accesibles para cualquier usuario autenticado, entonces el fetching data es muy sencillo (no hay que especificar nada en el header de la petición)
[Ejemplo](https://github.com/jponper533/TFG/blob/main/frontend/src/pages/home.jsx)

* Tipo 2: con token de autenticación, pido datos a backend que requieren de autenticación, por ejemplo, para acceder al perfil de usuario del usuario Luis, solo podrá acceder Luis, y esto se lo indicamos en el fetching data, adjuntándole el token de Luis en el header de la petición:
[ejemplo](https://github.com/jponper533/TFG/blob/main/frontend/src/pages/perfilUsuario.jsx)

**4. RUTAS PROTEGIDAS:**

Muy importante, la validación de las rutas protegidas, cada vez que se vaya a acceder a una ruta protegida, hay que validar ese token en backend

[ejemplo](https://github.com/jponper533/TFG/blob/main/frontend/src/components/rutaProtegida.jsx)

La protección real siempre debe estar en backend. El componente rutaProtegida del frontend solo controla la navegación/interfaz.

**5. FECHA DE ENTREGA - REQUERIMIENTO MÍNIMOS - SUBIDA DE NOTA**

Como ya os ha avisado Josemi, se ha adelantado una semana el proyecto, lo he dejado actualizado en el github tanto la fecha de presentación como la fecha de entrega de documentación.

[github - fechas actualizadas](https://github.com/rlopdav392/claseDaw2526#fechas-a-tener-en-cuenta)

Con esto, aquellos, que todavía os queden bastantes cosillas, os aconsejo lo siguiente:

No os pongáis a implementar funcionalidades avanzadas que no se pidan, ir primero a los requerimiento mínimos, que son:

Que funcione todo el ciclo de vida de vuestro modelo de negocio, como por ejemplo, el ejemplo de la librería, que ya os puse en el anterior email, esto es:

    * Parte backend-frontend: Que desde los tres roles: admin, empleado y cliente se pueda llevar a cabo todo el ciclo de vida correspondiente a la gestión de libros y usuarios, con la seguridad que se pide.
    * Parte diseño: Todas las vistas en figma y en CSS, y  maquetación CSS 100% responsive y con buena experiencia de usuario.
    * Parte despliegue: desplegado correctamente
    * Parte documentación: toda la documentación subida
    * Parte exposición: exposición preparada, ajustándose a los tiempos, a los 10 minutos que se pide.

Una vez que tengáis todo eso preparado, sobre todo, me refiero, a los que estáis empezando ahora, centraros en eso, teniendo en cuenta, que quedan 3 semanas nada más. 

Pues una vez que ya tenéis los requerimientos mínimos, pues podéis ir a por la subida nota, dotándole a vuestro proyecto de más complejidad, tanto desde la parte diseño como desde la parte desarrollo, un ejemplo de lo mismo:

    * parte diseño: por ejemplo, que haya componentes maquetados en CSS  de gran complejidad (paneles laterales, menús hamburguesa, tablas, listas, acordeones, carruseles avanzados, modales con estilo avanzado,dashboard complejos con gráficos, animaciones complejas, cards interactivas, ..)

    * parte desarrollo: inicio de sesión con Google, chats/foros con WebSockets o suscripciones de Supabase, uso de IA, recuperación de contraseña por email, suscripción con Stripe,...

**6. UX BIEN HECHA** (feedback claro, imágenes accesibles, contraste de colores adecuado)

* UX de fetching data bien hecha, es importante, gestionar bien los tres estados (data, loading, error). de tal forma, que si la conexión va lenta, debería aparecer un "cargando", que si se cae el backend debería aparecer algo como "servicio caído temporalmente".

* UX de formularios bien hecha,  se debe hacer tanto validación desde frontend como desde backend, el feedback al usuario ha de ser legible, quiero decir, si hay un error en el formulario porque el usuario no ha escrito bien el email, debe aparecer algo como "formato email incorrecto", para que el usuario sepa exactamente qué campo es el incorrecto y qué error es el que hay en ese campo, y por supuesto que no aparezca en inglés el mensaje.

* Imágenes accesibles: uso de alta descriptivo

* Contraste de colores: buen contrate entre fondo y frente

* Borrado con confirmación previa

