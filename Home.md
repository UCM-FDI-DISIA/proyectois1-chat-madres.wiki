# Scrabble

Scrabble es un juego de mesa clásico de palabras que combina estrategia, vocabulario y pensamiento crítico. Fue creado en 1938 por Alfred Butts, un arquitecto estadounidense, y desde entonces se ha convertido en uno de los juegos de palabras más populares del mundo.

En Scrabble, los jugadores utilizan fichas con letras para formar palabras sobre un tablero cuadriculado. Cada letra tiene un valor en puntos, y el objetivo del juego es obtener la mayor puntuación posible construyendo palabras en el tablero, aprovechando casillas especiales que duplican o triplican el valor de letras o palabras completas.

Scrabble puede jugarse entre 2 a 4 jugadores, aunque también existen variantes en línea y adaptaciones para más participantes. Además de su valor recreativo, es un juego ampliamente valorado por su capacidad para mejorar el vocabulario, la ortografía y las habilidades lingüísticas en general.

Con ediciones en más de 30 idiomas y millones de copias vendidas en todo el mundo, Scrabble no solo es un pasatiempo familiar, sino también una disciplina competitiva con torneos locales, nacionales e internacionales.

Este proyecto tiene como objetivo programar e implementar una versión digital de Scrabble, replicando sus mecánicas principales y permitiendo una experiencia de juego interactiva entre uno o varios jugadores, ya sea en forma local o en línea. La implementación también permitirá explorar aspectos técnicos como estructuras de datos para manejo de tablero, verificación de palabras mediante diccionarios, interfaz de usuario, y control de turnos.

Este proyecto no solo busca recrear una versión funcional del juego, sino también aplicar buenas prácticas de programación y colaboración en equipo.

# Objetivos

Scrubble es un juego que invita a jugar con el lenguaje desde la creatividad y la ocurrencia. Sus objetivos principales son:
* **Estimular la creatividad lingüística:** invitar a las personas jugadoras a formar palabras reales, a partir de combinaciones aleatorias de letras.
* **Fomentar la improvisación y la agilidad mental:** promover respuestas rápidas, ingeniosas y justificadas en el momento.
* **Explorar los límites del conocimiento y uso del idioma:** valorar palabras poco comunes, olvidadas o inesperadas, siempre dentro del idioma compartido.
* **Ejercitar la argumentación:** no basta con proponer una palabra, hay que defender su existencia, uso o significado ante el resto de las personas.
* **Celebrar el error:** convertir la duda o el fallo en una oportunidad para el juego, la reflexión y la risa.
* **Promover la complicidad y el juego colectivo:** generar momentos de humor, conexión y creatividad compartida.

# Gestión de riesgos

Basado en la gestión de riesgos de Boehm.

| Categoría       | Riesgo                                                                                         | Probabilidad | Severidad     | Nivel           | Mitigación                                                                                       |
|------------------|------------------------------------------------------------------------------------------------|-------------:|--------------:|---------------:|----------------------------------------------------------------------------------------------------|
| Técnico          | El sistema no detecta palabras inválidas y permite jugadas incorrectas.                        | Ocasional    | Serio         | Medio          | Revisar cómo se validan las palabras y probar distintos casos.                                     |
| Técnico          | Error en el cálculo de puntuación total, afectando el resultado final.                         | Ocasional    | Serio         | Medio          | Comprobar los cálculos con ejemplos reales y corregir si hay errores.                              |
| Técnico          | Fallo al actualizar el tablero en tiempo real, provocando inconsistencias entre jugadores.     | Probable     | Crítico       | Intolerable    | Probar partidas con varios jugadores para asegurar que todos ven lo mismo.                         |
| Técnico          | Pérdida de progreso al no guardar correctamente el estado de la partida.                       | Ocasional    | Crítico       | Alto           | Asegurarnos de guardar el juego varias veces durante la partida.                                   |
| Técnico          | Error en la selección de jugadores (por entradas inválidas), impidiendo iniciar la partida.    | Remoto       | Menor         | Tolerable      | Revisar las opciones de entrada antes de empezar el juego.                                         |
| Técnico          | El sistema no detecta correctamente la condición de fin de partida.                            | Remoto       | Serio         | Bajo           | Revisar bien las reglas de fin de juego y hacer pruebas completas.                                 |
| Técnico          | Fallos de interfaz: fichas que desaparecen, se superponen o no se pueden arrastrar correctamente. | Frecuente  | Menor         | Medio          | Probar la interfaz varias veces y arreglar los errores que aparezcan.                              |
| Organizativo     | Descoordinación entre miembros del equipo, provocando integración tardía de funcionalidades.   | Ocasional    | Crítico       | Alto           | Reunirnos regularmente y mantenernos al día con lo que hace cada uno.                              |
| Organizativo     | Retrasos en desarrollo por mala estimación del esfuerzo.                                       | Probable     | Serio         | Alto           | Planificar mejor y dividir el trabajo en tareas más pequeñas.                                      |
| Humano           | Dependencia excesiva en un único miembro para tareas críticas.                                 | Probable     | Serio         | Alto           | Compartir conocimientos y que más de una persona conozca cada parte.                               |
| Humano           | Ausencia de miembros clave en fechas de entrega.                                               | Remoto       | Crítico       | Medio          | Repartir bien el trabajo y tener un plan si alguien no está.                                       |
| Herramientas     | Fallo o conflicto con librerías externas (React, canvas) afectando la interfaz.                | Ocasional    | Serio         | Medio          | Probar las herramientas con tiempo y tener una alternativa si fallan.                              |
| Global           | Cambios de requisitos no controlados que alteran la arquitectura.                              | Remoto       | Crítico       | Medio          | Acordar bien lo que se va a hacer antes de cambiar cosas.                                          |
| Global           | No realizar suficientes pruebas antes de la entrega, resultando en errores graves.             | Frecuente    | Crítico       | Intolerable    | Probar todo bien antes de entregar para evitar fallos grandes.                                     |

