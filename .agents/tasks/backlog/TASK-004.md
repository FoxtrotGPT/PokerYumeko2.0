# TASK-004 — Board Texture & Range Engine

Status: BACKLOG

Priority: HIGH

Type: DOMAIN ENGINE

Owner: Qwen Coder

---

# Objective

Implementar los motores de análisis de la mesa (`boardTextureEngine.mjs`) y de rangos preflop/posflop (`rangeEngine.mjs`) para evaluar la conectividad de la mesa, wetness score, parejas, posibles escaleras/colores, y manipulación de matrices GTO de 13x13 (169 combinaciones).

---

# Context

El reconocimiento de la textura de la mesa y la lectura de rangos contextuales son habilidades clave para el jugador avanzado. Estos motores estructuran la información del board y del rango para alimentar la interfaz de entrenamiento y la evaluación pedagógica.

---

# Requirements

1. **Board Texture**:
   - Clasificación de textura: Monotone, Two-Tone, Rainbow, Paired, Heavy Draw.
   - Cálculo de `wetnessScore` (0-100: mesa seca vs mesa hiper-conectada).
   - Detección de posibles combinaciones completadas en el board.
2. **Range Engine**:
   - Representación de matriz 13x13 preflop (169 combinaciones de parejas, combos suited `s` y offsuited `o`).
   - Normalización de frecuencias y porcentajes de rango.
   - Filtros por posición (UTG, HJ, CO, BTN, SB, BB) y acción preflop (RFI, 3-Bet, Call vs 3-Bet).

---

# Acceptance Criteria

- [ ] `boardTextureEngine` clasifica mesas Rainbow, Monotone, Paired y calcula `wetnessScore` adecuado.
- [ ] `rangeEngine` construye correctamente la matriz 13x13 con 169 tipos de manos y 1326 combinaciones totales.
- [ ] Conversión limpia entre notación de rango (ej: `TT+, AJs+, KQs`) y objeto de rango matricial.
- [ ] Pruebas `tests/boardTextureEngine.test.mjs` y `tests/rangeEngine.test.mjs` aprobadas.

---

# Constraints

- Depende de `TASK-002`.
- Ejecución determinista y local.

---

# Out of Scope

- Renderizado visual en grid de Tailwind CSS (cubierto en TASK-012).

---

# Related Files

- `src/engine/boardTextureEngine.mjs`
- `src/engine/rangeEngine.mjs`
- `tests/boardTextureEngine.test.mjs`
- `tests/rangeEngine.test.mjs`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

