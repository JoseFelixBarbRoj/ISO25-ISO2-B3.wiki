## **📋1. Especificación de requisitos**

En esta la iteración 10 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

**-RF10:** El estudiante puede solicitar préstamo de hardware (portátiles, tablets, etc.).

Este requisito se corresponde con el caso de uso CDU10 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 10:

-Diagrama casos de uso del cliente. Objetivo: Mostrar cómo el estudiante/docente interactúa desde el cliente para solicitar la reserva temporal de hardware específico.

<img width="566" height="279" alt="RF10_EC" src="https://github.com/user-attachments/assets/39a7bcf0-205b-43ce-9749-06bf927dfdf7" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el servidor gestiona las solicitudes de préstamo temporal de hardware.  

<img width="602" height="285" alt="RF10_ES" src="https://github.com/user-attachments/assets/5738be3a-ffaa-4d67-b3b3-2adf30f95b9d" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar los componentes del cliente que intervienen en la gestión y envío de solicitudes de hardware.

<img width="632" height="97" alt="RF10_DC" src="https://github.com/user-attachments/assets/bc5552ef-b771-444b-9d37-9fee943fce4a" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo los componentes del servidor gestionan la solicitud y otorgan el préstamo temporal del hardware.

<img width="617" height="107" alt="RF10_DS" src="https://github.com/user-attachments/assets/3841746e-cdca-4e98-93fe-ba6ac2c4aa83" />

-Proyecto .vpp: 
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/a51eb5b4-ad1b-4090-8efe-1de61a660c70" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Analisis/it10/Proyecto_DCU_RF10.vpp)

Proyecto_DCU_RF10.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 10:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="781" height="263" alt="image" src="https://github.com/user-attachments/assets/77f82e92-3416-4e36-8392-b9eb993f6dc3" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="751" height="254" alt="image" src="https://github.com/user-attachments/assets/b7dd8f08-569d-4ac0-887d-ace5dc169158" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="626" height="316" alt="image" src="https://github.com/user-attachments/assets/e6d1090a-04f6-4172-823a-963c0030fef8" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="616" height="296" alt="image" src="https://github.com/user-attachments/assets/c23ba8c4-a2a8-42fd-a1d7-74c961f3aa9d" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it10/iteracion10Cliente.vpp)

iteracion10Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it10/iteracion10Servidor.vpp)

iteracion10Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteración 10

Se ha añadido un nuevo módulo de Maven con nombre it10, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 10:

`Cliente`

> Control_soli_h.java

> Usuario.java

> Proxy.java

> IU_solicitud_h.java

`Servidor`

> Control_prestamos_h.java

> Prestamos_h.java

> Agente.java

> IU_gestion_h.java

## 🧪 5. Testing
<img width="1118" height="418" alt="image" src="https://github.com/user-attachments/assets/d158a371-d188-48d5-8b41-d6537ebeca7e" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="648" height="107" alt="image" src="https://github.com/user-attachments/assets/97755e12-c817-4159-bcc7-67b68d8c47bf" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it10-0.10.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it10-0.10.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.