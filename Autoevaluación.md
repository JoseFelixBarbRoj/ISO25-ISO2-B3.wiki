# Autoevaluación del Proyecto UDP

---

## 1. Diario del proyecto

### Fase de inicio — *Iteración 0 (octubre)*

Al comienzo del proyecto, durante la reunión del **15 de octubre**, se definieron los **roles principales** del equipo, lo que permitió repartir responsabilidades de forma clara desde el inicio. Se asignaron roles de gestión (captura de requisitos, análisis, diseño, implementación y testing), ayudando a estructurar el trabajo y a evitar solapamientos. En esta fase comenzaron también la definición de **supuestos** y **requisitos**, sentando la base del desarrollo.

En la reunión del **20 de octubre** se detectó como principal problema la **falta de comunicación** dentro del equipo. Para corregirlo, se acordaron normas claras de colaboración y seguimiento entre compañeros, fomentando la ayuda mutua y la continuidad del trabajo.

A nivel técnico, se estableció el uso de **GitHub con GitFlow**, definiendo la estructura de ramas (`master`, `develop` y ramas `feature`), así como la **configuración de Maven** con un `pom.xml` padre y una arquitectura cliente-servidor bien definida. También se reforzó la importancia de mantener la **Wiki actualizada y con un formato profesional**.

---

### Fase de elaboración — *Iteraciones 1 a 4 (finales de octubre – noviembre)*

El **27 de octubre** se confirmó el correcto funcionamiento de **Maven**, la estructura del proyecto y el esquema de ramificación en GitHub. Esto fue clave para evitar problemas posteriores de compilación y dependencias.

Durante la **iteración 1**, finalizada el **6 de noviembre**, surgieron los primeros problemas reales del proyecto. Destacaron los errores relacionados con la **carpeta de tests**, que obligaron a modificar la planificación inicial y a configurar correctamente el **arquetipo Quickstart de Maven**.  
También se detectaron problemas en la Wiki y en la nomenclatura de commits, lo que llevó a reforzar las normas de documentación y los mensajes de commit. Esta iteración sirvió como punto de referencia para mejorar el trabajo en las siguientes.

En esta fase se identificaron las **características de calidad clave** del proyecto:

- **Seguridad**: autenticidad, confidencialidad, integridad y no repudio.  
- **Fiabilidad**: tolerancia a fallos, recuperación y disponibilidad.  
- **Capacidad de uso**: facilidad de aprendizaje y prevención de errores.

Durante las **iteraciones 2 y 3** se realizaron ajustes importantes en el **diseño del proxy**, mejorando la comunicación cliente-servidor. No se detectaron incidencias graves, reflejando una mejora notable en la coordinación del equipo.

En la reunión del **17 de noviembre** se revisó en profundidad la **política de ramas**, justificando el uso de un **monorepo** frente a un polyrepo, debido al fuerte acoplamiento entre cliente y servidor y al uso de un único equipo de desarrollo. Esta decisión facilitó el versionado y la trazabilidad.

---

### Fase de construcción — *Iteraciones 5 a 9 (noviembre – diciembre)*

A partir de la **iteración 4**, el equipo alcanzó una dinámica de trabajo estable. El tester asumió también la responsabilidad del **versionado**, incrementando una versión menor por iteración, lo que mejoró el control de releases.

Las **iteraciones 5, 6, 7, 8 y 9** se completaron **sin incidencias relevantes**, manteniendo un flujo de trabajo constante, una correcta gestión de issues y una trazabilidad clara entre requisitos, iteraciones e implementaciones.

En la fase final se propuso un sistema de **evaluación interna anónima**, reflejando la madurez del equipo y su interés por la mejora continua.

---

## 2. Autoevaluación como grupo

Consideramos que el trabajo del grupo merece una **nota alta (9,83)** debido a:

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

## 3. Autoevaluación personal

A continuación, cada integrante realiza una breve evaluación personal:

### Jose Félix
- **Nota al equipo**: 10  
- **Nota individual**: 10  

Lo que más he aprendido y a su vez lo más complicado ha sido dar independencia a cada miembro del equipo, siendo yo el coordinador. Es difícil mantener un balance adecuado que garantice que cada integrante pueda trabajar por separado, pero teniendo una visión común del proyecto.

---

### Jose Antonio
- **Nota al equipo**: 10  
- **Nota individual**: 9,75  

Al principio me costó entender la dinámica del grupo, aunque considero que he tenido un gran avance a lo largo del trabajo. Esto me ha ayudado a mejorar mi percepción sobre el trabajo en equipo, sobre la asignatura y sobre las herramientas utilizadas.

---

### Akil
- **Nota al equipo**: 10  
- **Nota individual**: 9  

A lo largo de las iteraciones he cometido algunos fallos debido a la complejidad de los diagramas y a la facilidad de equivocación que tienen, pero los he ido solucionando y en las últimas iteraciones no se han cometido errores. Debido a que algunos implementadores tenían dificultades, tuve que realizar más trabajo del esperado separando los diagramas en dos archivos para facilitar la generación de código.

---

### Rafael
- **Nota al equipo**: 10  
- **Nota individual**: 10  

Teniendo en cuenta la calidad del trabajo y el tiempo empleado tanto en tareas de equipo como en las asignadas en cada iteración, considero que he aprendido nuevas herramientas como Maven y la elaboración de informes con JaCoCo. Ha sido tedioso mantener el equilibrio entre calidad y tiempos de entrega, pero el equipo ha sabido adaptarse para sacar el proyecto adelante.

---

### Manuel Grillo

- **Nota al equipo**: 10  
- **Nota individual**: 8 

Inicialmente decidí desempeñar el rol de analista, ya que contaba con conocimientos previos en diagramas de casos de uso y análisis. Aunque el rol puede parecer sencillo, requiere una gran dedicación y tiempo para la elaboración correcta de los diagramas.

Durante las primeras iteraciones necesité comunicarme frecuentemente con mis compañeros para asegurarme de realizar correctamente la documentación, lo que formó parte de mi proceso de adaptación a la dinámica del grupo. Con el tiempo, el trabajo se desarrolló sin complicaciones, adaptándonos a nuevas formas de organización y compartición de materiales.

Cumplí con los objetivos asignados en la primera y gran parte de la segunda fase, salvo un descuido en la parte final de testing codificado, que fue corregido por mi compañera asignada, a quien estoy agradecido.

**¿Qué he aprendido?**  
He aprendido a ser más autónomo y a no depender en exceso de mis compañeros para confirmar cada paso, manteniendo un equilibrio entre preguntar y actuar con iniciativa.

**¿Qué he mejorado?**  
He mejorado en el desarrollo de diagramas y en mi capacidad de trabajo en equipo, adaptándome a las necesidades del grupo y al entorno de trabajo.

- **Nota individual final**: **8 / 10**

---

### Darío
- **Nota al equipo**: 10  
- **Nota individual**: 10  

Lo que más he aprendido es a usar Maven. Me arrepiento de no haberlo usado antes. Ojalá no se acabara el proyecto.

---

## 4. Evaluación de la asignatura

La asignatura ha resultado **exigente pero muy formativa**.

### Aspectos positivos
- Enfoque práctico y cercano a la realidad profesional.  
- Uso de herramientas reales de desarrollo software.  
- Importancia de la planificación, la calidad y la documentación.

### Aspectos mejorables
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
