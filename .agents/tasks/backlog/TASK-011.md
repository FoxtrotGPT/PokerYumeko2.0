# TASK-011 — PHT Mobile-First Game Screen Layout & Touch Controls

Status: BACKLOG

Priority: HIGH

Type: FRONTEND UI / LAYOUT

Owner: Qwen Coder

---

# Objective

Construir la pantalla principal de juego respetando estrictamente el sistema **PHT (Pure Horizontal Table)**: distribución vertical sin scroll en pantalla móvil (15% Header/Stats, 55% Mesa, 30% Panel de acciones), filas de cartas sin wrapping horizontal y botones táctiles con un área mínima de 48px.

---

# Context

La usabilidad móvil durante una mano rápida exige eliminar cualquier distracción o necesidad de scroll vertical. El usuario debe poder operar la partida con una sola mano con controles claros y accesibles.

---

# Requirements

1. **Estructura PHT**:
   - Layout contenedor con `height: 100svh` y `overflow: hidden`.
   - Distribución proporcional (15% Header, 55% Felt Table, 30% Control Bar).
2. **Cards Row**:
   - `display: flex !important`, `flex-direction: row !important`, `flex-wrap: nowrap !important`, `justify-content: center !important`.
   - Garantizar que las cartas de la comunidad (Flop, Turn, River) y las cartas del jugador se mantengan horizontales sin salto de línea.
3. **Controles Táctiles**:
   - Botones de acción principal (Fold, Call, Raise, All-In, Next Hand) con un área de contacto mínima de 48px de alto.
   - Deslizador de apuestas (Bet Slider) optimizado para gestos táctiles.
4. Adaptabilidad comprobada en viewports móviles: 320px, 360px, 375px, 390px, 412px, 430px.

---

# Acceptance Criteria

- [ ] Cero scroll vertical durante el juego activo en todas las resoluciones móviles objetivo.
- [ ] Cartas comunitarias y de jugador visibles horizontalmente en una sola fila sin envolver.
- [ ] Todos los botones de acción cumplen con el estándar táctil de mínimo 48px.
- [ ] Verificación táctil y responsive pasada con éxito.

---

# Constraints

- Depende de `TASK-010`.
- Respetar las reglas de `docs/design/pht-layout.md`.

---

# Out of Scope

- Paneles secundarios o modales extensos de estadísticas (cubiertos en TASK-012).

---

# Related Files

- `src/components/game/TableLayout.jsx`
- `src/components/game/ActionPanel.jsx`
- `src/components/game/CommunityCards.jsx`
- `docs/design/pht-layout.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

