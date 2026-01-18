# Manejo de Errores
- Control de errores en la validación de campos del form
- Control de errores si backend caído

# Mensajes de confirmación
- En operaciones de borrado

# Paginación
- Deshabilitar / habilitar botón previous-next
- Permitir que el usuario puede modificar el número de items a mostrar por página
<img width="397" height="62" alt="imagen" src="https://github.com/user-attachments/assets/f21f7a14-a1a3-485d-9245-376914ae15f6" />

# Carga de datos
- Para mejora experiencia de usuario, se propone usar spinner con skeleton. Usamos spinner cuando queremos mostrar que una página se está cargando, y usamos skeleton cuando queremos mostrar la forma del contenido mientras se carga, por ejemplo, una página que tiene que cargar los detalles de un post junto con el listado de comentarios del mismo, mientras se carga el contenido del post, spinner global, cuando ya tenemos el contenido del post, mostramos el post y mostramos skeleton para indicar que se están cargando los comentarios del mismo.

- **Cargando el post**

<img width="507" height="487" alt="imagen" src="https://github.com/user-attachments/assets/0e10abe6-86de-452f-81be-23fcd562e2d6" />


- **Cargando los comentarios del post con sekeleton**

<img width="527" height="527" alt="imagen" src="https://github.com/user-attachments/assets/5bd42367-30fa-44b8-83e2-8626b3ef23f4" />

# Fetching data: sequential data versus concurrent data
- Si yo tengo que hacer dos promesas, por defecto, ya sabéis, que su ejecución es secuencial, pero si una no depende de la otra, podemos hacer que sea una ejecución concurrente con promises.all o Promise.allSettled

```jsx
const result1 = await fetch("/api/data1");
const result2 = await fetch("/api/data2");
//Ejecución secuencial - tiempo total t1 + 2
```


```jsx
const [result1, result2] = await Promise.all([
  fetch("/api/data1"),
  fetch("/api/data2")
]);
//Ejecución concurrente en paralelo - tiempo total max(t1,t2), la usamos cuando nos interesa que las dos se ejecuten en paralelo, tal que si una falla, no //tiene sentido la otra, queremos la dos
```

```jsx
const results = await Promise.allSettled([
  fetch("/api/data1"),
  fetch("/api/data2")
]);

// results es un array con el estado de cada promesa
results.forEach((r, i) => {
  if (r.status === "fulfilled") {
    console.log(`Promesa ${i + 1} OK:`, r.value);
  } else {
    console.log(`Promesa ${i + 1} FALLÓ:`, r.reason);
  }
});
//Ejecución concurrente en paralelo - tiempo total max(t1,t2), la usamos cuando queremos una ejecución en paralelo, pero no importa que las dos se //ejecuten, quiero decir, que si una falla, quiero que se ejecute la otra.
```

## Paginación
Los ORM como prisma, traen ya take y skip (offset). Pero para paginaciones grandes, se recomienda usar cursor-based-pagination

## Upsert
Muchos ORM traen ya upsert que es hacer en una sola operación el editar y el crear