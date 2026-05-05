# 4. Diseño Técnico y Arquitectura

## 1. Arquitectura del Sistema

El sistema backend fue desarrollado con Spring Boot 4.0.4 sobre Java 17 y construido con Maven. La arquitectura adoptada es una arquitectura en capas, con tres niveles bien definidos: backend (lógica de la aplicación) y persistencia (base de datos), consumidos desde un cliente de pruebas. Esta separación garantiza bajo acoplamiento entre componentes y facilita el mantenimiento y la extensión futura del sistema.

## Cliente de pruebas

El sistema es consumido desde Postman o el navegador, que envían peticiones HTTP a localhost:8080 para verificar que los endpoints respondan correctamente y que la conexión con PostgreSQL funcione. Las peticiones protegidas requieren el header Authorization: Bearer {token}.

## Capa de backend — Spring Boot 4.0.4 · Java 17 · Maven

El backend está organizado en cinco subcapas internas:

### Controllers

Exponen todos los endpoints REST del sistema.

* UsuarioController maneja GET /usuarios, POST /usuarios/registro y POST /usuarios/login. El endpoint de login retorna además del token si el usuario ya pertenece a un grupo y, de ser así, el detalle del grupo con su lista de miembros, rol y código de invitación, evitando que el frontend necesite una segunda petición para determinar la pantalla de redirección.
* GrupoController expone GET /grupos, POST /grupos, GET /grupos/{id}/codigo-invitacion para que el administrador consulte el código de su grupo, y PATCH /grupos/{id}/codigo-invitacion para regenerarlo. Los endpoints de código validan que el solicitante sea administrador antes de responder.
* MiembroGrupoController gestiona GET /miembros-grupo y POST /miembros-grupo para que un usuario se una a un grupo mediante código de invitación.
* SesionController expone GET /sesiones y POST /sesiones/logout.
* RoleController expone GET /roles.
* TareaController expone GET /tareas/tablero, que devuelve las tareas del grupo del usuario autenticado filtradas por rol (el administrador ve todas las tareas del grupo, el miembro solo las asignadas a él); GET /tareas/grupo/{idGrupo}, que ofrece el mismo tablero identificando el grupo por ID para compatibilidad con el frontend; POST /tareas, que permite al administrador crear una nueva tarea doméstica; y PATCH /tareas/{idTarea}/estado, que permite cambiar el estado de una tarea validando que la transición sea permitida según el rol del usuario.
 

---

### Services

Contienen toda la lógica de negocio.

* UsuarioService implementa el registro con hash de contraseña y PIN, y la validación de credenciales.
* GrupoService gestiona la creación de grupos, la búsqueda por código de invitación y la generación y regeneración de códigos de invitación únicos.
* MiembroGrupoService verifica si un usuario ya pertenece a un grupo antes de permitir la vinculación, expone esAdminDelGrupo para validar permisos en endpoints protegidos y obtenerGrupoLoginPorUsuario para enriquecer la respuesta del login con el detalle del grupo.
* SesionService genera tokens UUID con expiración de 15 minutos, gestiona el cierre de sesión y expone obtenerUsuarioAutenticado para validar el token en cada petición protegida.
* RoleService permite consultar y buscar roles por nombre.
* TareaService contiene la lógica de negocio del módulo de tareas domésticas. El método crearTarea valida que el solicitante sea administrador del grupo, que el usuario asignado pertenezca al mismo grupo y que la fecha límite sea futura; la tarea se crea siempre con estado inicial PENDIENTE. Los métodos obtenerTablero y obtenerTableroPorGrupo retornan las tareas agrupadas por EstadoTarea, filtradas según el rol del usuario autenticado. El método cambiarEstado valida la transición de estados, actualiza fechaCambioEstado y, cuando el nuevo estado es COMPLETADA, calcula los puntos según la prioridad de la tarea (ALTA = 15 puntos, MEDIA = 10, BAJA = 5) y los acumula en MiembroGrupo.puntos; la respuesta incluye puntosSumados y puntosTotalesMiembro para el feedback de gamificación en tiempo real.


---

### Repositories

