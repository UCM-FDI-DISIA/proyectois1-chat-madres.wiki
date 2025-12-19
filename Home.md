# Scrabble

Scrabble es un juego de mesa clásico de palabras que combina estrategia, vocabulario y pensamiento crítico. Fue creado en 1938 por Alfred Butts, un arquitecto estadounidense, y desde entonces se ha convertido en uno de los juegos de palabras más populares del mundo.

En Scrabble, los jugadores utilizan fichas con letras para formar palabras sobre un tablero cuadriculado. Cada letra tiene un valor en puntos, y el objetivo del juego es obtener la mayor puntuación posible construyendo palabras en el tablero, aprovechando casillas especiales que duplican o triplican el valor de letras o palabras completas.

Scrabble puede jugarse entre 2 a 4 jugadores, aunque también existen variantes en línea y adaptaciones para más participantes. Además de su valor recreativo, es un juego ampliamente valorado por su capacidad para mejorar el vocabulario, la ortografía y las habilidades lingüísticas en general.

Con ediciones en más de 30 idiomas y millones de copias vendidas en todo el mundo, Scrabble no solo es un pasatiempo familiar, sino también una disciplina competitiva con torneos locales, nacionales e internacionales.

Este proyecto tiene como objetivo programar e implementar una versión digital de Scrabble, replicando sus mecánicas principales y permitiendo una experiencia de juego interactiva entre uno o varios jugadores, ya sea en forma local o en línea. La implementación también permitirá explorar aspectos técnicos como estructuras de datos para manejo de tablero, verificación de palabras mediante diccionarios, interfaz de usuario, y control de turnos.

Este proyecto no solo busca recrear una versión funcional del juego, sino también aplicar buenas prácticas de programación y colaboración en equipo.

En este proyecto utilizamos el motor Godot con un código escrito en GDScript.
Este proyecto fue creado como parte de una práctica educativa de Ingeniería de Software I mediante Github Classroom.


# Como jugar a nuestro Scrabble (reglas)


**Objetivo del juego:**

El objetivo del Scrabble es formar palabras sobre un tablero y sumar la mayor cantidad de puntos posibles usando las letras disponibles.



**Materiales del juego:**


* 1 tablero con 225 casillas (15x15).
* 100 fichas de letras, cada una con un valor en puntos.
* 4 atriles (uno por jugador).
* 1 bolsa para guardar las fichas.



**Distribución y valor de las letras (versión española):**


Letra | Cantidad | Puntos | Letra | Cantidad | Puntos
-- | -- | -- | -- | -- | --
A | 12 | 1 | N | 5 | 1
B | 2 | 3 | Ñ | 1 | 8
C | 4 | 3 | O | 9 | 1
CH | 1 | 5 | P | 2 | 3
D | 5 | 2 | Q | 1 | 5
E | 12 | 1 | R | 5 | 1
F | 1 | 4 | RR | 1 | 8
G | 2 | 2 | S | 6 | 1
H | 2 | 4 | T | 4 | 1
I | 6 | 1 | U | 5 | 1
J | 1 | 8 | V | 1 | 4
L | 4 | 1 | X | 1 | 8
LL | 1 | 8 | Y | 1 | 4
M | 2 | 3 | Z | 1 | 10
Comodines (blancos) | 2 | 0 |   |   |  



**Jugadores:**


De 2 a 4 jugadores.



**Preparación:**


* Todas las fichas van en la bolsa.
* Cada jugador toma 7 fichas al azar de la bolsa y las coloca en su atril.
* Se elige quién comienza (por sorteo).
* El turno de juego sigue en sentido horario.



**Desarrollo del juego:**


Cada turno, un jugador puede:
*  Formar una palabra válida en el tablero.
*  Intercambiar fichas (si quedan en la bolsa).
*  Pasar el turno (si no puede o no quiere jugar).


1. Colocación de palabras:


*  Las palabras pueden colocarse horizontal o verticalmente.
*  El primer jugador debe colocar una palabra horizontal o verticalmente de forma que una de las letras pase por el centro del tablero.
*  En turnos siguientes, las palabras nuevas deben conectarse con alguna ya existente (como en un crucigrama).
*  Se pueden formar varias palabras nuevas en un mismo turno, si al colocar una palabra se crean otras cruzadas.


2. Validez de las palabras:


*  Solo se aceptan palabras del diccionario oficial del idioma en que se juegue (por ahora, el español con la RAE).
*  No se permiten: nombres propios, abreviaturas, siglas, prefijos o sufijos aislados, palabras con guiones o apóstrofes.


3. Puntuación:


*  Cada letra tiene un valor.
*  Se suman los puntos de todas las letras que componen la palabra.
*  Si una letra o palabra se coloca sobre una casilla especial, se aplica el bono correspondiente:


