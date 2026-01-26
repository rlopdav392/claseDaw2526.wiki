# Manejo de Errores
- Control de errores en la validación de campos del form
- Control de errores si backend caído

# Mensajes de confirmación
- En operaciones de borrado

# Paginación
- Deshabilitar / habilitar botón previous-next
- En algunos casos, puede ser mejor usar en vez de una paginación numérica un "load more"
- Permitir que el usuario puede modificar el número de items a mostrar por página
<img width="397" height="62" alt="imagen" src="https://github.com/user-attachments/assets/f21f7a14-a1a3-485d-9245-376914ae15f6" />

# Carga de datos
- Para mejora experiencia de usuario, se propone usar spinner con skeleton. Usamos spinner cuando queremos mostrar que una página se está cargando, y usamos skeleton cuando queremos mostrar la forma del contenido mientras se carga, por ejemplo, una página que tiene que cargar los detalles de un post junto con el listado de comentarios del mismo, mientras se carga el contenido del post, spinner global, cuando ya tenemos el contenido del post, mostramos el post y mostramos skeleton para indicar que se están cargando los comentarios del mismo.

- **Cargando el post**

<img width="507" height="487" alt="imagen" src="https://github.com/user-attachments/assets/0e10abe6-86de-452f-81be-23fcd562e2d6" />


- **Cargando los comentarios del post con sekeleton**

<img width="527" height="527" alt="imagen" src="https://github.com/user-attachments/assets/5bd42367-30fa-44b8-83e2-8626b3ef23f4" />

# Panel deslizante en NEXT y Tailwind
[Ejemplo proyecto panel deslizante](https://github.com/rlopdav392/claseDaw2526/tree/main/NEXT/sidebar)