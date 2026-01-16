

# 1. Función para obtener el dominio (la base de la url) 

## 1.1 En VITE: recomendado definirlo en build-time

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

## 1.2 EN NEXT: se puede definir en runtime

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

# 3. docker: Definición de la variable de entorno en build-time para VITE
- La URL de producción del backend se inyecta durante la construcción de la imagen Docker, esto es, en fase build-time.

```sh
**Dockerfile**

ARG VITE_API_BASE_URL
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL

RUN npm run build
```
```sh
**docker-compose.yml**

build:
  context: .
  args:
    VITE_API_BASE_URL: https://api.miapp.com
```

# 4. docker: Definición de la variable de entorno en runtime para NEXT
```sh
 **yaml**
  environment:
      NEXT_PUBLIC_API_BASE_URL: https://api.miapp.com
```

