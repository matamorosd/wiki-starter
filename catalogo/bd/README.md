# Pack bd: Business Development

Para quien maneja cuentas, prospectos, alianzas o ventas: preparar reuniones, anotar lo que pasó, hacer seguimiento y ver el pipeline de un vistazo.

## Qué trae

**Carpetas que crea:** `cuentas/`, `mercado/`, `playbooks/` (las reuniones van en `meetings/`, que ya existe).

**Plantillas:** `cuenta.md`, `reunion-cliente.md`, `propuesta.md`.

**Skills (frases):**

| Dices | Claude hace |
| --- | --- |
| "prepara mi reunión con X" | Busca la reunión en tu calendario, lee la cuenta y las reuniones anteriores y te da un brief |
| "post-reunión" (y pegas tus apuntes) | Crea la nota de la reunión, actualiza la cuenta y redacta el correo de seguimiento |
| "nueva cuenta X" | Crea la nota de la cuenta con un par de preguntas |
| "seguimientos" | Lista las cuentas sin contacto hace rato y los próximos pasos vencidos |
| "pipeline" | Todas las cuentas por etapa, en una tabla |

**Agentes:**

| Agente | Lo pides así | Qué hace |
| --- | --- | --- |
| `brief-del-dia` | "brief del día" | Agenda de hoy cruzada con tus cuentas y seguimientos pendientes |
| `investigar-cuenta` | "investiga la empresa X" | Busca en la web la empresa, noticias y personas clave, y arma o actualiza su nota |
| `revision-pipeline` | "revisión del pipeline" | Revisión semanal: qué avanzó, qué está estancado, foco de la próxima semana |

## Dos modos

Al activar el pack, Claude pregunta qué modo usar:

- **Estricto** (por defecto): para empresas cuya política de IA prohíbe ingresar información confidencial o datos personales. Cuentas con nombre en clave, personas solo por rol, sin Google Calendar, los correos los escribe la persona y Claude solo los corrige, y las sugerencias son eso: sugerencias.
- **Normal:** el pack completo, con Calendar y nombres de contactos (nombre, rol y empresa). Úsalo solo si tu empresa lo permite por escrito.

Cambiar de modo: "pasa el pack bd a modo normal" (o estricto).

## Conectores (modo normal)

En modo estricto no se usa ningún conector.


- **Google Calendar: sí.** Para preparar reuniones y armar el brief del día. Claude solo lee; crea o mueve eventos solo si se lo confirmas.
- **Gmail (o cualquier correo): no.** Los correos suelen traer información sensible. El puente es copiar y pegar: pegas el correo que importa y Claude guarda solo un resumen; los correos de seguimiento los redacta Claude y tú los copias a tu correo.

## Reglas de datos del pack

| Sí va al wiki | No va al wiki |
| --- | --- |
| Nombre, rol y empresa de un contacto | Correos, teléfonos, direcciones o datos personales de terceros |
| Resumen de lo conversado | Correos o contratos completos |
| Etapa de la oportunidad | Montos, precios negociados y condiciones comerciales (eso queda en el CRM o sistema de tu empresa) |

Antes de guardar información de clientes de tu empresa, confirma que su política lo permite.

## Activación (lo hace Claude)

0. Preguntar qué modo usar (estricto o normal), explicando la diferencia en 2 líneas, y anotarlo en **Modo:**.
1. Crear `cuentas/`, `mercado/`, `playbooks/` y agregarlas a `index.md`.
2. Copiar `templates/*` a `templates/`.
3. Copiar `skills/*` a `.claude/skills/` y `agents/*` a `.claude/agents/`.
4. Agregar el contenido de `claude-md.md` al final de `CLAUDE.md` y anotar el pack en **Packs activos**.
5. Agregar el bloque de `ahora.md` a `Ahora.md`, antes de **Revisión semanal**.
6. Explicar en 5 líneas cómo empezar y, solo en modo normal, cómo conectar Google Calendar.
