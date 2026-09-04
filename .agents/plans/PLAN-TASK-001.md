# PLAN-TASK-001 — Ingeniería Inversa y Plan Maestro de Mano Rápida

Status: PLANNED

---

# Task

TASK-001 — Ingeniería inversa y plan maestro de Mano Rápida

---

# Objective

Establecer la arquitectura integral, mapa de módulos, contratos de dependencias, estrategia de seguridad, testing y descomposición jerárquica en micro-tareas atómicas (TASK-002 a TASK-015) para la construcción guiada de **Mano Rápida — Poker Trainer & AI Coach**.

---

# Current State

- El repositorio cuenta con la estructura gubernamental de agentes (`AGENTS.md`, `PROJECT_PROTOCOL.md`, `arquitectura.md`, `diseño.md`, `.agents/`).
- Las carpetas de código (`src/`) y pruebas (`tests/`) están limpias e inicializadas para el desarrollo.
- `TASK-001` ha sido asignado a Antigravity para elaborar el plan maestro sin implementar lógica prematuramente.

---

# Diagnosis

- Construir una PWA Mobile-First de poker con coach de IA requiere un estricto desacoplamiento entre el **Domain Engine** (matemático/reglas) y los **Services** de IA/persistencia.
- De acuerdo con la arquitectura declarada, la autoridad matemática debe ser 100% determinista y local (Offline First), mientras que la IA (Jumeko Jabami) actuará como coach, rival psicológico y analista narrativo sin intervenir en el cálculo de ganadores u odds.
- La experiencia Mobile-First sigue la filosofía **PHT (Pure Horizontal Table)** para evitar scroll durante la mano activa.

---

# Proposed Solution

Descomponer la construcción en 14 tareas consecutivas y paralelizables distribuidas en 6 fases estratégicas:

### Fase 1: Domain Core Engine
- **TASK-002**: Core Poker Evaluator & 7C5 / Kickers (`pokerEngine.mjs`)
- **TASK-003**: Poker Math Engine (`pokerMathEngine.mjs`: Pot Odds, Outs, Equity, EV, SPR)
- **TASK-004**: Board Texture Engine & Range Engine (`boardTextureEngine.mjs`, `rangeEngine.mjs`)

### Fase 2: Pedagogy & Player Analytics
- **TASK-005**: Level, XP & Skill Profile Engine (`levelEngine.mjs`, `skillProfileEngine.mjs`)
- **TASK-006**: Socratic Pedagogy Engine (`socraticEngine.mjs`)

### Fase 3: Infrastructure & Gateway Security
- **TASK-007**: Storage Service & Secure Persistence (`storageService.mjs`)
- **TASK-008**: Netlify Serverless Proxy Functions & Gateway Security (`jumeko-decision.mts`, `generate-report.mts`)
- **TASK-009**: Client AI Service & Local Fallback Engine (`aiService.mjs`)

### Fase 4: Presentation & Mobile-First PHT Layout
- **TASK-010**: Frontend Architecture Setup (Vite 5, React 18, Tailwind CSS v4, Lucide React)
- **TASK-011**: PHT Mobile-First Table View & Touch Interaction Controls
- **TASK-012**: GTO Range Matrix & Skill Profile Dashboard Components

### Fase 5: Game Modes & AI Simulation
- **TASK-013**: Drill Training Modes (Hand Reading, Kickers, Pot Odds Trainer)
- **TASK-014**: Heads-Up Mode vs Jumeko Jabami AI Opponent

### Fase 6: Production Hardening & Offline PWA
- **TASK-015**: Full System Integration, Offline PWA Hardening & E2E Test Suite

---

# Files Affected

- `.agents/tasks/backlog/TASK-001.md` (Update status to PLANNED)

---

# Files Created

