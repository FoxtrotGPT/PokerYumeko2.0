# TASK-003 — Poker Math Engine (Pot Odds, Outs, Equity, EV, SPR)

Status: BACKLOG

Priority: HIGH

Type: DOMAIN ENGINE

Owner: Qwen Coder

---

# Objective

Desarrollar `pokerMathEngine.mjs` para proveer cálculos matemáticos de poker: Pot Odds, Outs (Clean vs Dirty), Regla del 4 y 2, Simulación de Equity Monte Carlo, Expected Value (EV Call, EV Bet, EV Bluff), Stack-to-Pot Ratio (SPR) y Fold Equity requerida.

---

# Context

La toma de decisiones en Texas Hold'em requiere precisión en cálculos probabilísticos. Este motor atiende los requerimientos del pedagogo y entrenador, funcionando offline con rendimiento optimizado.

---

# Requirements

1. **Pot Odds**: Cálculo de porcentaje de equity requerida en relación al tamaño del bote y del call.
2. **Outs**: Contabilización y distinción entre `cleanOuts` (out limpio) y `dirtyOuts` (outs que pueden mejorar a un rival).
3. **Regla 4 y 2**: Cálculo de aproximación rápida vs cálculo exacto.
4. **Equity Engine**:
   - Enumeración exacta en el Turn (44 cartas restantes).
   - Monte Carlo en Flop y Preflop (250 iteraciones para baja latencia).
5. **Expected Value**: Fórmulas deterministas para EV Call, EV Bet y EV Bluff.
6. **SPR & Fold Equity**: Cálculo de Stack-to-Pot Ratio y Fold Equity necesaria para breakeven en bluffs.

---

# Acceptance Criteria

- [ ] Pot Odds calculado correctamente en porcentaje y ratio (ej. 25% o 3:1).
- [ ] Equity Engine calcula correctamente matchups Heads-Up preflop y posflop.
- [ ] Regla del 4 y 2 produce valores coherentes frente al calculador exacto.
- [ ] EV Call/Bet/Bluff responde de acuerdo con la fórmula matemática documentada.
- [ ] Suite `tests/pokerMathEngine.test.mjs` ejecutada y aprobada.

---

# Constraints

- Depende de `TASK-002` (`pokerEngine.mjs`).
- Debe mantener ejecución síncrona/asíncrona ultrarrápida (<50ms para Monte Carlo 250 iteraciones).

---

# Out of Scope

- Renderizado visual de resultados en componentes UI.
- Generación de texto pedagógico o socrático.

---

# Related Files

- `src/engine/pokerMathEngine.mjs`
- `tests/pokerMathEngine.test.mjs`
- `.agents/docs/architecture/poker-math.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

