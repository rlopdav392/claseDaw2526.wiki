-  Las variables de entorno se definirán en build-time y no en run-time, por simplicidad.

# 1. Función para obtener el dominio (la base de la url)
- Variable de entorno Vite-React: VITE_API_BASE_URL
- Variable de entorno Next: NEXT_PUBLIC_VERCEL_URL
```js
export const getBaseUrl = () => {
  const environment = process.env.NODE_ENV;

  const baseUrl =
    environment === "development"
      ? "http://localhost:7044"          
      : process.env.VITE_API_BASE_URL;  // Producción, definida en build-time 

  return baseUrl;
};
```
# 2. Endpoint centralizados
```js
ENDPOINTS = {
  LOGIN: `${API_BASE_URL}/api/Auth/login`,
  REGISTER: `${API_BASE_URL}/api/Auth/register`,
  PRODUCTS: `${API_BASE_URL}/api/products`,
};
```

# 3. Docker build-time
- La URL de producción del backend se inyecta durante la construcción de la imagen Docker, esto es, en fase build-time.

```sh
ARG VITE_API_BASE_URL


RUN VITE_API_BASE_URL=$VITE_API_BASE_URL npm run build

docker build \
  --build-arg VITE_API_BASE_URL=https://mi-backend-prod.com \
  -t frontend-app .
```

# 4. Docker run-time
- Aqui ya no hace falta definir la variable de entorno, ya que se hace en build-time
```sh
docker run -p 5173:80 frontend-app
```