Tipo de casilla | Color | Efecto
-- | -- | --
Doble letra (DL) | Azul claro | Duplica el valor de la letra colocada
Triple letra (TL) | Azul oscuro | Triplica el valor de la letra colocada
Doble palabra (DP) | Rosa | Duplica el valor total de la palabra
Triple palabra (TP) | Rojo | Triplica el valor total de la palabra


*  Si un jugador usa sus 7 fichas en un turno, obtiene un premio de +50 puntos.


4. Reposición de fichas:


* Después de colocar una palabra, el jugador toma nuevas fichas de la bolsa hasta volver a tener 7.


5. Intercambio de fichas


*  Solo se puede hacer si quedan al menos el mismo número de fichas a querer cambiar en la bolsa.
*  El jugador descarta las que quiera y toma el mismo número de fichas de la bolsa al azar.
*  Pierde su turno al hacerlo.


6. Paso de turno


* El jugador puede pasar si no desea jugar.



**Fin del juego:**


1. El juego termina cuando:


*  No quedan fichas en la bolsa y un jugador usa todas sus letras
* Todos los jugadores pasan dos turnos seguidos.


2. Puntuación final:


*  Se restan los puntos de las fichas no usadas.
*  Gana quien tenga más puntos totales.

## Posibles extensiones o variantes futuras:

* Modificar el tablero, fichas y efectos.
* Seleccionar el idioma: por ahora solo usaremos el español de la RAE.
* Tener un modo party: poder jugar más de 4 jugadores.
* Tener límite de tiempo por jugada.
* Tener un Scrabble temático.
* Tener jugadores automáticos (con selección de dificultad).
* Crear una cuenta y poder iniciar sesión automáticamente guardando así mi progreso.
* Completar misiones secundarias pudiendo obtener distintos aspectos visuales como tableros y fichas personalizadas.
* Poder realizar microtransacciones pudiendo así acelerar el proceso de obtención de aspectos sin necesidad de completar todas las misiones secundarias.
* Tener un botón de agradecimiento o donación.
* Poder jugar partidas online con otros usuarios.
* Añadir amigos a una lista.
* Seleccionar la música de fondo durante el juego.
* Seleccionar el tamaño de tablero y su dificultad.
* Personalizar los métodos de obtención de puntos (multiplicadores).
* Consultar un registro de estadísticas de las partidas anteriores.
* Poder realizar apuestas simbólicas entre amigos (educativo).
* Consultar un leaderboard global.
* Tener acceso a un botón de créditos donde conocer al equipo de desarrollo y leer los agradecimientos correspondientes.


# Objetivos del proyecto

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

A continuación, se detalla la gestión de riesgos del proyecto basada en el modelo Boehm.
El objetivo es identificar, evaluar y planificar la respuesta ante posibles riesgos técnicos, humanos, organizativos, de herramientas y globales que puedan afectar la calidad, el tiempo o el coste del proyecto.

Cada riesgo se evalúa según su probabilidad de ocurrencia, severidad del impacto y el nivel de riesgo resultante, proponiendo estrategias en tres fases:
* Reducción: acciones preventivas para minimizar la probabilidad o el impacto.
* Supervisión: mecanismos de seguimiento para detectar tempranamente el riesgo.
* Gestión: acciones correctivas en caso de materializarse.


