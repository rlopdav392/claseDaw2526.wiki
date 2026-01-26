# A TENER EN CUENTA:
- Ficheros variables de entorno:  .env.development (desarrollo: npm run dev), .env.production (producción: npm run build / start)
    - Los siguientes ficheros de entorno son comiteados, así que no incluir información sensible:
       - .env (para cualquier entorno), .env.development (desarrollo: npm run dev), .env.production (producción: npm run build / start)
    - Los siguientes ficheros de entorno no son commiteados, así que si se puede incluir información sensible:
       - .env.local
- Nombre variables de entorno: VITE: prefijo VITE_, y en NEXT: prefijo NEXT_PUBLIC_
- Lectura variables de entorno: VITE: import.meta.env.VITE_ENDPOINT_URL y NEXT: process.env.NEXT_PUBLIC_ENDPOINT_URL

Teniendo en cuenta esto, sería de esta forma, la centralización de endpoints para VITE y para NEXT:

# EJEMPLO CONCRETO EN VITE: 

```js
.env.development
VITE_ENDPOINT_URL="http://localhost:3000"

.env.production
VITE_ENDPOINT_URL="https://api.mitienda.com"

```js
export const API_BASE_URL = import.meta.env.VITE_ENDPOINT_URL
ENDPOINTS = {
  LOGIN: `${API_BASE_URL}/api/Auth/login`,
  REGISTER: `${API_BASE_URL}/api/Auth/register`,
  PRODUCTS: `${API_BASE_URL}/api/products`,
};
```

# EJEMPLO CONCRETO EN NEXT: 

```js
.env.development
NEXT_PUBLIC_ENDPOINT_URL="http://localhost:3000"

.env.production
NEXT_PUBLIC_ENDPOINT_URL="https://api.mitienda.com"

```js
export const API_BASE_URL = process.env.NEXT_PUBLIC_ENDPOINT_URL
ENDPOINTS = {
  LOGIN: `${API_BASE_URL}/api/Auth/login`,
  REGISTER: `${API_BASE_URL}/api/Auth/register`,
  PRODUCTS: `${API_BASE_URL}/api/products`,
};
```




