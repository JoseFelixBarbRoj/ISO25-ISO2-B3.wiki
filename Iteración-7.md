## **📋1. Especificación de requisitos**

En la iteración 7 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

**-RF7**: Los estudiantes/docentes pueden solicitar la adquisición de materiales bibliográficos (genéricos o específicos).

Este requisito se corresponde con el caso de uso CDU7 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 7:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo los estudiantes o docentes interactúan desde el cliente para solicitar materiales bibliográficos, distinguiendo entre solicitudes genéricas y específicas.

<img width="1063" height="369" alt="RF7_EC" src="https://github.com/user-attachments/assets/42fd1edf-80af-4df6-a8ce-fdb13e3e7a62" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el servidor procesa las solicitudes de adquisición de material bibliográfico, sean genéricos o específicos.

<img width="1063" height="319" alt="RF7_ES" src="https://github.com/user-attachments/assets/a618aff6-b41c-4449-85f1-5a7b9803f900" />

-Diagrama de clases de análisis del cliente. Objetivo: Visualizar cómo colaboran los componentes en el cliente para realizar y enviar solicitudes de adquisición de materiales.

<img width="639" height="148" alt="RF7_DC" src="https://github.com/user-attachments/assets/b595e41b-faca-4a42-9b39-296dbca42a07" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo el servidor gestiona las solicitudes de adquisición y las registra en el sistema.

<img width="622" height="124" alt="RF7_DS" src="https://github.com/user-attachments/assets/5dc0b859-e3bb-4420-9af3-cc8004b21f2e" />

-Proyecto .vpp: 
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/f70f60f5-0866-4af4-817c-f1c547afaf56" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Analisis/it7/Proyecto_DCU_RF7.vpp)

Proyecto_DCU_RF7.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 7:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="742" height="225" alt="image" src="https://github.com/user-attachments/assets/cd6c7595-1368-4740-a04a-f673e964564a" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="709" height="196" alt="image" src="https://github.com/user-attachments/assets/b7a2ba0d-3cf8-4aaa-b213-d0e6b03d8d13" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="634" height="282" alt="image" src="https://github.com/user-attachments/assets/e173c07c-f457-452d-a272-9fad652a05a2" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="737" height="273" alt="image" src="https://github.com/user-attachments/assets/9e049904-b164-4e49-a44f-2c6544e794bf" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it7/iteracion7Cliente.vpp)

iteracion7Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it7/iteracion7Servidor.vpp)

iteracion7Servidor.vpp


## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 7

Se ha añadido un nuevo módulo de Maven con nombre it7, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 7:

`Cliente`

> Control_solicitudes.java

> Usuario.java

> Proxy.java

> IU_solicitud_material.java

`Servidor`

> Control_adquisiciones.java

> Solicitud_adquisicion.java

> Agente.java

> IU_registro_solicitud.java

## 🧪 5. Testing
<img width="1153" height="415" alt="image" src="https://github.com/user-attachments/assets/6ee19ecc-add9-4247-8aab-9a6bb5a6ae24" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="647" height="109" alt="image" src="https://github.com/user-attachments/assets/d5f6bcaa-5aba-45eb-bfab-0a6a367391bf" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it7-0.7.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it7-0.7.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.