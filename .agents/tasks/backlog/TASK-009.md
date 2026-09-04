# TASK-009 — Client AI Service & Local Fallback Engine

Status: BACKLOG

Priority: HIGH

Type: SERVICES & OFFLINE ENGINE

Owner: Qwen Coder

---

# Objective

Construir `aiService.mjs` como cliente desacoplado en el frontend para interactuar con la IA de oponente y coach (Jumeko Jabami) a través del Gateway Serverless o llamada directa autorizada en memoria, incorporando un motor local de respaldo (*Local Heuristic Fallback Engine*) cuando no haya conexión a Internet.

---

# Context

Mano Rápida sigue el principio **Offline First**. Si el usuario pierde conexión a Internet o el proveedor de IA falla, la simulación de juego y la oponente virtual deben continuar operando mediante reglas heurísticas locales.

---

# Requirements

1. Cliente `aiService` con soporte para solicitudes de decisión de oponente y generación de coaching.
2. Manejo de credenciales suministradas temporalmente en sesión sin tocar `localStorage`.
3. **Local Fallback Engine**:
   - Algoritmo heurístico basado en fuerza de mano, bote y agresividad para simular acciones de rival en caso de fallo de red (Timeout > 3s o HTTP error).
   - Generación de mensajes sintéticos predeterminados de la personalidad de Jumeko.
4. Desacoplamiento total: la respuesta de la IA (sea remota o local) se entrega en formato unificado a la UI.

---

# Acceptance Criteria

- [ ] `aiService.getOpponentDecision` devuelve decisión coherente con o sin conexión a Internet.
- [ ] Ante simulación de falla de red, entra en funcionamiento el Fallback Heurístico Local en <100ms.
- [ ] Ninguna clave de API recibida por `aiService` se persiste en disco o `localStorage`.
- [ ] Pruebas de integración del cliente de IA pasando sin errores.

---

# Constraints

- Depende de `TASK-007` y `TASK-008`.
- Respeta aislamiento de autoridad: la IA no determina el ganador de la mano.

---

# Out of Scope

- Entrenamiento de modelos de IA locales.

---

# Related Files

- `src/services/aiService.mjs`
- `tests/aiSecurity.test.mjs`
- `.agents/docs/architecture/ai-integration.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

