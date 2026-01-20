

# 1. Función para obtener el dominio (la base de la url) 

## 1.1 En VITE: 

```js
export const getBaseUrl = () => {
  const environment = import.meta.env.MODE;

  const baseUrl =
    environment === "development"
      ? "http://localhost:7044"
      : import.meta.env.VITE_API_BASE_URL;

  return baseUrl;
};
```

## 1.2 EN NEXT: 

```js
export const getBaseUrl = () => {
  const environment = process.env.NODE_ENV;

  const baseUrl =
    environment === "development"
      ? "http://localhost:7044"
      : process.env.NEXT_PUBLIC_API_BASE_URL;

  return baseUrl;
};
```

# 2. Endpoint centralizados
```js
const API_BASE_URL = getBaseUrl();
ENDPOINTS = {
  LOGIN: `${API_BASE_URL}/api/Auth/login`,
  REGISTER: `${API_BASE_URL}/api/Auth/register`,
  PRODUCTS: `${API_BASE_URL}/api/products`,
};
```

# 3. Dándole valor a las variables de entorno (NEXT_PUBLIC_API_BASE_URL o API_BASE_URL)

- Pues se puede dar valor desde un .env que creeis en vuestro frontend, o sino desde el docker-compose.yml, lo suyo desde el docker, en la capa más externa.


