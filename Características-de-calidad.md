En este apartado, discutiremos las características de calidad que deberá de tener el sistema desarrollado, considerando tanto la adecuación funcional como aspectos no funcionales. 

---

## Seguridad

**Por qué la elegimos:**  
El sistema maneja SSO (RF1), derechos sobre recursos (RF5, RF17), trazas y auditorías (RF27), y roles/permisos (RF26) para múltiples perfiles y operaciones sensibles (RF19–RF23). Sin confidencialidad, integridad, no repudio, responsabilidad y autenticidad no hay confianza. 

**Cómo implementarla:**  
- Implementar un sistema que compruebe la identidad de cada usuario (autenticidad) y aplique permisos por rol visibles.  
- Implementar sistemas que protejan y cifren los datos personales y de investigación (confidencialidad).  
- Implementar un sistema de verificación capaz de detectar cambios indebidos en los datos (integridad).  
- Crear algo que deje constancia de quién hizo qué y cuándo y no permita negar acciones (responsabilidad y no repudio).  

**Evaluación:**  
Auditorías sin hallazgos críticos, revisión de muestras de trazas completas, ≥99% de accesos indebidos bloqueados y recorrido de casos por rol sin “huecos” de autorización.  

---

## Fiabilidad

**Por qué la elegimos:**  
Préstamos, reservas, renovaciones, notificaciones e integraciones (RF4, RF8–RF11, RF21–RF22, RF28) deben funcionar siempre. Aquí importan madurez, disponibilidad, tolerancia a fallos y capacidad de recuperación. Al fin y al cabo, el sistema que se pide implementar es un sistema de gestión donde se realizan transacciones que deben realizarse de forma adecuada.  

**Cómo implementarla:**  
- Implementar mecanismos que permitan mantener operativas las tareas esenciales, aunque falle una parte (tolerancia a fallos).  
- Implementar un mecanismo que reintente entregas de notificaciones y operaciones.  
- Implementar un sistema de rollback, que permita recuperar el servicio y los datos recientes (capacidad de recuperación).  
- Planificar mantenimientos fuera de hora punta y disponer de sistemas de notificación de incidencias en tiempo real (madurez y disponibilidad).  

**Evaluación:**  
Objetivo de disponibilidad mensual ≥ 99%, tiempo medio de recuperación acotado (p. ej. < 1 h en servicios críticos) y simulacros de fallo donde el sistema vuelve al estado operativo sin perder reservas/préstamos.  

---

## Capacidad de uso

**Por qué la elegimos:**  
La mayoría de las interacciones son de estudiantes y docentes (RF2–RF12). Si las tareas frecuentes no son evidentes, baja la adopción y sube el soporte. La capacidad de uso incluye reconocer su adecuación, ser usado, protección contra errores, estética, aprendizaje y accesibilidad.  

**Cómo implementarla:**  
- Implementar desde el inicio atajos a las tareas clave (búsqueda, reservar, renovar).  
- Implementar un sistema o una navegación que guíe paso a paso y permita deshacer/confirmar para evitar errores.  
- Diseñar y mantener una interfaz limpia y coherente, con una correcta disposición de sus elementos.  
- Mostrar ayudas breves y ejemplos (tooltips para ayuda contextual y documentación del sistema para ayuda general).  
- Diseñar el sistema para que pueda usarse con teclado, lectores y buen contraste en diferentes dispositivos.  

**Evaluación:**  
Pruebas con usuarios: tareas clave en < 1 minuto, cuestionario de satisfacción y verificación de accesibilidad nivel AA en pantallas principales.  

---

Para la gestión de calidad hemos supuesto que la consideración de las anteriores características de la calidad tendrá un efecto equivalente al aumento en un 25% del esfuerzo de todas las disciplinas en todas las iteraciones, a continuación, está el resultado de este aumento en las iteraciones:



