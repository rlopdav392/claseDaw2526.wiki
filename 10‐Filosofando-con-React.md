1-Gestión de formularios con javascript vanilla (versión imperativa) versus con React (versión declarativa)
 ```jsx     
function LoginImperativo() {
  function handleSubmit(e) {
    e.preventDefault();

    const username = e.target.username.value;
    console.log(username);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="username"
        placeholder="Usuario"
      />
      <button type="submit">Login</button>
    </form>
  );
}

export default LoginImperativo;
 ```


