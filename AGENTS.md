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
8. TASK correspondiente
9. PLAN correspondiente
10. AUDIT correspondiente
11. implementación existente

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
11. AUDIT previo, si existe

No se debe comenzar trabajo con contexto desactualizado.

---

# 3. Agentes principales

## 3.1 Antigravity

Antigravity actúa como:

- Orchestrator
- Planner
- Architect
- Auditor
- Reviewer
- coordinador de Security
- coordinador de QA

Responsabilidades principales:

- analizar tareas;
- inspeccionar el estado actual del repositorio;
- detectar dependencias;
- coordinar roles especializados;
- producir planes de implementación;
- revisar arquitectura;
- revisar seguridad;
- coordinar QA;
- auditar cambios realizados por Qwen;
- emitir `APPROVED`, `CHANGES_REQUIRED` o `BLOCKED`.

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
- crear integraciones;
- crear tests;
- actualizar tests;
- ejecutar pruebas;
- corregir hallazgos;
- preparar cambios para auditoría.

Qwen no puede aprobar su propio trabajo.

---

# 4. Roles especializados

Los roles especializados están definidos en:

`.agents/roles/`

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

## 5.1 Main

La rama:

`main`

representa exclusivamente el estado estable del proyecto.

Ningún agente puede trabajar directamente sobre `main`.

Está prohibido:

- modificar código directamente en main;
- crear commits funcionales directamente en main;
- hacer push directo a main;
- hacer force push a main;
- eliminar main;
- utilizar main como workspace normal de desarrollo.

Main solo recibe cambios mediante Pull Request.

El usuario conserva inicialmente la autoridad del merge.

---

## 5.2 Solo-qwen

La rama permanente de integración de Qwen es:

`Solo-qwen`

Se utiliza para:

- implementación;
- frontend;
- backend;
- lógica;
- servicios;
- integraciones;
- tests;
- correcciones.

Qwen no debe modificar directamente:

- `Solo-antigravity`
- `main`

---

## 5.3 Ramas temporales de Qwen Coder Web

Qwen Coder Web puede crear ramas temporales de sesión con formato:

`qwen-code-<session-id>`

Ejemplo:

`qwen-code-de142032-b564-45f8-a03d-3e29dfb6a071`

Estas ramas son válidas como ramas temporales de ejecución.

Su propósito es aislar el trabajo de una sesión de Qwen.

Flujo esperado:

`Solo-qwen`
↓
`qwen-code-<session-id>`
↓
implementación
↓
Pull Request
↓
`Solo-qwen`

Qwen Web no debe hacer merge directo desde `qwen-code-*` hacia `main` salvo autorización explícita del usuario.

---

## 5.4 Solo-antigravity

La rama permanente de trabajo de Antigravity es:

`Solo-antigravity`

Se utiliza para:

- análisis;
- planificación;
- auditorías;
- documentación;
- ADRs;
- backlog;
- informes técnicos;
- hallazgos;
- Security Review;
- QA.

Antigravity no debe modificar directamente:

- `Solo-qwen`
- `qwen-code-*`
- `main`

salvo autorización explícita y documentada.

Antigravity puede inspeccionar remotamente las ramas de Qwen para auditoría.

---

## 5.5 Regla de separación

La estructura de ramas del proyecto es:

- `main`
- `Solo-qwen`
- `Solo-antigravity`
- `qwen-code-*`

Reglas:

- Qwen implementa.
- Antigravity planifica y audita.
- `main` contiene el estado estable.
- `Solo-qwen` integra trabajo de implementación.
- `Solo-antigravity` integra planificación y auditoría.
- `qwen-code-*` representa sesiones temporales de Qwen Web.

Ningún agente debe modificar directamente la rama principal del otro.

---

# 6. GitHub como canal oficial de intercambio

GitHub constituye el canal oficial de intercambio entre Antigravity y Qwen.

Los agentes pueden trabajar desde IDEs distintos y no comparten automáticamente:

- filesystem;
- ramas locales;
- commits no publicados;
- archivos no subidos;
- contexto de conversación;
- cambios locales.

Todo artefacto que otro agente necesite consumir debe estar:

1. guardado;
2. incluido en un commit;
3. publicado mediante push;
4. disponible en GitHub.

Esto incluye:

- TASK;
- PLAN;
- AUDIT;
- ADR;
- documentación;
- código;
- tests;
- hallazgos;
- reportes.

---

# 7. Sincronización obligatoria

Antes de iniciar cualquier tarea o auditoría, el agente debe actualizar sus referencias del repositorio.

Como mínimo debe ejecutar o utilizar el equivalente de:

