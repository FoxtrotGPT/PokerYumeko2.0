# PROJECT_PROTOCOL.md

# Mano Rápida — Project Development Protocol

Este proyecto utiliza un flujo de desarrollo multiagente basado en:

- separación estricta de responsabilidades;
- ramas Git independientes;
- planificación previa;
- implementación controlada;
- sincronización mediante GitHub;
- auditoría posterior;
- Security Review;
- QA;
- Pull Requests;
- trazabilidad completa.

Los agentes principales son:

- Antigravity — Orchestrator, Planner, Auditor y Reviewer.
- Qwen Coder — Implementation Agent.

Los roles especializados son:

- architect
- frontend
- developer
- security
- tester

---

# 1. Principio operativo

Cada tarea debe tener:

1. un identificador;
2. un análisis;
3. un plan;
4. una implementación;
5. una auditoría;
6. un resultado verificable;
7. trazabilidad en Git.

El trabajo funcional no se realiza directamente sobre `main`.

GitHub constituye el canal oficial de intercambio entre Antigravity y Qwen.

Los agentes no deben asumir que comparten automáticamente:

- filesystem;
- cambios locales;
- historial del IDE;
- contexto de conversación;
- archivos no subidos.

Todo artefacto que otro agente necesite consumir debe estar disponible en GitHub mediante commit y push.

---

# 2. Agentes principales

## 2.1 Antigravity

Antigravity actúa como:

- Orchestrator;
- Planner;
- Architect;
- Auditor;
- Reviewer;
- coordinador de Security;
- coordinador de QA.

Responsabilidades:

- interpretar tareas;
- revisar documentación;
- inspeccionar el repositorio;
- analizar arquitectura;
- detectar dependencias;
- producir planes;
- crear backlog técnico;
- auditar código de Qwen;
- ejecutar o coordinar revisiones;
- emitir `APPROVED`, `CHANGES_REQUIRED` o `BLOCKED`.

Antigravity no debe actuar como implementador principal de una feature que posteriormente deba auditar.

---

## 2.2 Qwen Coder

Qwen actúa como:

Implementation Agent.

Responsabilidades:

- implementar planes aprobados;
- desarrollar frontend;
- desarrollar lógica;
- desarrollar backend;
- crear integraciones;
- crear y actualizar tests;
- corregir hallazgos;
- preparar código para auditoría;
- reportar riesgos y desviaciones.

Qwen no puede aprobar su propio trabajo.

---

# 3. Política de ramas

## 3.1 Main

La rama:

`main`

representa el estado estable y compartido del proyecto.

Está prohibido para Antigravity y Qwen:

- implementar features directamente en `main`;
- hacer commits funcionales directos en `main`;
- hacer push directo de implementación a `main`;
- hacer force push;
- eliminar `main`;
- utilizar `main` como rama normal de desarrollo.

Los cambios funcionales llegan a `main` únicamente mediante Pull Request.

---

# 3.2 Rama de Antigravity

Formato:

`agent/antigravity/<TASK-ID>`

Ejemplos:

`agent/antigravity/TASK-001`

`agent/antigravity/TASK-005`

Se utiliza para:

- análisis;
- planificación;
- auditorías;
- documentación;
 - ADRs;
- backlog;
- informes técnicos;
- hallazgos;
- cambios documentales.

Antigravity puede inspeccionar ramas de Qwen.

Por defecto no debe modificar código funcional dentro de la rama de Qwen.

---

# 3.3 Rama de Qwen

Formato:

`agent/qwen/<TASK-ID>`

Ejemplos:

`agent/qwen/TASK-002`

`agent/qwen/TASK-010`

Se utiliza para:

- implementación;
- frontend;
- backend;
- lógica;
- servicios;
- integraciones;
- tests;
- correcciones.

Qwen no debe implementar sobre ramas de Antigravity.

---

# 3.4 Regla de separación

Para una misma tarea pueden existir:

`agent/antigravity/TASK-XXX`

y:

`agent/qwen/TASK-XXX`

Cada agente trabaja en su rama asignada.

Nunca deben editar simultáneamente la misma rama.

---

# 4. GitHub como canal oficial de comunicación

Antigravity y Qwen pueden operar desde IDEs distintos.

Por ejemplo:

- Antigravity IDE;
- Qwen Coder Web.

No comparten automáticamente cambios locales.

Por tanto:

**todo artefacto que deba ser leído por el otro agente debe existir en GitHub.**

Esto incluye:

