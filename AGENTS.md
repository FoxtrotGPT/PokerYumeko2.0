Actualiza el archivo:

AGENTS.md

Objetivo:

Eliminar todas las referencias antiguas a ramas por tarea del tipo:

agent/qwen/<TASK-ID>
agent/antigravity/<TASK-ID>

y reemplazarlas por la política actual del repositorio:

main
Solo-qwen
Solo-antigravity
qwen-code-*

No modifiques innecesariamente otras reglas del documento.

Mantén la jerarquía, roles, estados, seguridad, testing, auditoría y trazabilidad actuales salvo que sea necesario ajustarlos para evitar contradicciones con PROJECT_PROTOCOL.md.

Antes de editar:

1. Lee completamente:
   - AGENTS.md
   - PROJECT_PROTOCOL.md

2. Trata PROJECT_PROTOCOL.md como la referencia operativa actual para la política de ramas y sincronización entre agentes.

3. Verifica que AGENTS.md quede compatible con el comportamiento real de:
   - Qwen Coder Web;
   - Antigravity;
   - GitHub;
   - ramas temporales qwen-code-*.

---

# CAMBIOS OBLIGATORIOS

## 1. Main

Mantén la regla:

main es la rama estable y protegida.

Ningún agente puede:

- implementar directamente sobre main;
- hacer commits funcionales directos en main;
- hacer push directo a main;
- hacer force push;
- eliminar main;
- usar main como rama normal de trabajo.

Los cambios funcionales deben llegar a main mediante Pull Request.

El usuario conserva inicialmente la autoridad del merge.

---

## 2. Rama principal de Qwen

Eliminar toda referencia a:

agent/qwen/<TASK-ID>

Reemplazar por:

Solo-qwen

Definir:

Solo-qwen es la rama permanente de integración del trabajo de Qwen.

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

Solo-antigravity

ni:

main

---

## 3. Ramas temporales de Qwen Coder Web

Añadir explícitamente que Qwen Coder Web puede crear ramas temporales con formato:

qwen-code-<session-id>

Ejemplo:

qwen-code-de142032-b564-45f8-a03d-3e29dfb6a071

Estas ramas son válidas como ramas temporales de ejecución.

Su propósito es aislar una sesión de Qwen.

Flujo esperado:

Solo-qwen
↓
qwen-code-<session-id>
↓
implementación
↓
Pull Request
↓
Solo-qwen

Qwen Web no debe hacer merge directo desde qwen-code-* hacia main salvo autorización explícita del usuario.

---

## 4. Rama principal de Antigravity

Eliminar toda referencia a:

agent/antigravity/<TASK-ID>

Reemplazar por:

Solo-antigravity

Definir:

Solo-antigravity es la rama permanente de trabajo de Antigravity.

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

Solo-qwen

ni:

qwen-code-*

salvo que exista una autorización explícita y documentada.

Antigravity puede inspeccionar esas ramas remotamente para auditar.

---

## 5. Regla de separación

Reemplazar la lógica antigua de:

agent/qwen/TASK-XXX
agent/antigravity/TASK-XXX

por esta estructura:

main
Solo-qwen
Solo-antigravity
qwen-code-*

Definir claramente:

- Qwen implementa.
- Antigravity planifica y audita.
- main contiene el estado estable.
- Solo-qwen integra trabajo de implementación.
- Solo-antigravity integra trabajo de planificación y auditoría.
- qwen-code-* representa sesiones temporales de Qwen Web.

Ningún agente debe modificar directamente la rama principal del otro.

---

## 6. GitHub como canal de intercambio

Añadir o reforzar que Antigravity y Qwen pueden operar desde IDEs distintos.

No comparten automáticamente:

- filesystem;
- cambios locales;
- commits no publicados;
- contexto de conversación;
- ramas locales;
- archivos no subidos.

Todo artefacto que otro agente necesite consumir debe estar:

1. guardado;
2. incluido en commit;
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
- hallazgos.

---

## 7. Sincronización de Qwen

Añadir que antes de implementar Qwen debe:

