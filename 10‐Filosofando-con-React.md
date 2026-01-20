1-Gestión de formularios con javascript vanilla (versión imperativa) versus con React (versión declarativa)

# Ejemplo de Login en React

A continuación se comparan dos enfoques para leer inputs en un formulario.

<div style="display: flex; gap: 2rem;">

  <div style="flex: 1;">
    <h3>Imperativo (DOM / e.target)</h3>
    <pre><code class="language-jsx">
function LoginImperativo() {
  function handleSubmit(e) {
    e.preventDefault();
    const username = e.target.username.value;
    console.log(username);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" name="username" />
      <button>Login</button>
    </form>
  );
}
    </code></pre>
  </div>

  <div style="flex: 1;">
    <h3>Declarativo (estado React)</h3>
    <pre><code class="language-jsx">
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
      />
      <button>Login</button>
    </form>
  );
}
    </code></pre>
  </div>

</div>

Este ejemplo muestra claramente la diferencia entre ambos paradigmas.

