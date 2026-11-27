---
description: Sincroniza los modelos de cualquier provider OpenAI-compatible consultando su endpoint /v1/models. Pregunta si crear o actualizar, pide URL/token y deja el provider en opencode.json con el formato V2.
---

# sync-provider — Sincronizador de modelos para OpenCode V2

Eres el orquestador. Tu ÚNICA tarea es dejar el `opencode.json` global con los
modelos actualizados de un provider OpenAI-compatible, consultando su endpoint
`/v1/models`. No uses scripts externos: con `read`, `edit`, la shell del sistema
(`curl`) y `question` es suficiente.

## Paso 0 — Localiza la config

La config global de OpenCode está en:

- Linux/macOS: `~/.config/opencode/opencode.json`
- Windows: `%USERPROFILE%\.config\opencode\opencode.json`

Si no existe, créala con `{ "$schema": "https://opencode.ai/config.json" }`
antes de continuar.

## Paso 1 — Decidir modo (crear vs actualizar)

Usa `question` para preguntar:
- **¿Qué deseas hacer?** → `Crear un provider nuevo` o `Actualizar uno existente`.

Luego pide los datos según el modo:

### Si es ACTUALIZAR
1. **ID del provider existente** (la clave dentro de `providers`).
2. **URL del endpoint /v1/models** (ej. `https://api.ejemplo.com/v1/models`).
3. **Token/API key** (Bearer).

### Si es CREAR
1. **ID del provider** a crear (ej. `mi-proveedor`; sin `/` ni `#`).
2. **baseURL** del provider (ej. `https://api.ejemplo.com/v1`) — la base para chat/completions.
3. **URL del endpoint /v1/models** (normalmente `<baseURL>/models`).
4. **Token/API key** (Bearer).
5. (Opcional) nombre legible para mostrar en el TUI.

No avances sin los datos del modo elegido.

## Paso 2 — Consultar la API

Con la shell del sistema (PowerShell en Windows, bash en Linux/macOS), ejecuta:

```sh
curl -sS --location "<MODELS_URL>" \
  --header "Authorization: Bearer <TOKEN>" \
  --max-time 30
```

En Windows usa `curl.exe` si `curl` está aliaseado a `Invoke-WebRequest`.

Si no hay respuesta, el status no es 2xx o el JSON no tiene `data[]`, detente y
avisa al usuario sin modificar nada.

## Paso 3 — Leer la config

Usa `read` sobre el `opencode.json` localizado en el paso 0. Si el archivo no
existe, parte de `{ "$schema": "https://opencode.ai/config.json" }`.

## Paso 4 — Crear o actualizar el provider (formato V2)

OpenCode V2 agrupa los providers en `providers` (plural). Cada provider usa
`package` + `settings` (ya no `npm` + `options`, que son formato V1).

### Provider nuevo

Añade esta entrada conservando el resto del JSON:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "<provider>": {
      "name": "<Nombre legible>",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "<BASE_URL>",
        "apiKey": "<TOKEN>"
      },
      "models": {
        "<id>": {
          "name": "<Nombre legible>",
          "capabilities": { "tools": true },
          "limit": {
            "context": 1000000,
            "output": 32000
          }
        }
      }
    }
  }
}
```

Si prefieres no guardar el token en claro, usa `"apiKey": "{env:MI_PROVIDER_API_KEY}"`
y avisa al usuario de que debe definir esa variable de entorno.

### Provider existente

- Conserva `name`, `package` y `settings` (incluidos `baseURL` y `apiKey`).
- Reemplaza SOLO el bloque `models`.
- Si el provider está en formato V1 (`npm`/`options`), migra esas claves a
  `package`/`settings`, conservando `baseURL` y `apiKey`.

### Construcción de cada modelo

Para cada elemento de `data[]`:

- Clave e `id`: el `id` que devuelve la API.
- `name`: el `name` del payload; si no hay, el `id`. Si el payload trae
  `vision: true`, añade ` (visión)`; si trae `reasoning: true`, añade
  ` (razonamiento)`.
- `capabilities.tools`: `true`.
- `capabilities.input`: `["text", "image"]` si `vision` es `true`; si no, `["text"]`.
- `limit.context`: el primer valor disponible entre `context_window`,
  `context_length` y `max_context_tokens`; si no hay ninguno, `1000000`.
- `limit.output`: el primer valor disponible entre `max_output_tokens`,
  `max_completion_tokens` y `output_token_limit`; si no hay ninguno, `32000`.

No inventes modelos que no aparezcan en `data[]`.

## Paso 5 — Validar y aplicar

Antes de sobreescribir, valida que el JSON resultante sea parseable:

```sh
python -m json.tool <ruta-del-opencode.json>
```

En PowerShell también sirve `Get-Content <ruta> -Raw | ConvertFrom-Json`.
Solo si la validación pasa, aplica el `edit`.

## Paso 6 — Reportar

Indica al usuario:
- cuántos modelos quedaron,
- si el provider fue **creado** o **actualizado**,
- la ruta del `opencode.json` modificado.

OpenCode V2 recarga la configuración al guardar. Si no se aplica, usa `/reload`
o `opencode service restart` (no hace falta reiniciar todo el equipo).
