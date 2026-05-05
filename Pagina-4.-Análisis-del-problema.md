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

A partir de la situación problemática relacionada con la organización de tareas domésticas en hogares compartidos, se identificaron diferentes dificultades que afectan la convivencia y el cumplimiento de responsabilidades. Entre los problemas más relevantes se encuentran la falta de claridad sobre quién debe realizar cada tarea, la ausencia de seguimiento del estado de las actividades, la distribución inequitativa de responsabilidades, la comunicación informal entre los miembros del hogar y la falta de trazabilidad sobre las tareas realizadas.

Estos problemas fueron agrupados en categorías activas como organización, responsabilidad, seguimiento, comunicación, motivación, control, trazabilidad y notificación. La organización se relaciona con la manera en que se asignan y estructuran las tareas; la responsabilidad con el compromiso de cada miembro frente a sus actividades; el seguimiento con la posibilidad de conocer el estado de cada tarea; la comunicación con el flujo de información entre los usuarios; y la trazabilidad con el registro de las acciones realizadas en el sistema.

A partir del análisis de influencia entre estas categorías, se identificó que la organización y la comunicación son variables activas, ya que tienen alta influencia sobre el resto del sistema. Por su parte, el seguimiento y la responsabilidad se consideran variables críticas, debido a que dependen de otras variables, pero también afectan directamente el cumplimiento de las tareas. Esto permite concluir que la solución debe centrarse en mejorar la asignación clara de responsabilidades, centralizar la información y permitir el seguimiento del estado de las tareas.

Con base en este análisis, el sistema propuesto busca intervenir las variables más influyentes mediante funcionalidades como creación de grupos familiares, asignación de tareas, estados de seguimiento, roles diferenciados y registro de información relevante para la gestión del hogar.

## Lluvia de problemas

Considerando la gestión de tareas en hogares o grupos compartidos, y partiendo de situaciones reales, se identifican los siguientes problemas:

* Usuarios que aceptan tareas pero no las realizan o las hacen fuera del tiempo establecido, afectando la dinámica del grupo.
* Algunas personas terminan realizando más tareas que otras, generando sensación de injusticia.
* No hay claridad sobre quién es responsable de cada tarea en determinado momento.
* Las tareas no tienen un estado visible, por lo que no se sabe si están pendientes, en proceso o finalizadas.
* La comunicación sobre tareas se realiza en canales informales, lo que genera pérdida de información o malentendidos.
* No existe un historial de tareas realizadas que permita evaluar el desempeño de los usuarios.
* No hay incentivos claros para cumplir las tareas, lo que reduce la motivación.
* Se presentan conflictos cuando varias personas creen estar encargadas de la misma tarea o cuando nadie la asume.
* Las tareas no están organizadas por prioridad, lo que hace que algunas importantes se posterguen.
* No hay mecanismos de control o supervisión del cumplimiento de las tareas.
* Los usuarios no reciben recordatorios o alertas sobre tareas pendientes.
- La asignación de tareas se hace de manera manual y poco estructurada.

## Agrupación en categorías y definición

A partir de los problemas identificados, se agrupan en las siguientes categorías:

* Organización: Forma en que se asignan, distribuyen y estructuran las tareas dentro del grupo.
* Responsabilidad: Nivel de claridad y compromiso de los usuarios frente a las tareas asignadas.
* Seguimiento: Capacidad de monitorear el estado y progreso de las tareas.
* Comunicación: Flujo de información entre los usuarios sobre tareas, cambios o novedades.
* Motivación: Incentivos que influyen en el cumplimiento de las tareas.
* Control: Supervisión del cumplimiento y validación de las tareas realizadas.
* Clasificación: Organización de tareas según prioridad o tipo.
* Trazabilidad: Registro histórico de las acciones realizadas en el sistema.
* Automatización: Nivel en que el sistema apoya o reemplaza procesos manuales.
* Notificación: Capacidad de informar oportunamente a los usuarios sobre tareas o cambios.

## Asignación de grados a las categorías

De acuerdo con la frecuencia y relevancia de los problemas, se asignan los siguientes niveles:

