# Enterprise Suite

[English](README.md) | **Español**

Un proyecto de portafolio: una suite de software empresarial construida con microfrontends (Angular y React) sobre una API modular en Node.js. Se construye paso a paso, con especificaciones, notas de decisión y commits pequeños, para que el proceso se vea tanto como el resultado.

> **Estado: en construcción.** Empezó el 24 de noviembre de 2026. Todavía no hay nada terminado; mira la tabla de módulos más abajo para ver el estado real.

## Qué es

Cinco módulos de negocio que comparten un mismo núcleo (autenticación, roles y registro de auditoría):

- **Pagos:** crear, aprobar y rechazar transferencias, con aprobación en varios niveles según el monto y límites diarios.
- **Mesa de ayuda:** tickets, asignación, portal del cliente y consola de agentes, con tiempos de respuesta (SLA) que dependen de la prioridad.
- **Recursos humanos:** empleados, solicitudes de vacaciones y onboarding, con reglas de saldo y aprobación del jefe.
- **CRM:** clientes, pipeline, actividades y reportes, donde un negocio solo pasa a estados permitidos.
- **Facturación e inventario:** productos, movimientos de stock y facturas. El stock nunca queda negativo y la numeración de facturas es consecutiva.

Dos apps móviles (extras, se construyen al final, un flujo cada una): una app en Ionic para el flujo de RR. HH. y otra en React Native para el flujo de Pagos. Ambas son clientes independientes de la misma API.

## Arquitectura

- Un **shell en Angular** (Native Federation) carga cada módulo como microfrontend. Los módulos en React se integran mediante Web Components.
- Una sola **API de monolito modular** (Node.js, TypeScript, Express) con límites claros entre módulos.
- **PostgreSQL**, con un esquema por módulo.
- Diseñado para ser multiempresa y para conectarse más adelante con proveedores contables externos (interfaz de adaptador y `tenant_id` en cada tabla). No se implementa ninguna integración real.

## Stack

| Pieza | Tecnología |
|---|---|
| Shell y algunos módulos | Angular |
| Otros módulos | React (Vite) |
| API | Node.js, TypeScript, Express |
| Base de datos | PostgreSQL |
| Validación | Zod (esquemas compartidos) |
| Pruebas | Vitest |
| Infraestructura | Docker Compose, GitHub Actions |
| Monorepo | npm workspaces |
| Móvil (después) | Ionic, React Native |

## Cómo se construye

Cada funcionalidad empieza con una especificación escrita en `specs/` (entradas, salidas, casos límite y criterios de aceptación). Las decisiones importantes se registran en `docs/decisiones/`. Todo el código se escribe a mano; las herramientas de IA solo se usan para revisar especificaciones y explicar conceptos, nunca para escribir la implementación.

## Estructura del repositorio

- `apps/`: shell, microfrontends, API y apps móviles
- `packages/`: esquemas y componentes visuales compartidos
- `specs/`: una especificación por funcionalidad
- `docs/decisiones/`: notas cortas de decisiones de arquitectura

## Hoja de ruta

La primera meta es una versión mínima presentable: el núcleo de la API (inicio de sesión, roles y auditoría), el shell con la federación y el módulo de Pagos con pruebas. Todo lo demás se construye después, un módulo a la vez.

| Módulo | Estado |
|---|---|
| Preparación (repositorio, especificaciones, base de datos) | En curso |
| Núcleo de la API | Sin empezar |
| Shell y federación | Sin empezar |
| Pagos | Sin empezar |
| Mesa de ayuda | Sin empezar |
| Recursos humanos | Sin empezar |
| CRM | Sin empezar |
| Facturación e inventario | Sin empezar |
| Apps móviles | Sin empezar |

## Fuera del alcance

Pasarelas de pago reales, conexiones reales con sistemas externos, facturación electrónica con validez legal y una interfaz para gestionar varias empresas. El proyecto no se despliega públicamente; el avance se muestra con videos cortos de demostración con datos de ejemplo inventados.

## Licencia

Ver [LICENSE](LICENSE).
