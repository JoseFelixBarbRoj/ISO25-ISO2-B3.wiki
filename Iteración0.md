🧩 **Supuestos para la planificación**

A continuación, se detallarán los supuestos necesarios para elaborar la planificación del proyecto de desarrollo software siguiendo la metodología Proceso Unificado de Desarrollo (PUD).
En caso de conflictos en el posterior desarrollo del proyecto, se dará prioridad a estos supuestos, puesto que una modificación en los mismos obligaría a volver a planificar el proyecto de desarrollo por completo.

🔹 **Supuestos generales**

-Cada requisito especificado en la especificación de requisitos del sistema se corresponderá con un único caso de uso.
→ Mapeo 1:1 de requisitos a casos de uso.

-Un caso de uso se realizará en una sola iteración, es decir, se realizará un mapeo 1:1 de casos de uso a iteraciones del PUD.
→ No se pueden solapar casos de uso diferentes en la misma iteración.

-No se puede terminar una iteración y empezar otra en el mismo día.

-Al tener una arquitectura cliente-servidor, los requisitos (y los casos de uso) se referirán en realidad a grupos funcionales, es decir, un caso de uso involucrará tanto al servidor como al cliente.
→ No habrá casos de uso específicos para el servidor o para el cliente; ambos componentes se desarrollarán conjuntamente en cada caso de uso (en cada iteración).

-Aunque trabajaremos con grupos funcionales, por simplicidad, nos referiremos a cada uno de ellos como caso de uso. Esto es simplemente una cuestión terminológica.

-El equipo estará dividido en roles:

* 1 experto en captura de requisitos

* 1 analista

* 1 diseñador

* 2 programadores

* 1 tester

-Cada disciplina de ingeniería (RADIP) solo podrá ser realizada por el correspondiente experto.

-Al haber dos programadores, la implementación puede ser distribuida entre ambos.
El resto de tareas solo las puede realizar una persona (la que tenga conocimiento de la disciplina).

-Debido a las restricciones del PUD, no se puede iniciar una disciplina sin haber finalizado la anterior.
Ejemplo: no se puede hacer el diseño sin haber terminado el análisis.

-Se trabajará 5 días a la semana (lunes a viernes), incluyendo festivos.

-La jornada laboral será de 8 horas.

-Todos los roles perciben el mismo salario: 25 € / hora.

-La fecha de inicio del proyecto será el 29 de octubre de 2025.

-Fase de Inicio (PUD) → Iteración inicial (it0) de 3 días laborales (8 h/día).
Salidas: plan de proyecto y modelo de casos de uso.

-Fase de Transición (PUD) → Iteración final (itf) de 1 semana laboral (5 días) (8 h/día).

🔹**Priorización de los casos de uso**

La prioridad de los casos de uso irá desde 1 (más alta) hasta 4 (más baja).



<!--StartFragment--><html><head></head><body>
Prioridad | Descripción
-- | --
1 | Parte de la arquitectura del sistema. Se desarrollan en la fase de elaboración.
2 | Funcionalidades básicas del sistema. Se implementan en las primeras iteraciones de la fase de construcción.
3 | Funcionalidades complementarias. Se desarrollan en las iteraciones intermedias de la construcción.
4 | Funcionalidades secundarias o de mejora. Se implementan en las últimas iteraciones.

</body></html><!--EndFragment-->




📋 **Especificación de requisitos**

**RF1:** El usuario debe realizar el inicio de sesión único con SSO para acceder al sistema.

**RF2:** Los estudiantes/docentes pueden buscar y consultar catálogos bibliográficos en general.

**RF3:** Los estudiantes/docentes pueden buscar y consultar material bibliográfico de las asignaturas matriculadas/impartidas.

**RF4:** El estudiante/docente puede reservar y renovar préstamos del material bibliográfico ofrecido.

**RF5:** El estudiante/docente puede acceder a recursos electrónicos si verifica sus derechos.

**RF6:** El estudiante/docente puede gestionar el historial de préstamos de la biblioteca.

**RF7:** Los estudiantes/docentes pueden solicitar la adquisición de materiales bibliográficos (genéricos o específicos).

**RF8:** El estudiante/docente recibe notificaciones sobre vencimiento de préstamos y disponibilidad de reservas.

**RF9:** El estudiante/docente puede reservar espacios físicos (salas, puestos de estudio).

**RF10:** El estudiante puede solicitar préstamo de hardware (portátiles, tablets, etc.).

**RF11:** Los estudiantes/docentes pueden reunirse en grupos de estudio.

**RF12:** Los estudiantes/docentes pueden inscribirse en clubes de lectura (general o especializado).

**RF13:** Los docentes/investigadores gestionan la bibliografía recomendada de asignaturas.

**RF14:** Los docentes/investigadores gestionan bibliografías y suscripciones para proyectos de investigación.

**RF15:** Los docentes/investigadores gestionan los grupos de estudio.

**RF16:** Los docentes/investigadores pueden consultar estadísticas de uso de recursos.

