# Reunión - Viernes 24 de octubre de 2025

**Asistencia:** faltan Manuel y José Antonio  

---

## Supervisando iteración 4

- Se ha revisado el estado actual de la **iteración 4**.  
- Se acuerda **aumentar el trabajo del tester**, quien a partir de ahora será también el responsable del **versionado de la rama `dev`**, aplicando **1 versión menor por cada iteración** (por ejemplo: 0.3.0 → 0.4.0).  
- Se confirma el flujo de trabajo para el versionado y la responsabilidad del tester en asegurar que las versiones sean consistentes entre iteraciones.

---

## Issues

### Issues completados en Iteración 4
*(añade aquí los enlaces reales)*  
- Issue IT4-1  
- Issue IT4-2  
- Issue IT4-3  

### Nuevos Issues creados para Iteración 5
*(añade aquí los enlaces reales)*  
- Issue IT5-1  
- Issue IT5-2  
- Issue IT5-3  

---

## Política de ramas

Se mantiene la política previamente establecida basada en GitFlow, aplicable a una arquitectura **cliente-servidor** incluida dentro de un mismo proyecto.  
Los criterios discutidos y reafirmados son los siguientes:

- **Monorepo**  
  - Un único repositorio para toda la aplicación (cliente y servidor).  
  - Los commits afectan al proyecto completo, manteniendo una evolución coherente de ambos componentes.  
  - Las ramas se basan **en funcionalidades**, no en componentes.  
  - Recomendado cuando:  
    - Los componentes están fuertemente acoplados (**nuestro caso**).  
    - El mismo equipo desarrolla cliente y servidor (**nuestro caso**).  
    - El ciclo de vida es compartido (**nuestro caso**).

- **Polyrepo**  
  - Repositorios separados por componentes.  
  - Aplicable cuando:  
    - Los componentes están desacoplados.  
    - Los equipos de desarrollo son distintos.  
    - Los ciclos de vida entre componentes difieren.

Conforme a GitFlow, se concluye que:  
- Las ramas deben estar orientadas **por funcionalidad**, no por componente.  
- Si se requiriera versionar por separado el cliente y el servidor, sería necesario un enfoque **polyrepo**, únicamente válido si sus ciclos de vida fuesen distintos (lo cual **no ocurre en este proyecto**).

