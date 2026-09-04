# TASK-015 — End-to-End PWA Offline Capability & Full Security/QA Hardening

Status: BACKLOG

Priority: CRITICAL

Type: PRODUCTION HARDENING & QA

Owner: Qwen Coder

---

# Objective

Realizar el endurecimiento final de producción (*Production Hardening*): configuración de Progressive Web App (PWA, Service Worker, web manifest, caching de assets offline), auditoría completa de seguridad (cumplimiento SEC-01 a SEC-10), optimización de rendimiento en dispositivos móviles y ejecución completa de la suite de pruebas automatizadas y de regresión.

---

# Context

Antes de dar la aplicación por terminada, es necesario garantizar que Mano Rápida sea totalmente instalable en dispositivos móviles como PWA, funcione sin conexión a Internet, cumpla todos los criterios de seguridad y pase la suite completa de QA.

---

# Requirements

1. **Configuración PWA & Service Worker**:
   - Manifest de PWA (`manifest.json`) con íconos, colores de tema y orientación preferida.
   - Cache de estrategias offline para assets estáticos y bundle de React/Vite.
2. **Auditoría de Seguridad (Security Review)**:
   - Verificación de no persistencia de API Keys en `localStorage` (**SEC-02**).
   - Verificación de cabeceras seguras en peticiones a Gemini (`x-goog-api-key`, **SEC-01**).
   - Verificación de sanitización de entradas y límites de payload (**SEC-05**, **SEC-09**).
3. **Suite Completa de Testing & QA**:
   - Ejecución masiva de `node --test tests/*.test.mjs`.
   - Pruebas de regresión y verificación de criterios de aceptación de todas las tareas previas.

---

# Acceptance Criteria

- [ ] La PWA se puede instalar y arranca en modo offline sin conexión a red.
- [ ] La suite completa de pruebas unitarias y de integración se ejecuta y pasa al 100% (0 errores).
- [ ] Audit de seguridad aprueba con 0 hallazgos CRITICAL / HIGH.
- [ ] Renderizado sin scroll PHT verificado en múltiples resoluciones móviles.

---

# Constraints

- Depende de todas las tareas anteriores (`TASK-002` a `TASK-014`).
- Cero tolerancia a hallazgos de seguridad vulnerables en producción.

---

# Out of Scope

- Despliegue automatizado en App Stores nativas (iOS App Store / Google Play Store nativas no PWA).

---

# Related Files

- `vite.config.js`
- `public/manifest.json`
- `tests/*.test.mjs`
- `.agents/docs/security/security-requeriments.md`
- `.agents/docs/testing/test-strategy.md`

---

# Priority

CRITICAL

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

