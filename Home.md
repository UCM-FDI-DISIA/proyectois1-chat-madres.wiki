# Scrabble

Scrabble es un juego de mesa clásico de palabras que combina estrategia, vocabulario y pensamiento crítico. Fue creado en 1938 por Alfred Butts, un arquitecto estadounidense, y desde entonces se ha convertido en uno de los juegos de palabras más populares del mundo.

En Scrabble, los jugadores utilizan fichas con letras para formar palabras sobre un tablero cuadriculado. Cada letra tiene un valor en puntos, y el objetivo del juego es obtener la mayor puntuación posible construyendo palabras en el tablero, aprovechando casillas especiales que duplican o triplican el valor de letras o palabras completas.

Scrabble puede jugarse entre 2 a 4 jugadores, aunque también existen variantes en línea y adaptaciones para más participantes. Además de su valor recreativo, es un juego ampliamente valorado por su capacidad para mejorar el vocabulario, la ortografía y las habilidades lingüísticas en general.

Con ediciones en más de 30 idiomas y millones de copias vendidas en todo el mundo, Scrabble no solo es un pasatiempo familiar, sino también una disciplina competitiva con torneos locales, nacionales e internacionales.

Este proyecto tiene como objetivo programar e implementar una versión digital de Scrabble, replicando sus mecánicas principales y permitiendo una experiencia de juego interactiva entre uno o varios jugadores, ya sea en forma local o en línea. La implementación también permitirá explorar aspectos técnicos como estructuras de datos para manejo de tablero, verificación de palabras mediante diccionarios, interfaz de usuario, y control de turnos.

Este proyecto no solo busca recrear una versión funcional del juego, sino también aplicar buenas prácticas de programación y colaboración en equipo.

# Objetivos

El objetivo general de este proyecto es desarrollar una versión digital del clásico juego de mesa Scrabble, adaptada al entorno digital bajo el nombre Scrubble, que ofrezca una experiencia de juego fluida, intuitiva y fiel a las reglas originales.

**Objetivos específicos**
* Desarrollar una versión digital y completamente funcional del juego Scrabble.
* Permitir partidas entre 2 y 4 jugadores, gestionando los turnos de forma automática y manteniendo la coherencia de las reglas.
* Diseñar una interfaz gráfica clara y atractiva, que muestre de manera visual el tablero, las fichas disponibles y la puntuación de cada jugador.
* Implementar un sistema de validación automática de palabras, que utilice un diccionario interno para comprobar la validez de las jugadas en tiempo real.
* Gestionar el reparto, colocación y reposición de fichas, respetando las cantidades y valores originales del juego.
* Calcular la puntuación de cada jugada de forma automática, teniendo en cuenta las casillas especiales del tablero (doble/triple letra o palabra).
* Registrar el historial de jugadas y puntuaciones para permitir la revisión de la partida en cualquier momento.
* Ofrecer un sistema de ayuda o guía que facilite la comprensión de las reglas a los nuevos jugadores.
* Mantener un registro de riesgos, tareas y avances, fomentando la colaboración y el seguimiento del progreso del desarrollo.
* Garantizar un rendimiento fluido y una experiencia de usuario estable, minimizando errores y optimizando tiempos de respuesta.
* Asegurar la calidad del código, mediante buenas prácticas de programación, control de versiones y pruebas continuas.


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

El repositorio de Scrubble está organizado para facilitar el desarrollo colaborativo, la documentación clara y el seguimiento ágil del progreso del proyecto. A continuación, se detallan los principales componentes que lo conforman:

README.md: archivo principal del repositorio que ofrece una visión general del proyecto. Incluye información básica sobre el objetivo del juego, el estado actual del desarrollo, enlaces a la wiki y a las herramientas de seguimiento, así como indicaciones iniciales para contribuir o ejecutar el proyecto.

Wiki: espacio dedicado a la documentación funcional y técnica del proyecto. Contiene los objetivos, la descripción del sistema, las historias de usuario, la gestión de riesgos, la arquitectura prevista y las guías de instalación y contribución. Se actualiza conforme avanza el desarrollo.

Project Backlog: repositorio de todas las funcionalidades planificadas, mejoras y requisitos pendientes de implementar. 

Sprint Backlog: conjunto de tareas seleccionadas del Project Backlog para desarrollarse durante un sprint determinado. Permite al equipo centrarse en objetivos concretos y medibles a corto plazo, facilitando la planificación y el seguimiento del progreso.

Issues: sección utilizada para registrar incidencias, nuevas funcionalidades o mejoras propuestas.

Project Board: tablero visual que refleja el estado actual de las tareas (To Do, In Progress, Done). Permite gestionar el flujo de trabajo de forma ágil y mantener una visión clara del progreso del equipo.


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