# Estructura

Scrubble se desarrolla en rondas donde cada jugador, por turno, debe formar una palabra real utilizando un conjunto limitado de letras obtenidas al azar. La mecánica principal se basa en el cruce entre azar, lenguaje y justificación verbal.
La estructura básica del juego es la siguiente:
1. **Elección del primer jugador:** se colocan todas las fichas dentro de su bolsa y cada jugador coge una ficha, aquel jugador que tenga la letra más próxima al principio del alfabeto será el que comience la partida (el comodín se considera anterior a la letra "A"). Se vuelven a dejar todas estas fichas dentro de la bolsa.
2. **Reparto de letras:** al inicio de cada ronda, cada jugador coge 7 fichas y las coloca en su atril.
3. **Turno del primer jugador:** combina dos o más letras para formar una palabra en vertical u horizontal, la cual debe tener una de sus letras en la casilla central. 
4. **Turno del resto de jugadores:** cada persona, en su turno, debe hacer uno de los siguientes movimientos: proponer una palabra real que pueda formarse únicamente con las letras disponibles, pasar (es decir, perder el turno) o cambiar una o todas las fichas de su atril por unas fichas nuevas de la bolsa (en este caso, ese jugador no podrá formar palabra hasta el siguiente turno). 
5. **Comprobación de palabras:** tras proponer su palabra, el sistema verificará automáticamente su validez utilizando su propio diccionario interno. De este modo, no será necesario que el grupo compruebe manualmente la palabra ni que recurra a fuentes externas.
6. **Puntuación:** la puntuación de una palabra se obtiene sumando el valor de cada letra y aplicando los premios del tablero (doble o triple letra/palabra). Cuando un jugador utiliza las 7 fichas de su atril en un solo turno, realiza un SCRABBLE y obtiene 50 puntos adicionales, que se suman al resultado de la palabra (tras aplicar los multiplicadores). Al finalizar su turno, el jugador repone sus fichas hasta tener nuevamente 7 en el atril.
7. **Final de la partida:** la partida termina cuando un jugador usa todas sus fichas y no quedan más en la bolsa o todos los jugadores pasan dos turnos consecutivos. Al final, el sistema resta de la puntuación de cada jugador el valor de las letras que le queden en el atril. Se suman esos puntos al total del jugador que se quedó sin fichas.

# Sprint

## Duración

* **Duración:** 2 semanas
* **Objetivo:** Implementar el juego Scrabble.

Este sprint marca el inicio del desarrollo del proyecto. Se centra en construir la estructura esencial para que una partida funcional pueda realizarse de principio a fin.

---

## Objetivos del Sprint

* Definir y aplicar las reglas básicas del juego en su versión digital.
* Desarrollar las funcionalidades principales descritas en las historias de usuario.
* Establecer una estructura mínima de trabajo colaborativo.
* Organizar y asignar tareas al equipo de desarrollo.
* Utilizar GitHub (Issues y Project Board) como herramienta central de seguimiento.

---


## Roles

* **Product Owner:** 
Antonio Gao
* **Scrum Master:** 
Sara Alonso Bartolomé
* **Equipo de desarrollo:** 
Rocío Larrea Briceño,
Silvia García Torres,
Sara Marín Ochoa,
Daniel Doménech Herranz y
Ana Marcos Hernández

> Estos roles se documentarán a medida que avance el trabajo colaborativo.

---

## Seguimiento

El progreso de este sprint se gestionará mediante:
* **Issues:** para registrar y asignar tareas.
* **Project Backlog:** para organizar el flujo de trabajo.
* **Revisiones periódicas:** para evaluar el avance y ajustar prioridades.
* [Ver Issues](https://github.com/UCM-FDI-DISIA/proyectois1-chat-madres/issues)
* [Ver Project Backlog](https://github.com/orgs/UCM-FDI-DISIA/projects/157/views/1)

