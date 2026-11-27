# mentor-aprendizaje

Skill para agentes de código (Claude Code, OpenCode u otros que soporten el formato `SKILL.md`) que actúa como **mentor de aprendizaje continuo**: guía la evolución del conocimiento del usuario en varios frentes a la vez (Java, arquitectura de software, inglés, Rust, ...), con sesiones cortas basadas en ciencia cognitiva.

## Qué hace

- **Recuerda tu nivel real por tema y sub-área** (Java avanzado por años de experiencia, Rust principiante, etc.) y calibra con preguntas de sondeo en lugar de asumir.
- **Guarda todo lo aprendido**: diario de sesiones, cambios de nivel, pendientes y agenda de repasos en una carpeta de estado persistente.
- **Aprovecha el tiempo transcurrido**: el plan de cada sesión cambia según cuánto pasó desde la última charla (2 horas ≠ 1 semana ≠ 1 mes), siguiendo la curva del olvido de Ebbinghaus.
- **Sesiones cortas de 15-25 min con 1 micro-tema** (chunking), con repaso activo: la pregunta va antes que la explicación (efecto testing).
- **Repaso espaciado con escalera `1→3→7→15→30→60→90` días**, ajustada por tu desempeño en cada repaso.

## Estructura del repo

```
mentor-aprendizaje/
├── SKILL.md                          # motor de la skill: flujo de sesión, niveles, espaciado
├── references/
│   ├── ciencia-aprendizaje.md        # evidencia científica y estrategia derivada
│   └── formato-datos.md              # esquema de los archivos de estado
├── assets/
│   └── perfil-inicial.md             # plantilla para crear la carpeta de estado
└── docs/
    └── investigacion-como-aprende-el-cerebro.md   # investigación completa (neurociencia del aprendizaje de idiomas y programación)
```

## Instalación

1. Copia la carpeta `mentor-aprendizaje/` al directorio de skills de tu agente:
   - **OpenCode**: `~/.config/opencode/skills/mentor-aprendizaje/` (global) o `<proyecto>/.opencode/skills/mentor-aprendizaje/`
   - **Claude Code**: `~/.claude/skills/mentor-aprendizaje/` (usuario) o `<proyecto>/.claude/skills/mentor-aprendizaje/`
   - **Otros agentes**: al directorio de skills que soporte (cualquiera que siga la convención `SKILL.md` con frontmatter `name` + `description`).
2. Crea la carpeta de estado `aprendizaje/` con los archivos semilla (`assets/perfil-inicial.md`): la skill la crea automáticamente en la primera sesión si no existe.
3. En una conversación nueva, di algo como *"vamos a estudiar"* o *"qué toca hoy"* y la skill arranca la sesión 1 (calibración de niveles).

## Carpeta de estado

La skill escribe en una carpeta externa (por defecto `~/aprendizaje/`; en Windows `%USERPROFILE%\aprendizaje\`) para que el progreso persista entre proyectos:

| Archivo | Contenido |
|---|---|
| `perfil.md` | Niveles 0-5 por tema y sub-área, metas, notas |
| `progreso.md` | Diario de sesiones (lo más reciente arriba) |
| `agenda.json` | Agenda de repasos espaciados por ítem |

## Base científica

Todas las reglas de la skill salen de investigación en neurociencia cognitiva y psicología del aprendizaje (espaciado, recuperación activa, chunking, práctica deliberada, input comprensible). El documento completo con fuentes está en `docs/investigacion-como-aprende-el-cerebro.md`.
