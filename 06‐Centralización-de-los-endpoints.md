# A TENER EN CUENTA:
- Los ficheros donde definir las variables de entorno son .env.local y .env.production, al parecer .env no se usa.
- Los nombres de las variables de entorno son:  en VITE: prefijo VITE_, y en NEXT: prefijo NEXT_PUBLIC_
- En VITE se acceden a través de import.meta.env.VITE_ENDPOINT_URL
- En NEXT se acceden a través de process.env.NEXT_PUBLIC_ENDPOINT_URL

Teniendo en cuenta esto, sería de esta forma, la centralización de endpoints para VITE y para NEXT:

# VITE: 

```js
.env.local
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

# NEXT: 

```js
.env.local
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




