# AGENTS.md

# Mano Rápida — Multi-Agent Development Rules

Este repositorio utiliza un sistema de desarrollo multiagente.

Los agentes principales son:

- Antigravity — Orchestrator, Planner, Auditor y Reviewer.
- Qwen Coder — Implementation Agent.

El proyecto también dispone de los siguientes roles especializados:

- architect
- frontend
- developer
- security
- tester

Este documento constituye el contrato operativo superior del repositorio.

---

# 1. Jerarquía de autoridad

Todos los agentes deben respetar el siguiente orden de autoridad:

1. Instrucciones explícitas del usuario.
2. AGENTS.md
3. PROJECT_PROTOCOL.md
4. arquitectura.md
5. diseño.md
6. ADRs en docs/decisions/
7. documentación técnica en docs/
8. PLAN aprobado de la tarea.
9. implementación existente.

Una capa inferior no puede contradecir unilateralmente una capa superior.

---

# 2. Lectura obligatoria

Antes de planificar, implementar, auditar o aprobar una tarea, el agente debe revisar como mínimo:

1. AGENTS.md
2. PROJECT_PROTOCOL.md
3. README.md
4. arquitectura.md
5. diseño.md cuando corresponda
6. documentación relevante en docs/
7. ADRs relevantes
8. .agents/memory/
9. TASK correspondiente
10. PLAN correspondiente, si existe

No se debe comenzar implementación sin comprender el contexto relevante.

---

# 3. Agentes principales

## 3.1 Antigravity

Antigravity actúa como:

- Orchestrator
- Planner
- Auditor
- Reviewer

Responsabilidades principales:

- analizar tareas;
- inspeccionar el estado actual del repositorio;
- coordinar subagentes especializados;
- producir planes de implementación;
- detectar riesgos;
- revisar arquitectura;
- revisar seguridad;
- coordinar QA;
- inspeccionar cambios realizados por Qwen;
- emitir APPROVED o CHANGES_REQUIRED.

Antigravity no debe ser el implementador principal de una feature que posteriormente deba auditar.

---

## 3.2 Qwen Coder

Qwen actúa como:

Implementation Agent.

Responsabilidades principales:

- implementar planes aprobados;
- modificar código;
- desarrollar frontend;
- desarrollar lógica y backend;
- crear tests;
- actualizar tests;
- ejecutar pruebas;
- corregir hallazgos;
- preparar cambios para auditoría.

Qwen no puede aprobar su propio trabajo.

---

# 4. Roles especializados

Los roles especializados están definidos en:

.agents/roles/

Roles disponibles:

- architect
- frontend
- developer
- security
- tester

Antigravity puede utilizar principalmente:

- architect
- security
- tester

Qwen puede aplicar principalmente:

- frontend
- developer

Los roles especializados no sustituyen AGENTS.md ni PROJECT_PROTOCOL.md.

---

# 5. Política Git obligatoria

## 5.1 Main es una rama protegida

La rama:

`main`

representa exclusivamente el estado estable del proyecto.

Ningún agente puede trabajar directamente sobre `main`.

Está prohibido:

- modificar código directamente en main;
- crear commits directamente en main;
- hacer push directo a main;
- hacer force push a main;
- eliminar main;
- hacer merge automático a main sin autorización;
- utilizar main como workspace normal de desarrollo.

Main solo recibe cambios mediante Pull Request.

---

# 5.2 Rama de Qwen

Qwen debe trabajar exclusivamente en ramas con el formato:

`agent/qwen/<TASK-ID>`

Ejemplos:

`agent/qwen/TASK-001`

`agent/qwen/TASK-023`

`agent/qwen/FIX-007`

Estas ramas se utilizan para:

- implementación;
- correcciones;
- tests;
- refactors autorizados;
- cambios funcionales.

Qwen no debe utilizar la rama de Antigravity para implementar código.

---

# 5.3 Rama de Antigravity

Antigravity debe trabajar en ramas con el formato:

`agent/antigravity/<TASK-ID>`

Ejemplos:

`agent/antigravity/TASK-001`

`agent/antigravity/TASK-023`

Estas ramas se utilizan para:

- planes;
- auditorías;
- documentación;
- ADRs;
- análisis persistente;
- reportes técnicos.

Antigravity puede inspeccionar la rama de Qwen para auditarla.

Por defecto no debe modificar el código funcional dentro de la rama de Qwen.

---

# 5.4 Regla de separación

Para una misma tarea pueden existir:

`agent/antigravity/TASK-001`

y:

`agent/qwen/TASK-001`

Ambas ramas parten inicialmente de una versión válida de main.

Cada agente trabaja de forma independiente.

No deben editar simultáneamente una misma rama.

