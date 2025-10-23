# Reunión: 1º 

Fecha: miércoles 15 de octubre, en la clase de las 10:00 

Asistencia: faltó Jose Antonio

Avances: 



> Hemos decidido los roles principales. 

  Roles de gestión: 

  * -Analista de requisitos: Jose Felix (Captura de requisitos) 

  * -Diseñador: Akil( diagramas de clases) y Manuel (diagrama de casos de uso) 

  * -Implementador: Darío y Jose Antonio 

  * -Tester: Rafael 

> Hemos empezado a crear los supuestos (Jose Felix) y los requisitos (Akil, Rafael y Manuel) 


PDF: [firstReunion.pdf](https://github.com/user-attachments/files/22922925/firstReunion.pdf)



# Reunión: 2º 

Fecha: lunes 20 de octubre, a las 9:30 

Asistencia: faltó Jose Antonio

Avances: 



Acuerdos del Equipo

 Trabajo en equipo y comunicación

- Se fomentará el **compañerismo**: todos los miembros pueden **pedir y ofrecer ayuda** durante el desarrollo del proyecto.  
- El principal fallo detectado fue la **comunicación**, por lo que se ha acordado mejorarla.  
- **Propuesta de Jose Felix:**  
  - Cada miembro debe estar atento al progreso del compañero anterior.  
  - Si alguien va apurado, se le ofrecerá ayuda.  
  - Al finalizar una tarea, se avisará al siguiente para mantener la continuidad.  
- Se debe **respetar la planificación**, mantener la **confianza** y **evitar invalidar opiniones** del equipo.  

---

Organización del trabajo técnico

- Se realizarán **4 diagramas de análisis por iteración** y **4 diagramas de diseño por iteración** y se subirá el código al **repositorio de GitHub**.  
- El **implementador** creará una **rama `develop`** a partir de `master`.  
- Desde `develop` se crearán las ramas **`feature-1`**, **`feature-2`**, etc., una por cada iteración, donde se harán los commits.  

Configuración del proyecto

- Habrá un archivo `pom.xml` (padre) con los siguientes valores:
  - **groupId:** `ISO2`
  - **artifactId:** `labB3`
- Estructura de carpetas:

src/
├── server/
│ ├── presentación/
│ ├── dominio/
│ └── persistencia/
└── client/
├── presentación/
├── dominio/
└── persistencia/

- Los **tests** se incluirán en la **misma rama `feature`** creada por el implementador.  

---

Documentación

- El **secretario** deberá mantener la **Wiki** actualizada y con un formato **profesional**.  
- Se debe dejar un **resumen de cada iteración** en la Wiki.  



[Volver al Home](./Home)