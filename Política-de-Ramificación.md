Para la creación de ramas en el repositorio del proyecto, se seguirá gitflow adaptándolo a 
nuestro primer ciclo del PUD. Por tanto, tendremos: 

**-Rama develop:** Rama principal de desarrollo y donde se realizará la integración de los 
módulos generados en las iteraciones. 

**-Ramas feature:** Tendremos una rama feature por iteración. En cada una de ellas se 
implementará un caso de uso (tanto en servidor como en cliente). También en estas ramas 
se implementarán las pruebas unitarias (tests de junit). 

**-Rama master:** Es la rama que refleja el entorno de producción, el software que 
desplegaremos en el cliente. 

Dado a que la **versión generada tras el primer ciclo** del 
PUD contiene solo 10 de los 30 casos de uso identificados, **no se publicará en esta rama 
dicha versión (sí será visible en develop).** En este sentido, **tampoco tendremos ramas 
release, dado que no publicaremos ninguna versión durante todo el ciclo.**