| Personas                          | It1 - Elaboración - CD1 |   |   |   |   | It2 - Elaboración - CD2 |   |   |   |   | It3 - Elaboración - CD3 |   |   |   |   | Totales |   |
|----------------------------------|-----------------------|---|---|---|---|------------------------|---|---|---|---|------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 4 |   |   |   |   | 3 |   |   |   |   | 4 |   |   |   |   | 11 | 275 |
| Analista                          |   | 10 |   |   |   |   | 9 |   |   |   |   | 9 |   |   |   | 28 | 700 |
| Diseñador                         |   |   | 8 |   |   |   |   | 10 |   |   |   |   | 10 |   |   | 28 | 700 |
| Programador 1                     |   |   |   | 8 |   |   |   |   | 7 |   |   |   |   | 7 |   | 22 | 550 |
| Programador 2                     |   |   |   | 8 |   |   |   |   | 7 |   |   |   |   | 7 |   | 22 | 550 |
| Tester                            |   |   |   |   | 5 |   |   |   |   | 7 |   |   |   |   | 7 | 19 | 475 |
| **Total horas**                   | 43 |   |   |   |   | 43 |   |   |   |   | 44 |   |   |   |   | 130 |   |
| **Total coste**                   | 1075 |   |   |   |   | 1075 |   |   |   |   | 1100 |   |   |   |   | 3250 |   |
| **Agenda**                        | 5 |   |   |   |   | 5 |   |   |   |   | 5 |   |   |   |   | 15 |   |


| Personas                          | It4 - Elaboración - CD4 |   |   |   |   | It5 - Construcción - CD5 |   |   |   |   | It6 - Construcción - CD6 |   |   |   |   | Totales |   |
|----------------------------------|-----------------------|---|---|---|---|------------------------|---|---|---|---|------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 5 |   |   |   |   | 3 |   |   |   |   | 2 |   |   |   |   | 10 | 250 |
| Analista                          |   | 8 |   |   |   |   | 7 |   |   |   |   | 7 |   |   |   | 22 | 550 |
| Diseñador                         |   |   | 9 |   |   |   |   | 8 |   |   |   |   | 7 |   |   | 24 | 600 |
| Programador 1                     |   |   |   | 8 |   |   |   |   | 7 |   |   |   |   | 5 |   | 20 | 500 |
| Programador 2                     |   |   |   | 8 |   |   |   |   | 7 |   |   |   |   | 5 |   | 20 | 500 |
| Tester                            |   |   |   |   | 8 |   |   |   |   | 5 |   |   |   |   | 4 | 17 | 425 |
| **Total horas**                   | 46 |   |   |   |   | 37 |   |   |   |   | 30 |   |   |   |   | 113 |   |
| **Total coste**                   | 1150 |   |   |   |   | 925 |   |   |   |   | 750 |   |   |   |   | 2825 |   |
| **Agenda**                        | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 13 |   |


| Personas                          | It7 - Construcción - CD7 |   |   |   |   | It8 - Construcción - CD8 |   |   |   |   | It9 - Construcción - CD9 |   |   |   |   | Totales |   |
|----------------------------------|-----------------------|---|---|---|---|------------------------|---|---|---|---|------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 3 |   |   |   |   | 4 |   |   |   |   | 3 |   |   |   |   | 10 | 250 |
| Analista                          |   | 5 |   |   |   |   | 5 |   |   |   |   | 5 |   |   |   | 15 | 375 |
| Diseñador                         |   |   | 7 |   |   |   |   | 5 |   |   |   |   | 5 |   |   | 17 | 425 |
| Programador 1                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 5 |   | 14 | 350 |
| Programador 2                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   | 13 | 325 |
| Tester                            |   |   |   |   | 4 |   |   |   |   | 5 |   |   |   |   | 4 | 13 | 325 |
| **Total horas**                   | 29 |   |   |   |   | 27 |   |   |   |   | 26 |   |   |   |   | 82 |   |
| **Total coste**                   | 725 |   |   |   |   | 675 |   |   |   |   | 650 |   |   |   |   | 2050 |   |
| **Agenda**                        | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 |   |


