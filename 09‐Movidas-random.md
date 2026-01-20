# Fetching data: sequential data versus concurrent data desde prisma y desde javascript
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

Desde prisma la ejecución concurrente, similiar a promises.all serían con transactions$, pero con una gran diferencia, prisma hace rollback

- Promise.all → todo o nada (sin rollback)

- prisma.$transaction → todo o nada (con rollback)

## Paginación
Los ORM como prisma, traen ya take y skip (offset). Pero para paginaciones grandes, se recomienda usar cursor-based-pagination

## Upsert
Muchos ORM traen ya upsert que es hacer en una sola operación el editar y el crear