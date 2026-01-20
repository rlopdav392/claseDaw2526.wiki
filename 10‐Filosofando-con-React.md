1-Gestión de formularios con javascript vanilla (versión imperativa) versus con React (versión declarativa)

| Imperativo (DOM / e.target) | Declarativo (estado React) |
|----------------------------|----------------------------|
| ```jsx                     | ```jsx                     |
| function LoginImperativo() { | import { useState } from "react"; |
|   function handleSubmit(e) { | function LoginDeclarativo() { |
|     e.preventDefault();     |   const [username, setUsername] = useState(""); |
|                             |                             |
|     const username = e.target.username.value; |   function handleSubmit(e) { |
|     console.log(username);  |     e.preventDefault();     |
|   }                         |     console.log(username);  |
|                             |   }                         |
|   return (                 |                             |
|     <form onSubmit={handleSubmit}> |   return (           |
|       <input type="text" name="username" /> |     <form onSubmit={handleSubmit}> |
|       <button>Login</button> |       <input               |
|     </form>                |         type="text"        |
|   );                        |         value={username}   |
| }                           |         onChange={(e) => setUsername(e.target.value)} |
|                             |       />                   |
| export default LoginImperativo; |       <button>Login</button> |
| ```                         |     </form>                |
|                             |   );                       |
|                             | }                           |
|                             | export default LoginDeclarativo; |
|                             | ```                         |
