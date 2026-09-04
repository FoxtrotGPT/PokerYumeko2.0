# Test Strategy

# Runner

Node Test Runner.

---

# Comando principal

node --test tests/*.test.mjs

---

# Suites obligatorias

## pokerLogic.test.mjs

Validar:

- 7C5;
- Wheel;
- kicker;
- split pot;
- Coach sin revelar cartas ocultas.

---

## boardTextureEngine.test.mjs

Validar:

- Monotone;
- TwoTone;
- Rainbow;
- Pairs;
- Straights;
- wetnessScore.

---

## levelEngine.test.mjs

Validar:

- niveles 0-10;
- XP;
- multiplicadores;
- streak.

---

## pokerMathEngine.test.mjs

Validar:

- Pot Odds;
- Rule 4/2;
- EV Call;
- EV Bet;
- EV Bluff;
- SPR;
- Implied Odds.

---

## rangeEngine.test.mjs

Validar:

- matriz 13x13;
- 169 combos;
- normalización;
- posiciones;
- acciones;
- duplicados.

---

## skillProfileEngine.test.mjs

Validar:

- 8 ejes;
- actualización;
- leak;
- misiones.

---

## socraticEngine.test.mjs

Validar:

- SPR;
- Blockers;
- Pot Odds;
- Texture Change;
- feedback.

---

## aiSecurity.test.mjs

Validar:

- x-goog-api-key;
- scrubbing de apiKey;
- localStorage seguro.

---

# Regression

Todo bug corregido debería producir test de regresión cuando sea razonable.

---

# QA

QA debe comprobar también criterios de aceptación definidos en TASK y PLAN.