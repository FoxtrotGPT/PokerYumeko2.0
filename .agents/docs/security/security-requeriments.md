# Security Requirements

# SEC-01 — Gemini API Header

Las solicitudes directas a Gemini deben utilizar:

x-goog-api-key

No utilizar Authorization para este flujo.

---

# SEC-02 — API Key Storage

apiKey nunca debe almacenarse en localStorage.

saveSettings debe excluir apiKey.

loadData debe eliminar apiKey heredada.

---

# SEC-03 — CORS

Validar Origin.

Permitir únicamente:

PUBLIC_SITE_ORIGIN

y localhost autorizado en desarrollo.

---

# SEC-04 — Gateway Identity

Las funciones protegidas pueden requerir:

X-Casino-Client-Token.

Comparar contra:

AI_GATEWAY_TOKEN.

---

# SEC-05 — Payload Limits

Decision:

64 KB.

Reports:

256 KB.

Responder:

413

ante exceso.

---

# SEC-06 — Rate Limiting

Decision endpoint:

60 requests/min.

Report endpoint:

20 requests/min.

Responder:

429

y Retry-After.

---

# SEC-07 — Card Validation

Ranks válidos:

2
3
4
5
6
7
8
9
10
J
Q
K
A

Suits válidos:

♠
♥
♦
♣

Eliminar duplicados.

---

# SEC-08 — Enum Validation

Validar contra listas permitidas:

VALID_STAGES

VALID_ACTIONS

VALID_PROFILES

---

# SEC-09 — Prompt Injection

actionHistory:

máximo 10 elementos.

Máximo recomendado por item:

100 caracteres.

Sanitizar caracteres peligrosos.

---

# SEC-10 — Secrets

Nunca incluir:

API Keys

tokens

secrets

en:

Git
logs
client bundles
error responses.