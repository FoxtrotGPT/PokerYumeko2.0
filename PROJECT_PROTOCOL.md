# PROJECT_PROTOCOL.md

# Mano Rápida — Project Development Protocol

Este proyecto utiliza un flujo de desarrollo multiagente basado en:

- separación de responsabilidades;
- ramas Git independientes;
- planificación previa;
- implementación controlada;
- auditoría posterior;
- Security Review;
- QA;
- Pull Requests.

Los agentes principales son:

- Antigravity — Orchestrator, Planner, Auditor y Reviewer.
- Qwen Coder — Implementation Agent.

---

# 1. Principio operativo

Cada tarea debe tener:

1. un identificador;
2. un análisis;
3. un plan;
4. una implementación;
5. una auditoría;
6. un resultado verificable.

El trabajo no se realiza directamente sobre main.

---

# 2. Política de ramas

## Main

`main`

es la rama estable.

No se utiliza como rama de trabajo.

Está prohibido para Qwen y Antigravity:

- hacer commits directos;
- hacer push directo;
- implementar features;
- hacer refactors;
- corregir bugs;
- escribir auditorías directamente en main.

Los cambios llegan a main exclusivamente mediante Pull Request.

---

## Rama de Antigravity

Formato:

`agent/antigravity/<TASK-ID>`

Ejemplo:

`agent/antigravity/TASK-001`

Se utiliza para:

- pre-auditoría;
- planificación;
- ADRs;
- documentación;
- auditorías;
- reportes;
- hallazgos persistentes.

---

## Rama de Qwen

Formato:

`agent/qwen/<TASK-ID>`

Ejemplo:

`agent/qwen/TASK-001`

Se utiliza para:

- implementación;
- frontend;
- backend;
- lógica;
- integraciones;
- tests;
- correcciones.

---

# 3. Inicio de una tarea

El usuario crea o solicita una tarea.

Ejemplo:

`TASK-001`

Estado inicial:

BACKLOG

La tarea debe contener como mínimo:

- objetivo;
- contexto;
- requisitos;
- criterios de aceptación;
- restricciones;
- elementos fuera de alcance cuando corresponda.

---

# 4. Fase 1 — Pre-Audit

Responsable:

Antigravity.

Antigravity debe trabajar desde:

`agent/antigravity/<TASK-ID>`

Debe analizar:

- AGENTS.md;
- PROJECT_PROTOCOL.md;
- arquitectura.md;
- diseño.md;
- documentación relevante;
- ADRs;
- memoria del proyecto;
- código existente;
- tests existentes.

Cuando corresponda debe utilizar el rol:

`architect`

---

# 5. Fase 2 — Planning

Antigravity genera:

`.agents/plans/PLAN-<TASK-ID>.md`

El plan debe contener:

- objetivo;
- estado actual;
- diagnóstico;
- estrategia;
- módulos afectados;
- archivos afectados;
- archivos nuevos;
- pasos de implementación;
- restricciones;
- riesgos;
- seguridad;
- tests requeridos;
- criterios de aceptación;
- fuera de alcance.

Estado:

PLANNED

---

# 6. Sincronización del plan

El PLAN debe quedar disponible para Qwen a través del repositorio compartido.

Antes de implementar, Qwen debe asegurarse de estar trabajando con la versión actualizada del plan.

Qwen no debe comenzar implementación si:

- no existe PLAN;
- el PLAN está incompleto;
- el PLAN está BLOCKED;
- existen contradicciones importantes sin resolver.

---

# 7. Fase 3 — Implementation

Responsable:

Qwen.

Qwen debe trabajar exclusivamente en:

`agent/qwen/<TASK-ID>`

Qwen recibe:

- TASK;
- PLAN;
- documentación;
- criterios.

Debe implementar únicamente el alcance autorizado.

Durante la implementación puede aplicar los roles:

- frontend;
- developer.

---

# 8. Implementación frontend

Cuando la tarea afecte UI o UX, Qwen debe seguir:

- diseño.md;
- docs/design/;
- .agents/roles/frontend.md.

Debe preservar:

- Mobile First;
- PHT;
- Design System;
- accesibilidad;
- comportamiento responsive.

---

# 9. Implementación lógica

Cuando la tarea afecte lógica, backend o integración, Qwen debe seguir:

- arquitectura.md;
- docs/architecture/;
- .agents/roles/developer.md.

Debe preservar:

- separación Engine / UI / AI;
- contratos existentes;
- determinismo matemático;
- compatibilidad;
- tests.

---

# 10. Testing de implementación

Antes de entregar, Qwen debe:

1. ejecutar tests existentes relevantes;
2. añadir tests nuevos cuando corresponda;
3. ejecutar nuevamente la suite afectada;
4. revisar errores;
5. registrar resultados.

No puede ocultar tests fallidos.

---

# 11. Entrega de Qwen

Cuando termine, Qwen debe entregar un resumen con:

## Task

TASK ID.

## Plan

PLAN ID.

## Branch

`agent/qwen/<TASK-ID>`

## Archivos modificados

Lista completa.

## Cambios realizados

Resumen técnico.

## Tests añadidos

Lista.

## Tests ejecutados