**RF17:** Los docentes/investigadores acceden a recursos restringidos con cargo a proyectos.

**RF18:** Los docentes/investigadores solicitan estudios bibliométricos para convocatorias I+D.

**RF19:** El personal bibliotecario puede dar de alta o baja usuarios.

**RF20:** El personal bibliotecario puede dar de alta o baja registros bibliográficos.

**RF21:** El personal gestiona préstamos y devoluciones de libros.

**RF22:** El personal controla reservas y renovaciones.

**RF23:** El personal bibliotecario mantiene el inventario y seguimiento del material físico.


**RF24:** El personal genera informes de recursos hardware y/o electrónicos.

**RF25:** El administrador configura parámetros del sistema (políticas, horarios, etc.).

**RF26:** El administrador otorga roles y permisos.

**RF27:** El administrador genera auditorías de actividades.

**RF28:** El administrador integra el sistema de biblioteca con otros sistemas universitarios.

**RF29:** El administrador genera informes de estadísticas globales.

**RF30:** El administrador mantiene actualizado el sistema.

📊 **Horas necesarias por caso de uso y disciplina de ingeniería**


<!--StartFragment--><html><head></head><body>
RF# | CDU# | Prioridad | Requisitos | Análisis | Diseño | Impl. | Pruebas
-- | -- | -- | -- | -- | -- | -- | --
RF1 | CDU1 | 1 | 3 | 8 | 6 | 12 | 4
RF2 | CDU2 | 1 | 2 | 7 | 8 | 10 | 5
RF3 | CDU3 | 1 | 3 | 7 | 8 | 10 | 5
RF4 | CDU4 | 1 | 4 | 6 | 7 | 12 | 6
RF5 | CDU5 | 2 | 2 | 5 | 6 | 10 | 4
RF6 | CDU6 | 2 | 1 | 5 | 5 | 8 | 3
RF7 | CDU7 | 2 | 2 | 4 | 5 | 8 | 3
RF8 | CDU8 | 2 | 3 | 4 | 4 | 6 | 4
RF9 | CDU9 | 2 | 2 | 4 | 4 | 7 | 3
RF10 | CDU10 | 2 | 1 | 3 | 4 | 6 | 2
RF11 | CDU11 | 2 | 2 | 4 | 5 | 7 | 3
RF12 | CDU12 | 1 | 1 | 3 | 4 | 6 | 2
RF13 | CDU13 | 3 | 3 | 5 | 6 | 9 | 4
RF14 | CDU14 | 3 | 3 | 5 | 6 | 9 | 4
RF15 | CDU15 | 3 | 2 | 4 | 5 | 7 | 3
RF16 | CDU16 | 3 | 1 | 4 | 5 | 7 | 3
RF17 | CDU17 | 3 | 2 | 3 | 4 | 6 | 2
RF18 | CDU18 | 3 | 2 | 3 | 4 | 6 | 2
RF19 | CDU19 | 2 | 3 | 5 | 6 | 9 | 4
RF20 | CDU20 | 3 | 2 | 4 | 5 | 8 | 3
RF21 | CDU21 | 2 | 3 | 5 | 6 | 9 | 4
RF22 | CDU22 | 2 | 3 | 4 | 5 | 8 | 3
RF23 | CDU23 | 3 | 2 | 4 | 5 | 8 | 3
RF24 | CDU24 | 4 | 2 | 3 | 4 | 6 | 2
RF25 | CDU25 | 2 | 2 | 5 | 5 | 7 | 3
RF26 | CDU26 | 2 | 1 | 4 | 4 | 6 | 2
RF27 | CDU27 | 4 | 1 | 4 | 4 | 6 | 2
RF28 | CDU28 | 4 | 3 | 5 | 5 | 7 | 3
RF29 | CDU29 | 3 | 2 | 4 | 4 | 6 | 2
RF30 | CDU30 | 4 | 1 | 4 | 4 | 6 | 2

</body></html><!--EndFragment-->

**Nota:**
La arquitectura del sistema está definida por los casos de uso de prioridad 1 (CDU1–CDU4), tal como se establece en los supuestos.

**La versión 1.0** del producto, resultante del primer ciclo PUD, **deberá incluir los 10 primeros casos de uso.**


📊 **Planificación de iteraciones**

<!--StartFragment--><html><head></head><body>
Personas | It1 - Elaboración - CD1 |   |   |   |   | It2 - Elaboración - CD2 |   |   |   |   | It3 - Elaboración - CD3 |   |   |   |   | Totales |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste
Experto para la captura de requisitos | 3 |   |   |   |   | 2 |   |   |   |   | 3 |   |   |   |   | 8 | 200
Analista |   | 8 |   |   |   |   | 7 |   |   |   |   | 7 |   |   |   | 22 | 550
Diseñador |   |   | 6 |   |   |   |   | 8 |   |   |   |   | 8 |   |   | 22 | 550
Programador 1 |   |   |   | 6 |   |   |   |   | 5 |   |   |   |   | 5 |   | 16 | 400
Programador 2 |   |   |   | 6 |   |   |   |   | 5 |   |   |   |   | 5 |   | 16 | 400
Tester |   |   |   |   | 4 |   |   |   |   | 5 |   |   |   |   | 5 | 14 | 350
Total horas | 33 |   |   |   |   | 32 |   |   |   |   | 33 |   |   |   |   | 98 |  
Total Coste | 825 |   |   |   |   | 800 |   |   |   |   | 825 |   |   |   |   |   | 2450
Agenda | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   |   | 12

