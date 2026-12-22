# Plan de seguridad — Panel SHEGIÁ
**Fecha:** 2026-10-02 · **Estado:** propuesta (no implementado)

## Problema actual
- `PANEL_KEY` está embebida en el JavaScript público de `panel.html` (cualquiera puede verla con "ver código fuente").
- El "login" del panel es cosmético: los usuarios y contraseñas viven en `localStorage` del navegador.
- Cualquiera con la `PANEL_KEY` puede llamar a `/api/send-welcome`, `/api/leads` y `/api/stats`.

## Propuesta: autenticación real en el servidor
1. **Sesiones con tokens opacos** (nuevo endpoint `POST /api/panel-login`):
   - El Worker valida usuario/clave contra una tabla `users` en KV (hash bcrypt, nunca texto plano).
   - Si es válido, genera un token aleatorio de 48 bytes, lo guarda en KV (`session:<token>` → userId, expira en 12 h) y lo devuelve.
   - El panel guarda el token en `sessionStorage` (no en `localStorage`) y lo envía como header `Authorization: Bearer <token>`.
2. **Proteger todos los endpoints** (`/api/send-welcome`, `/api/leads`, `/api/stats`):
   - Validar el Bearer token contra KV en cada llamada; 401 si falta o expiró.
   - Eliminar `PANEL_KEY` del JS público y del Worker (rotar el secreto).
3. **Gestión de usuarios en el servidor**:
   - Migrar la tabla de miembros del `localStorage` a KV (`user:<id>`).
   - El cambio de contraseña provisional se valida en el servidor.
   - Rate-limit de login: 8 intentos / 15 min por IP (igual que SEC-01 de GuáricoGo).
4. **Roles y permisos**: mantener el modelo actual (admin/operador), pero evaluado en el Worker, no en el cliente.

## Estimación
- Implementación: ~2–3 sesiones de trabajo (Worker + migración del panel).
- Migración: crear los usuarios actuales en KV con claves provisionales nuevas y avisar al equipo.
- Sin cambios para los visitantes del sitio público.

## Decisión requerida de César
- ¿Cuándo lo implementamos? (Recomendado: antes de dar acceso al panel a más operadores.)
