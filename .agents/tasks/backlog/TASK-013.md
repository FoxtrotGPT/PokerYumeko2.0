# TASK-013 — Drill Training Modes Integration

Status: BACKLOG

Priority: HIGH

Type: GAME MODES & LOGIC INTEGRATION

Owner: Qwen Coder

---

# Objective

Integrar los modos de entrenamiento rápido (*Drills*): Entrenamiento de Lectura de Manos (*Hand Reader*), Batalla de Kickers (*Kicker Battle*), Entrenador de Pot Odds & EV, y Cuestionario Socrático interactivo, conectando los motores de dominio con la interfaz de usuario.

---

# Context

Los *Drills* son la funcionalidad nuclear de aprendizaje acelerado en Mano Rápida. Permiten al estudiante realizar decenas de repeticiones por minuto sobre conceptos específicos antes de jugar partidas completas.

---

# Requirements

1. **Modo Lectura de Manos**: Presenta dos o más cartas/manos y exige identificar rápidamente cuál es la mejor jugada o si hay empate.
2. **Modo Batalla de Kickers**: Ejercicios enfocados exclusivamente en desempates de Pareja, Doble Pareja y Trío mediante la carta kicker decisiva.
3. **Modo Pot Odds & Outs**: Generación de escenarios hipotéticos donde el estudiante debe calcular si un Pagar (*Call*) es matemáticamente rentable.
4. **Modo Entrenador Socrático**: Integración de las pausas guiadas de `socraticEngine` antes de actuar en situaciones complejas.
5. Retroalimentación visual inmediata (Correcto/Incorrecto), temporizador opcional (*ShotClock*) y actualización automática de XP/Nivel.

---

# Acceptance Criteria

- [ ] Los 4 modos de entrenamiento son ejecutables desde la interfaz principal de selección de modo.
- [ ] La puntuación, racha (streak) y XP se otorgan correctamente al finalizar cada repetición.
- [ ] La interfaz responde al instante (<100ms) sin bloqueos ni recargas de página.
- [ ] Pruebas funcionales de los modos de entrenamiento pasadas exitosamente.

---

# Constraints

- Depende de `TASK-002`, `TASK-003`, `TASK-005`, `TASK-006` y `TASK-011`.
- Funciona 100% Offline.

---

# Out of Scope

- Simulación de oponente completo Heads-Up con IA (asignada a TASK-014).

---

# Related Files

- `src/views/DrillModeView.jsx`
- `src/hooks/useDrillGame.js`
- `ROADMAP.md` (Fase 2 y 4)

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