| Personas                          | It10 - Construcción - CD10 |   |   |   |   | It11 - Construcción - CD11 |   |   |   |   | It12 - Construcción - CD12 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 2 |   |   |   |   | 3 |   |   |   |   | 2 |   |   |   |   | 7 | 175 |
| Analista                          |   | 4 |   |   |   |   | 5 |   |   |   |   | 4 |   |   |   | 13 | 325 |
| Diseñador                         |   |   | 5 |   |   |   |   | 7 |   |   |   |   | 5 |   |   | 17 | 425 |
| Programador 1                     |   |   |   | 4 |   |   |   |   | 5 |   |   |   |   | 4 |   | 13 | 325 |
| Programador 2                     |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   | 12 | 300 |
| Tester                            |   |   |   |   | 3 |   |   |   |   | 4 |   |   |   |   | 3 | 10 | 250 |
| **Total horas**                   | 22 |   |   |   |   | 28 |   |   |   |   | 22 |   |   |   |   | 72 |   |
| **Total coste**                   | 550 |   |   |   |   | 700 |   |   |   |   | 550 |   |   |   |   | 1800 |   |
| **Agenda**                        | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 |   |


| Personas                          | It13 - Construcción - CDU19 |   |   |   |   | It14 - Construcción - CDU21 |   |   |   |   | It15 - Construcción - CDU22 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 12 | 300 |
| Analista                          |   | 7 |   |   |   |   | 7 |   |   |   |   | 5 |   |   |   | 19 | 475 |
| Diseñador                         |   |   | 8 |   |   |   |   | 8 |   |   |   |   | 7 |   |   | 23 | 575 |
| Programador 1                     |   |   |   | 7 |   |   |   |   | 7 |   |   |   |   | 5 |   | 19 | 475 |
| Programador 2                     |   |   |   | 5 |   |   |   |   | 5 |   |   |   |   | 5 |   | 15 | 375 |
| Tester                            |   |   |   |   | 5 |   |   |   | 5 |   |   |   |   | 4 |   | 14 | 350 |
| **Total horas**                   | 36 |   |   |   |   | 36 |   |   |   |   | 30 |   |   |   |   | 102 |   |
| **Total coste**                   | 900 |   |   |   |   | 900 |   |   |   |   | 750 |   |   |   |   | 2550 |   |
| **Agenda**                        | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 12 |   |


| Personas                          | It16 - Construcción - CDU25 |   |   |   |   | It17 - Construcción - CDU26 |   |   |   |   | It18 - Construcción - CDU13 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 3 |   |   |   |   | 2 |   |   |   |   | 4 |   |   |   |   | 9 | 225 |
| Analista                          |   | 7 |   |   |   |   | 5 |   |   |   |   | 7 |   |   |   | 19 | 475 |
| Diseñador                         |   |   | 7 |   |   |   |   | 5 |   |   |   |   | 8 |   |   | 20 | 500 |
| Programador 1                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 7 |   | 16 | 400 |
| Programador 2                     |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 5 |   | 13 | 325 |
| Tester                            |   |   |   |   | 4 |   |   |   | 3 |   |   |   |   | 5 |   | 12 | 300 |
| **Total horas**                   | 30 |   |   |   |   | 23 |   |   |   |   | 36 |   |   |   |   | 89 |   |
| **Total coste**                   | 750 |   |   |   |   | 575 |   |   |   |   | 900 |   |   |   |   | 2225 |   |
| **Agenda**                        | 4 |   |   |   |   | 3 |   |   |   |   | 4 |   |   |   |   | 11 |   |


| Personas                          | It19 - Construcción - CDU14 |   |   |   |   | It20 - Construcción - CDU15 |   |   |   |   | It21 - Construcción - CDU16 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 4 |   |   |   |   | 3 |   |   |   |   | 2 |   |   |   |   | 9 | 225 |
| Analista                          |   | 7 |   |   |   |   | 5 |   |   |   |   | 5 |   |   |   | 17 | 425 |
| Diseñador                         |   |   | 8 |   |   |   |   | 7 |   |   |   |   | 7 |   |   | 22 | 550 |
| Programador 1                     |   |   |   | 7 |   |   |   |   | 5 |   |   |   |   | 5 |   | 17 | 425 |
| Programador 2                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   | 13 | 325 |
| Tester                            |   |   |   |   | 5 |   |   |   | 4 |   |   |   |   | 4 |   | 13 | 325 |
| **Total horas**                   | 36 |   |   |   |   | 28 |   |   |   |   | 27 |   |   |   |   | 91 |   |
| **Total coste**                   | 900 |   |   |   |   | 700 |   |   |   |   | 675 |   |   |   |   | 2275 |   |
| **Agenda**                        | 4 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 10 |   |