</body></html><!--EndFragment-->



<!--StartFragment--><html><head></head><body>
Personas | It4 - Elaboración - CD4 |   |   |   |   | It5 - Construcción - CD5 |   |   |   |   | It6 - Construcción - CD6 |   |   |   |   | Totales |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste
Experto para la captura de requisitos | 4 |   |   |   |   | 2 |   |   |   |   | 1 |   |   |   |   | 7 | 175
Analista |   | 6 |   |   |   |   | 5 |   |   |   |   | 5 |   |   |   | 16 | 400
Diseñador |   |   | 7 |   |   |   |   | 6 |   |   |   |   | 5 |   |   | 18 | 450
Programador 1 |   |   |   | 6 |   |   |   |   | 5 |   |   |   |   | 4 |   | 15 | 375
Programador 2 |   |   |   | 6 |   |   |   |   | 5 |   |   |   |   | 4 |   | 15 | 375
Tester |   |   |   |   | 6 |   |   |   |   | 4 |   |   |   |   | 3 | 13 | 325
Total horas | 35 |   |   |   |   | 27 |   |   |   |   | 22 |   |   |   |   | 84 |  
Total Coste | 875 |   |   |   |   | 675 |   |   |   |   | 550 |   |   |   |   |   | 2100
Agenda | 4 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   |   | 10

</body></html><!--EndFragment-->



<!--StartFragment--><html><head></head><body>
Personas | It7 - Construcción - CD7 |   |   |   |   | It8 - Construcción - CD8 |   |   |   |   | It9 - Construcción - CD9 |   |   |   |   | Totales |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste
Experto para la captura de requisitos | 2 |   |   |   |   | 3 |   |   |   |   | 2 |   |   |   |   | 7 | 175
Analista |   | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   |   |   | 12 | 300
Diseñador |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   |   | 13 | 325
Programador 1 |   |   |   | 4 |   |   |   |   | 3 |   |   |   |   | 4 |   | 11 | 275
Programador 2 |   |   |   | 4 |   |   |   |   | 3 |   |   |   |   | 3 |   | 10 | 250
Tester |   |   |   |   | 3 |   |   |   |   | 4 |   |   |   |   | 3 | 10 | 250
Total horas | 22 |   |   |   |   | 21 |   |   |   |   | 20 |   |   |   |   | 63 |  
Total Coste | 550 |   |   |   |   | 525 |   |   |   |   | 500 |   |   |   |   |   | 1575
Agenda | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   |   | 9

</body></html><!--EndFragment-->



<!--StartFragment--><html><head></head><body>
Personas | It10 - Construcción - CD10 |   |   |   |   | Totales |  
-- | -- | -- | -- | -- | -- | -- | --
  | R | A | D | I | P | Horas | Coste
Experto para la captura de requisitos | 1 |   |   |   |   | 1 | 25
Analista |   | 3 |   |   |   | 3 | 75
Diseñador |   |   | 4 |   |   | 4 | 100
Programador 1 |   |   |   | 3 |   | 3 | 75
Programador 2 |   |   |   | 3 |   | 3 | 75
Tester |   |   |   |   | 2 | 2 | 50
Total horas | 16 |   |   |   |   | 16 |  
Total Coste | 400 |   |   |   |   |   | 400
Agenda | 2 |   |   |   |   |   | 2

</body></html><!--EndFragment-->

Por tanto, el esfuerzo en horas, así como el coste en euros y la agenda (días) necesarios para el **primer ciclo PUD (que incluye los 10 primeros casos de uso), **incluyendo** las fases de **inicio y transición** es:

| Concepto       | Valor  |
|----------------|--------|
| **Horas**      | 645    |
| **Coste (€)**  | 16125 |
| **Agenda (días)** | 41 |


🗓️ **Calendario del primer ciclo**

# 🗓️ Octubre 2025

| Do. | Lu. | Ma. | Mi. | Ju. | Vi. | Sá. |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|     |     | 1   |     | 2   | 3   | 4   |
| 5   | 6   | 7   | 8   | 9   | 10  | 11  |
| 12  | 13  | 14  | 15  | 16  | 17  | 18  |
| 19  | 20  | 21  | 22  | 23  | 24  | 25  |
| 26  | 27  | 28  | <div style="background-color:#a3f7a3; border-radius:4px; padding:4px;">29<br><b>Inicio</b></div> | <div style="background-color:#a3f7a3; border-radius:4px; padding:4px;">30<br><b>Inicio</b></div> | <div style="background-color:#a3f7a3; border-radius:4px; padding:4px;">31<br><b>Inicio</b></div> |     |

