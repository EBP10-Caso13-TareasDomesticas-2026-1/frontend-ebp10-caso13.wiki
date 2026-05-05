# 1. Contexto y Objetivos

## Propósito del Proyecto

El proyecto tiene como propósito dar solución a la falta de organización en la gestión de tareas dentro de grupos, especialmente en contextos como hogares o espacios compartidos. En estas situaciones, es común que las responsabilidades no estén claramente definidas, lo que genera desorden, incumplimiento y, en muchos casos, conflictos entre los integrantes. 

A partir de esta problemática, se propone el desarrollo de un sistema que permita estructurar la asignación de tareas, facilitar el seguimiento de su cumplimiento y mejorar la comunicación entre los miembros del grupo. Además, se busca incorporar mecanismos que fomenten la participación, como el uso de puntajes y rachas, con el fin de incentivar el compromiso de los usuarios. 

## Usuarios e Interesados

El sistema está dirigido principalmente a personas que comparten responsabilidades dentro de un mismo entorno, como familias, compañeros de vivienda o grupos de trabajo pequeños. Estos usuarios necesitan una herramienta que les permita organizar tareas de manera clara, conocer sus responsabilidades y hacer seguimiento a las actividades asignadas. Dentro de este grupo de usuarios se identifican dos perfiles principales: por un lado, los usuarios generales, quienes interactúan con el sistema consultando, actualizando y comentando tareas; y por otro, los administradores, que tienen la capacidad de crear grupos, asignar tareas y gestionar a los miembros.

Entre las principales necesidades se encuentran la facilidad de uso, la claridad en la asignación de tareas y la posibilidad de visualizar el estado de las mismas. Sin embargo, también existen algunos obstáculos, como la resistencia al uso de nuevas herramientas, la falta de hábito en la organización digital y la necesidad de que el sistema sea intuitivo para no generar confusión.

Además de los usuarios finales, también se consideran interesados indirectos, como los docentes o evaluadores del proyecto, quienes buscan que la solución esté bien estructurada, cumpla con los requerimientos y refleje una adecuada aplicación de los conceptos.

## Objetivos del Sistema y Alcance del Módulo

El objetivo principal del sistema es facilitar la gestión de tareas dentro de grupos, permitiendo organizar, asignar y hacer seguimiento a las actividades de manera eficiente. Para lograrlo, el sistema contempla funcionalidades como la creación de grupos, la asignación de tareas, la actualización de estados, la interacción mediante comentarios y la visualización de puntajes y rachas.

De manera más específica, se busca:
* Diseñar una aplicación web que permita registrar usuarios, autenticar el acceso y gestionar la información básica de cada cuenta dentro del sistema.
* Permitir la creación de grupos familiares, donde un usuario pueda asumir el rol de administrador e invitar a otros miembros mediante un código de acceso.
* Facilitar la creación, asignación y seguimiento de tareas domésticas dentro de un grupo familiar, considerando estados, prioridades y fechas límite.
* Definir un modelo de datos relacional que represente adecuadamente usuarios, grupos, miembros, roles, tareas, estados, prioridades, categorías y reglas asociadas al sistema.
* Establecer una arquitectura inicial que separe responsabilidades entre componentes, servicios, repositorios y entidades, favoreciendo la mantenibilidad del proyecto.
* Incorporar criterios de diseño orientados a la usabilidad, claridad visual y facilidad de interacción para los usuarios finales.

El alcance del sistema comprende el desarrollo de una aplicación web básica para la gestión de tareas domésticas en grupos familiares. En esta primera versión, el sistema permitirá el registro e inicio de sesión de usuarios, la creación de grupos familiares, la invitación de miembros mediante códigos, la gestión básica de usuarios dentro del grupo y la base funcional para la administración de tareas domésticas.

El sistema contempla dos roles principales: administrador del grupo familiar y miembro del grupo. El administrador podrá crear el grupo, invitar miembros y gestionar las tareas del hogar. El miembro podrá consultar sus responsabilidades y participar en el seguimiento de las tareas asignadas.

El proyecto no contempla, en esta etapa, integraciones externas, notificaciones en tiempo real, pagos, servicios de terceros ni funcionalidades avanzadas de inteligencia artificial. El enfoque principal es consolidar una solución funcional, clara y mantenible, que pueda ampliarse en futuros sprints.


## Visión del Producto

El producto final se concibe como una aplicación sencilla, intuitiva y accesible, que permita a los usuarios gestionar sus responsabilidades de manera organizada y eficiente. Se espera que la interfaz sea clara, facilitando la interacción incluso para usuarios con poca experiencia en herramientas digitales. A nivel funcional, se proyecta un sistema donde los usuarios puedan unirse a grupos mediante códigos, visualizar sus tareas asignadas, actualizar su estado y participar mediante comentarios. Asimismo, se espera que el sistema incorpore elementos de motivación, como puntajes y rachas, que hagan más dinámico el proceso de cumplimiento de tareas. 

En general, la visión del producto apunta a convertirse en una herramienta útil para mejorar la convivencia y la organización en grupos, promoviendo la responsabilidad compartida y el trabajo colaborativo.