# TASK-014 — Heads-Up Simulation Mode vs Jumeko Jabami AI

Status: BACKLOG

Priority: HIGH

Type: GAME MODES & AI INTEGRATION

Owner: Qwen Coder

---

# Objective

Construir el modo de simulación de partida completa **Heads-Up No-Limit Hold'em** enfrentando al jugador contra la IA rival **Jumeko Jabami**, integrando el bucle de juego completo (Preflop, Flop, Turn, River, Showdown), narrativa interactiva, provocaciones, análisis socrático de manos y reporte posterior a la sesión.

---

# Context

El modo Heads-Up reúne todos los sistemas de la aplicación: el motor matemático calcula el estado de la mano, la IA toma decisiones psicológicas y de provocación, y el sistema pedagógico evalúa el desempeño global del jugador.

---

# Requirements

1. **Bucle de Juego Heads-Up**:
   - Reparto de cartas, ciegas (SB/BB), turnos de apuesta, gestión de bote y resolución determinista de ganador en Showdown.
2. **Integración con Jumeko Jabami**:
   - Envío del estado comprimido a `aiService` / Netlify Function.
   - Procesamiento de la acción (Fold, Call, Raise), tamaño de apuesta y mensaje/diálogo narrativo.
   - Activación automática del motor local de respaldo si la conexión falla.
3. **Showdown & Feedback**:
   - Explicación clara de por qué ganó o perdió el jugador (`explainWinner`).
   - Revelado de cartas o faroles de la rival según la acción final.
4. **Reporte de Sesión**:
   - Al finalizar la partida/sesión, generación de reporte cualitativo a través de `generate-report.mts` analizando aciertos y errores cometidos.

---

# Acceptance Criteria

- [ ] Simulación fluida de manos de poker Heads-Up desde las ciegas hasta la resolución del bote.
- [ ] La IA de Jumeko responde con decisiones coherentes y diálogos en tiempo real.
- [ ] El juego continúa de forma ininterrumpida si se desconecta la red (cambiando a fallback local).
- [ ] El reporte de sesión se genera adecuadamente al concluir la ronda de manos.

---

# Constraints

- Depende de `TASK-002`, `TASK-003`, `TASK-008`, `TASK-009`, `TASK-011` y `TASK-013`.
- Cumplimiento de tiempos de respuesta (<2 segundos para acción de IA).

---

# Out of Scope

- Mesas multijugador (Multi-way pot) con más de 2 jugadores (el producto está enfocado exclusivamente en entrenamiento 1v1 / Heads-Up).

---

# Related Files

- `src/views/HeadsUpGameView.jsx`
- `src/hooks/useHeadsUpGame.js`
- `ROADMAP.md` (Fase 5 y 7)

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