Cada entidad tiene su propio repositorio que extiende JpaRepository de Spring Data JPA, eliminando la necesidad de escribir SQL manual para las operaciones básicas. UsuarioRepository, GrupoRepository, MiembroGrupoRepository, SesionRepository y RoleRepository cubren las entidades del sistema base. TareaRepository extiende JpaRepository e incorpora los métodos de consulta derivados por nombre findByGrupo_IdGrupo, para obtener todas las tareas de un grupo, y findByUsuarioAsignado_IdUsuario, para filtrar por miembro responsable. 

---

### DTOs

Se utilizan objetos de transferencia de datos para desacoplar la API de las entidades internas: RegistroUsuarioRequest, RegistroUsuarioResponse, InicioSesionRequest, InicioSesionResponse (con los campos tieneGrupo y grupo de tipo GrupoLoginResponse), CrearGrupoRequest, GrupoResponse, GrupoLoginResponse, UnirseGrupoRequest, UnirseGrupoResponse, MiembroGrupoResponse, CrearTareaRequest (nombre @NotBlank @Size, descripcion, idUsuarioAsignado @NotNull, prioridad, fechaLimite @Future), CrearTareaResponse, CambiarEstadoTareaRequest (@NotNull estado), CambiarEstadoTareaResponse (incluye puntosSumados y puntosTotalesMiembro) y TareaTableroResponse (idTarea, nombre, responsable, estado, fechaLimite y el booleano vencida como indicador visual para el frontend). 

---

### Configuración / Seguridad

La clase PasswordConfig define como @Bean un BCryptPasswordEncoder utilizado para hashear las contraseñas y PINs de seguridad de los usuarios. El control de acceso a los endpoints se realiza mediante tokens UUID generados en SesionService, almacenados en la tabla sesiones con una expiración de 15 minutos. SesionService.obtenerUsuarioAutenticado valida el token en cada endpoint protegido, y MiembroGrupoService.esAdminDelGrupo verifica el rol del solicitante antes de permitir operaciones restringidas al administrador, como crear tareas, cambiar el estado de cualquier tarea del grupo o regenerar el código de invitación. Los casos de error se gestionan mediante la excepción tipada ApiException, que encapsula HttpStatus y mensaje para garantizar respuestas de error consistentes en toda la capa de controladores.

---

### Entidades (@Entity · JPA · Hibernate ddl-auto=none): 

Usuario almacena nombre, correo, contrasenaHash (@JsonIgnore) y pinSeguridadHash (@JsonIgnore). Grupo almacena nombre, codigoInvitacion y creadoEn. MiembroGrupo relaciona usuario, grupo y rol con una restricción unique(id_usuario, id_grupo), y acumula el campo puntos inicializado en cero para la gamificación. Sesion almacena token, creadaEn, expiraEn y cerradaEn. Role almacena el nombre del rol. Tarea almacena nombre, descripcion, prioridad (enum PrioridadTarea: ALTA, MEDIA, BAJA), estado (enum EstadoTarea: PENDIENTE, EN_PROGRESO, COMPLETADA, VENCIDA con @JsonCreator para normalizar el valor recibido desde el cliente), fechaLimite, fechaCreacion, fechaCambioEstado y las relaciones hacia Grupo y Usuario.

---

## Capa de persistencia — PostgreSQL 17.9 · localhost:5432

La información se almacena en PostgreSQL 17.9.  

Se usan dos bases de datos:
- tareas_domesticas (para el entorno de desarrollo)  
- tareas_domesticas_test (para pruebas) 
 
El esquema de tareas_domesticas está definido por el script Sprint_1.sql, que crea las tablas roles, usuarios, grupos, miembros_grupo y sesiones, e inserta los datos semilla de roles (ADMINISTRADOR, MIEMBRO). Hibernate opera con ddl-auto=none, lo que significa que el equipo controla explícitamente cualquier cambio en el esquema, sin modificaciones automáticas al arrancar la aplicación. pgAdmin 4 se utiliza como herramienta visual de administración durante el desarrollo.

---
| Componente | Tecnología | Justificación |
|-----------|-----------|--------------|
| Framework | Spring Boot 4.0.4 | Autoconfiguración, soporte REST y JPA integrado |
| Lenguaje | Java 17 | LTS, requerido por Spring Boot 4.x |
| Build | Maven | Gestión estándar de dependencias en ecosistema Java |
| Cifrado | BCryptPasswordEncoder | Resistente a fuerza bruta, estándar de la industria |
| Autenticación | Token UUID + tabla sesiones | Simple, auditable, sin dependencias externas |
| ORM | Hibernate + Spring Data JPA | Abstracción del acceso a datos sin SQL manual |
| Base de datos | PostgreSQL 17.9 | Relacional, alineado con el modelo conceptual |
| Esquema | Sprint_1.sql manual | Control explícito, reproducible y versionado en Git |
| Gestor visual | pgAdmin 4 | Administración local de la BD durante desarrollo |

