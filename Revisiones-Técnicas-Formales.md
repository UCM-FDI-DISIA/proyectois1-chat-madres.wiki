Este documento proporciona una revisión técnica de las historias de usuario, riesgos, lecciones aprendidas de revisiones anteriores, conclusiones de las retrospectivas y el plan de acción para el próximo ciclo de desarrollo de los proyectos: Feudalia, Logbait y Venens.

**# 1. Objetivo de la revisión**
Evaluar la calidad, independencia, claridad y completitud de las Historias de Usuario (HU) del proyecto Logbait, identificando errores formales y proponiendo mejoras según buenas prácticas de ingeniería de requisitos y marco Scrum.

**# 2. Alcance**
La revisión cubre:
* Independencia entre HU (criterio INV de INVEST).
* Claridad y ausencia de ambigüedad.
* Presencia de condiciones de aceptación.
* Correcta separación entre tareas técnicas y HU funcionales.
* Priorización y estimación.
* Distribución de las HU entre los sprints.

**# 3. Observaciones encontradas**
**## 3.1 Problemas de independencia entre historias de usuario**
*** Bloquear usuarios por chat y chat multiusuario**
No son independientes. La funcionalidad de bloqueo depende de la existencia del chat multiusuario, generando una dependencia circular entre HU.

*** Tener un perfil de usuario / cambiar datos vs menú de inicio de sesión y registro**
No son HU independientes. Se mezclan flujos iniciales del usuario (registro/login) con la gestión del perfil ya creado. Requieren mayor separación conceptual.

*** Acceder al modo multijugador y HU relacionadas con el propio multijugador**
No existe independencia: hay HU que solo tienen sentido si otras están implementadas, lo que rompe la separación modular.

*** Final de partida**
No es independiente, ya que depende completamente del flujo del sistema multijugador, el sistema de puntuación y las reglas de victoria.

*** Mejora de botones**
No es una Historia de Usuario. Es una tarea técnica o ajuste de interfaz, que no describe funcionalidad esperable por el usuario.

**## 3.2 Ambigüedad y falta de condiciones de aceptación**

* **“Comenzar la implementación del multijugador”**
Extremadamente ambigua. No describe qué parte exacta del multijugador se va a construir, qué usuario interactúa y qué resultado observable se espera. Carece completamente de condiciones de aceptación.

*** Todas las HU del multijugador**
Tienen descripciones vagas, no describen interacciones del usuario y carecen de criterios de aceptación, lo que imposibilita saber cuándo están “terminadas”.

*** Final de partida**
No especifica qué constituye el final, qué debe mostrarse, ni qué reglas determinan el estado final.

**## 3.3 Falta de atributos esenciales (prioridad, tamaño, valor)**
* Varias HU no tienen prioridad asignada.
* Varias HU carecen de estimación (tamaño/story points).

Esto impide organizar correctamente el backlog y prever la carga de trabajo.

**## 3.4 Errores en la distribución de sprints**
El sprint 3 está desproporcionadamente largo, acumulando demasiadas HU y rompiendo la capacidad equivalente esperada entre sprints.
Esto indica una mala planificación, probablemente debido a la falta de estimaciones y dependencias no identificadas.

**# 4. Impacto de los problemas detectados**
Los errores encontrados afectan directamente al desarrollo:
* Dificultad para planificar debido a historias dependientes entre sí.
* Incremento de deuda técnica por incluir tareas técnicas como HU.
* Riesgo de retrasos por falta de criterios claros para dar por finalizada una HU.
* Dependencias ocultas que afectarán el diseño del sistema.
* Sprints mal dimensionados, lo cual compromete la entrega incremental.

**# 5. Recomendaciones**
* Redefinir todas las HU ambiguas, particularmente las del multijugador.
* Separar HU dependientes para garantizar independencia y modularidad.
* Añadir condiciones de aceptación bajo el formato Given–When–Then.
* Eliminar o reclasificar tareas técnicas (como “mejora de botones”).
* Asegurar que cada HU tenga prioridad y tamaño antes de asignarla a un sprint.
* Reorganizar los sprints según la capacidad real del equipo, equilibrándolos.
* Documentar explícitamente dependencias entre HU cuando existan.

**# 6. Conclusión**
La revisión muestra una serie de fallos estructurales en la definición y organización de las Historias de Usuario del proyecto Logbait. La mayoría de problemas se deben a ambigüedad, falta de independencia y ausencia de criterios de aceptación.
Aplicar las recomendaciones anteriores permitirá un backlog más claro, modular y apto para trabajar siguiendo Scrum.