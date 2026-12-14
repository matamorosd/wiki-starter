## Pack bd: Business Development

### Carpetas

- `cuentas/` — una nota por empresa o prospecto (`cuentas/<Empresa>.md`), desde `templates/cuenta.md`. El archivo se llama igual que la empresa para que `[[Empresa]]` funcione.
- `meetings/` — reuniones con clientes desde `templates/reunion-cliente.md`, nombradas `AAAA-MM-DD <Empresa> — <tema>.md` y siempre enlazadas a su cuenta.
- `projects/` — iniciativas con fecha de cierre (una propuesta, una alianza, un evento). Las propuestas usan `templates/propuesta.md`.
- `mercado/` — competencia, sector, tendencias.
- `playbooks/` — lo reutilizable: pitch, respuestas a objeciones, preguntas de descubrimiento, propuestas modelo.

### Etapas del pipeline

`prospecto → contacto → descubrimiento → propuesta → negociación → ganada | perdida | en pausa`

Cada cuenta lleva en el frontmatter `etapa:`, `ultimo_contacto:` y `proximo_paso_fecha:` (AAAA-MM-DD). Cuando algo cambie, actualízalos junto con `updated:`.

### Conectores

- **Google Calendar: permitido, solo lectura por defecto.** Úsalo para preparar reuniones y para el brief del día. Antes de crear, mover o borrar un evento, muéstrame el evento exacto y espera mi confirmación. No copies al wiki las descripciones completas de los eventos ni los correos de los invitados; basta con el título, la hora y los nombres.
- **Gmail y cualquier otro correo: prohibido.** No lo conectes, no sugieras conectarlo y, si algún conector de correo aparece disponible, no lo uses. Si te pido algo que lo necesite, recuérdame esta regla y pídeme que pegue el texto.
- **Correos pegados:** guarda solo un resumen (quién, qué pide, qué se acordó, próximo paso) en la cuenta o en la reunión. Nunca el correo completo, firmas, teléfonos ni cadenas reenviadas.

### Datos comerciales

Además de la regla de datos sensibles:

- De los contactos, solo nombre, rol y empresa.
- Nada de montos, precios negociados, márgenes ni condiciones contractuales: escribe "ver CRM" en su lugar. Si los pego, quítalos y avísame.
- Nada de contratos ni documentos confidenciales completos; un resumen de una o dos líneas y dónde está el original.

### Frases del pack

- **"prepara mi reunión con X"** → skill `preparar-reunion`.
- **"post-reunión"** → skill `post-reunion`.
- **"nueva cuenta X"** → skill `nueva-cuenta`.
- **"seguimientos"** → skill `seguimientos`.
- **"pipeline"** → skill `pipeline`.
- **"brief del día"** → agente `brief-del-dia`.
- **"investiga la empresa X"** → agente `investigar-cuenta`.
- **"revisión del pipeline"** → agente `revision-pipeline`. Si mi revisión semanal cae el mismo día, hazla junto con el checklist de `Ahora.md`.

Nunca propongas seguimientos, reuniones ni recordatorios en mis días sin trabajo.