* Alta Organización (la falta de estructura en la asignación es constante)
* Alta Responsabilidad (hay confusión frecuente sobre encargados y cumplimiento)
* Alta Seguimiento (no existe control claro del estado de tareas)
* Alta Comunicación (la información es dispersa o poco clara)
* Alta Motivación (no hay incentivos que promuevan el cumplimiento)
* Media Control (existe cierta supervisión informal, pero no estructurada)
* Media Clasificación (las tareas no siempre están organizadas, pero no es crítico)
* Alta Trazabilidad (no hay registros históricos confiables)
* Alta Automatización (los procesos dependen completamente de acciones manuales)
* Alta Notificación (no hay recordatorios ni alertas oportunas)

## Identificadores de variables

| Identificador | Variable |
|---|---|
| AORG | Alta Organización |
| ARES | Alta Responsabilidad |
| ASEG | Alta Seguimiento |
| ACOM | Alta Comunicación |
| AMOT | Alta Motivación |
| MCON | Medio Control |
| MCLA | Medio Clasificación |
| ATRAZ | Alta Trazabilidad |
| AAUTO | Alta Automatización |
| ANOT | Alta Notificación |

## Matriz de influencia

Se analiza cómo cada variable influye sobre las demás:

| Variable | AORG | ARES | ASEG | ACOM | AMOT | MCON | ATRAZ | ANOT | Total Activo |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| AORG | 0 | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 16 |
| ARES | 2 | 0 | 3 | 2 | 3 | 2 | 1 | 1 | 14 |
| ASEG | 1 | 3 | 0 | 2 | 2 | 3 | 2 | 2 | 15 |
| ACOM | 2 | 3 | 2 | 0 | 2 | 2 | 2 | 3 | 16 |
| AMOT | 1 | 3 | 2 | 1 | 0 | 1 | 1 | 1 | 10 |
| MCON | 1 | 2 | 3 | 1 | 1 | 0 | 2 | 1 | 11 |
| ATRAZ | 1 | 2 | 2 | 1 | 1 | 2 | 0 | 1 | 10 |
| ANOT | 1 | 2 | 2 | 2 | 2 | 1 | 1 | 0 | 11 |
| Total Pasivo | 9 | 18 | 17 | 11 | 13 | 13 | 11 | 11 |  |

Valores:

| Valor | Significado |
|---:|---|
| 0 | Sin influencia |
| 1 | Baja |
| 2 | Media |
| 3 | Alta |

## Cálculos

Cociente C = Activo / Pasivo

| Variable | Activo | Pasivo | C |
|---|---:|---:|---:|
| AORG | 16 | 9 | 1.78 |
| ARES | 14 | 18 | 0.78 |
| ASEG | 15 | 17 | 0.88 |
| ACOM | 16 | 11 | 1.45 |
| AMOT | 10 | 13 | 0.77 |
| MCON | 11 | 13 | 0.85 |
| ATRAZ | 10 | 11 | 0.91 |
| ANOT | 11 | 11 | 1.00 |

Producto P = Activo × Pasivo

| Variable | Producto P |
|---|---:|
| AORG | 144 |
| ARES | 252 |
| ASEG | 255 |
| ACOM | 176 |
| AMOT | 130 |
| MCON | 143 |
| ATRAZ | 110 |
| ANOT | 121 |

## Totales y análisis

A partir de la matriz se identifican:

* Variable más activa (mayor C):
Organización (AORG): es la que más impacto genera en el sistema (estrategia principal de solución).

* Variables críticas (mayor producto P):
- Seguimiento (ASEG)
- Responsabilidad (ARES)
( son el corazón del problema, si fallan, todo falla)

* Variables intermedias importantes:
Comunicación (ACOM)

Variables reactivas:
Control, Trazabilidad, Notificación
(dependen de las anteriores, mejoran cuando mejoras organización y seguimiento)

## Clasificación de variables

* Activas (alta influencia, baja dependencia):
Organización, Comunicación, Automatización

* Críticas (alta influencia y alta dependencia):
Seguimiento, Responsabilidad

* Reactivas (baja influencia, alta dependencia):
Control, Trazabilidad, Notificación

* Indiferentes (baja influencia y baja dependencia):
Clasificación

## Conclusión del análisis sistémico

El análisis evidencia que los principales problemas del sistema no dependen únicamente de la asignación de tareas, sino de un conjunto de factores interrelacionados, donde destacan la organización, la comunicación y la falta de seguimiento.

