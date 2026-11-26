# 0002 — Un solo repositorio para todo (monorepo)

**Fecha:** 2026-11-26 · **Estado:** aceptada · **Decidida por:** Aura

## Contexto
El shell, los microfrontends, la API y las apps móviles comparten código (esquemas Zod y componentes visuales) y se construyen juntos.

## Decisión
Un solo repositorio con todas las aplicaciones y los paquetes compartidos, y con las especificaciones y las notas de decisión junto al código.

## Alternativas consideradas
- **Un repositorio por módulo:** el código compartido habría que duplicarlo o publicarlo como paquete, y las versiones se desincronizan entre repositorios.

## Consecuencias
- Un cambio en un esquema compartido se comprueba contra todas las apps en un solo lugar.
- El repositorio crece y necesita una estructura de carpetas clara (ver 0004).
