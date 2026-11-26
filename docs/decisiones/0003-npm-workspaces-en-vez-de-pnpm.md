# 0003 — npm workspaces en vez de pnpm

**Fecha:** 2026-11-26 · **Estado:** aceptada · **Decidida por:** Aura

## Contexto
Un monorepo necesita un gestor de paquetes con workspaces. Versiones verificadas el 26 de noviembre de 2026: Node 22.23.1 y npm 10.9.8.

## Decisión
Usar npm workspaces. Ya uso npm y no quiero sumar una herramienta nueva en la primera semana del proyecto.

## Alternativas consideradas
- **pnpm:** instala más rápido, ocupa menos disco y es más estricto con las dependencias (un paquete no puede usar una librería que no declaró). Cuesta un paso extra de instalación y aprender diferencias pequeñas.

## Consecuencias
- Costo de aprendizaje cero, así que el tiempo se dedica al proyecto.
- Renuncio a la velocidad y la rigurosidad de pnpm. Si las instalaciones se vuelven lentas o aparecen problemas por dependencias no declaradas, esta decisión se revisa.