- TASK;
- PLAN;
- AUDIT;
- ADR;
- documentación;
- findings;
 - reportes;
- cambios de arquitectura;
- instrucciones de corrección.

La secuencia obligatoria para compartir información es:

archivo
↓
git add
↓
git commit
↓
git push
↓
GitHub
↓
otro agente sincroniza
↓
lectura

---

# 5. Regla de sincronización antes de trabajar

Antes de iniciar cualquier tarea o revisión, el agente debe actualizar su referencia del repositorio.

Como mínimo:

`git fetch origin`

Cuando corresponda:

`git pull`

o equivalente dentro del IDE.

Ningún agente debe trabajar suponiendo que su copia local está actualizada.

---

# 6. Regla de sincronización de Qwen

Antes de implementar una tarea, Qwen debe verificar que dispone de:

- TASK actual;
- PLAN actual;
- documentación actual;
- ADRs relevantes;
- memoria relevante.

Si el PLAN o AUDIT fue actualizado después de crear su rama, Qwen debe sincronizar esos cambios antes de continuar.

Por ejemplo:

`git fetch origin`

y después integrar los cambios necesarios desde:

`origin/main`

o desde la rama remota que contenga el artefacto.

Qwen no debe implementar basándose en una versión antigua de un PLAN.

---

# 7. Regla de sincronización de Antigravity

Antes de auditar código de Qwen, Antigravity debe:

1. ejecutar `git fetch origin`;
2. identificar el último commit de:
   `origin/agent/qwen/<TASK-ID>`;
3. revisar esa referencia exacta;
4. comparar contra la base correcta.

Por ejemplo:

`origin/main`

contra:

`origin/agent/qwen/TASK-XXX`

Antigravity no debe auditar una copia local desactualizada de la rama de Qwen.

---

# 8. Artefactos de coordinación

Los principales artefactos son:

## TASK

Ubicación:

`.agents/tasks/`

Describe qué se debe hacer.

---

## PLAN

Ubicación:

`.agents/plans/PLAN-<TASK-ID>.md`

Describe cómo debe abordarse la tarea.

---

## AUDIT

Ubicación:

`.agents/audits/AUDIT-<TASK-ID>.md`

Describe el resultado de la auditoración.

---

## ADR

Ubicación:

`docs/decisions/`

Registra decisiones arquitectónicas.

---

# 9. Flujo estándar de una tarea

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

No saltarse etapas.

---

# 10. Fase 1 — Intake

El usuario crea o solicita una tarea.

Estado inicial:

`BACKLOG`

La TASK debe incluir como mínimo:

- objetivo;
- contexto;
- requisitos;
- criterios de aceptación;
- restricciones;
- fuera de alcance.

---

# 11. Fase 2 — Pre-Audit

Responsable:

Antigravity.

Antes de analizar, debe verificar que está en una rama:

`agent/antigravity/<TASK-ID>`

Debe leer:

- AGENTS.md;
- PROJECT_PROTOCOL.md;
- README.md;
- arquitectura.md;
- diseño.md;
- documentación relevante;
- ADRs;
- memoria;
- TASK;
- código actual;
- tests actuales.

Puede utilizar:

`architect`

como subagente principal.

---

# 12. Fase 3 — Planning

Antigravity genera:

`.agents/plans/PLAN-<TASK-ID>.md`

El PLAN debe contener:

- objetivo;
- estado actual;
- diagnóstico;
- estrategia;
- módulos afectados;
- archivos afectados;
- archivos nuevos;
- pasos;
- dependencias;
- restricciones;
- riesgos;
- seguridad;
- tests;
- criterios de aceptación;
- fuera de alcance.

Estado:

`PLANNED`

---

# 13. Publicación del PLAN

Si Qwen necesita leer el PLAN, Antigravity debe publicarlo mediante Git.

Flujo:

Antigravity
↓
crea PLAN
↓
commit
↓
push
↓
GitHub

Después Qwen debe sincronizarlo.

Para simplificar el sistema, los documentos de coordinación pueden integrarse a `main` antes de la implementación funcional.

Esto incluye:

- TASK;
- PLAN;
- AUDIT;
 - ADR;
- documentación.

Esto no autoriza a integrar código funcional no aprobado.

---

# 14. Inicio de implementación

Qwen debe crear o utilizar:

`agent/qwen/<TASK-ID>`

La rama debe partir de una versión actualizada de `main`.

Antes de implementar:

1. sincronizar;
2. leer TASK;
3. leer PLAN;
4. leer documentación;
5. verificar branch;
6. verificar alcance.

