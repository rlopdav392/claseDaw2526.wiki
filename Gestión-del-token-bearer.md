# Creamos el token desde backend

[Ejemplo login desde backend](https://github.com/rlopdav392/claseDaw2526/blob/main/login%20backend.jpg)


# Petición a backend del token bearer y decodificación con jwtDecode

```jsx 
      const response = await fetch(LOGIN, {
        method: "POST",
        headers: {
          accept: "application/json",
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ email, password }),
      })

      if (!response.ok) {
        throw new Error("Credenciales inválidas")
      }

      const data: { token: string; rol: string; displayName: string } = await response.json()

      const userData = {
        token: data.token,
        rol: data.rol,
        displayName: data.displayName,
      }

      setUser(userData)
      setIsAuthenticated(true)
      const storageData = JSON.stringify(userData)
      localStorage.setItem("user", storageData)

```

# Uso del token en cada fetchinga data, pues dentro de la cabecera de la promesa

[Ejemplo fetching data con token](https://github.com/rlopdav392/claseDaw2526/blob/main/fetching%20data%20con%20token.jpg)

[Ejemplo logout](https://github.com/rlopdav392/claseDaw2526/blob/main/logout.jpg)

```jsx
 const response = await fetch(`${GETCURRENTUSER}${id}`, {
                headers:{
                    Authorization: `Bearer ${token}`
                }
            })
```