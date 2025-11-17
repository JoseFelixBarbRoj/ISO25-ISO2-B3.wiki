# Reunión - Lunes 17 de noviembre de 2025

**Asistencia:** falta José Antonio  

---

## Supervisando iteración 2

- La **iteración 2** se encuentra finalizada.  
- Se ha realizado la **comprobación del IT 2**.  
- Se ha revisado el proceso de la **iteración 3**, especialmente en lo referente a la **política de ramas**.  

---

## Issues

### Issues completados en Iteración 2
- #8  
- #9  
- #10  
- #11  
- #12  

### Issues completados en Iteración 3
- #19  
- #20  
- #21  

### Issues de tipo *fix*
- #13  
- #14  
- #16  
- #17  

---

## Política de ramas

Se ha debatido la política de ramas adecuada para el proyecto, teniendo en cuenta que se trata de una **aplicación multicomponente cliente-servidor** y siguiendo recomendaciones alineadas con **GitFlow**.  
Existen dos enfoques ampliamente aceptados en la industria:

### 🔹 Monorepo
Un único repositorio que contiene todos los componentes de la aplicación.  
Las ramas se gestionan **por funcionalidad**, no por componentes, y cada parte de la aplicación se organiza en **carpetas** para evitar interferencias entre implementadores.

Este enfoque es especialmente recomendado cuando:
- Los componentes están **fuertemente acoplados** → *nuestro caso (cliente y servidor dependen entre sí).*  
- El equipo de desarrollo es el mismo para todos los componentes → *también nuestro caso.*  
- El ciclo de vida y la planificación es común a todos los componentes → *nuestro caso igualmente.*

### 🔹 Polyrepo
Cada componente en un repositorio independiente.  
Adecuado cuando:
- Los componentes están **desacoplados**.  
- Los equipos de desarrollo son distintos.  
- Los ciclos de vida difieren significativamente.  

---

## Conclusiones sobre GitFlow

- GitFlow recomienda trabajar **por funcionalidades**, no por componentes.  
- Crear ramas separadas para cliente y servidor **no es adecuado** salvo que se siga un enfoque polyrepo.  
- Este proyecto **no** cumple las condiciones para un polyrepo, ya que cliente y servidor están acoplados, comparten equipo y planificación.  
- Por tanto, el modelo **monorepo** es el más adecuado para este proyecto.

---

## Feedback

El equipo no ha encontrado dificultades significativas durante la iteración, **salvo algunos fixes realizados por los implementadores** y ciertos problemas al **subir y descargar archivos de la Wiki**.  
Se consultará al profesor para aclarar estos problemas y establecer la manera correcta de proceder.
