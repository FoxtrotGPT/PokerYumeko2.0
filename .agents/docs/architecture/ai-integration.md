# AI Integration

# Objetivo

Utilizar IA para coaching, comportamiento del oponente y análisis.

---

# Proveedores

DeepSeek

Gemini

---

# Responsabilidades IA

- opponent decision;
- reasoning;
- coaching;
- reports;
- dialogue.

---

# No responsabilidades

La IA no debe:

- evaluar manos;
- calcular ganador;
- reemplazar poker math;
- decidir equity objetiva.

---

# Jumeko Decision

Contrato esperado:

{
  "decision": "fold|call|raise",
  "isBluff": boolean,
  "reasoning": "string"
}

---

# Fallback

Debe existir comportamiento local cuando no exista conexión.

---

# Seguridad

Nunca persistir API Key en localStorage.

Preferir servidor proxy cuando sea posible.