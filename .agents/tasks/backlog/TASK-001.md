# TASK-001 — Ingeniería inversa y plan maestro de Mano Rápida

Status: PLANNED

Priority: CRITICAL

Type: ARCHITECTURE / PRODUCT FOUNDATION

Owner: Antigravity

Implementation Agent: Qwen Coder

---

# 1. Objetivo

Analizar, validar y estructurar la arquitectura completa necesaria para
construir desde cero:

**Mano Rápida — Poker Trainer & AI Coach**

La tarea NO consiste en implementar toda la aplicación inmediatamente.

El objetivo de TASK-001 es convertir la especificación maestra del producto
en:

1. una arquitectura verificable;
2. un mapa de módulos;
3. contratos entre componentes;
4. un plan maestro de implementación;
5. una secuencia de tareas independientes y ejecutables por Qwen;
6. criterios de aceptación;
7. estrategia de pruebas;
8. riesgos arquitectónicos;
9. requisitos de seguridad;
10. dependencias entre tareas.

Antigravity debe actuar como Orchestrator, Principal Systems Architect
y Auditor.

Qwen NO debe comenzar una implementación general del producto hasta que
TASK-001 haya producido un plan maestro aprobado.

---

# 2. Producto

Mano Rápida es una PWA Mobile-First orientada al entrenamiento acelerado
de Texas Hold'em No-Limit.

El sistema debe entrenar:

- lectura de manos;
- reconocimiento de combinaciones;
- desempates por kickers;
- Pot Odds;
- Outs;
- Equity;
- Expected Value;
- rangos;
- board texture;
- toma de decisiones;
- pensamiento probabilístico;
- entrenamiento socrático;
- Heads-Up.

Además incorpora una oponente y coach basada en IA:

**Jumeko Jabami**

La IA puede participar en:

- comportamiento del oponente;
- narrativa;
- provocación;
- coaching;
- análisis;
- feedback;
- informes posteriores a sesión.

La IA NO constituye la autoridad matemática del juego.

---

# 3. Principio arquitectónico fundamental

Debe existir desacoplamiento absoluto entre:

MOTOR MATEMÁTICO

e:

INTELIGENCIA ARTIFICIAL

---

## 3.1 Motor matemático

Debe ejecutarse localmente.

Debe ser determinista siempre que el problema lo permita.

Es responsable de:

- evaluación de manos;
- evaluación 5C;
- evaluación 7C5;
- kickers;
- comparación de manos;
- resolución de ganador;
- resolución de botes;
- outs;
- equity;
- Pot Odds;
- Expected Value;
- SPR;
- Fold Equity;
- reglas de apuesta;
- cálculos pedagógicos.

Los resultados objetivos nunca deben depender de un LLM.

---

## 3.2 Inteligencia Artificial

La IA se utiliza para:

- comportamiento psicológico;
- narrativa;
- diálogo;
- perfiles de rival;
- bluffing estratégico;
- coaching;
- preguntas socráticas;
- explicaciones;
- análisis post-sesión;
- generación de informes.

Puede consumir resultados producidos por el motor matemático.

No puede sustituirlos.

---

# 4. Mobile-First PHT

La aplicación debe utilizar el sistema:

**PHT — Pure Horizontal Table**

Objetivo:

mantener la experiencia principal de juego dentro de una pantalla móvil
vertical sin scroll durante una mano.

Distribución conceptual:

Header / Metrónomo / Stats:

15%

Mesa / Community Cards / Player:

55%

Panel de acciones:

30%

---

## Reglas principales

Las cartas deben permanecer horizontalmente.

No debe producirse wrapping de cartas.

Las acciones táctiles principales deben tener un área mínima aproximada de:

48px.

El diseño debe priorizar:

1. claridad;
2. velocidad;
3. lectura;
4. interacción táctil;
5. mínima distracción.

---

# 5. Offline First

La aplicación debe mantener funcionalidad significativa sin conexión.

Sin acceso a servicios remotos deben continuar funcionando:

- evaluación de manos;
- poker engine;
- cálculos matemáticos;
- entrenamiento básico;
- reglas;
- simulaciones locales;
- comportamiento local fallback cuando sea posible.

La ausencia de un proveedor de IA no debe inutilizar el núcleo de
entrenamiento.

---

# 6. Seguridad de credenciales

Regla obligatoria:

SEC-02.

Una API Key de IA nunca debe persistirse en:

localStorage.

Si el usuario suministra una credencial desde cliente:

debe permanecer únicamente en memoria durante la sesión

o:

utilizarse mediante una arquitectura serverless segura.

Los secretos del servidor deben almacenarse mediante variables de entorno
del proveedor y nunca dentro del repositorio.

---

# 7. Stack objetivo

Antigravity debe validar el stack contra el código y las necesidades
actuales antes de congelarlo mediante ADR.

Stack propuesto:

## Frontend

React 18

react

react-dom

---

## Build

Vite 5

vite

@vitejs/plugin-react

---

## Styling

Tailwind CSS v4

@tailwindcss/vite

tailwindcss

CSS Vanilla para variables y reglas específicas PHT.

---

## Icons

lucide-react

---

## Serverless

Netlify Functions.

Las funciones nuevas deberán seguir las convenciones actuales de Netlify.

Para TypeScript se debe evaluar utilizar:

@netlify/functions

Las funciones se ubicarán normalmente en:

netlify/functions/

Los detalles definitivos deberán documentarse en:

docs/architecture/serverless.md

No asumir automáticamente que configuraciones históricas de Netlify siguen
siendo la opción correcta.

---

## Testing

Node Test Runner.

Comando objetivo:

node --test tests/*.test.mjs

o la variante requerida por la estructura definitiva de tests.

---

## Persistencia

localStorage para información no sensible.

Debe existir tratamiento seguro ante datos corruptos o inexistentes.

Nunca almacenar secretos.

---

# 8. Arquitectura conceptual

```mermaid
graph TD

    UI[Core UI React / Views]

    UI --> Engine[Motor Matemático Local]
    UI --> Storage[Storage Service]
    UI --> AIService[AI Service]

    AIService --> DeepSeek[DeepSeek]
    AIService --> Gemini[Gemini]
    AIService --> Netlify[Netlify Functions]
    AIService --> LocalAI[Local Rule Engine / Offline Fallback]

    Engine --> HandEval[Hand Evaluator]
    Engine --> Best5[7C5 Evaluator]
    Engine --> Equity[Equity Engine]
    Engine --> Kicker[Kicker Resolver]
    Engine --> Draws[Draw / Outs Engine]
    Engine --> Math[Poker Math Engine]