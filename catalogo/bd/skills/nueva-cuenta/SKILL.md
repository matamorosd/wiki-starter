---
name: nueva-cuenta
description: 'Crea la nota de una cuenta o prospecto en cuentas/ desde la plantilla. Úsala cuando la persona diga "nueva cuenta X", "agrega a X como prospecto" o mencione una empresa que aún no tiene nota.'
---
# Nueva cuenta

1. Busca en `cuentas/` (por nombre y por alias) que no exista ya. Si existe, ábrela y dilo.
2. Copia `templates/cuenta.md` a `cuentas/<Empresa>.md`. El archivo se llama igual que la empresa.
3. Haz como máximo 3 preguntas, una a la vez: qué hace la empresa y por qué nos interesa; cómo llegamos y con quién hablamos (nombre y rol); cuál es el próximo paso y para cuándo.
4. Llena la nota con eso. `etapa:` = prospecto salvo que se diga otra cosa.
5. Agrega la cuenta a `index.md` bajo **Cuentas** (crea la sección si no existe) y, si es foco, al **Pipeline** de `Ahora.md`.
6. Ofrece investigarla ("investiga la empresa X") para completar el contexto.

**Modo estricto** (ver `CLAUDE.md`): pide primero el nombre en clave y usa solo ese. Si la persona da el nombre real, no lo escribas y recuérdale que la tabla de claves la guarda ella fuera del wiki. Contactos solo por rol.