`git fetch origin`

Qwen debe verificar que dispone de:

- TASK actual;
- PLAN actual;
- AUDIT actual si existe;
- documentación actual;
- ADRs relevantes;
- criterios de aceptación actuales.

Antigravity debe verificar:

- rama real de implementación;
- último commit remoto;
- base correcta de comparación.

La implementación puede estar en:

- `origin/Solo-qwen`
- `origin/qwen-code-<session-id>`

Antigravity no debe asumir que `Solo-qwen` contiene siempre el código más reciente.

---

# 8. Flujo obligatorio de una tarea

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

# 9. Estados permitidos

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

# 10. Scope

Los agentes deben respetar estrictamente el alcance de la tarea.

No deben:

- añadir features no solicitadas;
- realizar refactors no relacionados;
- sustituir tecnologías sin autorización;
- modificar UX fuera del alcance;
- cambiar contratos públicos sin documentarlo;
- introducir cambios secundarios innecesarios.

---

# 11. Arquitectura

Las decisiones arquitectónicas existentes deben conservarse.

Si una tarea requiere una modificación arquitectónica significativa:

1. detener esa parte de la implementación;
2. documentar el problema;
3. crear una propuesta;
4. crear un ADR;
5. obtener aprobación cuando corresponda;
6. continuar.

---

# 12. Diseño

Las decisiones de diseño existentes deben respetarse.

Las reglas de UI y UX se encuentran en:

- `diseño.md`
- `docs/design/`

Ningún agente debe introducir un nuevo Design System sin autorización.

---

# 13. Seguridad

Nunca:

- guardar secretos en Git;
- guardar API Keys en localStorage;
- incluir credenciales en código;
- incluir secretos en logs;
- desactivar controles de seguridad para hacer pasar tests;
- eliminar validaciones sin justificación;
- ejecutar comandos destructivos sin necesidad explícita.

---

# 14. Testing

Toda modificación funcional debe:

- conservar tests existentes;
- añadir tests cuando corresponda;
- ejecutar la suite relevante;
- registrar qué tests fueron ejecutados;
- registrar qué tests no pudieron ejecutarse.

Nunca afirmar que una prueba pasó si no fue ejecutada.

---

# 15. READY_FOR_AUDIT

Qwen solo puede declarar:

`READY_FOR_AUDIT`

si los cambios están publicados en GitHub.

Si trabaja en:

`Solo-qwen`

los cambios deben estar disponibles en:

`origin/Solo-qwen`

Si trabaja en:

`qwen-code-*`

los cambios deben estar disponibles en esa rama remota.

---

# 16. Auditoría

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

El AUDIT debe registrar:

- branch auditada;
- commit auditado;
- base de comparación.

Antigravity no debe auditar código que exista únicamente en el entorno local de Qwen.

---

# 17. CHANGES_REQUIRED

Antigravity puede emitir:

`CHANGES_REQUIRED`

Cada hallazgo debe incluir:

- ID;
- severidad;
- archivo;
- ubicación;
- problema;
- impacto;
- corrección requerida.

Qwen debe:

- sincronizar el AUDIT más reciente;
- corregir los hallazgos;
- ejecutar tests;
- publicar los cambios;
- volver a `READY_FOR_AUDIT`.

---

# 18. APPROVED

Solo Antigravity puede declarar:

`APPROVED`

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

# 19. Pull Requests

Flujo de Qwen Web:

`qwen-code-*`
↓
Pull Request
↓
`Solo-qwen`

Después de `APPROVED`:

`Solo-qwen`
↓
Pull Request
↓
`main`

Trabajo documental de Antigravity:

`Solo-antigravity`
↓
Pull Request
↓
`main`

---

# 20. Merge

El merge a main queda inicialmente bajo control del usuario.

Antigravity puede declarar:

`APPROVED`

pero APPROVED no significa merge automático.

---

# 21. DONE

`READY_FOR_AUDIT`
≠
`APPROVED`
≠
`DONE`

DONE solo ocurre después de:

- implementación aprobada;
- Pull Request;
- merge exitoso a main.

---

# 22. Trazabilidad

Las decisiones persistentes deben quedar registradas en:

`.agents/memory/`

o:

`docs/decisions/`

No se debe depender únicamente del historial de conversación de los agentes.

---

# 23. Principio fundamental

Antigravity define qué debe cambiar y verifica qué cambió.

Qwen implementa cómo realizar técnicamente el cambio dentro del plan aprobado.

El implementador nunca aprueba su propio trabajo.

Ningún agente trabaja directamente sobre main.
