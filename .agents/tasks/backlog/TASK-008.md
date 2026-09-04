# TASK-008 — Netlify Serverless Proxy Functions & Gateway Security

Status: BACKLOG

Priority: HIGH

Type: SERVERLESS & BACKEND SECURITY

Owner: Qwen Coder

---

# Objective

Desarrollar las funciones serverless en Netlify (`netlify/functions/jumeko-decision.mts` y `generate-report.mts`) para servir como proxy seguro hacia las APIs de IA (Gemini / DeepSeek), aplicando validación de esquema, limites de payload, rate limiting, cabeceras seguras (`x-goog-api-key`) y aislamiento de secretos.

---

# Context

Para evitar exponer las claves de API en el paquete del cliente web, la comunicación con servicios remotos de IA debe realizarse a través de funciones serverless en Netlify. Estas funciones actúan como Gateway con defensas de seguridad integradas.

---

# Requirements

1. **`jumeko-decision.mts`**:
   - Recibe el estado resumido de la mano (sin exponer la solución si el cliente no debe conocerla).
   - Valida el payload de entrada (máx 64 KB, responde HTTP 413 si excede).
   - Aplica rate limit (60 req/min, responde HTTP 429).
   - Retorna JSON estricto: `{ "decision": "fold|call|raise", "isBluff": boolean, "reasoning": "string" }`.
2. **`generate-report.mts`**:
   - Procesa estadísticas de sesión finalizada.
   - Máximo payload 256 KB, rate limit (20 req/min).
   - Genera análisis cualitativo y narrativo de la sesión.
3. **Seguridad Gateway**:
   - Cabecera `x-goog-api-key` para llamadas a Gemini (**SEC-01**).
   - Verificación opcional de token de cliente `X-Casino-Client-Token` (**SEC-04**).
   - Sanitización de `actionHistory` para prevenir Prompt Injection (**SEC-09**).

---

# Acceptance Criteria

- [ ] Las funciones compilan correctamente en TypeScript para Netlify Functions.
- [ ] Rechazan solicitudes que superen los límites de tamaño (413 Payload Too Large).
- [ ] No exponen stack traces ni credenciales internas en caso de error HTTP 500.
- [ ] Retornan estructura JSON válida analizable por el cliente.

---

# Constraints

- Usar TypeScript y convención `@netlify/functions`.
- No guardar credenciales en el código fuente.

---

# Out of Scope

- Lógica del juego o evaluación de manos en el servidor.

---

# Related Files

- `netlify/functions/jumeko-decision.mts`
- `netlify/functions/generate-report.mts`
- `.agents/docs/architecture/serverless.md`
- `.agents/docs/security/security-requeriments.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

