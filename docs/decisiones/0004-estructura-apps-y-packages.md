# 0004 — Estructura de carpetas: `apps/` y `packages/`

**Fecha:** 2026-11-26 · **Estado:** aceptada · **Decidida por:** Aura

## Contexto
El proyecto tiene un shell, varios microfrontends, una API y, más adelante, dos apps móviles. Parte del código (esquemas, componentes visuales) lo usan varias de ellas.

## Decisión
- `apps/`: cada aplicación por separado y al mismo nivel (shell, cada microfrontend, la API y las apps móviles).
- `packages/`: el código compartido entre aplicaciones.
- Regla: las aplicaciones usan los paquetes y los paquetes nunca importan de una aplicación.

Elegí esta estructura porque en `apps/` puedo separar cada microfrontend y la API para construirlos de forma independiente.

## Alternativas consideradas
- **`frontend/` y `backend/`:** no deja un lugar natural para el código compartido, y `frontend/` terminaría con varias aplicaciones adentro.

## Consecuencias
- Los módulos nuevos se agregan como carpetas nuevas en `apps/`, sin mover nada.
- Las aplicaciones se crean solo cuando les llega su turno, no por adelantado.
