# Tipos de variables de entorno
# Hay dos tipos de variable de entorno que podemos usar:

## Variables de entorno que se resuelven en tiempo de compilación
- Definición: VITE_API_BASE_URL=https://localhost:7044
- Lectura: API_BASE_URL = import.meta.env.VITE_API_BASE_URL

## Variables de entorno que se resuelven en runtime 
- Definición:
window._env_ = {
  API_BASE_URL: "http://localhost:7044"
}

-Lectura:
API_BASE_URL = window._env_.API_BASE_URL


# Centralización de los endpoint haciendo uso de variables de entorno que se resuelven en runtime
## fichero public/config.js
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

## docker-entrypoint.sh
```sh
#!/bin/sh
if [ -n "$VITE_API_BASE_URL" ]; then
  sed -i "s|http://localhost:7044|$VITE_API_BASE_URL|g" /usr/share/nginx/html/config.js
fi
exec "$@"
```
## Arranque del docker frontend
docker run -e VITE_API_BASE_URL=https://splitzy-back -p 5173:80 frontend-app
