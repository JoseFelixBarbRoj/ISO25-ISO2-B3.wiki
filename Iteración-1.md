## **📋1. Especificación de requisitos**

En la primera iteración se implementará por completo el siguiente requisito funcional de los identificados en la fase de inicio:

-RF1: El usuario debe realizar el inicio de sesión único con SSO para acceder al sistema.

Este requisito se corresponde con el caso de uso CDU1 tal y como se planificó y especificó en la fase de inicio (iteración 0).

## **🧩2. Diagramas de análisis**

A continuación, se mostrarán los diagramas de casos de uso y clases de análisis del cliente/servidor correspondiente al requisito funcional de la iteración 1:

-Diagrama casos de uso del cliente.
Objetivo: Representar cómo los usuarios (estudiantes/docentes) acceden al sistema mediante SSO desde el cliente.

<img width="505" height="318" alt="RF1_EC" src="https://github.com/user-attachments/assets/6e259875-58de-4591-9105-22a980a0c097" />

 

-Diagrama casos de uso del servidor.
Objetivo: Mostrar cómo el sistema servidor valida la sesión con SSO.

<img width="600" height="318" alt="RF1_ES" src="https://github.com/user-attachments/assets/7edc925b-980b-4155-b413-5ef77040076f" />

-Diagrama de clases de análisis del cliente. 
Objetivo: Representar cómo los componentes del cliente colaboran para permitir que el usuario realice el inicio de sesión único (SSO) y envíe la información al servidor. 

<img width="649" height="206" alt="RF1_DC" src="https://github.com/user-attachments/assets/2f443080-52bb-4d6f-96a4-a7bd0e060c3c" />

-Diagrama de clases de análisis del servidor.
Objetivo: Mostrar cómo los componentes del servidor colaboran para validar la autenticación SSO recibida desde el cliente y gestionar la sesión del usuario. 

<img width="610" height="157" alt="RF1_DS" src="https://github.com/user-attachments/assets/45480ccf-b005-4031-a386-0c0ba11c989d" /> 

-Proyecto .vpp:

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/blob/1928b4c045096e111bb41c49f9541be04c4f9b78/diagramas/Analisis/it1/Proyecto_DCU_RF1.vpp)

Proyecto_DCU_RF1.zip

## 🎨 3. Diagramas de diseño

A continuación, se mostrarán los diagramas de clases y de secuencia del cliente y servidor correspondientes al requisito funcional de la iteración 1:

-Diagrama de clases del cliente.  
Objetivo: Representar las clases concretas del cliente.

<img width="845" height="248" alt="image" src="https://github.com/user-attachments/assets/2188626b-fb6b-43cb-9334-b13db9f70a6b" />

-Diagrama de clases del servidor.  
Objetivo: Mostrar las clases concretas del servidor.

<img width="1118" height="271" alt="image" src="https://github.com/user-attachments/assets/ff9ffea5-e4a9-44cc-8a81-0d92311f9e2a" />

-Diagrama de secuencia del cliente.  
Objetivo: Representar la secuencia de acciones concretas del cliente.

<img width="927" height="314" alt="image" src="https://github.com/user-attachments/assets/3163da68-6adb-43e5-8892-0153ec3e0023" />

-Diagrama de secuencia del servidor.  
Objetivo: Mostrar la secuencia de acciones concretas del servidor.

<img width="771" height="227" alt="image" src="https://github.com/user-attachments/assets/3f44515a-f9bf-4349-993c-8a1a93f9ef54" />

-Proyectos .vpp(dos archivos .vpp correspondientes uno a cliente y otro a servidor, en cada uno están los diagramas de clases y de secuencia de cada uno, es decir dos diagramas por archivo):

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it1/iteracion1Cliente.vpp)

iteracion1Cliente.vpp

[<img width="113" height="126" src="https://github.com/user-attachments/assets/17b54608-09fc-4806-b7ae-ce58223ed119" width="70"/>](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/raw/refs/heads/develop/diagramas/Dise%C3%B1o/it1/iteracion1Servidor.vpp)

iteracion1Servidor.vpp

## 💼 4. Implementación

A continuación se explica como los implementadores han desarrollado la iteracion 1

Se ha creado un proyecto maven, con el comando 

[mvn archetype:generate -DarchetypeArtifactId="maven-archetype-quickstart" -DarchetypeGroupId="org.apache.maven.archetypes" -DarchetypeVersion="1.4" -DgroupId="iso2" -DartifactId="lab_b3"]

Esto genera el proyecto con el pom padre es el que maneja las dependencias del Junit.

Despues se crea un pom hijo como nuevo modulo en una carpeta it1 donde está el src con las clases .java

<img width="188" height="199" alt="image" src="https://github.com/user-attachments/assets/8b5e924f-b839-45a2-9ebd-ca6ac7debef3" />

Clases añadidas en la iteracion 1:

`Cliente`

> Controlador_autentificacion.java

> Usuario.java

> Proxy.java

> Pantalla_login_sso.java (Contiene el main)

`Servidor`

> Controlador_sesion.java

> UsuarioServ.java

> Agente.java

> Interfaz_sso_universidad.java

# 🧪 5. Testing
Se realizó la validación técnica del módulo mediante Maven. Se ejecutó primero el ciclo completo `mvn clean verify`, que incluye la compilación del código fuente y la ejecución automática de las pruebas unitarias. 
<img width="1604" height="532" alt="image" src="https://github.com/user-attachments/assets/2c1119c5-be7e-4839-84c1-cbe30ab3f8cb" />

## 🛠️ 6. Construcción
La build finalizó con 'BUILD SUCCESS', se generó el artefacto `it1-1.0-SNAPSHOT.jar` en la carpeta `target/` y se comprobó que el `.jar` se ejecutaba correctamente mediante `java -jar it1-1.0-SNAPSHOT.jar`. 
<img width="726" height="245" alt="image" src="https://github.com/user-attachments/assets/92e1e000-cdb5-46d0-8e70-d6834cd26436" />

## Fix de implementación y test
Hemos cambiado el nombre de la capa de persistencia del cliente de Agente a Proxy. Por consecuencia, hemos cambiado los test de AgenteTest a ProxyTest. Las debidas implementaciones han sido probadas con los mismo comandos, funciona y se construye todo a la perfección. No se insertan fotos ya que el resultado es bastante parecido al original solo cambiando que el nombre de la clase AgenteTest ahora se llama ProxyTest.

