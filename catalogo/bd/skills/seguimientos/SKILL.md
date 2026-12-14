---
name: seguimientos
description: 'Lista lo que hay que mover: cuentas sin contacto hace tiempo y próximos pasos vencidos o de esta semana. Úsala cuando la persona diga "seguimientos", "a quién tengo que escribir" o "qué tengo pendiente con clientes".'
---
# Seguimientos

1. Lee el frontmatter de todas las notas en `cuentas/` que no estén en etapa `ganada`, `perdida` o `en pausa`.
2. Arma tres listas (usa la fecha de hoy):
   - **Vencidos:** `proximo_paso_fecha` antes de hoy.
   - **Esta semana:** `proximo_paso_fecha` entre hoy y los próximos 7 días.
   - **Fríos:** `ultimo_contacto` hace más de 14 días (o el número que la persona haya pedido) y sin próximo paso.
3. Para cada una: `[[Cuenta]]` — etapa — próximo paso — fecha. Ordena por fecha.
4. Si falta `proximo_paso_fecha` o `ultimo_contacto` en alguna cuenta activa, lístala aparte para completarla.
5. Ofrece redactar los correos de seguimiento de los vencidos (para copiar al correo) y actualizar **Seguimientos pendientes** en `Ahora.md`.

No propongas fechas nuevas en los días sin trabajo de la persona.

**Modo estricto** (ver `CLAUDE.md`): en el paso 5 no redactes correos; entrega los puntos de cada seguimiento.
