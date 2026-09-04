# PHT — Pure Horizontal Table

# Objetivo

Mantener la experiencia principal completamente usable en móvil vertical sin scroll durante juego.

---

# Distribución

Header / Stats:

15%

Table:

55%

Controls:

30%

---

# Cards Row

Las filas de cartas deben utilizar:

display: flex !important;

flex-direction: row !important;

flex-wrap: nowrap !important;

align-items: center !important;

justify-content: center !important;

gap: 6px !important;

width: 100% !important;

---

# Card Sizes

Default:

42px × 60px

Small screens:

36px × 52px

Modal:

36px × 52px

---

# Touch Controls

Objetivo mínimo:

48px.

---

# Responsive

Probar como mínimo:

320px

360px

375px

390px

412px

430px

---

# No permitido

- wrap de cartas;
- scroll vertical durante mano;
- controles inaccesibles;
- texto crítico fuera de viewport.