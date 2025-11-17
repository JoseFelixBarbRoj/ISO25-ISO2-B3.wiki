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
- [#8](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/8)  
- [#9](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/9)  
- [#10](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/10)  
- [#11](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/11)  
- [#12](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/12)  

### Issues completados en Iteración 3
- [#19](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/19) 
- [#20](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/20)
- [#21](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/21)

### Issues de tipo *fix*
- [#13](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/13)  
- [#14](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/14)  
- [#16](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/16)  
- [#17](https://github.com/JoseFelixBarbRoj/ISO25-ISO2-B3/issues/17)  

---

Política de ramas: dada una aplicación multicomponente, en este caso cliente-servidor, y siguiendo el estilo recomendado por GitFlow, realmente se tienen en la industria 2 alternativas ampliamente aceptadas:

- **Monorepo**  
  Un único repositorio para toda la aplicación. Los commits y cambios son a nivel de aplicación y se desarrollan de forma paralela todos los componentes.  
  Esto implica que las ramas son a nivel de funcionalidad tal y como recomienda GitFlow.  
  Cada componente ocupa una parte distinta en el repo (carpetas), de modo que no haya interferencias en el trabajo de distintos implementadores y se permita que varios trabajen a la vez.  
  Este enfoque está particularmente recomendado para las siguientes situaciones:  
    - Los componentes (cliente y servidor) están fuertemente acoplados: este es nuestro caso, no hay ningún caso en el que el cliente y el servidor no interactúen.  
    - El equipo de desarrollo es el mismo para todos los componentes: este también es nuestro caso.  
    - El ciclo de vida y la planificación es la misma para todos los componentes: este también es nuestro caso.

- **Polyrepo**  
  Cada componente se desarrolla en un repositorio aparte. Esto está recomendado para las situaciones inversas al monorepo:  
    - Los componentes están desacoplados (sistemas de publicación y suscripción).  
    - Los equipos de desarrollo o incluso las empresas encargadas de los componentes son distintas.  
    - Los componentes siguen ciclos de vida muy diferentes y existen diferencias en la velocidad de generación de versionado.

GitFlow, en cualquier caso, recomienda trabajar a nivel de funcionalidad, de modo que al versionar se versione en cuanto al contenido (funcionalidades incluidas) en el producto o servicio.  
GitFlow no recomienda hacer ramas por componentes porque esto atenta contra la independencia con respecto a la **estructura** del proyecto.  
Si lo que se pretende es versionar aparte cliente y servidor, se debe utilizar un enfoque polyrepo, y solo si los ciclos de vida son radicalmente distintos para ambos componentes (lo cual normalmente se da) porque están desacoplados y el desarrollo de uno no necesariamente implica el desarrollo del otro, **LO CUAL NO ES NUESTRO CASO**.
