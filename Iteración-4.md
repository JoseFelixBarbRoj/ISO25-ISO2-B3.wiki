## **📋1. Especificación de requisitos**

En la iteración 4 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

RF4: El estudiante/docente puede reservar y renovar préstamos del material bibliográfico ofrecido.

Este requisito se corresponde con el caso de uso CDU4 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 4:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo el estudiante/docente interactúa desde el cliente para realizar reservas y renovaciones de préstamos del material bibliográfico.

<img width="490" height="301" alt="RF4_EC" src="https://github.com/user-attachments/assets/afbbf2b3-8d99-4254-97c7-d19777a11f85" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el sistema servidor gestiona las solicitudes de reserva y renovación de préstamos recibidas desde el cliente. 

<img width="620" height="323" alt="RF4_ES" src="https://github.com/user-attachments/assets/8d19df3a-493d-45f1-bdfe-e55d854df6c7" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar cómo los componentes del cliente colaboran para que el usuario pueda reservar y renovar préstamos. 

<img width="619" height="248" alt="RF4_DC" src="https://github.com/user-attachments/assets/ddd4451b-b2d1-4d7d-93e0-2456623486cd" />

-Diagrama de clases de análisis del servidor. Objetivo: Describir cómo los componentes del servidor gestionan las reservas y renovaciones de préstamos.

<img width="625" height="227" alt="RF4_DS" src="https://github.com/user-attachments/assets/852d42fa-6383-47a0-99e5-2c27f23142e0" />

-Proyecto .vpp:

[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/aa4d23dc-7141-47ef-b934-b2f03abced77">](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/blob/1928b4c045096e111bb41c49f9541be04c4f9b78/diagramas/Analisis/it4/Proyecto_DCU_RF4.vpp)

Proyecto_DCU_RF4.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 4:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="1164" height="337" alt="image" src="https://github.com/user-attachments/assets/b9274f5a-e2a0-4c3e-81bb-caef61778e5f" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="1123" height="313" alt="image" src="https://github.com/user-attachments/assets/7ebedb8f-f916-4c91-9a9f-e81f83395fc5" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="1099" height="471" alt="image" src="https://github.com/user-attachments/assets/65f0cde0-e128-422a-9aac-39ac9d347782" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="1067" height="475" alt="image" src="https://github.com/user-attachments/assets/c1cb369f-7f9c-46a9-b750-3a55d98e20e7" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it4/iteracion4Cliente.vpp)

iteracion5Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it4/iteracion4Servidor.vpp)

iteracion5Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 4

Se ha añadido un nuevo módulo de Maven con nombre it4, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 4:

`Cliente`

> Control_renovacion.java

> Control_reserva.java

> Usuario.java

> Proxy.java

> IU_renovacion.java (Contiene el main)

> IU_reserva.java

`Servidor`

> Control_renovaciones.java

> Control_reservas.java

> Prestamo.java

> Agente.java

> IU_gestion_renovaciones.java

> IU_gestion_reservas.java

## 🧪 5. Testing
<img width="1276" height="682" alt="image" src="https://github.com/user-attachments/assets/e3eb0968-d2f1-42d7-858d-09b33bed2317" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="731" height="132" alt="image" src="https://github.com/user-attachments/assets/31d93bb9-1840-4da9-8005-78c1873e2249" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it4-0.4.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -it4-0.4.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.


A partir de ahora usaremos Semantic Versioning para el archivo `.jar` generado por el `mvn clean install`. Pasa del nombre de `it4-1.0-SNAPSHOT.jar` a `it4-0.4.0-SNAPSHOT.jar`, siendo el dígito minor el número de la iteración.