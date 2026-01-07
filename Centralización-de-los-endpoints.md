# Arquitectura: React + Laravel

Hay dos tipos de variable de entorno que podemos usar:

## Variables de entorno que se resuelven en tiempo de compilación
- Definición: Se definen como VITE_* en .env o como --build-arg en Docker. Ejemplo: VITE_API_BASE_URL=https://localhost:7044
- Lectura: Se leen como import.meta.env.VITE_API_BASE_URL

El valor queda fijo en el bundle, por lo que cambiarlo requiere rebuild.

## Variables de entorno que se resuelven en runtime 
- Definición: Se definen en un fichero como public/config.js y/o sobrescribiendo el contenido con un script de entrada (docker-entrypoint.sh).
```js
window._env_ = {
  API_BASE_URL: "http://localhost:7044"
}
```
-Lectura: Se leen con window._env_.API_BASE_URL. Ejemplo:API_BASE_URL = window._env_.API_BASE_URL

Permiten usar el mismo bundle para local y producción, solo cambiando la variable del contenedor, por lo que no se requiere un rebuild si su valor cambia.

# Centralización de los endpoint haciendo uso de variables de entorno que se resuelven en runtime
## fichero public/config.js: valor por defecto (localhost) para desarrollo.
```js
window._env_ = {
  API_BASE_URL: "http://localhost:7044" // valor por defecto
}
```

## fichero src/config.js

```js
export const API_BASE_URL = window._env_.API_BASE_URL
export const LOGIN = `${API_BASE_URL}/api/Auth/login`
```

## docker-entrypoint.sh: Reemplaza la URL por la real usando la variable de entorno del contenedor (VITE_API_BASE_URL).
```sh
#!/bin/sh
if [ -n "$VITE_API_BASE_URL" ]; then
  sed -i "s|http://localhost:7044|$VITE_API_BASE_URL|g" /usr/share/nginx/html/config.js
fi
exec "$@"
```
## Arranque en producción  del docker frontend
- docker run -e VITE_API_BASE_URL=https://splitzy-back -p 5173:80 frontend-app

- Este comando le paso el valor de la variable de entorno ya en producción y ejecuta script docker-entrypoint.sh, que lo que hace es sobreescribir ese valor y como lo hace, pues modifica public/config.js, que es leído en runtime por src/config.js mediante window._env_.API_BASE_URL.

## Arranque en desarrollo
npm run dev => Lee el valor por defecto de la variable de entorno: API_BASE_URL: "http://localhost:7044"

# Arquitectura Next
```js
getBaseUrl 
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

Arranque docker definiendo variable de entorno vercel
docker run \
  -e NODE_ENV=production \
  -e NEXT_PUBLIC_VERCEL_URL=mi-backend-prod.com \
  -p 3000:3000 \
  next-app

```