# Mano Rápida — Poker Trainer & AI Coach

Mano Rápida es una aplicación web progresiva orientada al aprendizaje y entrenamiento de Texas Hold'em No-Limit.

El sistema combina:

- entrenamiento de lectura de manos;
- evaluación de kickers;
- Pot Odds;
- Outs;
- Equity;
- Expected Value;
- rangos;
- board texture;
- entrenamiento socrático;
- simulación Heads-Up;
- IA para coaching y comportamiento de oponente.

---

# Filosofía

El motor matemático local es la autoridad para resultados objetivos.

Los modelos de IA se utilizan para:

- coaching;
- narrativa;
- comportamiento;
- análisis;
- explicaciones.

La IA no sustituye al motor matemático.

---

# Stack

Frontend:

- React 18
- Vite 5
- Tailwind CSS 4
- Lucide React

Backend:

- Netlify Functions
- TypeScript

Testing:

- Node Test Runner
- node:assert/strict

Persistencia:

- localStorage seguro para datos no sensibles.

---

# Arquitectura

Consultar:

arquitectura.md

docs/architecture/

---

# Diseño

Consultar:

diseño.md

docs/design/

---

# Seguridad

Consultar:

docs/security/security-requirements.md

---

# Testing

Consultar:

docs/testing/test-strategy.md

---

# Desarrollo multiagente

Este repositorio utiliza:

Antigravity:
planificación y auditoría.

Qwen:
implementación.

Reglas:

AGENTS.md

Proceso:

PROJECT_PROTOCOL.md

---

# Instalación

Instalar dependencias:

npm install

Ejecutar desarrollo:

npm run dev

Ejecutar tests:

node --test tests/*.test.mjs

---

# Git

La rama estable es:

main

Los agentes trabajan en ramas independientes.

Ejemplo:

agent/qwen/TASK-001