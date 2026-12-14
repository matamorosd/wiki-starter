# Catálogo de packs

Agentes, skills y plantillas listos para activar según tu trabajo. Nada de esto está encendido hasta que lo pides.

## Cómo se usa

- **"¿qué packs hay?"**: Claude te muestra la lista de abajo.
- **"activa el pack bd"**: Claude instala ese pack en tu wiki y te explica qué cambió.
- **"desactiva el pack bd"**: Claude lo quita. Tus notas se quedan donde están.

Una vez activado, el pack es tuyo: puedes pedirle a Claude que cambie una skill ("que el brief del día incluya también los cumpleaños") y solo cambia en tu wiki.

## Packs disponibles

| Pack | Para quién | Qué trae |
| --- | --- | --- |
| [bd](bd/README.md) | Business Development, ventas, alianzas | Cuentas, pipeline, preparar reuniones y post-reunión, seguimientos, brief del día con Google Calendar |

## Qué es cada cosa

- **Plantilla:** el esqueleto de un tipo de nota (una cuenta, una reunión).
- **Skill:** una receta que Claude sigue cuando dices una frase ("prepara mi reunión con X").
- **Agente:** un ayudante que hace una tarea más larga por su cuenta y te entrega el resultado (investigar una empresa, revisar el pipeline).

## Para quien arma packs

Cada pack es una carpeta con:

- `README.md`: qué trae, carpetas que crea y conectores que usa.
- `claude-md.md`: la sección que se agrega a `CLAUDE.md` al activarlo.
- `ahora.md` (opcional): el bloque que se agrega a `Ahora.md`.
- `templates/`: se copian a `templates/`.
- `skills/<nombre>/SKILL.md`: se copian a `.claude/skills/<nombre>/`.
- `agents/<nombre>.md`: se copian a `.claude/agents/`.

Nada de un pack puede tener datos personales ni de ninguna empresa: es una plantilla pública.