| **Categoría** | **Riesgo** | **Probabilidad** | **Severidad** | **Nivel** | **Reducción (Prevención)** | **Supervisión (Seguimiento)** | **Gestión (Respuesta)** |
|----------------|-------------|------------------|----------------|------------|-----------------------------|-------------------------------|---------------------------|
| **Técnico** | El sistema no detecta palabras inválidas y permite jugadas incorrectas. | Ocasional | Serio | Medio | Revisar la lógica de validación de palabras y probar distintos casos. | Ejecutar pruebas automáticas de validación tras cada cambio. | Corregir el algoritmo y volver a probar el módulo de validación. |
| **Técnico** | Error en el cálculo de puntuación total, afectando el resultado final. | Ocasional | Serio | Medio | Comprobar cálculos con ejemplos reales. | Monitorear puntuaciones durante las pruebas. | Revisar el algoritmo de puntuación y revalidar con datos reales. |
| **Técnico** | Fallo al actualizar el tablero en tiempo real, provocando inconsistencias entre jugadores. | Probable | Crítico | Intolerable | Verificar la sincronización de datos entre clientes y servidor. | Monitorear partidas de prueba con varios usuarios. | Implementar parche urgente en comunicación y sincronización. |
| **Técnico** | Pérdida de progreso al no guardar correctamente el estado de la partida. | Ocasional | Crítico | Alto | Implementar guardado automático periódico. | Revisar logs de guardado y restauración. | Recuperar partida desde backup y depurar la función de guardado. |
| **Técnico** | Error en la selección de jugadores (por entradas inválidas), impidiendo iniciar la partida. | Remoto | Menor | Tolerable | Validar entradas antes de iniciar partida. | Ejecutar pruebas de entrada en cada versión. | Corregir el formulario de selección y reiniciar la partida. |
| **Técnico** | El sistema no detecta correctamente la condición de fin de partida. | Remoto | Serio | Bajo | Revisar reglas de finalización de partida. | Simular escenarios de fin de partida. | Corregir las condiciones y volver a testear. |
| **Técnico** | Fallos de interfaz: fichas que desaparecen, se superponen o no se pueden arrastrar correctamente. | Frecuente | Menor | Medio | Revisar lógica del arrastre y renderizado. | Ejecutar pruebas manuales de interfaz por sprint. | Corregir errores visuales y validar nuevamente. |
| **Organizativo** | Descoordinación entre miembros del equipo, provocando integración tardía de funcionalidades. | Ocasional | Crítico | Alto | Establecer reuniones semanales y definir roles claros. | Revisar el avance de tareas en herramientas como GitHub/Trello. | Reasignar tareas y realizar reunión de replanificación. |
| **Organizativo** | Retrasos en el desarrollo por mala estimación del esfuerzo. | Probable | Serio | Alto | Planificar mejor y dividir tareas grandes en subtareas. | Evaluar avance real en cada iteración. | Ajustar plazos o redistribuir la carga de trabajo. |
| **Humano** | Dependencia excesiva en un único miembro para tareas críticas. | Probable | Serio | Alto | Fomentar la documentación y compartir conocimientos. | Verificar en reuniones la distribución de tareas. | Redistribuir responsabilidades y realizar sesiones de transferencia. |
| **Humano** | Ausencia de miembros clave en fechas de entrega. | Remoto | Crítico | Medio | Repartir responsabilidades equitativamente. | Confirmar disponibilidad antes de entregas clave. | Activar plan alternativo o reasignar tareas temporalmente. |
| **Herramientas** | Fallo o conflicto con librerías externas (React, Canvas) afectando la interfaz. | Ocasional | Serio | Medio | Probar librerías con antelación y versiones estables. | Revisar logs de errores y compatibilidad. | Cambiar de librería o revertir versión problemática. |
| **Global** | Cambios de requisitos no controlados que alteran la arquitectura. | Remoto | Crítico | Medio | Documentar y aprobar cambios antes de implementarlos. | Revisar solicitudes de cambio en reuniones de control. | Revertir cambios o ajustar arquitectura según impacto. |
| **Global** | No realizar suficientes pruebas antes de la entrega, resultando en errores graves. | Frecuente | Crítico | Intolerable | Planificar pruebas exhaustivas antes de cada entrega. | Controlar avance del testing en cada sprint. | Retrasar entrega si es necesario para asegurar calidad. |


**Planificación temporal de seguimiento**

| **Etapa** | **Actividad** | **Frecuencia** | **Responsable** |
|------------|----------------|----------------|------------------|
| Identificación de riesgos | Revisión inicial del documento de riesgos. | Inicio del proyecto | Líder de equipo |
| Evaluación y actualización | Reevaluar niveles de probabilidad y severidad según los avances. | Cada sprint o iteración | Todo el equipo |
| Supervisión | Monitorear los indicadores de riesgo y registrar incidencias. | Semanal | Scrum Master o Coordinador |
| Gestión | Aplicar planes correctivos cuando un riesgo se materializa. | En cuanto se detecte un incidente | Responsable del módulo afectado |
| Cierre y retrospectiva | Analizar efectividad de las acciones tomadas y actualizar el registro de riesgos. | Final de cada sprint o entrega | Líder de proyecto |


**Probabilidad VS Severidad**

| **Probabilidad / Severidad** | **Menor** | **Serio** | **Crítico** |
|-------------------------------|------------|-------------|--------------|
| **Remoto** | Bajo | Bajo | Medio |
| **Ocasional** | Medio | Medio | Alto |
| **Probable** | Medio | Alto | Intolerable |
| **Frecuente** | Alto | Alto | Intolerable |


En resumen, la gestión de riesgos del proyecto Scrabble permite anticipar los principales problemas que pueden surgir durante el desarrollo.
Al introducir las fases de reducción, supervisión y gestión, el equipo puede:
1. Reducir la probabilidad de errores mediante buenas prácticas preventivas.
2. Detectar tempranamente los incidentes mediante un seguimiento regular.
3. Actuar con rapidez y eficacia en caso de que los riesgos se materialicen.

El seguimiento continuo y las reuniones de revisión son esenciales para garantizar que los riesgos estén controlados y el proyecto cumpla los objetivos de calidad, tiempo y funcionalidad.


# Estructura 