Se observa que variables como la organización y la comunicación tienen un alto impacto en el sistema, por lo que intervenir puede generar mejoras significativas. Por otro lado, variables como el seguimiento y la responsabilidad son críticas, ya que dependen de otras pero también afectan directamente el funcionamiento del sistema.

Con base en este análisis, se propone el desarrollo de un sistema que centralice la gestión de tareas, permita asignar responsabilidades de forma clara, incorpore estados para el seguimiento, facilite la comunicación entre usuarios y establezca mecanismos de motivación como puntajes y rachas.

La solución busca intervenir principalmente las variables activas del sistema, generando un efecto positivo en las variables críticas y mejorando así la eficiencia, organización y convivencia dentro de los grupos.

---

## 2. Modelo conceptual (dominio)

El modelo conceptual del sistema se representa mediante un modelo relacional que permite estructurar de forma organizada la información necesaria para la gestión de tareas domésticas dentro de grupos familiares. Este modelo fue diseñado a partir de las historias de usuario definidas, garantizando que cada entidad y relación responda directamente a las necesidades funcionales del sistema.

En el núcleo del modelo se encuentran las entidades principales: usuarios, grupos familiares y tareas. La tabla de usuarios almacena la información básica de cada persona registrada en el sistema, incluyendo sus credenciales y datos de perfil. La tabla de grupos representa los hogares o entornos colaborativos donde se gestionan las tareas domésticas.

La relación entre usuarios y grupos se maneja mediante una entidad intermedia de membresía (miembros del grupo), lo cual permite modelar correctamente una relación de muchos a muchos, donde un usuario puede pertenecer a un grupo y un grupo puede tener múltiples usuarios. Esta entidad adicional permite almacenar atributos relevantes como el rol del usuario dentro del grupo, su puntaje acumulado y su racha, lo cual no sería posible si la relación se modelara de forma directa.

La entidad de tareas constituye el componente central del sistema, ya que permite representar las actividades domésticas asignadas dentro de un grupo. Cada tarea se encuentra asociada a un grupo y a un usuario responsable, y contiene información como título, descripción, fecha límite y estado actual. A su vez, las tareas se relacionan con tablas de catálogo como estados, prioridades y categorías, las cuales se gestionan de forma independiente para evitar inconsistencias y permitir la reutilización de valores.

Siguiendo buenas prácticas de diseño de bases de datos, todos los valores que representan listas finitas (como estados, prioridades y roles) se modelan como tablas independientes, lo que garantiza integridad referencial y facilita la evolución del sistema. Adicionalmente, se incluye una tabla de categorías de estado que permite agrupar los estados en niveles más abstractos, lo que aporta flexibilidad al sistema.

En cuanto a las reglas de negocio, se incorporan tablas adicionales para gestionar configuraciones como puntajes, rachas y posibles recompensas. Estas tablas permiten desacoplar la lógica de negocio del código del sistema, facilitando la modificación de condiciones sin necesidad de realizar cambios en la implementación.

El modelo también contempla la gestión de comentarios asociados a tareas, lo que permite mantener un historial de interacción entre los usuarios dentro del contexto de cada actividad. Esto fortalece la trazabilidad del sistema sin necesidad de crear estructuras redundantes.

En conjunto, este modelo relacional garantiza consistencia, integridad y escalabilidad, permitiendo que el sistema soporte correctamente las funcionalidades definidas en las historias de usuario. Además, su diseño basado en relaciones claras y normalización adecuada facilita el mantenimiento, la extensión futura del sistema y la implementación eficiente en una base de datos relacional.

