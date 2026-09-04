# TASK-002 — Core Poker Evaluator & 7C5 / Kicker Engine

Status: BACKLOG

Priority: CRITICAL

Type: DOMAIN ENGINE

Owner: Qwen Coder

---

# Objective

Implementar el motor determinista de evaluación de manos de Texas Hold'em (`pokerEngine.mjs`) capaz de evaluar combinaciones de 5 cartas (`evaluate5`), seleccionar la mejor combinación de 7 cartas (`getBest5` evaluando C(7,5)=21), resolver desempates vectoriales, determinar la carta kicker decisiva (`getDecisiveKickerCard`) y generar explicaciones textuales del ganador (`explainWinner`).

---

# Context

El motor de evaluación es la base matemática sobre la cual descansa toda la aplicación. Debe ejecutarse localmente de forma puramente determinista, sin ninguna dependencia externa ni integración con modelos de lenguaje (IA).

---

# Requirements

1. Estructura de rangos/categorías de mano (0: Carta Alta a 9: Escalera Real).
2. Soporte completo de la rueda (Wheel: A-2-3-4-5 como Escalera de 5 alta).
3. Mezcla de baraja utilizando algoritmo Fisher-Yates respaldado por `crypto.getRandomValues`.
4. Evaluación determinista de desempates basada en vectores ordenados de valor de cartas.
5. Funciones auxiliares para explicación de desempates por kicker decisivo.
6. Cero dependencias de React, DOM o servicios de IA.

---

# Acceptance Criteria

- [ ] `evaluate5` clasifica correctamente las 10 categorías de manos de poker.
- [ ] `getBest5` evalúa las 21 combinaciones de 7 cartas y selecciona la de mayor rango.
- [ ] Reconoce correctamente la escalera A-2-3-4-5 (Wheel) como menor a 2-3-4-5-6.
- [ ] Resolve desempates idénticos devolviendo empate (Split Pot) o la carta kicker decisiva.
- [ ] La suite de pruebas `tests/pokerLogic.test.mjs` pasa al 100% con Node Test Runner.

---

# Constraints

- No utilizar librerías externas de poker.
- Código Javascript ESM nativo (`.mjs`).

---

# Out of Scope

- Cálculo de probabilidades Monte Carlo o equity (cubierto en TASK-003).
- Interfaz gráfica o componentes React.

---

# Related Files

- `src/engine/pokerEngine.mjs`
- `tests/pokerLogic.test.mjs`
- `.agents/docs/architecture/poker-engine.md`

---

# Priority

CRITICAL

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

