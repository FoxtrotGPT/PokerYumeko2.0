# System Overview

# 1. Flujo principal

UI
↓
Engine
↓
Services
↓
Serverless / External AI

---

# 2. UI

React.

Responsable únicamente de presentación e interacción.

---

# 3. Engine

Incluye:

- pokerEngine;
- pokerMathEngine;
- rangeEngine;
- boardTextureEngine;
- levelEngine;
- skillProfileEngine;
- socraticEngine.

---

# 4. Services

Incluye:

- storageService;
- aiService;
- networking;
- configuration.

---

# 5. IA

Puede utilizar:

- DeepSeek;
- Gemini;
- Netlify proxy;
- fallback local.

---

# 6. Principio de dependencia

Engine nunca debe depender de IA.

IA puede consumir resultados del Engine.

---

# 7. Testing

Cada engine debe poder testearse de forma aislada.