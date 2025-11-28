 ## **📋1. Especificación de requisitos**

En la iteración 5 se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

RF5: El estudiante/docente puede acceder a recursos electrónicos si verifica sus derechos.

Este requisito se corresponde con el caso de uso CDU3 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 5:

-Diagrama casos de uso del cliente. Objetivo: Representar cómo el estudiante/docente interactúa desde el cliente para verificar sus derechos y luego acceder a recursos electrónicos.

<img width="511" height="272" alt="RF5_EC" src="https://github.com/user-attachments/assets/389ee105-2e99-4cf4-9ac9-d05af486edf3" />

-Diagrama casos de uso del servidor. Objetivo: Mostrar cómo el sistema servidor gestiona la verificación de derechos y concede acceso a recursos electrónicos.

<img width="554" height="269" alt="RF5_ES" src="https://github.com/user-attachments/assets/a08db88c-5f06-43e6-882b-7588246352f9" />

-Diagrama de clases de análisis del cliente. Objetivo: Mostrar la colaboración entre componentes cliente para verificar derechos y acceder a recursos electrónicos.

<img width="625" height="177" alt="RF5_DC" src="https://github.com/user-attachments/assets/005bff22-1891-4dad-bf80-13928b79b09a" />

-Diagrama de clases de análisis del servidor. Objetivo: Mostrar cómo el servidor gestiona la validación de derechos y gestión de recursos electrónicos.

<img width="625" height="177" alt="DS2 0" src="https://github.com/user-attachments/assets/49f066f1-ef1f-4725-853a-d30db2870c51" />

-Proyecto .vpp:

[<img width="113" height="126" alt="Imagen_vpp" src="https://github.com/user-attachments/assets/3a275b86-e6df-4eab-90d7-75b057ac5904" />](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/blob/1928b4c045096e111bb41c49f9541be04c4f9b78/diagramas/Analisis/it5/Proyecto_DCU_RF5.vpp)

Proyecto_DCU_RF5.vpp

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 5:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="916" height="295" alt="image" src="https://github.com/user-attachments/assets/889f38f3-7de6-411d-b985-675a4f0217ed" />

-Diagrama de clases del servidor.
Objetivo: Mostrar las clases concretas del servidor.

<img width="947" height="238" alt="image" src="https://github.com/user-attachments/assets/8feceebc-91a6-42d8-9b76-8232f099a0ec" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="1016" height="502" alt="image" src="https://github.com/user-attachments/assets/cdfb4ff6-5aa6-4e9b-80ca-585a33301523" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="929" height="470" alt="image" src="https://github.com/user-attachments/assets/f9349523-b2ef-4d57-94e6-d30eb4d72821" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it5/iteracion5Cliente.vpp)

iteracion5Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it5/iteracion5Servidor.vpp)

iteracion5Servidor.vpp


## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 5

Se ha añadido un nuevo módulo de Maven con nombre it5, este genera automáticamente la estructura del nuevo módulo, después se añaden las clases en sus respectivos packages, tambien se ha cambiado el pom para facilitar los casos de prueba.

Clases añadidas en la iteración 5:

`Cliente`

> Control_recursos.java

> Control_verificacion.java

> Usuario.java

> Proxy.java

> IU_recursos.java (Contiene el main)

> IU_verificar.java

`Servidor`

> Control_gesition_recursos.java

> Control_validar.java

> Recursos.java

> Agente.java

> IU_acceso_recursos.java

> IU_verificacion_derechos.java

## 🧪 5. Testing
<img width="1303" height="684" alt="image" src="https://github.com/user-attachments/assets/1d3c66eb-c4da-4318-a41a-0df5cd37702b" />

Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias.

## 🛠️ 6. Construcción
<img width="734" height="152" alt="image" src="https://github.com/user-attachments/assets/04956c94-d0fc-479c-873f-587958c7b617" />


La build finalizó con BUILD SUCCESS, se generó el artefacto `it5-0.5.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -it5-0.5.0-SNAPSHOT.jar`. Finalmente, se lanzó `mvn clean install` para construir e instalar el módulo en el repositorio local, dejando el proyecto preparado para el resto de las iteraciones.