- ejecutar o usar el equivalente de git fetch origin;
- comprobar si origin/main contiene documentación más reciente;
- verificar que dispone de TASK, PLAN y AUDIT actuales;
- evitar implementar con información desactualizada.

Si trabaja directamente en Solo-qwen puede sincronizar con origin/main.

Si Qwen Web trabaja en qwen-code-* debe verificar que la rama parte de una base actualizada.

---

## 8. Sincronización de Antigravity

Añadir que antes de auditar Antigravity debe:

- ejecutar o usar el equivalente de git fetch origin;
- identificar la rama real de implementación;
- identificar el último commit remoto;
- comparar contra la base correcta.

La implementación puede estar en:

origin/Solo-qwen

o:

origin/qwen-code-<session-id>

Antigravity no debe asumir que Solo-qwen contiene siempre el código más reciente.

---

## 9. Auditoría

Mantén que Antigravity debe revisar directamente:

- git diff;
- commits;
- archivos modificados;
- dependencias;
- tests;
- criterios de aceptación;
- arquitectura;
- seguridad;
- regresiones.

Añade que el AUDIT debe registrar:

- branch auditada;
- commit auditado;
- base de comparación.

No debe auditar código que exista únicamente en el entorno local de Qwen.

---

## 10. READY_FOR_AUDIT

Mantén:

Qwen termina su trabajo en:

READY_FOR_AUDIT

Para poder declarar READY_FOR_AUDIT:

los cambios deben estar publicados en GitHub.

Si Qwen trabaja en:

Solo-qwen

deben estar disponibles en:

origin/Solo-qwen

Si trabaja en:

qwen-code-*

deben estar disponibles en esa rama remota.

---

## 11. CHANGES_REQUIRED

Mantén:

Antigravity puede emitir:

CHANGES_REQUIRED

Cuando exista, Qwen debe:

- sincronizar el AUDIT más reciente;
- corregir únicamente los hallazgos;
- ejecutar tests;
- publicar los cambios;
- volver a READY_FOR_AUDIT.

---

## 12. APPROVED

Mantén:

APPROVED solo puede emitirlo Antigravity.

No declarar APPROVED si existe:

- CRITICAL abierto;
- HIGH abierto;
- QA FAIL;
- criterio incumplido;
- test obligatorio fallando;
- regresión bloqueante;
- cambio arquitectónico no aprobado.

---

## 13. Pull Requests

Definir el flujo esperado:

qwen-code-*
↓
PR
↓
Solo-qwen

y después, cuando la implementación esté APPROVED:

Solo-qwen
↓
PR
↓
main

Para trabajo documental:

Solo-antigravity
↓
PR
↓
main

---

## 14. DONE

Mantén:

READY_FOR_AUDIT
≠
APPROVED
≠
DONE

DONE solo ocurre después del merge exitoso a main.

---

# RESULTADO ESPERADO

Después de editar AGENTS.md:

1. No debe quedar ninguna referencia operativa a:
   - agent/qwen/<TASK-ID>
   - agent/antigravity/<TASK-ID>

2. Deben aparecer correctamente:
   - main
   - Solo-qwen
   - Solo-antigravity
   - qwen-code-*

3. AGENTS.md no debe contradecir PROJECT_PROTOCOL.md.

4. Mantén AGENTS.md como contrato superior y PROJECT_PROTOCOL.md como protocolo operativo detallado.

5. No implementes código funcional.

6. No cambies otros archivos salvo que sea estrictamente necesario.

---

# VALIDACIÓN FINAL

Antes de terminar:

busca dentro de AGENTS.md todas las ocurrencias de:

agent/qwen/
agent/antigravity/

El resultado esperado es:

0 referencias operativas.

Después verifica que existan referencias correctas a:

Solo-qwen
Solo-antigravity
qwen-code-*
main

Entrega un resumen con:

- secciones modificadas;
- referencias antiguas eliminadas;
- nueva política de ramas;
- cualquier contradicción detectada;
- resultado final.

Estado esperado:

UPDATED
