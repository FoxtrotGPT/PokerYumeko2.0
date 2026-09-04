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
- archivos no subidos;
- ramas locales;
- commits no publicados.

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

## 3.2 Rama principal de Antigravity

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
- cambios documentales;
- coordinación de Security;
- coordinación de QA.

Antigravity debe trabajar normalmente sobre:

`Solo-antigravity`

Antigravity puede inspeccionar cualquier rama remota de Qwen sin cambiarse a ella.

Antigravity no debe modificar directamente la rama `Solo-qwen`.

---

## 3.3 Rama principal de Qwen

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

`Solo-antigravity`

ni:

`main`

---

## 3.4 Ramas temporales de Qwen Coder Web

Qwen Coder Web puede crear ramas temporales de sesión con nombres similares a:

`qwen-code-<session-id>`

Ejemplo:

`qwen-code-de142032-b564-45f8-a03d-3e29dfb6a071`

Estas ramas son válidas como ramas temporales de ejecución.

Su propósito es aislar el trabajo de una sesión de Qwen.

El flujo correcto es:

`Solo-qwen`
↓
`qwen-code-<session-id>`
↓
implementación
↓
Pull Request
↓
`Solo-qwen`

Qwen Coder Web puede implementar sobre una rama `qwen-code-*`.

No debe hacer merge directo desde `qwen-code-*` hacia `main`.

---

# 3.5 Regla de separación

La estructura de ramas del proyecto es:

`main`

`Solo-qwen`

`Solo-antigravity`

y opcionalmente:

`qwen-code-*`

Reglas:

- Qwen implementa.
- Antigravity planifica y audita.
- `main` recibe únicamente cambios aprobados.
- `Solo-qwen` integra trabajo de implementación.
- `Solo-antigravity` integra trabajo de planificación y auditoría.
- `qwen-code-*` representa sesiones temporales de Qwen Web.

Ningún agente debe modificar directamente la rama de trabajo principal del otro.

---

# 4. GitHub como canal oficial de comunicación

Antigravity y Qwen pueden operar desde IDEs distintos.

Por ejemplo:

- Antigravity IDE;
- Qwen Coder Web.

No comparten automáticamente cambios locales.

Por tanto:

todo artefacto que deba ser leído por el otro agente debe existir en GitHub.

Esto incluye:

- TASK;
- PLAN;
- AUDIT;
- ADR;
- documentación;
- findings;
- reportes;
- cambios de arquitectura;
- instrucciones de corrección;
- código;
- tests.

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

# 5. Regla de sincronización general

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
- memoria relevante;
- AUDIT previo si existe;
- criterios de aceptación actualizados.

Si `origin/main` contiene documentación más reciente necesaria para la tarea, Qwen debe sincronizar antes de implementar.

Si Qwen trabaja directamente en:

`Solo-qwen`

puede utilizar:

`git fetch origin`

y después:

`git merge origin/main`

si el protocolo y el estado del repositorio lo permiten.

Si Qwen Coder Web trabaja en una rama:

`qwen-code-*`

debe verificar que esa rama fue creada desde una base actualizada.

Qwen no debe implementar basándose en una versión antigua de TASK, PLAN o AUDIT.

---

# 7. Regla de sincronización de Antigravity

Antes de auditar código de Qwen, Antigravity debe:

1. ejecutar `git fetch origin`;
2. identificar la rama remota real que contiene la implementación;
3. identificar el último commit;
4. revisar esa referencia exacta;
5. comparar contra la base correcta.

La implementación puede estar en:

`origin/Solo-qwen`

o:

`origin/qwen-code-<session-id>`

Antigravity no debe asumir que el código más reciente está siempre en `Solo-qwen`.

Antes de auditar debe confirmar qué rama contiene realmente la implementación más reciente.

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

Describe el resultado de la auditoría.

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

No deben saltarse etapas.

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

Debe trabajar sobre:

`Solo-antigravity`

Antes de analizar debe leer:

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

El PLAN puede quedar en:

`Solo-antigravity`

y después integrarse mediante PR a:

`main`

Para simplificar el intercambio, los documentos de coordinación pueden integrarse a `main` antes de la implementación funcional.

Esto incluye:

- TASK;
- PLAN;
- AUDIT;
- ADR;
- documentación.

Esto no autoriza a integrar código funcional no aprobado.

---

# 14. Inicio de implementación

Responsable:

Qwen.

La implementación puede realizarse de dos formas válidas.

## Opción A — Qwen directo sobre Solo-qwen

Qwen trabaja en:

`Solo-qwen`

## Opción B — Qwen Coder Web

Qwen Web crea una rama temporal:

`qwen-code-*`

y trabaja ahí.

Cuando termine, debe crear un Pull Request hacia:

`Solo-qwen`

No debe crear un PR directo hacia `main` salvo autorización explícita del usuario.

---

# 15. Fase 4 — Implementation

Qwen debe implementar únicamente el alcance definido.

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

Si trabaja en:

`Solo-qwen`

debe publicar en:

`origin/Solo-qwen`

Si Qwen Web trabaja en:

`qwen-code-*`

debe publicar esa rama y crear PR hacia:

`Solo-qwen`

Antigravity no puede auditar cambios que existan únicamente en el entorno local de Qwen.

---

# 20. Entrega de Qwen

Qwen debe reportar:

## Task

TASK-ID

## Rama real de implementación

Indicar una de:

`Solo-qwen`

o:

`qwen-code-<session-id>`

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

## Commit

Hash del último commit.

## Push

Confirmar que la rama fue publicada en GitHub.

## Estado

READY_FOR_AUDIT

Qwen no puede declarar:

