# Poker Engine

# Responsabilidad

Resolver reglas deterministas del juego.

---

# Categorías

0 — Carta Alta

1 — Pareja

2 — Doble Pareja

3 — Trío

4 — Escalera

5 — Color

6 — Full House

7 — Póker

8 — Escalera de Color

9 — Escalera Real

---

# Deck

El barajado debe utilizar Fisher-Yates.

Preferir crypto.getRandomValues para aleatoriedad local.

---

# evaluate5

Debe detectar:

- High Card;
- Pair;
- Two Pair;
- Trips;
- Straight;
- Flush;
- Full House;
- Four of a Kind;
- Straight Flush;
- Royal Flush.

Debe soportar:

A-2-3-4-5.

---

# getBest5

Debe evaluar:

C(7,5) = 21

combinaciones posibles.

Seleccionar determinísticamente la mejor.

---

# Tiebreak

Los resultados deben incluir vector de desempate.

---

# Kickers

Funciones esperadas:

getDecisiveKickerCard()

explainWinner()

---

# Regla

La IA nunca decide cuál mano gana.