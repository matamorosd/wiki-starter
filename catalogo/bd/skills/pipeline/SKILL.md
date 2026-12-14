---
name: pipeline
description: 'Muestra todas las cuentas activas agrupadas por etapa, con su próximo paso. Úsala cuando la persona diga "pipeline", "cómo va el pipeline" o "en qué etapa está cada cuenta".'
---
# Pipeline

1. Lee el frontmatter y la sección **▶ Próximo paso** de cada nota en `cuentas/`.
2. Muestra una tabla por etapa, en el orden `prospecto → contacto → descubrimiento → propuesta → negociación`, con: cuenta (`[[link]]`), próximo paso, fecha y días desde el último contacto.
3. Debajo, una línea con el conteo por etapa y otra con las ganadas, perdidas y en pausa del último mes (por `updated:`).
4. Señala en una lista corta lo raro: cuentas sin etapa, sin próximo paso, o en la misma etapa hace más de 30 días.
5. Sin montos: el pipeline del wiki es de etapas y pasos, no de dinero.

Si la persona lo pide, ofrece copiar la tabla al bloque **Pipeline** de `Ahora.md`.

**Modo estricto** (ver `CLAUDE.md`): igual, con las cuentas por su nombre en clave.
