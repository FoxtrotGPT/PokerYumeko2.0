# Diseño — Mano Rápida

# 1. Principio visual

Mano Rápida utiliza una estética de mesa de poker sobria, funcional y enfocada en entrenamiento.

Prioridades:

1. legibilidad;
2. velocidad;
3. interacción táctil;
4. ausencia de clutter;
5. jerarquía visual clara.

---

# 2. Mobile First

La pantalla principal de juego debe diseñarse primero para móvil vertical.

Durante una mano activa se debe evitar scroll vertical.

---

# 3. PHT — Pure Horizontal Table

Distribución aproximada:

Header / Stats:
15%

Mesa:
55%

Controles:
30%

---

# 4. Cartas

Las filas de cartas nunca deben hacer wrap.

Cartas normales:

42 × 60 px.

Pantallas menores a 380 px:

36 × 52 px.

Modal:

36 × 52 px.

---

# 5. Colores

--bg-felt: #072B22

--table-felt: #0A4234

--gold-primary: #C89B3C

--gold-light: #E4C075

--cream-light: #F5EFDD

--red-card: #A3271F

--ink-card: #1B1712

---

# 6. Tipografía

Display:

Fraunces

Mono:

IBM Plex Mono

Sans:

Inter

---

# 7. Componentes principales

Header

CardView

ShotClock

SkillProfileCard

ModeSelector

GtoRangeMatrixView

---

# 8. Interacción

Controles táctiles importantes:

mínimo recomendado de 48px.

---

# 9. Consistencia

Los agentes no deben introducir un nuevo Design System sin autorización.

Toda modificación visual importante debe respetar:

docs/design/pht-layout.md