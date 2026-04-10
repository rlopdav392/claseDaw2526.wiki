#  UN EJEMPLO:
No es recomendable hacer las peticiones escribiendo directamente la URL completa en cada componente:

```js
 try {
            const response = await fetch("http://localhost:8000/api/users");
            const data = await response.json();
            console.log(data);
            setUsers(data);
        } catch (error) {
            console.error("Error al cargar los usuarios:", error);
        }
```

¿Por qué no es recomendable?

Porque esa URL depende del entorno en el que se ejecuta la aplicación.

En desarrollo, por ejemplo, puede ser:

http://localhost:8000/api

Pero en producción podría ser:

https://midominio.com/api

Si esa URL está escrita manualmente en muchos componentes, cuando llegue el momento de desplegar la aplicación habrá que ir cambiando una por una todas las llamadas. Eso hace el código más frágil, más difícil de mantener y más propenso a errores.

La parte variable de la URL, es decir, el dominio base de la API, debe guardarse en una variable de entorno.

Las variables de entorno se utilizan precisamente para almacenar valores que cambian según el entorno.

Ejemplo
* Variable de entorno en desarrollo: VITE_API_URL=http://localhost:8000/api
* Variable de entorno en producción: VITE_API_URL=https://midominio.com/api

Entonces en el código en lugar de hardcodear la URL completa, construimos el endpoint dinámicamente:

```js
const API_URL = import.meta.env.VITE_API_URL;

try {
  const response = await fetch(`${API_URL}/users`);
  const data = await response.json();
  console.log(data);
  setUsers(data);
} catch (error) {
  console.error("Error al cargar los usuarios:", error);
}
```
Aquí un ejemplo donde centralizo la base URL:
* [fichero variables de entorno desarrollo](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/.env.development)
* [fichero variables de entorno producción](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/.env.production)
* [Montaje de las rutas de forma dinámica, sin harcodear](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/config.js)
* [llamando a un endpoint, que se ha armado su dominio a través de variables de entorno](https://github.com/rlopdav392/claseDaw2526/blob/main/REACT/Soless-main/Front-End-vFinal/src/components/AdminUsersList.jsx)

# A TENER EN CUENTA:
- Ficheros variables de entorno: .env.development (desarrollo: npm run dev), .env.production (producción: npm run build / start)
    - Los siguientes ficheros de entorno son comiteados, así que no incluir información sensible:
       - .env (para cualquier entorno), .env.development (desarrollo: npm run dev), .env.production (producción: npm run build / start)
    - Los siguientes ficheros de entorno no son commiteados, así que si se puede incluir información sensible:
       - .env.local
- Nombre variables de entorno: VITE: prefijo VITE_, y en NEXT: prefijo NEXT_PUBLIC_
- Lectura variables de entorno: VITE: import.meta.env.VITE_ENDPOINT_URL y NEXT: process.env.NEXT_PUBLIC_ENDPOINT_URL

# EJEMPLO CONCRETO EN VITE FICHERO endpoints.js: 

```js
.env.development
VITE_ENDPOINT_URL="http://localhost:3000"

.env.production
VITE_ENDPOINT_URL="https://api.mitienda.com"

export const API_BASE_URL = import.meta.env.VITE_API_URL;

export const ENDPOINTS = {
  auth: {
    login: `${API_BASE_URL}/api/auth/login`,
    register: `${API_BASE_URL}/api/auth/register`,
    refresh: `${API_BASE_URL}/api/auth/refresh`,
    logout: `${API_BASE_URL}/api/auth/logout`,
  },

  products: {
    base: `${API_BASE_URL}/api/products`,         // GET all, POST create
    byId: (id) => `${API_BASE_URL}/api/products/${id}`, // GET one, PUT update, DELETE
  },
};

```

# ARQUITECTURA PROPUESTA PARA NEXT:

- endpoints.ts → APIs externas.
- paths.ts → rutas internas de tu aplicación (redirects, links, navegación, páginas de Next.js)

# EJEMPLO CONCRETO EN NEXT FICHERO paths.ts:

```js
export const homePath = () => "/";

export const pricingPath = () => "/pricing";

export const signUpPath = () => "/sign-up";
export const signInPath = () => "/sign-in";

export const passwordForgotPath = () => "/password-forgot";
export const passwordResetPath = () => "/password-reset";
```

# EJEMPLO CONCRETO EN NEXT FICHERO endpoints.ts: 

```js
.env.development
NEXT_PUBLIC_ENDPOINT_URL="http://localhost:3000"

.env.production
NEXT_PUBLIC_ENDPOINT_URL="https://api.mitienda.com"


export const API_BASE_URL = process.env.NEXT_PUBLIC_ENDPOINT_URL;

export const ENDPOINTS = {
  auth: {
    login: `${API_BASE_URL}/api/auth/login`,
    register: `${API_BASE_URL}/api/auth/register`,
    refresh: `${API_BASE_URL}/api/auth/refresh`,
    logout: `${API_BASE_URL}/api/auth/logout`,
  },

  products: {
    base: `${API_BASE_URL}/api/products`,          // GET all, POST create
    byId: (id) => `${API_BASE_URL}/api/products/${id}`, // GET one, PUT update, DELETE
  },
};
```




