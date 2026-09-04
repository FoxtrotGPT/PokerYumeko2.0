# TASK-012 — GTO Range Matrix View & Skill Profile Dashboard Components

Status: BACKLOG

Priority: MEDIUM

Type: FRONTEND COMPONENTS

Owner: Qwen Coder

---

# Objective

Desarrollar la vista interactiva de la matriz de rangos GTO de 13x13 (`GtoRangeMatrixView.jsx`) y el tablero de perfil de habilidades (`SkillProfileCard.jsx`) para visualizar porcentajes de combinación, frecuencias de acción y el gráfico de radar/barras de las 8 dimensiones de juego con sus fugas (*leaks*).

---

# Context

El estudiante necesita herramientas de visualización rápida para entender rangos de apertura/3-bet y diagnosticar sus puntos débiles en el perfil de habilidad.

---

# Requirements

1. **`GtoRangeMatrixView`**:
   - Grid interactiva de 13x13 celdas representando las 169 combinaciones (parejas en diagonal, suited arriba, offsuited abajo).
   - Codificación por colores según la acción recomendada (Fold, Call, Raise) o frecuencia.
   - Tooltip o inspección al presionar/hacer hover en una celda.
2. **`SkillProfileCard`**:
   - Visualización de puntuación global y desglose en los 8 ejes de habilidad.
   - Indicador visual prominente de *leaks* detectados (fugas activas).
   - Botón directo para iniciar entrenamiento enfocado en la fuga actual.

---

# Acceptance Criteria

- [ ] Matriz 13x13 renderizada limpiamente en pantalla sin descuadre ni desbordamiento.
- [ ] Selección de celdas resalta adecuadamente el combo y muestra sus combinaciones (4, 6 o 12 combos).
- [ ] `SkillProfileCard` proyecta con fidelidad los 8 ejes calculados por `skillProfileEngine`.
- [ ] Pruebas de renderizado de componentes visuales completadas.

---

# Constraints

- Depende de `TASK-004`, `TASK-005` y `TASK-010`.
- Interacción fluida en dispositivos móviles mediante toques.

---

# Out of Scope

- Edición manual avanzada de matrices complejas (mantener enfoque en consulta y entrenamiento).

---

# Related Files

- `src/components/analytics/GtoRangeMatrixView.jsx`
- `src/components/analytics/SkillProfileCard.jsx`
- `diseño.md`

---

# Priority

MEDIUM

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