![Diagrama de despliegue](https://drive.google.com/uc?export=view&id=1iMXAbqqVu_eQmBUN6x9v5k1siF6nEUoZ)

---

## 2. Diseño Estático - Diagrama de Clases

El diagrama de clases representa la arquitectura del sistema de gestión de tareas domésticas organizada en capas: controladores, servicios, repositorios y entidades. En él se modelan componentes principales como Usuario, Grupo, MiembroGrupo, Role, Sesión y Tarea, junto con sus atributos, métodos y relaciones, mostrando tanto la estructura de datos como la lógica general del sistema.

La capa de controladores gestiona las solicitudes del cliente y delega el procesamiento a los servicios, mientras que la capa de servicios contiene la lógica de negocio relacionada con autenticación, administración de grupos, manejo de miembros y gestión de tareas. Por su parte, los repositorios se encargan del acceso a la base de datos y las entidades representan los objetos principales del dominio y sus relaciones.

El diagrama evidencia cómo interactúan los diferentes componentes para soportar funcionalidades como registro e inicio de sesión, creación de grupos, unión de miembros y administración del tablero de tareas. Además, el diseño aplica principios de programación orientada a objetos y buenas prácticas como separación de responsabilidades, bajo acoplamiento y alta cohesión, facilitando la mantenibilidad, escalabilidad y evolución del sistema.

![Diagrama de clases](https://drive.google.com/uc?export=view&id=1j36kJSr10Cjxluk-Sc_zo90wC-q8-Ia_)

---

## 3. Diseño Dinámico - Diagramas de Secuencias

### Secuencia de caja negra:

La secuencia de caja negra describe la interacción entre el usuario y el sistema sin entrar en detalles internos de implementación. En este nivel, el sistema se observa como una unidad completa que recibe solicitudes, valida información y devuelve respuestas al usuario.

Para el proyecto HomeSync, el flujo principal inicia cuando un usuario se registra o inicia sesión en la plataforma. Luego, el sistema valida sus credenciales y lo dirige a una pantalla donde puede crear un grupo familiar o unirse a uno existente mediante un código de invitación. Una vez dentro de un grupo, el usuario puede consultar el tablero de tareas, mientras que el administrador puede crear tareas, asignarlas a miembros, definir prioridad y fecha límite. Los miembros pueden actualizar el estado de sus tareas y consultar su avance.

Este enfoque permite comprender el comportamiento esperado del sistema desde la perspectiva del usuario final, sin depender todavía de detalles técnicos como controladores, servicios o repositorios.

![Diagrama de caja negra](https://drive.google.com/uc?export=view&id=1EA72O94Y9mBR4Zj8BmM2eVndCFmhuh3A)

### Secuencia caja blanca:

El diagrama de secuencia de caja blanca muestra cómo se comunican internamente los componentes del sistema para ejecutar una funcionalidad. A diferencia de la caja negra, aquí sí se representan elementos internos como interfaz, controlador, servicio, repositorio y base de datos.

HomeSync se diseñó con una separación de responsabilidades clara. La interfaz permite la interacción del usuario, los controladores reciben las solicitudes, los servicios aplican la lógica de negocio, los repositorios gestionan la persistencia y la base de datos almacena la información.

### * Secuencia caja blanca: creación de grupo familiar
Esta funcionalidad corresponde a la HU-004. El usuario autenticado crea un grupo familiar y automáticamente queda registrado como administrador del grupo.

![Caja blanca de crear grupo familiar](https://drive.google.com/uc?export=view&id=14rqwG-GMhU2UU0z43MHxLs22K5fduWP7)

### * Secuencia caja blanca: creación de tarea
Esta funcionalidad corresponde al proceso principal del sistema. El administrador crea una tarea asignando responsable, prioridad y fecha límite. La tarea inicia en estado pendiente.

![Caja blanca de crear tarea](https://drive.google.com/uc?export=view&id=1niWcAA-RuMikYwQ1Y2QH1y2oQom2mzka)