# Arquitectura — Mano Rápida

# 1. Objetivo

Mano Rápida es una PWA Mobile-First para aprendizaje y entrenamiento de Texas Hold'em No-Limit.

La arquitectura prioriza:

- determinismo matemático;
- baja latencia;
- separación de responsabilidades;
- funcionamiento offline;
- seguridad;
- extensibilidad.

---

# 2. Principio fundamental

El motor matemático y la IA están desacoplados.

## Motor matemático

Responsable de:

- evaluación de manos;
- combinaciones;
- kickers;
- equity;
- outs;
- pot odds;
- EV;
- resolución de botes.

Debe ser:

- local;
- determinista;
- testeable;
- independiente del LLM.

## Inteligencia Artificial

Responsable de:

- comportamiento del oponente;
- coaching;
- análisis;
- explicación;
- narrativa.

La IA no debe determinar resultados matemáticos objetivos.

---

# 3. Capas

## Presentation

React UI.

Responsable de:

- vistas;
- componentes;
- controles;
- visualización;
- interacción.

## Domain Engine

Motores de poker.

Responsable de:

- reglas;
- matemática;
- estados;
- cálculos.

## Services

Responsable de:

- persistencia;
- IA;
- networking;
- integración.

## Serverless

Responsable de:

- proxy AI;
- protección de secrets;
- validación;
- rate limiting.

---

# 4. Dependencias

UI puede depender de:

- Engine
- Services

Engine no debe depender de:

- React
- IA
- UI

AI Service puede depender de:

- API externa
- Netlify Functions
- fallback local

---

# 5. Stack

Frontend:

React 18
Vite 5
Tailwind CSS 4
Lucide React

Backend:

Netlify Functions
TypeScript

Testing:

Node Test Runner

---

# 6. Offline First

El funcionamiento básico debe mantenerse sin conexión.

Sin IA remota deben seguir disponibles:

- reglas;
- evaluación;
- entrenamiento básico;
- simulación local;
- cálculos.

---

# 7. Seguridad

Las credenciales nunca deben persistirse en localStorage.

Preferir proxy serverless para servicios remotos cuando corresponda.

---

# 8. Cambios arquitectónicos

Todo cambio importante debe documentarse mediante ADR.