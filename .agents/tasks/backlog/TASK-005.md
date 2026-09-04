# TASK-005 — Level Engine, XP & Skill Profile Engine

Status: BACKLOG

Priority: MEDIUM

Type: PEDAGOGY / ANALYTICS ENGINE

Owner: Qwen Coder

---

# Objective

Desarrollar los motores de gamificación y perfil de habilidades del jugador (`levelEngine.mjs` y `skillProfileEngine.mjs`) para gestionar la progresión de niveles (0-10), racha de aciertos (streaks), asignación de XP, multiplicadores y evaluación de 8 ejes de habilidad con detección de fugas (leaks).

---

# Context

Mano Rápida entrena al usuario mediante retroalimentación constante. El motor de habilidades mide el progreso en 8 dimensiones clave (Lectura de Manos, Kickers, Pot Odds, Equity, EV, SPR, Manejo de Rangos, Resistencia al Bluff).

---

# Requirements

1. **Level & XP Engine**:
   - Cálculo de nivel (0 a 10) según XP acumulada.
   - Sistema de racha (streak) y multiplicadores de experiencia por respuestas correctas consecutivas.
2. **Skill Profile Engine**:
   - Mantenimiento de puntuación (0-100) en 8 ejes de habilidad.
   - Algoritmo de detección automática de fugas principales (*leaks*).
   - Generación de misiones y recomendaciones de entrenamiento basadas en la fuga más acusada.

---

# Acceptance Criteria

- [ ] `levelEngine` otorga XP acorde a la dificultad del ejercicio y calcula subidas de nivel correctamente.
- [ ] `skillProfileEngine` actualiza los 8 ejes de habilidad tras cada ejercicio sin distorsionar el historial.
- [ ] Detección precisa de leaks cuando un eje cae por debajo del umbral mínimo tolerable.
- [ ] Pruebas `tests/levelEngine.test.mjs` y `tests/skillProfileEngine.test.mjs` pasadas al 100%.

---

# Constraints

- Depende de `TASK-003`.
- Debe permitir serialización y deserialización JSON sin pérdida de estado.

---

# Out of Scope

- Persistencia en `localStorage` (asignada a TASK-007).
- Interfaz gráfica del panel de perfil (asignada a TASK-012).

---

# Related Files

- `src/engine/levelEngine.mjs`
- `src/engine/skillProfileEngine.mjs`
- `tests/levelEngine.test.mjs`
- `tests/skillProfileEngine.test.mjs`

---

# Priority

MEDIUM

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