![Diagrama relacional](https://drive.google.com/uc?export=view&id=1xL9HsA_Wwhj6Q_kJOvFqgIpdaPEmpAMw)

![Diagrama MER clásico](https://drive.google.com/uc?export=view&id=1QKey4VfkuG7U4slm0JyExiOSMPaJdwrM)

---

## 3. Diagramas de Casos de Uso

El diagrama de casos de uso representa las principales funcionalidades del sistema de gestión de tareas domésticas, identificando dos actores principales: el usuario y el administrador del grupo. Aunque ambos actores comparten ciertas funcionalidades básicas, como la gestión de tareas, se diferencian en sus permisos y responsabilidades dentro del sistema.

El usuario general puede registrarse, iniciar sesión, unirse a un grupo mediante un código de invitación, visualizar las tareas asignadas, actualizar su estado, comentar y consultar su puntaje y racha. Por otro lado, el administrador del grupo posee capacidades adicionales como la creación del grupo, la generación de códigos de invitación, la asignación de tareas, la definición de prioridades y la gestión de los miembros.

A nivel de interacción, varios casos de uso están relacionados entre sí. Por ejemplo, el caso “Unirse a grupo” depende directamente de la funcionalidad de “Generar código de invitación”, lo que implica una relación implícita entre ambos procesos. De igual forma, la gestión de tareas involucra múltiples acciones como asignar, actualizar estado y comentar, que pueden interpretarse como extensiones del flujo principal de administración de tareas.

Este diagrama permite visualizar claramente la separación de responsabilidades y los permisos dentro del sistema, facilitando la comprensión del alcance funcional definido en las historias de usuario.

![Diagrama casos de uso](https://drive.google.com/uc?export=view&id=1GJ712M0ehuvSGrHYQc8CSWEx8SbjrupU)

---

## 4. Diagrama de Procesos

Para el Sistema de Gestión de Tareas Domésticas, el siguiente diagrama de procesos modela el flujo general de la aplicación bajo el estándar BPMN 2.0. El diagrama está organizado en cuatro carriles que representan los actores principales del sistema: el usuario no autenticado, el sistema, el administrador del grupo familiar y el miembro del grupo familiar.

El flujo inicia con el acceso y autenticación del usuario, continúa con la configuración del grupo familiar y la gestión de tareas domésticas, incluyendo su ciclo de vida completo desde la creación hasta el vencimiento o completitud, y finaliza con la consulta de reportes e historial de desempeño. Cada acción está alineada con las épicas e historias de usuario definidas en el backlog del proyecto.

## Estructura y organización del diagrama

El diagrama se organiza en cuatro carriles horizontales o swimlanes que representan los actores del sistema:

CARRIL 1 - USUARIO NO AUTENTICADO: Representa todas las acciones que realiza el usuario antes de autenticarse y durante su interacción con el sistema. Incluye el registro inicial con email, nombre, contraseña y PIN de seguridad, el inicio de sesión, el acceso a funcionalidades del sistema, la visualización de tareas asignadas, y el cierre de sesión.

CARRIL 2 - SISTEMA: Centraliza todas las operaciones de lógica de negocio, validaciones y acceso a datos que se ejecutan automáticamente. Valida existencia de usuarios, verifica credenciales contra la base de datos, genera y almacena tokens de sesión con expiración de 15 minutos, monitorea continuamente el tiempo de la sesión, realiza notificaciones a miembros sobre nuevas tareas, consulta la tabla de tarifa interna para asignar puntos según prioridad, registra historial de cambios y gestiona eventos del sistema.

CARRIL 3 - ADMINISTRADOR DEL GRUPO FAMILIAR: Modela las acciones exclusivas del administrador del grupo. Incluye crear el grupo familiar con nombre único, generar códigos de invitación para agregar miembros, crear nuevas tareas con título, descripción, asignación a miembros, prioridad y fecha límite, cambiar el estado de cualquier tarea (no solo las asignadas a él), visualizar reportes completos del grupo, acceder al historial de desempeño de todos los miembros, reabrir tareas vencidas cuando sea necesario, y gestionar permisos del grupo.

CARRIL 4 - MIEMBRO DEL GRUPO FAMILIAR: Representa las acciones que realizan los miembros que se unieron al grupo. Incluye unirse al grupo usando un código de invitación, visualizar el tablero con las tareas asignadas personalmente, cambiar el estado de sus propias tareas desde PENDIENTE a EN_PROGRESO y luego a COMPLETADA, agregar comentarios a sus tareas, visualizar su historial personal de desempeño, consultar sus puntos acumulados y rachas de completación, y recibir notificaciones de nuevas tareas asignadas.

## Flujos principales y procesos

FASE 1 - AUTENTICACIÓN Y ACCESO: El usuario no autenticado accede a la aplicación. El sistema verifica si el usuario ya existe en la base de datos. Si es un usuario nuevo, debe completar un formulario de registro ingresando email, nombre, contraseña y PIN de seguridad. El sistema valida que el email sea único en la base de datos, encripta la contraseña usando algoritmo BCrypt, y almacena los datos. Si el usuario ya existe, procede directamente a ingresar email y contraseña. El sistema valida las credenciales contra la base de datos. Si son válidas, genera un token UUID único con expiración de 15 minutos, lo almacena en la tabla de sesiones junto con la fecha de creación y expiración, y redirige al usuario al tablero principal. El sistema monitorea continuamente el tiempo de la sesión, y si transcurren 15 minutos sin actividad, invalida el token automáticamente. Si las credenciales son inválidas, muestra un mensaje de error y permite reintentar.

FASE 2 - GESTIÓN DE GRUPO FAMILIAR: Una vez autenticado, el sistema verifica si el usuario ya pertenece a un grupo familiar. Si ya es miembro, lo redirige directamente al tablero del grupo. Si no pertenece a ningún grupo, le presenta dos opciones.
Opción A - Crear grupo nuevo: El usuario administrador ingresa el nombre del grupo. El sistema valida que sea único en la base de datos. Una vez validado, el sistema crea el grupo, asigna automáticamente el rol de ADMINISTRADOR al creador, genera un código de invitación único (por ejemplo ABC123XYZ), lo almacena con estado activo, y lo muestra al administrador para que pueda compartirlo con otros miembros de la familia. El administrador accede inmediatamente al tablero del grupo.
Opción B - Unirse a grupo existente: El usuario ingresa un código de invitación recibido del administrador. El sistema valida que el código exista en la base de datos, que esté activo (no expirado), y que el usuario no sea ya miembro de ese grupo. Si todas las validaciones pasan, el sistema agrega el usuario como MIEMBRO del grupo (asignando automáticamente el rol correspondiente) y lo redirige al tablero. Si cualquier validación falla, muestra un mensaje de error indicando si el código es inválido, expirado u otro problema.

FASE 3 - CREACIÓN DE TAREAS: El administrador del grupo accede al tablero y hace clic en crear nueva tarea. Completa un formulario con título (obligatorio), descripción (obligatorio), selecciona el miembro al que asignar la tarea (obligatorio), elige la prioridad (Alta, Media o Baja - obligatorio), e ingresa la fecha límite (obligatorio, debe ser una fecha futura). El sistema valida que todos los campos estén completos y que la fecha límite sea válida (futura). Si pasa la validación, el sistema crea la tarea en la base de datos con estado inicial PENDIENTE, registra la fecha y hora de creación, notifica al miembro asignado que tiene una nueva tarea, y muestra la tarea en el tablero en la columna PENDIENTE. Si la validación falla porque falta información, muestra un mensaje de error especificando qué campo debe completarse.

FASE 4 - CAMBIO DE ESTADO DE TAREAS: El tablero muestra todas las tareas organizadas en cuatro columnas según su estado: PENDIENTE (tareas sin empezar), EN_PROGRESO (tareas en ejecución), COMPLETADA (tareas finalizadas), y VENCIDA (tareas cuya fecha límite pasó sin completarse).
Para MIEMBRO: El miembro visualiza solo las tareas asignadas a él. Puede cambiar el estado de sus tareas mediante drag-drop o botones, con las transiciones permitidas: PENDIENTE a EN_PROGRESO (cuando comienza) y EN_PROGRESO a COMPLETADA (cuando termina). Al cambiar estado, puede agregar opcionalmente un comentario. El sistema valida que la transición sea válida, actualiza el estado en la base de datos, y registra la fecha y hora del cambio. Si el nuevo estado es COMPLETADA, el sistema consulta la tabla interna de tarifa, que mapea cada nivel de prioridad a puntos: prioridad Alta = 15 puntos, Media = 10 puntos, Baja = 5 puntos. El sistema suma automáticamente estos puntos al puntaje acumulado del miembro, actualiza su racha (streak) si ha completado tareas consecutivamente, registra el logro, la tarea se mueve a la columna COMPLETADA, y el sistema notifica al administrador de la completación.
Para ADMINISTRADOR: El administrador visualiza el tablero completo de todas las tareas del grupo, sin restricciones. Puede cambiar el estado de cualquier tarea, incluyendo reabrir tareas VENCIDAS si es necesario establecer una nueva fecha límite. Al cambiar estado, puede agregar comentarios, el sistema valida y actualiza en la base de datos, calcula puntos si corresponde, y el cambio se refleja inmediatamente en el tablero.

FASE 5 - MONITOREO AUTOMÁTICO DE TAREAS VENCIDAS: El sistema revisa automáticamente cada tarea PENDIENTE y EN_PROGRESO diariamente (o en tiempo real según configuración). Para cada tarea, compara la fecha límite actual con la fecha actual del sistema. Si la fecha límite ya pasó, el sistema cambia automáticamente el estado de la tarea a VENCIDA, notifica al miembro asignado que su tarea se venció, y la tarea se mueve a la columna VENCIDA en el tablero donde aparecerá en rojo o con indicador de vencimiento. A partir de ese momento, la tarea no puede ser completada normalmente para obtener puntos. Solo el administrador puede reabrir una tarea vencida, en cuyo caso establece una nueva fecha límite y la tarea vuelve al estado PENDIENTE.

FASE 6 - REPORTES E HISTORIAL DE DESEMPEÑO: El sistema mantiene un registro completo y detallado de todas las acciones. Para cada miembro individual, registra total de tareas completadas en el período, puntaje acumulado (suma de todos los puntos ganados), racha actual (número de tareas completadas consecutivamente sin romper la cadena), historial detallado de cada tarea completada con fecha, puntos obtenidos, comentarios realizados, cambios de estado con marcas de tiempo exactas, y tasas de desempeño expresadas como porcentaje de tareas completadas versus total de tareas asignadas. Para el administrador, el sistema genera un resumen consolidado de todos los miembros, una comparativa de desempeño entre miembros, lista de tareas vencidas sin completar, trazabilidad completa de quién creó cada tarea, cuándo fue asignada, todos los cambios de estado con timestamps, comentarios de cada usuario, puntos asignados, y estadísticas generales del grupo familiar.

FASE 7 - CIERRE DE SESIÓN: El usuario hace clic en cerrar sesión. El sistema invalida el token de sesión en la base de datos, marca la sesión como terminada, el cliente limpia todos los datos de sesión almacenados (localStorage, sessionStorage, cookies), y redirige al usuario a la pantalla de login. Si la sesión expira automáticamente por los 15 minutos de inactividad, el sistema invalida el token automáticamente y la siguiente acción del usuario lo redirige a login con un mensaje indicando que la sesión expiró por timeout.

## Desiciones y compuertas XOR

* ¿Usuario existe? - Determina si el usuario es nuevo (requiere registro) o ya está registrado (procede a login).
* ¿Credenciales válidas? - Valida que email y contraseña sean correctos. Si sí, genera token y acceso. Si no, muestra error.
* ¿Usuario pertenece a grupo? - Verifica si el usuario ya es miembro de algún grupo. Si sí, acceso directo al tablero. Si no, debe crear o unirse.
* ¿Crear o unirse? - El usuario decide entre crear un nuevo grupo o unirse a uno existente.
* ¿Código válido? - Valida el código de invitación: existencia, vigencia y no duplicidad de membresía.
* ¿Datos válidos? - Valida que todos los campos obligatorios de la tarea estén completos y sean válidos.
* ¿Transición de estado válida? - Valida que el cambio de estado solicitado sea permitido según el rol y el estado actual.
* ¿Estado = COMPLETADA? - Determina si la tarea fue completada para ejecutar el cálculo de puntos y actualización de racha.
* ¿Tarea vencida? - Revisa si la fecha límite pasó para cambiar automáticamente a estado VENCIDA.
* ¿Miembro o Admin? - Diferencia los permisos y acciones permitidas según el rol del usuario.

![Diagrama de procesos](https://drive.google.com/uc?export=view&id=1T6DGwyPaPO6pXfreXFdemTf_hnHf1HRA)

### PDF Diagrama de Procesos: 
https://drive.google.com/file/d/1teD_hr_C93U0JRPwGNCHk2bC-ZzL-SKJ/view?usp=sharing 

### Link del diagrama en línea:  
https://lucid.app/lucidchart/f9863759-34ec-4ee0-b849-f1a0c7073b52/edit