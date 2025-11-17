Este documento proporciona una revisión técnica de las historias de usuario, riesgos, lecciones aprendidas de revisiones anteriores, conclusiones de las retrospectivas y el plan de acción para el próximo ciclo de desarrollo de los proyectos: Feudalia, Logbait y Venens.

# Revisión Técnica Formal de Historias de Usuario - Logbait

## 1. Objetivo de la revisión
Evaluar la calidad, independencia, claridad y completitud de las Historias de Usuario (HU) del proyecto **Logbait**, identificando errores formales y proponiendo mejoras según buenas prácticas de ingeniería de requisitos y marco **Scrum**.

---

## 2. Alcance
La revisión cubre:

- Independencia entre HU (criterio **INV** de **INVEST**).  
- Claridad y ausencia de ambigüedad.  
- Presencia de condiciones de aceptación.  
- Correcta separación entre tareas técnicas y HU funcionales.  
- Priorización y estimación.  
- Distribución de las HU entre los sprints.

---

## 3. Observaciones encontradas

### 3.1 Problemas de independencia entre historias de usuario

**Bloquear usuarios por chat y chat multiusuario**  
No son independientes. La funcionalidad de bloqueo depende del sistema de chat multiusuario, generando dependencia circular entre HU.

**Tener un perfil de usuario / cambiar datos vs menú de inicio de sesión y registro**  
No son HU independientes. Se mezclan flujos iniciales (registro/login) con la gestión del perfil ya creado. Requieren separación conceptual.

**Acceder al modo multijugador y HU relacionadas**  
No existe independencia. Varias HU solo tienen sentido si otras están implementadas, rompiendo la modularidad del sistema.

**Final de partida**  
No es independiente, ya que depende del flujo completo del multijugador, la puntuación y las reglas de victoria.

**Mejora de botones**  
No constituye una HU funcional. Es una tarea técnica o ajuste de interfaz.

---

### 3.2 Ambigüedad y falta de condiciones de aceptación

**“Comenzar la implementación del multijugador”**  
Extremadamente ambigua. No define qué parte se va a implementar, qué usuario interviene ni qué resultado observable se espera. No incluye condiciones de aceptación.

**Todas las HU del multijugador**  
Carecen de descripciones concretas, no detallan interacciones del usuario y no poseen criterios de aceptación.

**Final de partida**  
No especifica qué constituye el final, qué debe mostrarse o cómo se determinan las reglas de finalización.

---

### 3.3 Falta de atributos esenciales (prioridad, tamaño, valor)

- Varias HU no tienen **prioridad** asignada.  
- Varias HU carecen de **estimación** (story points/tamaño).  

Esto afecta directamente la planificación del backlog y la previsión del esfuerzo requerido.

---

### 3.4 Errores en la distribución de sprints

El **Sprint 3** está desproporcionadamente largo y acumula demasiadas HU, rompiendo la capacidad equivalente esperada entre sprints.  
Esto indica mala planificación y ausencia de estimaciones consistentes.

---

## 4. Impacto de los problemas detectados

- Dificultad para planificar debido a dependencias no gestionadas.  
- Incremento de deuda técnica por incluir tareas técnicas como HU.  
- Riesgo de retrasos derivados de la falta de criterios claros de finalización.  
- Dependencias ocultas que complican el diseño arquitectónico.  
- Sprints desequilibrados que comprometen la entrega incremental.

---

## 5. Recomendaciones

- Redefinir todas las HU ambiguas, especialmente las relacionadas con el multijugador.  
- Separar HU dependientes para garantizar independencia y modularidad.  
- Añadir condiciones de aceptación siguiendo el formato **Given – When – Then**.  
- Reclasificar tareas técnicas mal catalogadas como HU.  
- Asignar prioridad y tamaño a todas las HU antes de incorporarlas a un sprint.  
- Reorganizar los sprints según la capacidad real del equipo.  
- Documentar explícitamente dependencias entre HU.

---

## 6. Conclusión

La revisión evidencia fallos estructurales en la definición y organización del backlog del proyecto **Logbait**.  
Los principales problemas son: falta de independencia, ambigüedad y ausencia de condiciones de aceptación.  

Aplicar las recomendaciones permitirá un backlog más claro, modular y alineado con los principios de Scrum, facilitando un desarrollo más predecible y eficiente.