---

# 15. Fase 4 — Implementation

Responsable:

Qwen.

Debe implementar únicamente el alcance definido.

Puede aplicar:

- `frontend`
- `developer`

Debe respetar:

- arquitectura;
- diseño;
- ADRs;
 - seguridad;
- criterios de aceptación.

---

# 16. Implementación frontend

Cuando la tarea afecte UI/UX, Qwen debe seguir:

- `diseño.md`;
- `docs/design/`;
- `.agents/roles/frontend.md`.

Debe preservar:

- Mobile First;
- PHT;
- Design System;
- responsive;
- accesibilidad.

---

# 17. Implementación lógica

Cuando la tarea afecte lógica, backend o servicios, Qwen debe seguir:

- `arquitectura.md`;
- `docs/architecture/`;
- `.agents/roles/developer.md`.

Debe preservar:

- separación Engine / UI / AI;
- determinismo matemático;
- contratos;
- tests;
- compatibilidad.

---

# 18. Testing durante implementación

Antes de entregar, Qwen debe:

1. ejecutar tests relevantes;
2. añadir tests nuevos cuando corresponda;
3. ejecutar nuevamente la suite afectada;
4. revisar regresiones;
5. verificar criterios;
6. registrar resultados.

Nunca debe ocultar tests fallidos.

---

# 19. Publicación de cambios de Qwen

Cuando Qwen termine:

1. debe hacer commit;
2. debe hacer push;
3. debe dejar la rama remota actualizada.

La rama debe ser:

`agent/qwen/<TASK-ID>`

Antigravity no puede auditar cambios que existan únicamente en el entorno local de Qwen.

---

# 20. Entrega de Qwen

Qwen debe reportar:

## Task

TASK-ID

## Branch

agent/qwen/TASK-ID

## Implementación

Qué se hizo.

## Archivos modificados

Lista.

## Tests añadidos

Lista.

## Tests ejecutados

Comandos y resultados.

## Riesgos

Lista.

## Desviaciones

Ninguna o descripción.

## Estado

READY_FOR_AUDIT

Qwen no puede declarar:

APPROVED

ni:

DONE

---

# 21. Fase 5 — Post-Audit

Responsable:

Antigravity.

Antigravity debe sincronizar primero:

`git fetch origin`

Luego revisar:

`origin/main`

contra:

`origin/agent/qwen/<TASK-ID>`

Debe inspeccionar directamente:

- git diff;
- commits;
- archivos modificados;
- dependencias;
- tests;
- arquitectura;
- diseño;
- criterios;
- regresiones;
- seguridad.

---

# 22. Security Review

Antigravity debe usar:

`security`

cuando la tarea afecte:

- autenticación;
- autorización;
- APIs;
- IA;
- serverless;
- storage;
- secrets;
- inputs;
- dependencias;
- networking;
- configuración sensible.

Resultados posibles:

PASS

PASS_WITH_NOTES

FAIL

Hallazgos:

CRITICAL

HIGH

MEDIUM

LOW

---

# 23. QA Review

Antigravity debe usar:

`tester`

para validar:

- criterios de aceptación;
- comportamiento;
- tests;
- edge cases;
- regresiones;
- funcionamiento general.

Resultado:

PASS

o:

FAIL

---

# 24. Generación del AUDIT

Antigravity debe generar:

`.agents/audits/AUDIT-<TASK-ID>.md`

El archivo debe incluir:

- commit auditado;
- branch auditada;
- scope;
- arquitectura;
- seguridad;
- QA;
- tests;
- findings;
- riesgos;
- verdict.

---

# 25. Publicación del AUDIT

Si Qwen necesita leer el AUDIT, Antigravity debe publicarlo mediante:

commit
+
push

El AUDIT no puede quedar únicamente en el IDE de Antigravity.

Después Qwen debe sincronizarlo antes de corregir.

---

# 26. CHANGES_REQUIRED

Si Antigravity detecta:

- CRITICAL;
- HIGH;
- QA FAIL;
- criterio incumplido;
- test obligatorio fallando;
- regresión importante;

debe emitir:

`CHANGES_REQUIRED`

Cada hallazgo debe indicar:

- ID;
- severidad;
- archivo;
- ubicación;
- problema;
- impacto;
- corrección esperada.

---

# 27. Flujo de corrección

Cuando existe `CHANGES_REQUIRED`:

