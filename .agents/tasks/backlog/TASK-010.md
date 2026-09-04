# TASK-010 — Frontend Architecture Setup & Base Design System

Status: BACKLOG

Priority: HIGH

Type: FRONTEND FOUNDATION

Owner: Qwen Coder

---

# Objective

Configurar la estructura base del proyecto Frontend utilizando Vite 5, React 18, Tailwind CSS v4, Lucide React y definir el Design System visual sobrio de mesa de poker especificado en `diseño.md` (variables CSS, paleta de colores, fuentes Fraunces, IBM Plex Mono, Inter y componentes base).

---

# Context

El proyecto requiere un sistema visual uniforme y optimizado para móviles antes de construir las pantallas interactivas de entrenamiento y juego.

---

# Requirements

1. Estructura de componentes React en `src/components/`, `src/views/`, `src/hooks/`.
2. Integración de Tailwind CSS v4 con variables personalizadas:
   - `--bg-felt: #072B22`
   - `--table-felt: #0A4234`
   - `--gold-primary: #C89B3C`
   - `--gold-light: #E4C075`
   - `--cream-light: #F5EFDD`
   - `--red-card: #A3271F`
   - `--ink-card: #1B1712`
3. Fuentes e íconos: `Fraunces`, `IBM Plex Mono`, `Inter`, `lucide-react`.
4. Componentes UI atómicos: `Button`, `CardView`, `Badge`, `Modal`, `Header`.

---

# Acceptance Criteria

- [ ] El servidor de desarrollo de Vite 5 arranca limpiamente (`npm run dev`).
- [ ] Renderizado perfecto de `CardView` en dimensiones estándar (42x60px) y pantallas pequeñas (36x52px).
- [ ] Paleta de colores y tipografías cargadas y aplicadas de acuerdo con `diseño.md`.
- [ ] Pruebas de integración visual o de renderizado básico ejecutadas.

---

# Constraints

- Mobile First.
- No introducir librerías UI pesadas adicionales (mantener cero clutter y máxima velocidad).

---

# Out of Scope

- Lógica compleja del juego de poker (cubierta por los motores de backend local).

---

# Related Files

- `src/App.jsx`
- `src/main.jsx`
- `src/components/common/CardView.jsx`
- `src/components/common/Header.jsx`
- `diseño.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

