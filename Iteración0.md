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

🔹 Priorización de los casos de uso

La prioridad de los casos de uso irá desde 1 (más alta) hasta 4 (más baja).

<html>
<body>
<!--StartFragment--><html><head></head><body>
Prioridad | Descripción
-- | --
1 | Parte de la arquitectura del sistema. Se desarrollan en la fase de elaboración.
2 | Funcionalidades básicas del sistema. Se implementan en las primeras iteraciones de la fase de construcción.
3 | Funcionalidades complementarias. Se desarrollan en las iteraciones intermedias de la construcción.
4 | Funcionalidades secundarias o de mejora. Se implementan en las últimas iteraciones.

</body></html><!--EndFragment-->
</body>
</html>