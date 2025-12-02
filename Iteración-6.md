## **📋1. Especificación de requisitos**

En la iteración 6 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

**RF6:** El estudiante/docente puede gestionar el historial de préstamos de la biblioteca.

Este requisito se corresponde con el caso de uso CD6 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**
A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 6:

-Diagrama casos de uso del cliente. Objetivo: Mostrar cómo el estudiante/docente interactúa con el cliente para gestionar su historial de préstamos.

<img width="458" height="281" alt="RF6_EC" src="https://github.com/user-attachments/assets/4c059e6f-e186-458b-99b0-bc71f44cc4e9" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el sistema servidor soporta la gestión del historial de préstamos.

<img width="528" height="290" alt="RF6_ES" src="https://github.com/user-attachments/assets/07b1d728-cd66-4980-a7ce-03f8b57f0c50" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar los componentes del cliente que participan en la gestión del historial de préstamos.

<img width="626" height="117" alt="RF6_DC" src="https://github.com/user-attachments/assets/e2c95c3d-85dd-4eef-95ee-ceb3dc57b180" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo el servidor gestiona las solicitudes relacionadas con el historial de préstamos.

<img width="636" height="115" alt="RF6_DS" src="https://github.com/user-attachments/assets/47dea41d-34c8-4837-9d4a-782439143346" />

-Proyecto .vpp:
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/c6e3dffd-a3a1-4b82-8246-1d67c4706bc8" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Analisis/it6/Proyecto_DCU_RF6.vpp)

Proyecto_DCU_RF6.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 6:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="783" height="314" alt="image" src="https://github.com/user-attachments/assets/edc399f8-4903-4e33-96c4-db0969ea4121" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="871" height="281" alt="image" src="https://github.com/user-attachments/assets/307b59fb-b6bb-44f0-80ea-b095a58f447f" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="723" height="491" alt="image" src="https://github.com/user-attachments/assets/c3cf388b-0613-413a-a916-50cead5a51ab" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="706" height="426" alt="image" src="https://github.com/user-attachments/assets/3fd5ef04-7425-46ee-9e48-676566a8b61b" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it6/iteracion6Cliente.vpp)

iteracion6Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it6/iteracion6Servidor.vpp)

iteracion6Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 6

Se ha añadido un nuevo módulo de Maven con nombre it6, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 6:

`Cliente`

> Control_historial.java

> Usuario.java

> Proxy.java

> IU_historial_prestamos.java

`Servidor`

> Control_historial.java

> Historial_prestamo.java

> Agente.java

> IU_historial.java

## 🧪 5. Testing
<img width="1268" height="510" alt="image" src="https://github.com/user-attachments/assets/4130f86b-e258-4351-8eec-a9c0d9bd8bfd" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="739" height="134" alt="image" src="https://github.com/user-attachments/assets/b68b8101-cb08-468e-a82c-13d9aa2e2d02" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it6-0.6.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -it6-0.6.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.
