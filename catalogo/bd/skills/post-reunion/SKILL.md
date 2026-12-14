---
name: post-reunion
description: 'Después de una reunión: convierte apuntes o transcripción pegados en la nota de la reunión, actualiza la cuenta y redacta el seguimiento. Úsala cuando la persona diga "post-reunión", "anota la reunión con X" o pegue apuntes de una reunión.'
---
# Post-reunión

1. Si no se pegaron apuntes, pídelos (sirven desordenados, una transcripción o un audio ya transcrito). Pregunta con qué cuenta fue si no es obvio.
2. **Limpia primero:** quita montos, precios, condiciones, correos, teléfonos y cualquier dato de la regla de datos sensibles. Si quitaste algo, dilo al final.
3. **Nota de la reunión:** si ya existe la de hoy para esa cuenta en `meetings/`, complétala; si no, créala desde `templates/reunion-cliente.md` como `meetings/AAAA-MM-DD <Empresa> — <tema>.md`. Llena aprendizajes, objeciones, acuerdos y próximos pasos (quién, qué, cuándo).
4. **Actualiza la cuenta** en `cuentas/`:
   - Una línea arriba del historial enlazando la reunión.
   - `ultimo_contacto:` = fecha de la reunión; `etapa:` si cambió (confírmalo conmigo); `proximo_paso_fecha:` y la sección **▶ Próximo paso**.
   - Personas nuevas (nombre y rol) y lo nuevo en **Lo que sabemos**.
   - Decisiones en `## Decisiones`.
5. **Borrador de seguimiento:** escríbelo en la nota de la reunión y muéstralo en el chat, listo para copiar al correo. Breve, en el tono de la persona, con los acuerdos y próximos pasos. Sin montos.
6. Fechas comprometidas: lístalas para el calendario. Crea eventos solo si la persona lo confirma, y nunca en sus días sin trabajo.
7. Agrega una línea en *Hecho hoy* del daily.

**Modo estricto** (ver `CLAUDE.md`): en el paso 2, cambia nombres reales por la clave o el rol y quita detalles confidenciales del cliente. En el paso 5 no escribas el correo: entrega los puntos a cubrir y ofrece corregir el borrador que escriba la persona. En el paso 6 solo lista las fechas.
