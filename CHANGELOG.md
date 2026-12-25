# Changelog

## 2026-12-25 — v1.2.1

- `CLAUDE.md`: la entrevista inicial pregunta por el **modo estricto** antes de pedir los proyectos, para que no entren nombres reales de clientes.
- `.obsidian/daily-notes.json`: el ícono de daily ahora crea la nota en `daily/AAAA/MM/AAAA-MM-DD.md` (antes creaba una carpeta llamada literalmente `YYYY/MM`).

## 2026-12-14 — v1.2

- Pack `bd`: **modo estricto** (por defecto) para empresas cuya política de IA prohíbe ingresar información confidencial o datos personales: cuentas con nombre en clave, personas solo por rol, sin conectores, correos escritos por la persona (Claude solo corrige) y sugerencias como opciones. El modo normal queda para cuando la empresa lo permita por escrito.

## 2026-12-14 — v1.1

- `catalogo/`: packs opcionales de plantillas, skills y agentes que se activan con "activa el pack X".
- Pack `bd` (Business Development): plantillas de cuenta, reunión con cliente y propuesta; skills preparar-reunion, post-reunion, nueva-cuenta, seguimientos y pipeline; agentes brief-del-dia, investigar-cuenta y revision-pipeline. Google Calendar sí (solo lectura por defecto); correo no.
- `CLAUDE.md`: secciones **Conectores** y **Catálogo de packs**, frase "crea una skill para X", la entrevista inicial pregunta qué no conectar.

## 2026-11-20 — v1

- Estructura base: `Ahora.md`, `index.md`, `inbox/`, `daily/`, `projects/`, `evergreen/`, `meetings/`, `attachments/`, `templates/`.
- `CLAUDE.md` con entrevista de configuración inicial, ritmo de trabajo, frases y reglas de datos sensibles.
- Plantillas: daily, proyecto (con `▶ Retomar aquí` y `## Decisiones`), reunión, evergreen y decisión.
- README paso a paso para personas no técnicas, con un anexo de respaldo automático.
