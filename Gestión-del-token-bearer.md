# Petición a backend del token bearer y decodificación con jwtDecode

```jsx 
"use client"

import { LOGIN } from "../config.ts"
import jwtDecode from "jwt-decode"
import { createContext, useContext, useState, useEffect, type ReactNode } from "react"
import { useNavigate } from "react-router-dom"

interface AuthContextType {
  isAuthenticated: boolean
  user: any | null
  login: (email: string, password: string, rememberMe: boolean) => Promise<void>
  logout: () => void
  isLoading: boolean
}

interface DecodedUser {
  email: string
  // añade aquí cualquier otro campo que tengas en tu JWT
  [key: string]: any
}

const AuthContext = createContext<AuthContextType | undefined>(undefined)

export function AuthProvider({ children }: { children: ReactNode }) {
  const [isAuthenticated, setIsAuthenticated] = useState(false)
  const [user, setUser] = useState<DecodedUser | null>(null)
  const [isLoading, setIsLoading] = useState(true)
  const navigate = useNavigate()

  useEffect(() => {
    const token = localStorage.getItem("user") || sessionStorage.getItem("user")
    if (token) {
      try {
        const decodedUser: DecodedUser = jwtDecode(token)
        setUser(decodedUser)
        setIsAuthenticated(true)
      } catch (err) {
        console.log("Token inválido")
        setUser(null)
        setIsAuthenticated(false)
        localStorage.removeItem("user")
        sessionStorage.removeItem("user")
      }
    }
    setIsLoading(false)
  }, [])

  const login = async (email: string, password: string, rememberMe: boolean) => {
    try {
**      const response = await fetch(LOGIN, {**
        **method: "POST",**
        **headers: {**
          **accept: "text/plain",**
          **"Content-Type": "application/json",**
        **},**
        **body: JSON.stringify({ email, password }),**
      **})**

      if (!response.ok) throw new Error("Credenciales inválidas")

      const token = await response.text()
**      const decodedUser: DecodedUser = jwtDecode(token)**

      setUser(decodedUser)
      setIsAuthenticated(true)

      if (rememberMe) {
        localStorage.setItem("user", token)
      } else {
        sessionStorage.setItem("user", token)
      }
    } catch (error) {
      console.error("Error en login:", error)
      throw error
    }
  }

  const logout = () => {
    setUser(null)
    setIsAuthenticated(false)
    localStorage.removeItem("user")
    sessionStorage.removeItem("user")
    navigate("/")
  }

  return (
    <AuthContext.Provider value={{ isAuthenticated, user, login, logout, isLoading }}>
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (!context) throw new Error("useAuth debe ser usado dentro de un AuthProvider")
  return context
}

```

# Uso del token en cada fetchinga data, pues dentro de la cabecera de la promesa

```jsx
 const response = await fetch(`${GETCURRENTUSER}${id}`, {
                headers:{
                    Authorization: `Bearer ${token}`
                }
            })
```