El repositorio de Scrabble está organizado para facilitar el desarrollo colaborativo, la documentación clara y el seguimiento ágil del progreso del proyecto. A continuación, se detallan los principales componentes que lo conforman:

* Carpeta principal scrabble-definitivo: recoge la implementación digital del juego del Scrabble y el código fuente necesario para crear y gestionar partidas de Scrabble digitalizado; incluyendo lógica del juego, interfaz…

* Archivo README.md: archivo principal del repositorio que ofrece una visión general del proyecto. Incluye información básica sobre el objetivo del juego, el estado actual del desarrollo, enlaces a la wiki y a las herramientas de seguimiento, así como indicaciones iniciales para contribuir o ejecutar el proyecto.

* Archivo CONTROLES.MD: archivo que proporciona una guía clara sobre los controles necesarios para jugar al Scrabble implemetado en el repositorio. Además, incluye posibles errores y que hacer ante estos.

* Wiki: espacio dedicado a la documentación funcional y técnica del proyecto. Contiene los objetivos, la descripción del sistema, las historias de usuario, la gestión de riesgos, la arquitectura prevista, los sprints y las guías de instalación y contribución. Se actualiza conforme avanza el desarrollo.

* Issues: sección que contiene todas las tareas pero sin organizar.

* Project Backlog: repositorio de todas las funcionalidades planificadas, mejoras y requisitos pendientes de implementar. 

* Project Board: tablero visual que refleja el estado actualizado de las tareas del proyecto.  Permite gestionar el flujo de trabajo de forma ágil y mantener una visión clara del progreso del equipo. El tablero se organiza en diferentes columnas, cada una representando la fase en la que se encuentra cada tarea dentro del proceso de trabajo del equipo: 

1. Pendientes: Tareas que aún no han sido realizadas ni planificadas para los próximos sprints.
2. Sprint actual: Tareas seleccionadas y planificadas para que se realicen durante el sprint en curso.
3. In progress: Tareas en las que el equipo está trabajando activamente en este momento.
4. Review: Tareas que requieren ser revisadas o que han presentado algún error durante su desarrollo.
5. Done: Tareas que ya han sido revisadas y finalizadas correctamente.


# Sprint

## Duración

* **Duración:** 2 semanas
* **Objetivo:** Implementar el juego Scrabble.

Este sprint marca el inicio del desarrollo del proyecto. Se centra en construir la estructura esencial para que una partida funcional pueda realizarse de principio a fin.

---

## Objetivos del Sprint

* Revisar las historias de usuario incorrectas.
* Definir y aplicar las reglas básicas del juego en su versión digital.
* Establecer una estructura mínima de trabajo colaborativo.
* Organizar y asignar tareas al equipo de desarrollo.
* Utilizar GitHub (Issues y Project Backlog) como herramienta central de seguimiento.

---


## Roles

* **Product Owner:** 
Antonio Gao
* **Scrum Master:** 
Sara Alonso Bartolomé
* **Equipo de desarrollo:** 
Sara Alonso Bartolomé,
Daniel Doménech Herranz,
Rocío Larrea Briceño,
Antonio Gao,
Silvia García Torres,
Ana Marcos Hernández y
Sara Marín Ochoa

> Estos roles se documentarán a medida que avance el trabajo colaborativo.

---

## Seguimiento