- `.agents/plans/PLAN-TASK-001.md`
- `.agents/audits/AUDIT-TASK-001.md`
- `.agents/tasks/backlog/TASK-002.md`
- `.agents/tasks/backlog/TASK-003.md`
- `.agents/tasks/backlog/TASK-004.md`
- `.agents/tasks/backlog/TASK-005.md`
- `.agents/tasks/backlog/TASK-006.md`
- `.agents/tasks/backlog/TASK-007.md`
- `.agents/tasks/backlog/TASK-008.md`
- `.agents/tasks/backlog/TASK-009.md`
- `.agents/tasks/backlog/TASK-010.md`
- `.agents/tasks/backlog/TASK-011.md`
- `.agents/tasks/backlog/TASK-012.md`
- `.agents/tasks/backlog/TASK-013.md`
- `.agents/tasks/backlog/TASK-014.md`
- `.agents/tasks/backlog/TASK-015.md`

---

# Implementation Steps

1. Crear el documento maestro de planificación `PLAN-TASK-001.md`.
2. Generar las especificaciones atómicas de las tareas de backlog `TASK-002` a `TASK-015` en `.agents/tasks/backlog/`.
3. Establecer el mapa de dependencias bloqueantes y paralelizables para ejecución coordinada por Qwen.
4. Generar el reporte de auditoría `AUDIT-TASK-001.md` con veredicto final **APPROVED**.

---

# Constraints

- **Main es una rama protegida**: Ningún agente modificará `main` directamente.
- **Desacoplamiento Estricto**: `Engine` no debe importar React ni cliente de IA.
- **PHT Compliance**: Vistas táctiles móviles sin scroll vertical durante juego activo (15% Header, 55% Mesa, 30% Panel de control).
- **SEC-02 Compliance**: Nunca almacenar API Keys en `localStorage`.

---

# Risks

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Latencia en llamadas a IA remota durante partida en vivo | Media | Alto | Implementar fallback local inmediato y timeout estricto en proxy serverless. |
| Inconsistencia en la evaluación 7C5 / desempates | Baja | Crítico | Suite extensiva de pruebas unitarias deterministas en `tests/pokerLogic.test.mjs`. |
| Scroll accidental en dispositivos móviles con Viewport reducido | Media | Medio | CSS PHT con unidades de viewport relativas `svh` y desactivación de touch scroll en mesa. |

---

# Security Considerations

- **SEC-01**: Cabecera `x-goog-api-key` para llamadas a Gemini.
- **SEC-02**: Manejo de credenciales exclusivamente en memoria o via variables de entorno Netlify.
- **SEC-03/SEC-04**: CORS restrictivo y verificación de `X-Casino-Client-Token`.
- **SEC-05/SEC-06**: Rate limiting (60 req/min decision, 20 req/min report) y límites de payload (64 KB / 256 KB).
- **SEC-09**: Sanitización de inputs y límite de `actionHistory` (máx 10 items, 100 caracteres por item).

---

# Tests Required

- Pruebas unitarias para motores matemáticos (`Node Test Runner`).
- Pruebas de seguridad de credenciales y sanitización.
- Pruebas de simulación de fallback offline.

---

# Acceptance Criteria Mapping

| Criterio | Implementación |
|---|---|
| AC-01: Verificación de rama | Verificado `agent/antigravity/TASK-001` mediante `git status` |
| AC-02: Lectura de especificaciones | AGENTS, PROJECT_PROTOCOL, arquitectura, diseño, roles, docs y memory leídos |
| AC-03: Plan y Auditoría | Generados `PLAN-TASK-001.md` y `AUDIT-TASK-001.md` |
| AC-04: Descomposición en backlog | Generadas tareas `TASK-002` a `TASK-015` |
| AC-05: Inclusión de detalles | Arquitectura, módulos, dependencias, riesgos, seguridad, testing y paralelización mapeados |

---

# Out of Scope

- Implementación directa de código funcional en React o TypeScript en esta tarea (reservado a Qwen bajo las tareas descompuestas).

---

# Architect Result

APPROVED

