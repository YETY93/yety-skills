# yety-skills

Skills y comandos personales para agentes de código (OpenCode V2 y Claude Code).

## Contenido

| Ruta | Tipo | Qué hace |
|---|---|---|
| [`skills/mentor-aprendizaje/`](skills/mentor-aprendizaje/) | Skill | Mentor de aprendizaje continuo con estado persistente y repaso espaciado (Java, arquitectura, inglés, Rust, etc.). |
| [`commands/sync-provider.md`](commands/sync-provider.md) | Comando de OpenCode | Sincroniza los modelos de cualquier provider OpenAI-compatible consultando `/v1/models` y actualiza `opencode.json` en formato V2. |

## Instalación

### OpenCode (global)

Copia cada skill y comando a la configuración global:

```powershell
# Windows
$repo = "<ruta-de-este-repo>"
$dst = "$env:USERPROFILE\.config\opencode"
New-Item -ItemType Directory -Force "$dst\skills", "$dst\commands" | Out-Null
Copy-Item "$repo\skills\*" "$dst\skills\" -Recurse -Force
Copy-Item "$repo\commands\*.md" "$dst\commands\" -Force
```

```sh
# Linux / macOS
repo="<ruta-de-este-repo>"
mkdir -p ~/.config/opencode/skills ~/.config/opencode/commands
cp -R "$repo/skills/." ~/.config/opencode/skills/
cp "$repo"/commands/*.md ~/.config/opencode/commands/
```

### OpenCode (por proyecto)

```text
<proyecto>/.opencode/skills/<skill>/SKILL.md
<proyecto>/.opencode/commands/<comando>.md
```

### Claude Code

```text
~/.claude/skills/<skill>/SKILL.md        # usuario
<proyecto>/.claude/skills/<skill>/SKILL.md  # proyecto
```

Los comandos de OpenCode no aplican a Claude Code.

## Notas

- **Estado de `mentor-aprendizaje`:** la skill guarda el progreso en
  `~/aprendizaje/` (`%USERPROFILE%\aprendizaje\` en Windows). Es información
  personal: no se versiona en este repo.
- **Token de `sync-provider`:** el comando puede escribir el token en
  `opencode.json`. No subas ese archivo al repositorio; si puedes, usa
  `"apiKey": "{env:TU_VARIABLE}"`.
- **Requisitos:** `curl` para `sync-provider` y, opcionalmente, Python 3 para
  validar el JSON antes de aplicar los cambios.

## Estructura

```text
yety-skills/
├── skills/
│   └── mentor-aprendizaje/
│       ├── SKILL.md
│       ├── README.md
│       ├── assets/
│       ├── docs/
│       └── references/
└── commands/
    └── sync-provider.md
```

Los flujos y skills específicos de una empresa no van aquí: se mantienen en el
repositorio privado de la organización.
