# Serverless Architecture

# Plataforma

Netlify Functions.

---

# Funciones principales

jumeko-decision.mts

Responsable de:

- recibir estado;
- validar input;
- solicitar decisión;
- devolver JSON.

generate-report.mts

Responsable de:

- recibir datos de sesión;
- validar;
- generar reporte estructurado.

---

# Gateway

Las funciones deben aplicar:

- request validation;
- authentication cuando aplique;
- CORS;
- rate limiting;
- payload limits.

---

# Error Handling

Nunca exponer:

- stack traces;
- secrets;
- API Keys;
- prompts internos sensibles.

---

# Respuestas

Utilizar códigos HTTP coherentes.

401:
credencial inválida.

413:
payload excesivo.

429:
rate limit.

5xx:
errores de servicio.