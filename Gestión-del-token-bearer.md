# Creamos el token desde backend

[Ejemplo login desde backend](https://github.com/rlopdav392/claseDaw2526/blob/main/login%20backend.jpg)


# Petición a backend del token bearer y decodificación con jwtDecode

```jsx 

import jwtDecode from "jwt-decode"


  const login = async (email: string, password: string, rememberMe: boolean) => {
    try {
      const response = await fetch(LOGIN, {
        method: "POST",
        headers: {
          accept: "text/plain",
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ email, password }),
      })

      const token = await response.text()
      const decodedUser: DecodedUser = jwtDecode(token)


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