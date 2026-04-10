# 2. Análisis del problema

En muchos entornos familiares o grupos cercanos, la distribución de tareas suele ser poco organizada y, en muchos casos, inequitativa. Esto genera conflictos, incumplimiento de responsabilidades y falta de compromiso por parte de los integrantes. Generalmente, las tareas se asignan de forma informal, lo que dificulta hacer seguimiento, verificar su cumplimiento o mantener una comunicación clara entre los miembros. Además, no existe una herramienta centralizada que permita gestionar estas actividades de manera estructurada. Como resultado, las tareas pueden olvidarse, duplicarse o recaer repetidamente en las mismas personas. Esta situación afecta la convivencia, la eficiencia del grupo y la percepción de responsabilidad compartida. 

Frente a este problema, surge la necesidad de desarrollar una solución que permita organizar, asignar y hacer seguimiento a las tareas de forma clara, además de incentivar la participación de los usuarios dentro del grupo.

## Objetivo de la solución

Desarrollar un sistema que permita la gestión colaborativa de tareas en grupos, facilitando:

- La asignación de responsabilidades  
- El seguimiento del estado de las tareas  
- La comunicación entre los miembros  
- La motivación mediante puntajes y rachas  

## 1. Análisis sistémico de la situación problemática

Desde una perspectiva sistémica, el problema no se limita únicamente a la falta de organización, sino que involucra un conjunto de elementos que interactúan entre sí. En este contexto participan los usuarios, los grupos en los que se organizan, las tareas asignadas, los mecanismos de comunicación y los incentivos para cumplir responsabilidades.

Dentro de este sistema se identifican como actores principales los usuarios, quienes participan activamente en la ejecución de tareas, y los administradores del grupo, que son usuarios con mayores privilegios para gestionar tareas y miembros. El grupo actúa como el entorno donde se desarrollan todas las interacciones. 

En cuanto a los procesos, se destacan actividades como la creación de grupos, la vinculación de usuarios mediante códigos de invitación, la asignación de tareas, el seguimiento de su estado, la interacción a través de comentarios y el cálculo de puntajes o rachas como forma de motivación. 

Las principales causas del problema están relacionadas con la ausencia de una estructura formal para la gestión de tareas, la falta de seguimiento continuo, la comunicación dispersa y la escasa motivación para cumplir responsabilidades. 

A partir de este análisis, se pueden identificar varias categorías activas dentro del sistema, como la organización de tareas, la participación de los usuarios, el control del cumplimiento y la motivación. 

Con base en lo anterior, se propone una solución que integre todos estos elementos en una única plataforma. Esta solución permitirá gestionar grupos mediante códigos de invitación, asignar y hacer seguimiento a tareas, manejar estados y prioridades, facilitar la interacción mediante comentarios y establecer un sistema de incentivos basado en puntajes y rachas. De esta manera, no solo se mejora la organización, sino también la participación y el compromiso de los usuarios.

## Link del documento del análisis sistémico del problema completo:

https://docs.google.com/document/d/1gJenxpOtn5cHnryUrAVmaqz6Ow61quE3O_I2tO0k6RE/edit?usp=sharing

---

## 2. Modelo conceptual (dominio)

El modelo conceptual del sistema se representa mediante un modelo relacional, el cual permite organizar la información en tablas (relaciones) que contienen atributos y se conectan entre sí mediante claves primarias y foráneas. Este enfoque facilita la implementación posterior en una base de datos y garantiza la integridad de la información. 

Dentro de este modelo, se identifican como tablas principales usuario, grupo y tarea, ya que representan los elementos centrales del sistema. La tabla Usuario almacena la información de cada persona que interactúa con la aplicación, mientras que Grupo representa el espacio donde se organizan las actividades. Por su parte, la tabla Tarea contiene los datos asociados a las actividades que deben ser realizadas dentro de cada grupo. 

Para gestionar la relación entre usuarios y grupos, se define una tabla intermedia llamada MiembroGrupo, la cual permite representar la relación de muchos a muchos entre estas entidades. Además, esta tabla incluye atributos adicionales como el puntaje y la racha, que son fundamentales para el sistema de motivación. 

La tabla Tarea se relaciona con otras tablas que permiten clasificar y controlar su estado. Entre ellas se encuentran Estado, que indica el progreso de la tarea, CategoríaEstado, que agrupa los estados en niveles más generales, Prioridad, que define su nivel de importancia, y Categoría, que permite clasificar las tareas según su tipo. 

Asimismo, se incluye la tabla Comentario, que permite a los usuarios interactuar dentro de cada tarea, y la tabla Rol, que define los permisos de los usuarios dentro de un grupo. 

Las relaciones entre las tablas se establecen mediante claves foráneas, garantizando la coherencia del sistema. Por ejemplo, una tarea está asociada a un grupo y a un usuario, un comentario pertenece a una tarea y a un usuario, y un usuario puede pertenecer a múltiples grupos a través de la tabla intermedia. 

Este modelo relacional proporciona una estructura clara, escalable y alineada con los requerimientos del sistema, permitiendo una gestión eficiente de la información y facilitando su implementación en una base de datos.

### Links:

- Diagrama:  
https://drive.google.com/file/d/1aYb5nzNRexZSFVDWq665SY1rI4FPjk5t/view?usp=sharing  

- Diagrama MER clásico:  
https://drive.google.com/file/d/1QKey4VfkuG7U4slm0JyExiOSMPaJdwrM/view?usp=sharing  

---

## 3. Diagramas de Casos de Uso

Los diagramas de casos de uso permiten representar de manera visual cómo los actores interactúan con el sistema y cuáles son las funcionalidades principales que este debe ofrecer. 

En este caso, el actor principal es el usuario, quien puede registrarse, iniciar sesión, unirse a un grupo mediante un código de invitación, consultar las tareas asignadas, actualizar su estado, realizar comentarios y visualizar su puntaje y racha. 

Adicionalmente, existe un rol de administrador, que corresponde a un usuario con permisos especiales dentro del grupo. Este actor tiene la capacidad de crear grupos, generar códigos de invitación, asignar tareas, definir prioridades y gestionar los miembros del grupo. 

Este tipo de diagrama es fundamental para identificar los requisitos funcionales del sistema y garantizar que todas las interacciones necesarias estén contempladas antes de avanzar a etapas más técnicas del desarrollo.

### Link del diagrama de casos de uso:

https://drive.google.com/file/d/1GJ712M0ehuvSGrHYQc8CSWEx8SbjrupU/view?usp=sharing  

---

## 4. Diagrama de Procesos

Para el Sistema de Gestión de Tareas Domésticas, el siguiente diagrama de procesos modela el flujo general de la aplicación bajo el estándar BPMN 2.0. 

El diagrama está organizado en cuatro carriles que representan los actores principales del sistema:
- Usuario no autenticado  
- Sistema  
- Administrador del grupo familiar  
- Miembro del grupo familiar  

El flujo inicia con el acceso y autenticación del usuario, continúa con la configuración del grupo familiar y la gestión de tareas domésticas, incluyendo su ciclo de vida completo desde la creación hasta el vencimiento o completitud, y finaliza con la consulta de reportes e historial de desempeño. 

Cada acción está alineada con las épicas e historias de usuario definidas en el backlog del proyecto.

### Links:

- PDF Diagrama de Procesos:  
https://drive.google.com/file/d/1teD_hr_C93U0JRPwGNCHk2bC-ZzL-SKJ/view?usp=sharing  

- Diagrama en línea:  
https://lucid.app/lucidchart/f9863759-34ec-4ee0-b849-f1a0c7073b52/edit