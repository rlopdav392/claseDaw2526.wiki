1-Gestión de formularios con javascript vanilla (versión imperativa) versus con React (versión declarativa)
 ```jsx     
import { useState } from "react";

function LoginDeclarativo() {
  const [username, setUsername] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    console.log(username);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
        placeholder="Usuario"
      />
      <button type="submit">Login</button>
    </form>
  );
}

export default LoginDeclarativo;
 ```j