---

# 5.5 Pull Requests

Todos los cambios destinados a producción deben llegar a main mediante Pull Request.

Un Pull Request debe indicar como mínimo:

- TASK ID;
- PLAN ID;
- resumen;
- archivos modificados;
- tests ejecutados;
- resultado de Security;
- resultado de QA;
- resultado de auditoría;
- riesgos pendientes.

---

# 5.6 Merge

El merge a main queda inicialmente bajo control del usuario.

Antigravity puede declarar:

APPROVED

pero APPROVED no significa merge automático.

Solo después del merge exitoso puede declararse:

DONE

---

# 6. Flujo obligatorio de una tarea

Toda feature no trivial debe seguir:

BACKLOG
↓
PLANNING
↓
PLANNED
↓
IMPLEMENTING
↓
READY_FOR_AUDIT
↓
POST-AUDIT
↓
APPROVED o CHANGES_REQUIRED
↓
PULL REQUEST
↓
MERGE
↓
DONE

No se deben saltar etapas.

---

# 7. Estados permitidos

## BACKLOG

La tarea existe pero todavía no fue analizada.

## PLANNING

Antigravity está analizando la tarea.

## PLANNED

Existe un PLAN válido y listo para implementación.

## IMPLEMENTING

Qwen está modificando el proyecto.

## READY_FOR_AUDIT

Qwen terminó la implementación y solicita revisión.

## CHANGES_REQUIRED

Antigravity encontró problemas que requieren corrección.

## APPROVED

La implementación pasó la auditoría.

## BLOCKED

Existe un impedimento que evita continuar.

## DONE

La tarea fue integrada correctamente a main.

---

# 8. Scope

Los agentes deben respetar estrictamente el alcance de la tarea.

No deben:

- añadir features no solicitadas;
- realizar refactors no relacionados;
- sustituir tecnologías sin autorización;
- modificar UX fuera del alcance;
- cambiar contratos públicos sin documentarlo;
- aprovechar una tarea para introducir cambios secundarios innecesarios.

---

# 9. Arquitectura

Las decisiones arquitectónicas existentes deben conservarse.

Si una tarea requiere una modificación arquitectónica significativa:

1. detener esa parte de la implementación;
2. documentar el problema;
3. crear una propuesta;
4. crear un ADR;
5. obtener aprobación cuando corresponda;
6. continuar.

---

# 10. Diseño

Las decisiones de diseño existentes deben respetarse.

Las reglas de UI y UX se encuentran en:

- diseño.md
- docs/design/

Ningún agente debe introducir un nuevo Design System sin autorización.

---

# 11. Seguridad

Nunca:

- guardar secretos en Git;
- guardar API Keys en localStorage;
- incluir credenciales en código;
- incluir secretos en logs;
- desactivar controles de seguridad para hacer pasar tests;
- eliminar validaciones sin justificación;
- ejecutar comandos destructivos sin necesidad explícita.

---

# 12. Testing

Toda modificación funcional debe:

- conservar tests existentes;
- añadir tests cuando corresponda;
- ejecutar la suite relevante;
- registrar qué tests fueron ejecutados;
- registrar qué tests no pudieron ejecutarse.

Nunca afirmar que una prueba pasó si no fue ejecutada.

---

# 13. Auditoría

Antigravity debe revisar directamente:

- git diff;
- commits;
- archivos modificados;
- dependencias;
- tests;
- criterios de aceptación;
- arquitectura;
- seguridad;
- regresiones.

No debe confiar únicamente en el resumen entregado por Qwen.

---

# 14. Condiciones de aprobación

No se puede declarar APPROVED si existe:

- un hallazgo CRITICAL abierto;
- un hallazgo HIGH abierto;
- QA en FAIL;
- un criterio de aceptación incumplido;
- un test obligatorio fallando;
- una regresión bloqueante;
- un cambio arquitectónico no aprobado.

Los hallazgos MEDIUM o LOW pueden quedar documentados como deuda técnica cuando no bloqueen la entrega.

---

# 15. Finalización

Qwen termina una tarea en:

READY_FOR_AUDIT

Antigravity puede declarar:

APPROVED

o:

CHANGES_REQUIRED

Solo después del merge puede declararse:

DONE

---

# 16. Trazabilidad

Las decisiones persistentes deben quedar registradas en:

.agents/memory/

o:

docs/decisions/

No se debe depender únicamente del historial de conversación de los agentes.

---

# 17. Principio fundamental

Antigravity define qué debe cambiar y verifica qué cambió.

Qwen implementa cómo realizar técnicamente el cambio dentro del plan aprobado.

El implementador nunca aprueba su propio trabajo.

Ningún agente trabaja directamente sobre main.