Comandos y resultado.

## Riesgos

Lista.

## Desviaciones del plan

Ninguna o descripción.

## Estado

READY_FOR_AUDIT

---

# 12. Fase 4 — Post-Audit

Responsable:

Antigravity.

Antigravity debe revisar la implementación de Qwen.

La revisión debe comparar:

`main`

contra:

`agent/qwen/<TASK-ID>`

o la referencia equivalente del Pull Request.

Antigravity debe inspeccionar directamente:

- git diff;
- commits;
- archivos;
- tests;
- dependencias;
- comportamiento;
- scope;
- arquitectura.

No debe confiar únicamente en el informe de Qwen.

---

# 13. Security Review

Antigravity debe utilizar el rol:

`security`

cuando la tarea afecte:

- autenticación;
- autorización;
- API;
- IA;
- serverless;
- datos;
- storage;
- secretos;
- inputs;
- dependencias;
- networking;
- configuración sensible.

Security emite:

PASS

PASS_WITH_NOTES

o:

FAIL

Hallazgos:

CRITICAL

HIGH

MEDIUM

LOW

---

# 14. QA Review

Antigravity debe utilizar:

`tester`

para validar:

- criterios de aceptación;
- funcionalidad;
- tests;
- regresiones;
- edge cases;
- comportamiento esperado.

QA emite:

PASS

o:

FAIL

---

# 15. Correcciones

Si Antigravity detecta:

- CRITICAL;
- HIGH;
- QA FAIL;
- criterio incumplido;
- test obligatorio fallando;
- regresión importante;

debe emitir:

CHANGES_REQUIRED

Qwen debe continuar trabajando en:

`agent/qwen/<TASK-ID>`

Debe corregir los hallazgos.

Después debe volver a:

READY_FOR_AUDIT

Antigravity repetirá la revisión.

---

# 16. Ciclo de revisión

El flujo puede repetirse:

Antigravity
↓
CHANGES_REQUIRED
↓
Qwen
↓
Correcciones
↓
READY_FOR_AUDIT
↓
Antigravity

hasta alcanzar:

APPROVED

o:

BLOCKED

---

# 17. Condiciones para APPROVED

APPROVED requiere:

- 0 CRITICAL;
- 0 HIGH;
- QA PASS;
- tests obligatorios pasando;
- criterios de aceptación cumplidos;
- arquitectura respetada;
- scope respetado;
- ausencia de regresiones bloqueantes.

---

# 18. Pull Request

Después de APPROVED se puede crear un Pull Request desde:

`agent/qwen/<TASK-ID>`

hacia:

`main`

El Pull Request debe incluir:

- TASK ID;
- PLAN ID;
- branch;
- resumen;
- archivos modificados;
- tests ejecutados;
- Security Result;
- QA Result;
- Audit Result;
- riesgos pendientes;
- deuda técnica conocida.

---

# 19. Revisión final

Antes del merge, Antigravity puede realizar una segunda pasada final sobre el Pull Request.

Esta segunda auditoría debe comprobar:

- que no aparecieron commits nuevos sin revisar;
- que los checks continúan pasando;
- que no cambió el scope;
- que los hallazgos anteriores siguen resueltos.

Si encuentra un problema:

CHANGES_REQUIRED

Si todo sigue correcto:

APPROVED

---

# 20. Merge

El usuario conserva inicialmente la autoridad para realizar el merge.

Los agentes no deben hacer merge automático a main.

Después del merge:

la tarea puede pasar a:

DONE

---

# 21. Sincronización entre IDEs

Qwen Coder Web y Antigravity pueden utilizar IDEs diferentes.

El punto común es GitHub.

El flujo esperado es:

Antigravity
↓
push de PLAN / documentación
↓
GitHub
↓
Qwen sincroniza
↓
implementación
↓
push rama Qwen
↓
GitHub
↓
Antigravity sincroniza
↓
auditoría

No es necesario que compartan la misma carpeta local.

---

# 22. Conflictos

Si ambas ramas modifican el mismo archivo:

no resolver silenciosamente.

El agente que detecte el conflicto debe:

1. identificar cambios;
2. determinar cuál es la fuente de verdad;
3. preservar decisiones aprobadas;
4. documentar el conflicto;
5. resolverlo antes del merge.

---

# 23. Qué no debe ocurrir

No permitido:

Qwen → main

Antigravity → main

Qwen y Antigravity editando la misma rama.

Qwen aprobando su propio código.

Antigravity implementando y auditando una feature completa sin separación.

Merge sin auditoría cuando la tarea requiera revisión.

---

# 24. Estado final

Estados válidos de entrega:

APPROVED

La implementación pasó auditoría pero todavía no fue integrada.

DONE

La implementación fue integrada exitosamente a main.

BLOCKED

La tarea no puede continuar.

---

# 25. Resumen del flujo

TASK
↓
Antigravity
↓
PLAN
↓
Qwen
↓
IMPLEMENTATION
↓
TESTS
↓
READY_FOR_AUDIT
↓
Antigravity
↓
Security + QA
↓
CHANGES_REQUIRED / APPROVED
↓
Pull Request
↓
Final Audit
↓
Merge
↓
DONE