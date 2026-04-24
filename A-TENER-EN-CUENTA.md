## 🎨 DISEÑO

### 📌 Requerimientos

- Prototipado de fidelidad alta.  
- Al menos un **90% de semejanza** entre el prototipo y la maquetación final en CSS.  
- Diseño CSS **100% responsive**.  
- Dentro de los requerimientos se detalla a continuación la **buena experiencia de usuario**.  

> **Se valorará positivamente el nivel de elaboración y coherencia del diseño trabajado**  
> *(jerarquía visual, consistencia, componentes)*

---

### 🧠 Buena experiencia de usuario

Todo el diseño de las vistas ha de girar en **BUENA EXPERIENCIA DE USUARIO**.

Para ello:

- Debe existir **total consistencia entre las vistas**.
- Las vistas han de ser **accesibles y usables**.

#### 🔬 Definición de los elementos (átomos)

Cada uno de los elementos que conforman las vistas ha de estar elegido minuciosamente:

- **🎨 Colores**
  - Color primario y su paleta
  - Color secundario (si existe) y su paleta
  - Color acento
  - Escala de grises
  - Posible uso de psicología del color
  - Método de elección (rueda de colores: complementario, análogo, etc.)

- **🔤 Tipografía**
  - Uso de una o varias fuentes (pairing tipográfico)
  - Tipos: serif / sans-serif

- **🧱 Elementos de interfaz**
  - Representación de información:
    - Tablas, listas, cards, rejillas, contenedores
    - Gráficos
  - Navegación:
    - Menús laterales/superiores, hamburguesa, breadcrumb
  - Interacción:
    - Botones, dropdowns, checkbox, inputs

- **📐 Disposición de elementos**
  - Jerarquía visual:
    - Tamaño
    - Espaciado
    - Color
    - Sombra
    - Tipografía
    - Forma (redondeado/cuadrado)

---

### 🧩 Enfoque global

El diseño debe evolucionar desde:

- **Átomos simples** (color, tipografía)  
➡️ **Moléculas** (cards, botones, inputs)  
➡️ **Sistema completo de vistas**

Todo ello orientado a un único objetivo:

> **UNA BUENA EXPERIENCIA DE USUARIO**


## 💻 DESARROLLO (frontend + backend) 

### 📌 Requerimientos

El alumnado deberá desarrollar una aplicación web completa basada en un modelo de negocio elegido, garantizando que dicha aplicación cubra **todo el ciclo de vida funcional** del dominio seleccionado.

> **Se valorará positivamente la complejidad del modelo implementado.**

---

### 🧩 Cobertura del modelo de negocio

La aplicación deberá ser coherente y consistente con el modelo de negocio planteado, incluyendo todos los procesos necesarios para su correcto funcionamiento.

- Se exige representar el **flujo completo de operaciones** del sistema.
- No se aceptarán soluciones parciales que omitan fases clave.

> Si no se cubre el ciclo de vida completo, el proyecto se considerará incompleto.

---

### 🔐 Sistema de autenticación y roles

La aplicación deberá implementar un sistema de autenticación con, al menos, los siguientes roles:

- Usuario Administrador  
- Usuario Registrado  
- Usuario Anónimo  

Cada rol deberá disponer de **permisos diferenciados** y acceso a funcionalidades específicas.

---

### 🖥️ Vistas y funcionalidades por rol

#### 👑 Usuario Administrador
- Gestión completa de usuarios (**CRUD**)
- Control general del sistema acorde al modelo de negocio

#### 👤 Usuario Registrado
- Acceso a vista de perfil  
- Consulta de históricos (pedidos, reservas, acciones, etc.)  
- Interacción activa con el sistema  

#### 🌐 Usuario Anónimo / Registrado
- Acceso a vistas públicas dinámicas  

---

### 🧾 Formularios e interacción con el usuario

La aplicación deberá incluir formularios que permitan la interacción completa con el sistema:

- Formulario de registro de usuario  
- Formulario de inicio de sesión (login)  
- Formulario de edición de perfil  
- Formularios del modelo de negocio:
  - Creación/edición de entidades (productos, libros, pedidos…)  
  - Procesos propios (reservas, compras, solicitudes…)  

---

### 🔐 Autenticación y gestión de sesiones

El sistema deberá incluir:

- Inicio de sesión (login)  
- Cierre de sesión (logout)  
- Persistencia de sesión (token, cookies, localStorage o equivalente)  

#### Control de acceso basado en roles:
- Protección de rutas y vistas  
- Validación en backend del token para autenticar al usuario  
- Autorización según rol  
- Validación en cada operación sobre datos:
  - Identidad  
  - Permisos  
  - Rechazo de accesos no autorizados  

---

### 🔄 Ciclo de vida completo del sistema

El proyecto deberá reflejar el ciclo completo del modelo de negocio.

#### Ejemplo: Biblioteca

- **Administrador** → Gestión de usuarios  
- **Empleado** → Gestión de libros y reservas  
- **Cliente** → Registro, reserva, histórico  
- **Sistema** → Control de devoluciones y sanciones  
- **Usuarios** → Consulta de catálogo, paginación, detalle  

---

### 🎯 Criterio de evaluación clave

Se evaluará especialmente:

- Integridad del flujo del negocio  
- Conexión entre roles, acciones y datos  
- Capacidad de representar un caso real completo  

---

### ❌ Ejemplo de incumplimiento

Si el sistema permite registrar usuarios y mostrar libros, pero no contempla reservas, devoluciones o sanciones, **no se considerará válido**.



## 🚀 DESPLIEGUE 

### Despliegue en producción
Ha de estar desplegado en producción haciendo uso de lo dado en clase.

---

## 📄 DOCUMENTACIÓN 

### Anteproyecto
- Autor  
- Título  
- Temática  
- Objetivos  
- Arquitectura  
- Esquema E/R  

### Documentación final
- Instalación  
- Vídeo-manual  
- Enlace a prototipado de alta fidelidad  
- Enlace URL de la aplicación  
- Documentación técnica (profundizar en arquitectura del anteproyecto)  
- Bitácora  
- Mejoras  
- Bibliografía  

---

## 🎤 EXPOSICIÓN

Se ha de presentar el ciclo de vida del proyecto en orden  
(se ha de preparar la presentación en el soporte que veas adecuado: Prezi, Canva, etc.)

🔗 **CUADRANTE HORARIO DE LAS EXPOSICIONES**

### Contenido de la exposición

- **Contextualización del mismo**: de dónde surge la idea, responde a alguna necesidad  
- **Título, temática, objetivos/conclusión**  
- **Arquitectura del mismo**: qué tecnologías se han usado para desarrollarlo  

- **Prototipado/Diseño**:
  - Enseñar vistas principales  
  - Explicar colores elegidos (primario, secundario, acento, grises…)  
  - Posible referencia a psicología del color  
  - Tipografía (fuente y jerarquía)  
  - Justificación del diseño (accesibilidad, usabilidad, estética)

- **Aplicación**:
  - Enseñar en producción (no localhost)  
  - Mostrar flujo de usuario según modelo de negocio  
    - Ejemplo: reserva de libro en una biblioteca  
  - Responsive (al menos la vista principal)

- **Dificultades encontradas**:
  - Explicar cómo se han resuelto  

- **Buenas prácticas de programación / librerías**:
  - Código reutilizable y escalable  
  - Ejemplo: custom hooks para fetching  
  - Gestión de errores reutilizable  
  - Validaciones centralizadas  
  - Uso de variables de entorno  

- **Versiones futuras**:
  - Qué funcionalidades propones a futuro  

- **Preguntas**