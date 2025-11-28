## **📋1. Especificación de requisitos**

En esta la iteración 2 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

-RF2: Los estudiantes/docentes pueden buscar y consultar catálogos bibliográficos en general.

Este requisito se corresponde con el caso de uso CDU2 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 2:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo los usuarios (estudiantes/docentes) interactúan desde el cliente para buscar y consultar el catálogo bibliográfico general.

<img width="483" height="306" alt="RF2_EC" src="https://github.com/user-attachments/assets/086130bc-6e0f-4580-a91d-bf2d82bf91d1" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el sistema servidor procesa la búsqueda y consulta del catálogo bibliográfico.

<img width="664" height="330" alt="RF2_ES" src="https://github.com/user-attachments/assets/c7d12473-b0e9-4d28-8097-7350fc1c4827" />


-Diagrama de clases de análisis del cliente. Objetivo: Representar cómo los componentes del cliente colaboran para permitir que el estudiante busque y consulte el catálogo bibliográfico general.

<img width="693" height="93" alt="Consulta" src="https://github.com/user-attachments/assets/f9ce9fb3-5e0a-4fe8-9d08-c8906e263cbe" />


-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo los componentes del servidor colaboran para procesar la consulta de catálogo bibliográfico (y su/sus respectivo(s) libros) y devolver los resultados al cliente.

<img width="723" height="208" alt="DS" src="https://github.com/user-attachments/assets/159b405c-1cc1-46a7-a486-8f3872220aaa" />

-Proyecto .vpp:

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/blob/1928b4c045096e111bb41c49f9541be04c4f9b78/diagramas/Analisis/it2/Proyecto_DCU_RF2.vpp)

Proyecto_DCU_RF2.zip

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 2:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="756" height="246" alt="image" src="https://github.com/user-attachments/assets/d20c77c4-f267-435e-bec7-2905938ecc5a" />

-Diagrama de clases del servidor.  
Objetivo: Mostrar las clases concretas del servidor.

<img width="713" height="319" alt="image" src="https://github.com/user-attachments/assets/1379ae30-1e91-43d3-b815-ecce5a2875b4" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="789" height="309" alt="image" src="https://github.com/user-attachments/assets/39c3fc8d-8f32-449a-9e4d-7b373cb3bdce" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="789" height="416" alt="image" src="https://github.com/user-attachments/assets/0baf463e-ad5e-49d3-ab0e-2b9a678ef14a" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it2/iteracion2Cliente.vpp)

iteracion2Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it2/iteracion2Servidor.vpp)

iteracion2Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 2

Se ha creado un proyecto maven, con el comando 

[mvn archetype:generate -DarchetypeArtifactId="maven-archetype-quickstart" -DarchetypeGroupId="org.apache.maven.archetypes" -DarchetypeVersion="1.4" -DgroupId="iso2" -DartifactId="lab_b3"]

Esto genera el proyecto con el pom padre es el que maneja las dependencias del Junit.

Despues se crea un pom hijo como nuevo modulo en una carpeta it2 donde está el src con las clases .java

Este nuevo proyecto se añade con la it1 pasada

<img width="292" height="130" alt="image" src="https://github.com/user-attachments/assets/beac5544-5512-4d02-b7ab-1d69184a684d" />

En la carpeta src de esta iteración 2 se ha implementado dentro del cliente las clases Catalogo y Control_consulta dentro de la capa de dominio, la clase Proxy en la capa de persistencia y la clase IU_buscar_catalogo en la clase de presentación. Mientras que en servidor se ha implementado la case Catologo, Control_catalogo y Libro en la capa de dominio, la clase Agente en la capa de persistencia y la clase IU_consultar_catalogo en la capa de presentación

## 🧪 5. Testing
<img width="1263" height="525" alt="image" src="https://github.com/user-attachments/assets/79ba6548-eb4e-4b8d-aae6-5dd93d4f3afa" />
Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo mvn clean verify, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="733" height="135" alt="image" src="https://github.com/user-attachments/assets/5f66949d-e160-42ba-90e9-1481c5cfe234" />

La build finalizó con **BUILD SUCCESS**, se generó el artefacto `it2-1.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it2-1.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.
