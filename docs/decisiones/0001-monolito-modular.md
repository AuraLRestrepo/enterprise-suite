# 0001 — Monolito modular para la API

**Fecha:** 2026-11-26 · **Estado:** aceptada · **Decidida por:** Aura

## Contexto
Cinco módulos de negocio (pagos, mesa de ayuda, RR. HH., CRM y facturación) comparten un mismo núcleo: autenticación, roles y registro de auditoría. Una sola desarrolladora, unas 15 horas semanales.

## Decisión
Una sola API en Node.js, TypeScript y Express, con un módulo por dominio y límites claros entre ellos. PostgreSQL con un esquema por módulo.

## Alternativas consideradas
- **Microservicios (un servicio por módulo):** más infraestructura, más despliegues y fallos de red, sin beneficio real a este tamaño para una sola persona.

## Consecuencias
- Un solo despliegue, configuración local sencilla y transacciones compartidas.
- Los módulos no deben leer directamente las tablas de otros; se comunican mediante interfaces claras.
- Si un módulo necesita escalar por separado, se puede extraer después. Es una decisión futura, solo si hace falta.
