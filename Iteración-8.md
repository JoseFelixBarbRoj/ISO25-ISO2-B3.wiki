## **📋1. Especificación de requisitos**

En la iteración 8 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

**-RF8**: El estudiante/docente recibe notificaciones sobre vencimiento de préstamos y disponibilidad de reservas.

Este requisito se corresponde con el caso de uso CDU8 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 8:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo el estudiante/docente interactúa desde el cliente para recibir y gestionar notificaciones relacionadas con préstamos y reservas.

<img width="467" height="249" alt="RF8_EC" src="https://github.com/user-attachments/assets/84e91399-d512-4ae1-bc51-9b9c45c6ca28" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el servidor gestiona y envía notificaciones automáticas de vencimientos y disponibilidades.

<img width="616" height="237" alt="RF8_ES" src="https://github.com/user-attachments/assets/a59734a2-d684-4fd4-bf6c-2ba6e1d81d34" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar la interacción de los componentes del cliente para recibir y mostrar notificaciones al usuario.

<img width="632" height="157" alt="RF8_DC" src="https://github.com/user-attachments/assets/86a8bc2e-bc78-475e-9f3a-2d0cb06c3860" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo el servidor genera y envía notificaciones de manera automática o programada.

<img width="627" height="125" alt="RF8_DS" src="https://github.com/user-attachments/assets/4f524e87-3736-4aa7-98e8-4e132fddcdde" />

-Proyecto .vpp: 
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/89176a89-dbda-402f-9ceb-d8a5560ed22d" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Analisis/it8/Proyecto_DCU_RF8.vpp)

Proyecto_DCU_RF8.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 8:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="695" height="235" alt="image" src="https://github.com/user-attachments/assets/11fff1f0-f75b-4f73-b0cc-4f9c53573a32" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="692" height="228" alt="image" src="https://github.com/user-attachments/assets/5f41d4e9-7a95-4084-81a3-749caf7186de" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="648" height="314" alt="image" src="https://github.com/user-attachments/assets/6e3b3f03-71b0-4609-946f-56dad946479c" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="676" height="276" alt="image" src="https://github.com/user-attachments/assets/a9eaf80f-ed11-4ae8-bfd1-34af4f6bb4f8" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it8/iteracion8Cliente.vpp)

iteracion8Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it8/iteracion8Servidor.vpp)

iteracion8Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteración 8

Se ha añadido un nuevo módulo de Maven con nombre it8, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 8:

`Cliente`

> Control_notificaciones.java

> Usuario.java

> Proxy.java

> IU_notificaciones.java

`Servidor`

> Control_notif.java

> Notificaciones.java

> Agente.java

> IU_enviar_notificaciones.java

## 🧪 5. Testing
<img width="1195" height="418" alt="image" src="https://github.com/user-attachments/assets/0f920903-487b-41f1-bc8c-3fd60a9de2ec" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="644" height="110" alt="image" src="https://github.com/user-attachments/assets/94d2e80b-7e99-4b79-ac85-074a3d4493b2" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it8-0.8.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it8-0.8.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.