| Personas                          | It22 - Construcción - CDU17 |   |   |   |   | It23 - Construcción - CDU18 |   |   |   |   | It24 - Construcción - CDU20 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 | 225 |
| Analista                          |   | 4 |   |   |   |   | 4 |   |   |   |   | 5 |   |   |   | 13 | 325 |
| Diseñador                         |   |   | 5 |   |   |   |   | 5 |   |   |   |   | 7 |   |   | 17 | 425 |
| Programador 1                     |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 5 |   | 13 | 325 |
| Programador 2                     |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 5 |   | 13 | 325 |
| Tester                            |   |   |   |   | 3 |   |   |   | 3 |   |   |   |   | 4 |   | 10 | 250 |
| **Total horas**                   | 23 |   |   |   |   | 23 |   |   |   |   | 29 |   |   |   |   | 75 |   |
| **Total coste**                   | 575 |   |   |   |   | 575 |   |   |   |   | 725 |   |   |   |   | 1875 |   |
| **Agenda**                        | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 |   |


| Personas                          | It25 - Construcción - CDU23 |   |   |   |   | It26 - Construcción - CDU29 |   |   |   |   | It27 - Construcción - CDU24 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 | 225 |
| Analista                          |   | 5 |   |   |   |   | 5 |   |   |   |   | 4 |   |   |   | 14 | 350 |
| Diseñador                         |   |   | 7 |   |   |   |   | 5 |   |   |   |   | 5 |   |   | 17 | 425 |
| Programador 1                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   | 13 | 325 |
| Programador 2                     |   |   |   | 5 |   |   |   |   | 4 |   |   |   |   | 4 |   | 13 | 325 |
| Tester                            |   |   |   |   | 4 |   |   |   | 3 |   |   |   |   | 3 |   | 10 | 250 |
| **Total horas**                   | 29 |   |   |   |   | 24 |   |   |   |   | 23 |   |   |   |   | 76 |   |
| **Total coste**                   | 725 |   |   |   |   | 600 |   |   |   |   | 575 |   |   |   |   | 1900 |   |
| **Agenda**                        | 3 |   |   |   |   | 3 |   |   |   |   | 3 |   |   |   |   | 9 |   |


| Personas                          | It28 - Construcción - CDU27 |   |   |   |   | It29 - Construcción - CDU28 |   |   |   |   | It30 - Construcción - CDU30 |   |   |   |   | Totales |   |
|----------------------------------|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------------------------|---|---|---|---|--------|---|
|                                  | R | A | D | I | P | R | A | D | I | P | R | A | D | I | P | Horas | Coste |
| Experto para la captura de requisitos | 2 |   |   |   |   | 4 |   |   |   |   | 2 |   |   |   |   | 8 | 200 |
| Analista                          |   | 5 |   |   |   |   | 7 |   |   |   |   | 5 |   |   |   | 17 | 425 |
| Diseñador                         |   |   | 5 |   |   |   |   | 7 |   |   |   |   | 5 |   |   | 17 | 425 |
| Programador 1                     |   |   |   | 4 |   |   |   |   | 5 |   |   |   |   | 4 |   | 13 | 325 |
| Programador 2                     |   |   |   | 4 |   |   |   |   | 4 |   |   |   |   | 4 |   | 12 | 300 |
| Tester                            |   |   |   |   | 3 |   |   |   | 4 |   |   |   |   | 3 |   | 10 | 250 |
| **Total horas**                   | 23 |   |   |   |   | 31 |   |   |   |   | 23 |   |   |   |   | 77 |   |
| **Total coste**                   | 575 |   |   |   |   | 775 |   |   |   |   | 575 |   |   |   |   | 1925 |   |
| **Agenda**                        | 3 |   |   |   |   | 4 |   |   |   |   | 3 |   |   |   |   | 10 |   |


Por tanto, el esfuerzo en horas, el coste en euros y la duración del proyecto en días son: 

| **Total coste**                   | 575 |
| **Agenda**                        | 3 |
| Horas | 1291 |
| Coste | 32275 |
| Agenda | 115 |