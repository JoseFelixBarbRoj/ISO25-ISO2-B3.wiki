## **📋1. Especificación de requisitos**

En la iteración 3 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

-RF3: Los estudiantes/docentes pueden buscar y consultar material bibliográfico de las asignaturas matriculadas/impartidas.

Este requisito se corresponde con el caso de uso CDU3 tal y como se planificó y especificó en la fase de inicio (iteración 0).


## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 3:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo los estudiantes/docentes interactúan desde el cliente para buscar y consultar material bibliográfico vinculado a sus asignaturas matriculadas o impartidas.
 
<img width="717" height="453" alt="CUC" src="https://github.com/user-attachments/assets/f0ea0b48-e6bf-456b-b0ff-6b844834fc85" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el sistema servidor procesa la búsqueda y consulta de material bibliográfico específico para cada asignatura.
 
<img width="917" height="461" alt="CUS" src="https://github.com/user-attachments/assets/d7cbfb15-c592-4c02-a134-eb2e6272d16a" />

-Diagrama de clases de análisis del cliente. Objetivo: Reflejar cómo los componentes del cliente colaboran para que en nuestro catálogo se realicen las búsquedas y consultas del material bibliográfico filtrado por asignaturas. 
 
<img width="766" height="136" alt="1dcd" src="https://github.com/user-attachments/assets/14f17be4-19fc-46fa-9897-1086ed78809b" />


-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo los componentes del servidor colaboran para que el estudiante consulte en el sistema el catálogo y sus libros correspondientes a una asignatura concreta. 
 
<img width="912" height="267" alt="2" src="https://github.com/user-attachments/assets/f1afd8d3-656f-419a-8ff0-718b05cc2b24" />

-Proyecto .vpp:
 
[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/2c292522-99a9-439f-bcc3-d52ac76ff1ec"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/blob/1928b4c045096e111bb41c49f9541be04c4f9b78/diagramas/Analisis/it3/Proyecto_DCU_RF3.vpp)

Proyecto_DCU_RF3.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 3:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="1073" height="288" alt="image" src="https://github.com/user-attachments/assets/fd57211f-b2bd-47e5-9e5b-86283970acab" />

-Diagrama de clases del servidor.  
Objetivo: Mostrar las clases concretas del servidor.

<img width="1135" height="380" alt="image" src="https://github.com/user-attachments/assets/8dcc9a7b-ff76-4b34-91fb-08a7f705e3f5" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="893" height="319" alt="image" src="https://github.com/user-attachments/assets/f1cc0ae7-4124-4b4a-8698-3a2687f17f4c" />


-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="718" height="468" alt="image" src="https://github.com/user-attachments/assets/30f97ecc-7860-419d-a36d-ca3f1e45306b" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it3/iteracion3Cliente.vpp)

iteracion3Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it3/iteracion3Servidor.vpp)

iteracion3Servidor.vpp


## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 3

Se ha añadido un nuevo módulo de Maven con nombre it3, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages.

Clases añadidas en la iteración 3:

`Cliente`

> Control_consulta.java

> Catalogo.java

> Proxy.java

> IU_buscar_catalogo.java (Contiene el main)

`Servidor`

> Controlador_catalogo.java

> Estudiante.java

> Libro.java

> Catalogo.java

> Agente.java

> IU_consultar_catalogo.java


## 🧪 5. Testing
<img width="1274" height="560" alt="image" src="https://github.com/user-attachments/assets/d4591a66-4ade-41c4-9a21-001403401353" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="739" height="129" alt="image" src="https://github.com/user-attachments/assets/5a484954-34b3-4f51-abf8-1e5b54e0a5b8" />

La build finalizó con BUILD SUCCESS, se generó el artefacto `it3-1.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it3-1.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.


