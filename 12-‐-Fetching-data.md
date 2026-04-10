En la primera evaluación vimos, el fetching data a un backend "firebase", pues a un backend "laravel", el patrón sería el mismo, esto es:
Petición asíncrona para para el fetching data, ya sea con async await, con fetch o con axios.
Uso de tres estados: loading, error, data
Uso de useEffect para la petición asíncrona

Aquí un ejemplo:

```js
const fetchUsers = async () => {
        try {
            const response = await fetch(`${GET_USERS_ENDPOINT}`);
            const data = await response.json();
            console.log(data);
            setUsers(data);
        } catch (error) {
            console.error("Error al cargar los usuarios:", error);
        }
    };

    useEffect(() => {
        fetchUsers();
    }, [user]);

```