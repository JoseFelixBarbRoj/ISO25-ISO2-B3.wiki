# Autoevaluación del Proyecto UDP

## 1. Diario del proyecto

### Inicio del proyecto y organización (octubre)
Al comienzo del proyecto, durante la reunión del **15 de octubre**, se definieron los **roles principales** del equipo, lo que permitió repartir responsabilidades de forma clara desde el inicio. Se asignaron roles de gestión (captura de requisitos, análisis, diseño, implementación y testing), lo que ayudó a estructurar el trabajo y evitar solapamientos. En esta fase comenzaron también la definición de **supuestos** y **requisitos**, sentando la base del desarrollo.

En la reunión del **20 de octubre** se detectó como principal problema la **falta de comunicación** dentro del equipo. Para corregirlo, se acordaron normas claras de colaboración y seguimiento entre compañeros, fomentando la ayuda mutua y la continuidad del trabajo.  

A nivel técnico, se estableció el uso de **GitHub con GitFlow**, la estructura de ramas (`master`, `develop` y ramas `feature`) y la **configuración Maven** con un `pom.xml` padre y una estructura cliente-servidor bien definida. También se reforzó la importancia de mantener la **Wiki actualizada y con un formato profesional**.
---
priero fase de inicio it0, fase elaboracion 1-4 y resto contruccion
---
### Primeras iteraciones y ajustes técnicos (finales de octubre – noviembre)
El **27 de octubre** se confirmó el correcto funcionamiento de **Maven**, la estructura del proyecto y el esquema de ramificación en GitHub. Esto fue clave para evitar problemas posteriores de compilación y dependencias.

Durante la **iteración 1**, finalizada el **6 de noviembre**, surgieron los primeros problemas reales del proyecto. Destacan los errores relacionados con la **carpeta de tests**, que obligaron a modificar la planificación inicial y a configurar correctamente el **arquetipo Quickstart de Maven**.  
También se detectaron problemas en la Wiki y en la nomenclatura de commits, lo que llevó a reforzar las normas de documentación y de mensajes de commit. Esta iteración sirvió como punto de referencia para mejorar el trabajo en las siguientes.

En esta fase se identificaron **características de calidad clave** para el proyecto:
- Seguridad (autenticidad, confidencialidad, integridad, no repudio).
- Fiabilidad (tolerancia a fallos, recuperación, disponibilidad).
- Capacidad de uso (facilidad de aprendizaje y prevención de errores).

### Iteraciones intermedias y madurez del equipo (noviembre)
Durante las iteraciones 2 y 3 se realizaron ajustes importantes en el **diseño del proxy**, mejorando la comunicación cliente-servidor. No se detectaron incidencias graves, lo que reflejó una mejora en la coordinación del equipo.

En la reunión del **17 de noviembre** se revisó en profundidad la **política de ramas**, justificando el uso de un **monorepo** frente a un polyrepo, debido al fuerte acoplamiento entre cliente y servidor y al uso de un único equipo de desarrollo. Esta decisión facilitó el versionado y la trazabilidad.

### Iteraciones finales y estabilidad (noviembre – diciembre)
A partir de la **iteración 4**, el equipo alcanzó una dinámica de trabajo estable. El tester asumió también la responsabilidad del **versionado**, incrementando una versión menor por iteración, lo que mejoró el control de releases.

Las iteraciones 5, 6, 7, 8 y 9 se completaron **sin incidencias relevantes**, manteniendo un flujo de trabajo constante, una correcta gestión de issues y una trazabilidad clara entre requisitos, iteraciones e implementaciones.  
En la fase final se propuso un sistema de **evaluación interna anónima**, reflejando la madurez del equipo y su interés por la mejora continua.

---

## 2. Autoevaluación como grupo

Consideramos que el trabajo del grupo merece una **nota alta 9.83** debido a:

- Buena **organización y reparto de roles**.
- Capacidad de **adaptación** ante problemas de comunicación y errores técnicos.
- Uso correcto de **GitHub, GitFlow, Maven y la Wiki**.
- Finalización de las iteraciones finales sin incidencias.

### Traza de un requisito funcional

- **Requisito funcional**: Comunicación cliente-servidor mediante llamadas remotas.
- **Análisis**: Definición del caso de uso correspondiente.
- **Diseño**: Diagramas de clases y diseño del proxy.
- **Implementación**: Desarrollo del proxy cliente-servidor.
- **Corrección**: Rediseño del proxy en la iteración 2 para mejorar la organización del código.
- **Release**: Inclusión de la funcionalidad estable en la versión correspondiente tras la iteración 2.

Esta traza demuestra el correcto seguimiento del proceso desde el requisito hasta la entrega final.

---

## 3. Autoevalución personal

A contiunación cada integrante dará una pequeña evaluación personal:

-Jose Felix:

Nota que da al equipo 10
Nota individual 10
Lo que mas he aprendido y a su vez lo mas complicado a sido darle independencia a cada mienbro del equipo, siendo yo el coordinador. Es dificil mantener un balance adecuado que garantice que cada integrante pueda trabajr por separado pero teniendo una vision común del proyecto.

-Jose Antonio:

Nota del equipo 10
Nota individual 9.75
Al principio me costto entender la dinamica del grupo, unque considero que h etenudo un gran avannze a lo largo del trabajo y me he ayudado para conseguir una mejor percepcion sobre el trabajo en equipo, sobre la asignatura y sobre la herramientas utilizadas.

-Akil:

-Rafael:

-Manuel:

-Darío: 

Nota del equipo 10
Nota individual 10
Lo que más he aprendido es a usar maven, me arrepiento de no aberlo usado antes. Ojala no se acabara el proyecto.

---


## 4. Evaluación de la asignatura

La asignatura ha resultado **exigente pero muy formativa**.

**Aspectos positivos:**
- Enfoque práctico y cercano a la realidad profesional.
- Uso de herramientas reales de desarrollo software.
- Importancia de la planificación, la calidad y la documentación.

**Aspectos mejorables:**
- Mayor orientación inicial para evitar errores o malentendidos.
- Ajustar la carga de trabajo al comienzo del proyecto.

En general, es una asignatura muy útil para comprender el desarrollo completo de un proyecto software.

---

## 5. Consejos para los alumnos del año que viene

- Definid bien los **roles desde el principio**.
- Cuidar la **comunicación** es fundamental.
- Usad Git y GitFlow correctamente desde el primer día.
- No dejéis la **Wiki y la documentación** para el final.
- Seguid una nomenclatura clara en los commits.
- Aprended de las primeras iteraciones.
- Mantened siempre la trazabilidad entre requisitos, código y releases.