El progreso de este sprint se gestionará mediante:
* **Issues:** para registrar y asignar tareas.
* **Project Backlog:** para organizar el flujo de trabajo.
* **Revisiones periódicas:** para evaluar el avance y ajustar prioridades.
* [Ver Issues](https://github.com/UCM-FDI-DISIA/proyectois1-chat-madres/issues)
* [Ver Project Backlog](https://github.com/orgs/UCM-FDI-DISIA/projects/157/views/1)

## Sprint - Viernes 17/10
### Revisión del Sprint

1. Objetivos del Sprint
* Empezar a armar la base del juego de Scrabble.
* Organizarnos como equipo.
* Crear los primeros elementos visuales (tablero y menú de ayuda).
* Pensar en posibles riesgos y en historias de usuario opcionales.

2. Planificación del Sprint
* Revisión y corrección de historias de usuario iniciales.
* Definición de las reglas básicas del Scrabble a implementar.
* Creación de una estructura inicial del proyecto.
* Diseño visual preliminar del tablero.
* Creación de un menú de ayuda básico.
* Organización del equipo y asignación inicial de roles.
* Configuración del repositorio de GitHub, Issues y Project Backlog.

3. Criterios de finalización
* Tablero visible en pantalla.
* Menú de ayuda funcional.
* Repositorio organizado y flujo de trabajo establecido.

4. Logros del Sprint

* Tablero visual:
  * Se diseñó y mostró la cuadrícula principal del juego.
  * No tiene funcionalidad todavía, pero servirá como base para seguir construyendo.

* Menú de ayuda y navegación inicial:
  * Se creó una interfaz sencilla para mostrar información y opciones.

* Organización del equipo:
  * Se repartieron tareas y roles.
  * Se anotaron riesgos y posibles historias de usuario futuras.
  * Se dejó claro qué hacer en las próximas etapas.

5. Conclusiones de la Revisión
* El tablero ya es visible, aunque aún no funcional.
* Se cumplieron las tareas planeadas para este sprint inicial.
* La estructura general del proyecto está encaminada para empezar con la lógica principal del juego en el siguiente sprint.

### Retrospectiva del Sprint
1. Qué salió bien
* Buena organización desde el principio.
* Comunicación fluida entre los compañeros.
* Se consiguió mostrar una primera versión visual del tablero.
* Se documentaron ideas y posibles mejoras para adelante.

2. Qué se puede mejorar
* Empezar antes con la parte funcional y no quedarnos tanto en lo visual.
* Coordinar mejor entre todos para que las piezas encajen más rápido.
* Definir mejor qué tareas son realmente prioritarias.

3. Acciones para el próximo Sprint
* Empezar con la lógica básica del juego (turnos, colocación de fichas, validación de palabras, cálculo de puntos).
* Conectar el tablero visual con la lógica real.
* Trabajar en historias de usuario que tengan que ver directamente con jugar.
* Mantener la buena organización y comunicación que ya tenemos.

4. Conclusiones de la Retrospectiva
* Es más eficiente empezar por la funcionalidad principal y dejar lo visual para después.
* Tener una base clara facilita todo lo que se haga más adelante.
* La buena organización y comunicación son un punto fuerte que conviene mantener.

## Sprint - Viernes 31/10
### Revisión del Sprint

1. Objetivos del Sprint
* Crear las fichas y su repartición aleatoria
* Desarrollar la colocación de palabras en el tablero.
* Implementar la validación de palabras, de modo que si son válidas se fijen en el tablero, y si no, se devuelvan las fichas al atril.

2. Planificación del Sprint
* Implementación del sistema de fichas y bolsa.
* Reparto aleatorio de fichas a los jugadores.
* Desarrollo de la colocación de fichas en el tablero.
* Control de posiciones válidas y contigüidad.
* Inicio de la validación de palabras colocadas.
* Devolución de fichas al atril en caso de jugada inválida.
* Reorganización de tareas en GitHub mediante Issues.

3. Criterios de finalización
* Fichas visibles y funcionales.
* Colocación correcta de palabras en el tablero.
* Validaciones básicas de colocación implementadas.

4. Logros del Sprint
* Fichas
  * Creación de las fichas y de la bolsa que las gestiona.
  * Asignación aleatoria en función de la cantidad de cada letra disponible en la bolsa.

* Interfaz de turno
  * Mensaje informativo de inicio de turno.
  * Pantalla de turno mostrando tablero actualizado y fichas de jugador.

* Colocación de fichas en el tablero
  * Desplazamiento correcto de las fichas del atril a posiciones válidas del tablero.
  * Cada letra se fija en la posición elegida durante la fase de colocación y se retiran si no se determina válida la palabra.
  * Si una ficha no es contigua al resto de las colocadas y en la misma orientación se devuelve al atril.

* Validación de palabras
  * Botón de fin de colocación que llama a la función de validación.
  * Elaboración de lista de palabras formadas para validar.
  * Validación de palabra no repetida con las del tablero.

* Organización del equipo:
  * Asignación de tareas y plazos de finalización a cada integrante.
  * Elaboración de riesgos e historias de usuario futuras.
  * Buena planificación de las tareas clave a implementar.

5. Conclusiones de la Revisión
* Los objetivos del sprint eran demasiado ambiciosos y no pudieron completarse a tiempo.
* Un error en una funcionalidad importante impidió el desarrollo de las demás y con ello el avance de nuestro proyecto.
* Se desarrollaron los esenciales del juego: las fichas y colocación de palabras.
* Se quedó pendiente de acabar una función muy grande pero muy importante: la validación de palabra.
* Estamos desarrollando la parte más importante de la mecánica del Scrabble, necesaria para asentar una base sólida sobre la que continuar en el próximo sprint.

### Retrospectiva del Sprint

1. Qué salió bien
* Se mantuvo una buena comunicación y colaboración dentro del equipo.
* Los integrantes estuvieron dispuestos a colaborar con la solución de errores.
* Se consiguió implementar correctamente la base de la mecánica principal del juego.
* El trabajo técnico se distribuyó de forma organizada y cada miembro contribuyó activamente.

2. Qué se puede mejorar
* Los objetivos fueron demasiado ambiciosos para el tiempo disponible.
* Un error en una tarea crítica bloqueó el progreso general del sprint.
* Faltó previsión de posibles errores y margen de tiempo para resolverlos sin afectar otras tareas.
* La interdependencia de tareas impidió el desarrollo de las siguientes cuando una tardaba más de lo esperado en completarse.

3. Acciones para el próximo Sprint
* Implementar una auto-asignación de tareas, permitiendo que cada miembro elija las que mejor se adapten a sus habilidades y a su horario.
* Guardar tiempo de margen para imprevistos y resolución de errores.
* División granular de las tareas para que sean más manejables y se detecten los errores de manera inmediata.
* Aumentar la independencia de tareas para que se puedan desarrollar simultáneamente y sin que se vean afectadas por errores o retrasos en las anteriores.

4. Conclusiones de la Retrospectiva
* Es importante ajustar la planificación de los sprints a una carga de trabajo más realista.
* La previsión de errores y reserva de tiempo para solucionarlos permitirá mantener el ritmo del proyecto.
* La auto-asignación e independencia de tareas facilitará el progreso de nuestro proyecto en el futuro.
* La organización y comunicación seguirán siendo puntos clave para el éxito de los próximos sprints.
* Comenzar por los elementos más primitivos es muy beneficioso a la hora de construir los demás.

## Sprint - Martes 18/11
### Revisión del Sprint

1. Objetivos del Sprint
* Implementar el sistema completo de puntuación del Scrabble.
* Integrar los multiplicadores de casilla del tablero (Lx2, Lx3, Px2, Px3).
* Permitir reordenar las fichas del atril manualmente.
* Implementar el robo aleatorio de fichas desde la bolsa.
* Finalizar la validación de palabras con la RAE.
* Implementar la validación completa de palabras colocadas en el tablero.
* Mostrar mensaje de error si la palabra no es válida o no existe en la RAE.

2. Planificación del Sprint
* Implementación del sistema de puntuación por letra.
* Integración de multiplicadores de casilla (Lx2, Lx3, Px2, Px3).
* Finalización de la validación completa de palabras.
* Integración de la validación con la RAE.
* Implementación del robo automático de fichas desde la bolsa.
* Mejora de la gestión del atril (reordenación de fichas).
* Manejo de errores y mensajes informativos al jugador.

3. Criterios de finalización
* Cálculo correcto de puntuación por jugada.
* Validación completa de todas las palabras colocadas.
* Flujo de turno estable sin errores críticos.

4. Logros del Sprint
* Sistema de puntuación
  * Implementación de la puntuación estándar del Scrabble para cada letra.
  * Aplicación correcta de los multiplicadores de casilla:
  * Cálculo final de los puntos de cada jugada tras validar la palabra.

* Reordenar fichas del atril
  * Función para reordenar libremente las fichas del atril.
  * Actualización visual inmediata al moverlas.

* Robo aleatorio de fichas
  * Robo automático y aleatorio desde la bolsa al inicio y al finalizar cada turno.
  * Control de disponibilidad real en la bolsa antes de asignar nuevas fichas.

* Validación con la RAE
  * Terminación de la conexión con la herramienta/función de validación de la RAE.
  * Comprobación automática cuando el jugador finaliza la colocación.

* Validación de palabras
  * Comprobación de que todas las fichas colocadas forman palabras válidas.
  * Detección de errores como: palabra inexistente en la RAE, palabras incompletas o no contiguas...

* Mensaje de error claro cuando la palabra no es válida.
  * Devolución automática de fichas al atril si la validación falla.

* Organización del equipo
  * Flujo de trabajo más fluido gracias a una mejor distribución de tareas.
  * Colaboración activa entre integrantes para pulir detalles de la validación y la puntuación.

5. Conclusiones de la Revisión
* Se ha completado un bloque fundamental del Scrabble: la puntuación y los multiplicadores.
* La validación con la RAE quedó completamente integrada y funcional.
* La posibilidad de reordenar las fichas mejora mucho la jugabilidad.
* El robo aleatorio de fichas garantiza el progreso natural de la partida.
* El sprint ha reforzado la base mecánica del juego y lo acerca a una versión jugable.

### Retrospectiva del Sprint
1. Qué salió bien
* El sistema de puntuación se implementó de forma correcta y sin errores críticos.
* La conexión con la RAE quedó robusta tras varias pruebas.
* El equipo logró coordinarse correctamente y cerrar tareas de validación y puntuación.
* Las nuevas funcionalidades mejoraron la experiencia de juego.

2. Qué se puede mejorar
* La validación requirió más tiempo del previsto debido a casos especiales.
* Faltó un pequeño periodo de testing conjunto.
* Algunas tareas dependían de otras y causaron leves retrasos.

3. Acciones para el próximo Sprint
* Dedicar tiempo a pruebas conjuntas de la mecánica principal antes de añadir nuevas funciones.
* Implementar toda la parte de multijugador.
* Perfeccionar algunos detalles para un uso del juego más cómodo.

4. Conclusiones de la Retrospectiva
* El sprint ha sido muy productivo y ha reforzado la mecánica principal del juego.
* La correcta implementación de puntuación, validación y RAE marca un antes y un después en el desarrollo.
* Mantener una buena organización será clave para los siguientes sprints.

## Sprint – Viernes 28/11
### Revisión del Sprint

1. Objetivos del Sprint
* Implementar el menú inicial con las distintas opciones del juego.
* Desarrollar la lógica de selección del número de jugadores.
* Integrar el sistema multijugador básico: atriles independientes, turnos y rotación entre jugadores.
* Implementar la colocación de fichas con el teclado.
* Implementar un botón de cancelación de colocación de palabra para corregir jugadas antes de validar.
* Mantener un flujo de desarrollo en paralelo para mejorar la organización y eficiencia del equipo.
* Implementar la funcionalidad completa de la ficha comodín.
* Crear los menús de registro, inicio de sesión y gestión de contraseñas.

2. Planificación del Sprint
* Creación del menú inicial del juego.
* Implementación de la selección del número de jugadores.
* Desarrollo del sistema multijugador con turnos.
* Atriles independientes por jugador.
* Implementación de colocación de fichas mediante teclado.
* Botón de cancelación de jugada antes de validación.
* Implementación de la ficha comodín.
* Desarrollo de menús de registro e inicio de sesión.
* Trabajo en paralelo para reducir dependencias.

3. Criterios de finalización
* Multijugador funcional con rotación de turnos.
* Menús de navegación operativos.
* Comodín integrado correctamente.

4. Logros del Sprint
* Menú inicial
  * Creación del menú principal con las opciones básicas del juego (nueva partida, configuración, etc.).
  * Navegación funcional entre las diferentes pantallas.

* Selección de jugadores
  * Implementación de la interfaz para escoger el número de jugadores.
  * Conexión entre la selección y la creación de las estructuras internas de cada jugador.

* Multijugador
  * Creación de un atril independiente para cada jugador con fichas diferenciadas.
  * Implementación del sistema de turnos:
  * Al finalizar un turno, el juego cambia automáticamente al siguiente jugador.
  * Actualización dinámica del tablero y del atril según quién esté jugando.

* Colocación de fichas con teclado
  * Posibilidad de colocar fichas directamente desde el teclado.
  * Actualización inmediata del tablero en respuesta a la entrada del jugador.

* Botón de cancelación de jugada
  * Implementación del botón para cancelar la jugada actual.
  * Las fichas vuelven al atril si el jugador decide modificar la palabra antes de validarla.

* Organización del equipo
  * Trabajo en paralelo, lo que mejoró la eficiencia y evitó bloqueos.
  * Mejor distribución del trabajo según habilidades de cada miembro.
  * Comunicación fluida entre los integrantes durante el desarrollo simultáneo de módulos.

* Ficha comodín
  * Implementación completa de la mecánica del comodín.
  * Permite asignar manualmente la letra deseada al usarlo en el tablero.
  * Integración con el sistema de validación y el cómputo de la palabra.

* Menús de usuario
  * Creación del menú de registro para nuevos jugadores.
  * Implementación de inicio de sesión funcional.
  * Gestión básica de contraseñas (introducción, confirmación y validación).
  * Navegación correcta entre login, registro e inicio de partida.

5. Conclusiones de la Revisión
* Se avanzó notablemente en funcionalidades clave: multijugador, colocación de fichas, validación y menú inicial.
* Trabajar en paralelo mejoró mucho el rendimiento y la organización del equipo.
* El sprint construyó una base sólida para seguir desarrollando características avanzadas del Scrabble.

### Retrospectiva del Sprint
1. Qué salió bien
* El trabajo en paralelo redujo tiempos muertos y aceleró el desarrollo.
* Todos los miembros del equipo pudieron avanzar simultáneamente sin bloquear a los demás.
* Se consolidó por fin la mecánica multijugador.
* Buena comunicación y coordinación entre los integrantes.

2. Qué se puede mejorar
* Surgieron pequeñas incompatibilidades al integrar módulos desarrollados en paralelo.
* Algunos elementos necesitaban una especificación más detallada antes de implementarse.
* Faltó tiempo de testing intermedio para evitar correcciones tardías.

3. Acciones para el próximo Sprint
* Finalizar la implementación del juego de forma online.
* Reservar tiempo para pruebas de integración antes del cierre de cada módulo.
* Mejorar la documentación interna para facilitar el trabajo en paralelo.
* Definir hitos intermedios para verificar compatibilidad entre componentes.

4. Conclusiones de la Retrospectiva
* Trabajar en paralelo fue un gran acierto y permitió avanzar de manera más eficiente.
* La integración constante será clave para evitar incompatibilidades futuras.
* Con el multijugador ya funcional, el proyecto está prácticamente finalizado.
* Mantener una buena comunicación y una estructura organizada seguirá siendo esencial para el éxito de los próximos sprints.

## Sprint – Martes 9/12
### Revisión del Sprint

1. Objetivos del Sprint
* Revisar y estabilizar todas las funcionalidades implementadas en sprints anteriores.
* Finalizar tareas que habían quedado a medias para obtener una versión totalmente ejecutable del juego.
* Mejorar el apartado visual y la experiencia de usuario.
* Implementar funcionalidades opcionales que aporten valor añadido al proyecto.
* Preparar el proyecto final para su entrega y presentación.

2. Planificación del Sprint
* Revisión y corrección global de errores.
* Integración final de todas las funcionalidades.
* Mejora del apartado visual del juego.
* Implementación de funcionalidades opcionales.
* Creación de pantallas de carga y fin de partida.
* Mejora de la experiencia de usuario.
* Preparación del proyecto para su entrega final.

3. Criterios de finalización
* Juego completamente funcional y estable.
* Experiencia de usuario cuidada.
* Proyecto listo para presentación.

4. Logros del Sprint
* Revisión y corrección general
  * Revisión completa del funcionamiento del juego para asegurar su estabilidad.
  * Corrección de errores detectados en turnos, validaciones y flujo de partida.
  * Finalización de tareas pendientes de sprints anteriores.

* Mejoras visuales y de experiencia de usuario
  * Implementación de un logo propio del juego.
  * Incorporación de imágenes de fondo para mejorar la ambientación visual.
  * Creación de distintos modos de juego temáticos (Navidad, Ciencia, Naturaleza).
  * Mejora general de la estética del juego para una presentación más cuidada.

* Nuevas funcionalidades opcionales
  * Implementación de un sistema de validación temática.
  * Antes de validar una palabra, el resto de jugadores puede decidir si la palabra encaja con la temática seleccionada.
  * La palabra solo se acepta si el grupo la considera válida dentro del contexto del modo de juego.

* Pantalla de carga
  * Creación de una pantalla de carga con barra de progreso y porcentaje mientras se inicializa la partida.

* Pantalla de fin de juego
  * Implementación de una pantalla final que muestra el ganador de la partida y el resultado final.

* Mejoras en la jugabilidad
  * Implementación del botón de finalizar partida en cualquier momento.
  * Posibilidad de finalizar el turno sin necesidad obligatoria de colocar o intercambiar fichas.
  * Ajustes en el flujo de turnos para hacerlo más flexible e intuitivo.

* Sistema de progresión
  * Implementación de un sistema de experiencia.
  * Obtención de experiencia al ganar partidas.
  * Sistema de misiones para conseguir experiencia adicional.

* Creación de una tienda
  * Posibilidad de desbloquear elementos con la experiencia obtenida.
  * Implementación inicial centrada en la compra de música de fondo.

* Audio
  * Incorporación de música de fondo para mejorar la inmersión durante la partida.

5. Conclusiones de la Revisión
* El sprint permitió cerrar el proyecto con una versión completamente funcional y ejecutable.
* Se mejoró notablemente la experiencia de usuario tanto a nivel visual como jugable.
* Las funcionalidades opcionales añadieron personalidad y diferenciación al juego.
* El proyecto quedó listo para su presentación final, mostrando un alto nivel de completitud y cuidado en los detalles.

### Retrospectiva del Sprint

1. Qué salió bien
* Se logró integrar y estabilizar todas las funcionalidades desarrolladas a lo largo del proyecto.
* El equipo consiguió transformar el juego en un producto completo y pulido.
* Las mejoras visuales y opcionales aportaron un valor añadido notable al resultado final.
* Buena coordinación del equipo para cerrar tareas pendientes y realizar ajustes finales.

2. Qué se puede mejorar
* Algunas mejoras visuales y opcionales podrían haberse planteado antes para distribuir mejor el trabajo.
* El volumen de tareas finales fue elevado al concentrarse muchas mejoras en el último sprint.
* Habría sido útil disponer de más tiempo para pruebas finales con todos los modos de juego.

3. Acciones para el próximo Sprint
* Priorizar la estabilidad y corrección de errores frente a la incorporación de nuevas funcionalidades.
* Finalizar completamente todas las tareas pendientes antes de añadir mejoras opcionales.
* Centrar el trabajo en la experiencia de usuario y en la presentación final del proyecto.

4. Conclusiones de la Retrospectiva
* Este sprint sirvió para consolidar todo el trabajo realizado durante el cuatrimestre.
* El equipo fue capaz de entregar un proyecto completo, funcional y con un alto nivel de detalle.
* La experiencia adquirida a lo largo de los sprints permitió trabajar de forma eficiente en la fase final.
* El resultado final refleja una evolución clara tanto en el uso de Scrum como en la productividad y organización del equipo.
