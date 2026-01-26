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




