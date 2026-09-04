# TASK-006 — Socratic Pedagogy Engine

Status: BACKLOG

Priority: MEDIUM

Type: PEDAGOGY ENGINE

Owner: Qwen Coder

---

# Objective

Construir `socraticEngine.mjs` para guiar al usuario mediante preguntas socráticas interactivas antes de tomar decisiones críticas en la mesa (analizando Pot Odds, SPR, Blockers, Cambio de textura en la mesa y Rangos percibidos).

---

# Context

El aprendizaje profundo en poker se logra forzando al estudiante a justificar su razonamiento antes de actuar. El motor socrático genera preguntas guiadas y evalúa si la respuesta del usuario coincide con los fundamentos matemáticos de la situación.

---

# Requirements

1. Generación de cuestionarios socráticos basados en el estado actual de la mano:
   - Factor Pot Odds ("¿Qué porcentaje de equity necesitas para pagar?").
   - Factor Texture ("¿Cómo afecta la carta del Turn a los rangos rivales?").
   - Factor SPR ("¿Estás comprometido con el bote según el SPR actual?").
   - Factor Blockers ("¿Tu mano bloquea las combinaciones de nuts del oponente?").
2. Evaluación socrática local determinista (sin necesidad de IA remota).
3. Generación de retroalimentación didáctica inmediata.

---

# Acceptance Criteria

- [ ] `socraticEngine` selecciona la pregunta más relevante según la fase de la mano (Flop/Turn/River).
- [ ] Valida numéricamente las respuestas socráticas dentro de rangos de tolerancia permitidos (ej. ±2% en Pot Odds).
- [ ] Proporciona explicaciones didácticas coherentes tras la respuesta del jugador.
- [ ] Pruebas `tests/socraticEngine.test.mjs` pasadas con éxito.

---

# Constraints

- Depende de `TASK-003` y `TASK-004`.
- Funciona 100% offline.

---

# Out of Scope

- Generación de voces o avatares animados.
- Integración con modelos LLM externos (reservado para coaching avanzado en TASK-008).

---

# Related Files

- `src/engine/socraticEngine.mjs`
- `tests/socraticEngine.test.mjs`
- `.agents/docs/architecture/system-overview.md`

---

# Priority

MEDIUM

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