Antigravity
↓
AUDIT
↓
commit + push
↓
GitHub
↓
Qwen sincroniza
↓
lee AUDIT
↓
corrige
↓
tests
↓
commit + push
↓
GitHub
↓
Antigravity sincroniza
↓
nueva auditoría

---

# 28. Sincronización de Qwen durante correcciones

Antes de corregir:

Qwen debe asegurarse de tener el AUDIT más reciente.

Puede hacerlo mediante:

`git fetch origin`

y luego integrar la referencia documental correspondiente.

No debe corregir basándose en una auditoría antigua.

---

# 29. Sincronización de Antigravity durante reauditoría

Antes de reauditar:

Antigravity debe comprobar el último commit de la rama de Qwen.

Debe revisar únicamente la versión más reciente subida a GitHub.

---

# 30. Repetición del ciclo

El ciclo puede repetirse:

Qwen
↓
READY_FOR_AUDIT
↓
Antigravity
↓
CHANGES_REQUIRED
↓
Qwen
↓
READY_FOR_AUDIT
↓
Antigravity

hasta:

APPROVED

o:

BLOCKED

---

# 31. Condiciones para APPROVED

APPROVED requiere:

- 0 CRITICAL;
- 0 HIGH;
- QA PASS;
- tests obligatorios pasando;
- criterios cumplidos;
- arquitectura respetada;
- scope respetado;
- sin regresiones bloqueantes.

MEDIUM y LOW pueden registrarse como deuda técnica cuando no bloqueen.

---

# 32. Pull Request de implementación

Cuando Antigravity declare:

APPROVED

se puede crear un Pull Request desde:

`agent/qwen/<TASK-ID>`

hacia:

`main`

El PR debe incluir:

- TASK ID;
- PLAN ID;
- branch;
- resumen;
- archivos;
- tests;
- Security Result;
- QA Result;
- Audit Result;
- riesgos;
- deuda técnica.

---

# 33. Auditoría final del Pull Request

Antes del merge, Antigravity puede realizar una segunda pasada final.

Debe verificar:

- que no aparecieron commits nuevos;
- que los checks siguen pasando;
- que no cambió el scope;
- que no reaparecieron findings;
- que el commit auditado coincide con el PR.

Si hay cambios no revisados:

CHANGES_REQUIRED

Si todo sigue correcto:

APPROVED

---

# 34. Merge

El usuario conserva inicialmente la autoridad del merge.

Los agentes no deben hacer merge automático a `main`.

Después del merge:

la tarea puede pasar a:

DONE

---

# 35. Estado DONE

`DONE` significa:

- implementación aprobada;
- PR creado;
- merge completado;
- main actualizado.

Antes del merge:

usar `APPROVED`.

---

# 36. Conflictos entre ramas

Si Antigravity y Qwen modifican el mismo archivo en ramas diferentes:

no resolver silenciosamente.

El agente que detecte el conflicto debe:

1. identificarlo;
2. revisar cuál versión es fuente de verdad;
3. preservar decisiones aprobadas;
4. documentar la resolución;
5. evitar pérdida de cambios.

---

# 37. Fuente de verdad documental

La prioridad documental es:

1. AGENTS.md
2. PROJECT_PROTOCOL.md
3. arquitectura.md
4. diseño.md
5. ADRs
6. docs/
7. TASK
8. PLAN
9. AUDIT
10. código existente

Una capa inferior no puede contradecir silenciosamente una superior.

---

# 38. Qué no debe ocurrir

No permitido:

Qwen → main directamente

Antigravity → implementación directa en main

Qwen y Antigravity editando la misma rama

Qwen aprobando su código

Antigravity auditando código no subido

Qwen leyendo un AUDIT no sincronizado

Antigravity leyendo una rama Qwen desactualizada

Merge sin auditoría cuando corresponda

Uso de conversaciones como única memoria del proyecto

---

# 39. Flujo completo

Usuario
↓
TASK
↓
Antigravity
↓
PLAN
↓
commit + push
↓
GitHub
↓
Qwen sincroniza
↓
IMPLEMENTATION
↓
commit + push
↓
GitHub
↓
Antigravity sincroniza
↓
POST-AUDIT
↓
Security + QA
↓
AUDIT
↓
commit + push
↓
GitHub
↓
CHANGES_REQUIRED / APPROVED
↓
si CHANGES_REQUIRED:
Qwen sincroniza
↓
corrige
↓
commit + push
↓
reauditoría
↓
APPROVED
↓
Pull Request
↓
Final Audit
↓
Merge
↓
DONE