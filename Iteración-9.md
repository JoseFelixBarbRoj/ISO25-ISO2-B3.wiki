## **📋1. Especificación de requisitos**

En la iteración 9 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

**RF9:** El estudiante/docente puede reservar espacios físicos (salas, puestos de estudio).

Este requisito se corresponde con el caso de uso CDU9 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 9:

-Diagrama casos de uso del cliente. Objetivo: Mostrar cómo el estudiante/docente interactúa desde el cliente para solicitar la reserva de espacios físicos.

<img width="396" height="257" alt="RF9_EC" src="https://github.com/user-attachments/assets/1ea5c9ac-1a01-4fc6-adff-0e627ffb45cd" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el servidor gestiona las solicitudes para reservar espacios físicos de la biblioteca.

<img width="513" height="275" alt="RF9_ES" src="https://github.com/user-attachments/assets/74d0d5c6-bdab-4db2-9ef2-2ffd3f2011f5" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar los componentes del cliente involucrados en la gestión y envío de solicitudes de reserva de espacios.

<img width="640" height="92" alt="RF9_DC" src="https://github.com/user-attachments/assets/33f749fc-8ebd-4cf8-8057-e78c81cb0a4b" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo los componentes del servidor gestionan las solicitudes para reservar espacios físicos.

<img width="609" height="108" alt="RF9_DS" src="https://github.com/user-attachments/assets/57e4b495-d29c-496f-ab88-6956a46da87c" />

-Proyecto .vpp: 
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/89176a89-dbda-402f-9ceb-d8a5560ed22d" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Analisis/it9/Proyecto_DCU_RF9.vpp)

Proyecto_DCU_RF9.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 9:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="834" height="246" alt="image" src="https://github.com/user-attachments/assets/7ee48326-a81f-4299-8911-b8cd8d84d2a0" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="677" height="247" alt="image" src="https://github.com/user-attachments/assets/4328a871-8e00-4f20-8f83-27fce3919936" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="664" height="272" alt="image" src="https://github.com/user-attachments/assets/a5ab32ab-5e84-4961-a4eb-185d9e218407" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="591" height="275" alt="image" src="https://github.com/user-attachments/assets/9ef41c51-a114-4cb0-89e6-ce54b2f423e4" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it9/iteracion9Cliente.vpp)

iteracion9Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it9/iteracion9Servidor.vpp)

iteracion9Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteración 9

Se ha añadido un nuevo módulo de Maven con nombre it9, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 9:

`Cliente`

> Control_reserva_sala.java

> Usuario.java

> Proxy.java

> IU_reserva_sala.java

`Servidor`

> Control_reserva.java

> Reserva.java

> Agente.java

> IU_gestion_reserva.java

## 🧪 5. Testing
<img width="1113" height="413" alt="image" src="https://github.com/user-attachments/assets/76fbe587-c94a-48bd-8820-d222dca16215" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="645" height="110" alt="image" src="https://github.com/user-attachments/assets/de67b945-b240-4dc3-8a0f-f44a6904b6e1" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it9-0.9.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it9-0.9.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.