APPROVED

ni:

DONE

---

# 21. Integración de ramas temporales Qwen

Si la implementación está en:

`qwen-code-*`

debe integrarse primero hacia:

`Solo-qwen`

mediante Pull Request.

Flujo:

`qwen-code-*`
↓
PR
↓
`Solo-qwen`

Después de ese merge:

Antigravity puede auditar:

`origin/Solo-qwen`

contra:

`origin/main`

Alternativamente, Antigravity puede auditar directamente la rama `qwen-code-*` si el usuario así lo decide.

---

# 22. Fase 5 — Post-Audit

Responsable:

Antigravity.

Debe trabajar desde:

`Solo-antigravity`

Antes de auditar:

`git fetch origin`

Luego debe identificar la rama real que contiene la implementación.

Puede ser:

`origin/Solo-qwen`

o:

`origin/qwen-code-*`

Debe comparar contra:

`origin/main`

o contra la base definida en la TASK/PLAN.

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

# 23. Security Review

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

# 24. QA Review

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

# 25. Generación del AUDIT

Antigravity debe generar:

`.agents/audits/AUDIT-<TASK-ID>.md`

El archivo debe incluir:

- branch auditada;
- commit auditado;
- base de comparación;
- scope;
- arquitectura;
- seguridad;
- QA;
- tests;
- findings;
- riesgos;
- verdict.

---

# 26. Publicación del AUDIT

Antigravity debe publicar el AUDIT mediante:

commit
+
push

El AUDIT debe quedar en:

`Solo-antigravity`

y, cuando deba ser consumido por Qwen, integrarse mediante PR a:

`main`

o quedar disponible en una rama remota claramente indicada.

El AUDIT no puede quedar únicamente en el IDE de Antigravity.

---

# 27. CHANGES_REQUIRED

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

# 28. Flujo de corrección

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

# 29. Correcciones en Qwen Web

Si Qwen Web está utilizando una rama temporal:

`qwen-code-*`

puede continuar corrigiendo en esa misma rama mientras la tarea siga activa.

Después debe volver a publicar sus commits.

Si la rama temporal ya fue integrada a:

`Solo-qwen`

las correcciones deben:

- continuar en `Solo-qwen`, o
- utilizar una nueva rama `qwen-code-*` basada en `Solo-qwen`.

No debe modificar `main`.

---

# 30. Sincronización de Qwen durante correcciones

Antes de corregir:

Qwen debe asegurarse de tener el AUDIT más reciente.

Debe ejecutar o utilizar el equivalente de:

`git fetch origin`

y sincronizar la documentación correspondiente.

No debe corregir basándose en una auditoría antigua.

---

# 31. Sincronización de Antigravity durante reauditoría

Antes de reauditar:

Antigravity debe comprobar:

- rama real de implementación;
- último commit remoto;
- timestamp o hash del commit;
- base correcta de comparación.

Debe revisar únicamente la versión más reciente subida a GitHub.

---

# 32. Repetición del ciclo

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

# 33. Condiciones para APPROVED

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

# 34. Pull Request de implementación

Cuando Antigravity declare:

APPROVED

se puede crear un Pull Request desde:

`Solo-qwen`

hacia:

`main`

Si la implementación todavía está en:

`qwen-code-*`

primero debe integrarse a:

`Solo-qwen`

salvo que el usuario autorice explícitamente un PR directo.

El PR final debe incluir:

- TASK ID;
- PLAN ID;
- branch;
- commit;
- resumen;
- archivos;
- tests;
- Security Result;
- QA Result;
- Audit Result;
- riesgos;
- deuda técnica.

---

# 35. Auditoría final del Pull Request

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

# 36. Merge

El usuario conserva inicialmente la autoridad del merge.

Los agentes no deben hacer merge automático a `main`.

Después del merge:

la tarea puede pasar a:

DONE

---

# 37. Estado DONE

`DONE` significa:

- implementación aprobada;
- PR creado;
- merge completado;
- main actualizado.

Antes del merge:

usar `APPROVED`.

---

# 38. Conflictos entre ramas

Si Antigravity y Qwen modifican el mismo archivo en ramas diferentes:

no resolver silenciosamente.

El agente que detecte el conflicto debe:

1. identificarlo;
2. revisar cuál versión es fuente de verdad;
3. preservar decisiones aprobadas;
4. documentar la resolución;
5. evitar pérdida de cambios.

---

# 39. Fuente de verdad documental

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

# 40. Qué no debe ocurrir

No permitido:

Qwen → main directamente

Antigravity → implementación directa en main

Qwen modificando Solo-antigravity

Antigravity modificando Solo-qwen

Qwen aprobando su código

Antigravity auditando código no subido

Qwen leyendo un AUDIT no sincronizado

Antigravity leyendo una rama Qwen desactualizada

Merge sin auditoría cuando corresponda

Uso de conversaciones como única memoria del proyecto

PR directo de qwen-code-* a main sin autorización

---

# 41. Flujo completo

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
Solo-antigravity
↓
PR documental
↓
main
↓
Qwen sincroniza
↓
Qwen Web puede crear qwen-code-*
↓
IMPLEMENTATION
↓
commit + push
↓
qwen-code-* o Solo-qwen
↓
si aplica:
PR qwen-code-* → Solo-qwen
↓
Antigravity
↓
git fetch origin
↓
audita origin/Solo-qwen o origin/qwen-code-*
↓
Security + QA
↓
AUDIT
↓
commit + push
↓
Solo-antigravity
↓
PR documental
↓
main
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
PR Solo-qwen → main
↓
Final Audit
↓
Merge
↓
DONE
