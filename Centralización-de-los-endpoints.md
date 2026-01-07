# 1. Función para obtener el dominio (la base de la url)
- Variable de entorno Vite-React: VITE_API_BASE_URL
- Variable de entorno Next: NEXT_PUBLIC_VERCEL_URL
```js
export const getBaseUrl = () => {
  const environment = process.env.NODE_ENV;

  const baseUrl =
    environment === "development"
      ? "http://localhost:7044"          
      : process.env.VITE_API_BASE_URL;   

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

# 3. Definir variable de entorno en docker en buildtime

