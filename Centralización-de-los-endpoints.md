# Arquitectura: React + Laravel
- .env.production: VITE_API_BASE_URL=https://mi-backend-prod.com
- .env.local: VITE_API_BASE_URL=http://localhost:7044

```js

export const getBaseUrl = () => {
  const environment = process.env.NODE_ENV;

  const baseUrl =
    environment === "development"
      ? "http://localhost:3000"
      : `https://${process.env.NEXT_PUBLIC_VERCEL_URL}`;

  return baseUrl;
};

ENDPOINTS = {
  LOGIN: `${API_BASE_URL}/api/Auth/login`,
  REGISTER: `${API_BASE_URL}/api/Auth/register`,
  PRODUCTS: `${API_BASE_URL}/api/products`,
};
```
- Inyecto variable de entorno en docker build time
   ARG VITE_API_BASE_URL
   RUN VITE_API_BASE_URL=$VITE_API_BASE_URL npm run build
- Inyecto variable de entorno en docker produccion
    docker build --build-arg VITE_API_BASE_URL=https://mi-backend-prod.com -t frontend-app .
   docker run -p 5173:80 frontend-app

# Arquitectura Next

- Inyecto variable de entorno en docker build time / produccion 
docker run \
  -e NODE_ENV=production \
  -e NEXT_PUBLIC_VERCEL_URL=mi-backend-prod.com \
  -p 3000:3000 \
  next-app

