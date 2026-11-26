# Fix: mensaje de error de email (issue #1)

**Fecha:** 2026-11-26

## Qué se hizo
- Leído el issue #1: el mensaje de error al introducir un email inválido no indicaba el formato esperado.
- Localizado en `booking_system_frontend/src/components/user/UserIdentification.tsx`, línea 30.
- Cambiado `'Please enter a valid email address'` → `'Please enter a valid email address (e.g. user@domain.com)'`.
- Issue cerrado como completado.

## Archivos modificados
- `booking_system_frontend/src/components/user/UserIdentification.tsx` (1 línea)
