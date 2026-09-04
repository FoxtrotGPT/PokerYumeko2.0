# TASK-007 — Storage Service & Secure State Persistence

Status: BACKLOG

Priority: HIGH

Type: SERVICES & SECURITY

Owner: Qwen Coder

---

# Objective

Implementar `storageService.mjs` para gestionar la persistencia local de datos no sensibles (progreso, perfil de habilidades, estadísticas, configuración de audio/UI) garantizando el cumplimiento estricto de la regla de seguridad **SEC-02** (exclusión absoluta de API Keys de `localStorage`).

---

# Context

El almacenamiento del usuario en navegador debe ser resiliente frente a datos corruptos o versiones antiguas del esquema, previniendo fallos inesperados y protegiendo credenciales.

---

# Requirements

1. Encapsulación de lectura/escritura en `localStorage` con fallback seguro en memoria si `localStorage` está bloqueado o deshabilitado.
2. Validación de esquemas y migración segura ante esquemas deserializados dañados o incompletos.
3. **SEC-02 Enforcement**:
   - `saveSettings` debe filtrar y descartar explícitamente cualquier campo `apiKey`.
   - `loadData` debe depurar y purgar claves `apiKey` heredadas que pudieran existir por versiones previas.
4. Exportación e importación de estado de entrenamiento (Backup & Restore).

---

# Acceptance Criteria

- [ ] `storageService.saveData` persiste el estado del usuario correctamente.
- [ ] Intento de guardar objeto con `apiKey` en `storageService` elimina automáticamente dicha propiedad antes de escribir en `localStorage`.
- [ ] Carga de datos con JSON corrupto inicializa el estado por defecto sin lanzar excepción fatal.
- [ ] Suite de seguridad `tests/aiSecurity.test.mjs` valida el aislamiento de credenciales.

---

# Constraints

- Cumplimiento de regla de seguridad `SEC-02`.
- Cero dependencias de servidor.

---

# Out of Scope

- Sincronización con bases de datos remotas en la nube.

---

# Related Files

- `src/services/storageService.mjs`
- `tests/aiSecurity.test.mjs`
- `.agents/docs/security/security-requeriments.md`

---

# Priority

HIGH

---

# Requested By

Antigravity (TASK-001 Master Plan)

---

# Created

2026-09-03

