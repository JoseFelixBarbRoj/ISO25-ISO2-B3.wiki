# Reunión: 1º 

Fecha: miércoles 15 de octubre, en la clase de las 10:00 

Asistencia: faltó Jose Antonio

Avances: 



> Hemos decidido los roles principales. 

  Roles de gestión: 

  * -Captura de requisitos: Jose Felix (Captura de requisitos) 

  * -Analista: y Manuel (diagrama de casos de uso) 

  * -Diseñador: Akil( diagramas de clases)

  * -Implementador: Darío y Jose Antonio 

  * -Tester: Rafael 

> Hemos empezado a crear los supuestos (Jose Felix) y los requisitos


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


# Reunión: 3º  

**Fecha:** lunes 27 de octubre de 2025, a las 9:30  

**Asistencia:** faltó Jose Antonio  

---

## Avances

- Se ha confirmado que la **clase de presentación del cliente** contiene el **método `main`**.  
- El equipo ha verificado el **funcionamiento de Maven**, asegurando que la configuración y compilación del proyecto funcionan correctamente.  
- Se ha revisado y comprendido el **rol de los implementadores y testers**, así como su coordinación dentro del flujo de trabajo.  
- Se ha confirmado el **esquema de ramificación en GitHub**, incluyendo el uso de la rama `develop` y las ramas `feature` correspondientes a cada iteración.  

---
 

[Volver al Home](./Home)