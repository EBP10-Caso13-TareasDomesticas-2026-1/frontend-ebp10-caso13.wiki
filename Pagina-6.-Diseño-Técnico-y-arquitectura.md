# 4. Diseño Técnico y Arquitectura

## 1. Arquitectura del Sistema

El sistema implementado en el backend, fue desarrollado con Spring Boot 4.0.4 sobre Java 17 y construido con Maven. La arquitectura adoptada es una arquitectura en capas, con tres niveles bien definidos: backend (lógica de la aplicación) y persistencia (base de datos), consumidos durante el Sprint 1 desde un cliente de pruebas. Esta separación garantiza bajo acoplamiento entre componentes y facilita el mantenimiento y la extensión futura del sistema. 

## Cliente de pruebas

Durante el Sprint 1, el sistema es consumido desde Postman o el navegador, que envían peticiones HTTP a localhost:8080 para verificar que los endpoints respondan correctamente y que la conexión con PostgreSQL funcione. 

## Capa de backend — Spring Boot 4.0.4 · Java 17 · Maven

El backend está organizado en cinco subcapas internas:

### ● Controllers

Exponen todos los endpoints REST del sistema.

- UsuarioController maneja:
  - GET /usuarios  
  - POST /usuarios/registro  
  - POST /usuarios/login  

- GrupoController expone:
  - GET /grupos  
  - POST /grupos  

- MiembroGrupoController gestiona:
  - GET /miembros-grupo  
  - POST /miembros-grupo (unirse mediante código)  

- SesionController expone:
  - GET /sesiones  
  - POST /sesiones/logout  

- RoleController expone:
  - GET /roles  

---

### ● Services

Contienen toda la lógica de negocio.

- UsuarioService: Implementa el egistro con hash de contraseña y PIN, y la validación de credenciales  

- GrupoService: Gestiona la creación de grupos y la búsqueda por código de invitación  

- MiembroGrupoService: Verifica si un usuario ya pertenece a un grupo antes de permitir la vinculación

- SesionService: Genera tokens UUID con expiración de 15 minutos y gestions el cierre de sesión  

- RoleService: Permite consultar y buscar roles por nombre

---

### ● Repositories

Cada entidad tiene su propio repositorio:

- UsuarioRepository  
- GrupoRepository  
- MiembroGrupoRepository  
- SesionRepository  
- RoleRepository  

Todos extienden JpaRepository de Spring Data JPA, eliminando la necesidad de escribir SQL manual para operaciones básicas.  

---

### ● DTOs

Se utilizan objetos de transferencia de datos para desacoplar la API de las entidades internas:

- RegistroUsuarioRequest  
- RegistroUsuarioResponse  
- InicioSesionRequest  
- InicioSesionResponse  
- CrearGrupoRequest  
- UnirseGrupoRequest  

---

### ● Config / Seguridad

La clase PasswordConfig define como @Bean un BCryptPasswordEncoder utilizado para hashear las contraseñas y PINs de seguridad de los usuarios. El control de acceso a los endpoints se realiza mediante tokens UUID generados en SesionService, almacenados en la tabla sesiones con una expiración de 15 minutos.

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


### Link diagrama de despliegue en Figma:
https://www.figma.com/board/6MUzgflZwxUULKDTTNvD2B/Diagrama-Arquitectura?node-id=0-1&t=RGApUXquOcpocBxQ-1  

### PDF diagrama de despliegue:
https://drive.google.com/file/d/1dABOvw2hFmgwpHmCD6XxBCKRzUpSwvaf/view?usp=sharing  

---

## 2. Diseño Estático - Diagrama de Clases

El diagrama de clases representa la arquitectura del sistema de gestión de tareas domésticas organizada en capas: controlador, servicios, repositorios y entidades. En él se modelan componentes clave como Usuario, Grupo, MiembroGrupo, Rol y Sesión, junto con sus atributos, métodos y relaciones, reflejando tanto la estructura de datos como la lógica del sistema.

Se evidencia la separación de responsabilidades entre capas, donde los controladores gestionan las solicitudes, los servicios contienen la lógica de negocio, los repositorios manejan el acceso a datos y las entidades representan el dominio. Además, se incluyen relaciones entre clases con sus respectivas dependencias, mostrando cómo interactúan los diferentes componentes para soportar funcionalidades como registro, autenticación, creación de grupos e incorporación de miembros.

Este diseño aplica principios de programación orientada a objetos como encapsulamiento y abstracción, y sigue buenas prácticas como bajo acoplamiento y alta cohesión, lo que facilita la mantenibilidad, escalabilidad y evolución del sistema.

Imagen PNG diagrama de clases: https://drive.google.com/file/d/1377V9a3rWdHrRUPGG8e96361uTQRnrpy/view?usp=sharing 
Link diagrama de clases [draw.io](http://draw.io/): https://drive.google.com/file/d/1HsEOaSa2Mies9hUGEfHZwESTmyiyFFBw/view?usp=sharing