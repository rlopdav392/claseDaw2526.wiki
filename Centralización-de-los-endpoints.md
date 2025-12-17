# fichero config.ts
export const API_BASE_URL = import.meta.env.VITE_API_BASE_URL

const LOGIN = `${API_BASE_URL}/api/Auth/login`

# fichero .env.development
VITE_API_BASE_URL=https://localhost:7044

# fichero .env.production
VITE_API_BASE_URL=https://splitzy-back