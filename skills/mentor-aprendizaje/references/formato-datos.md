# Formato de datos de `aprendizaje/`

Esquema exacto de los archivos de estado. Léela antes de escribir en la carpeta para no romper el formato: `agenda.json` lo leen y escriben sesiones futuras, y un campo mal nombrado hace que el cálculo de repasos falle en silencio.

## Carpeta de estado

```
~/aprendizaje/          # en Windows: %USERPROFILE%\aprendizaje\
├── perfil.md      # niveles por tema/sub-área y metas (lectura y escritura)
├── progreso.md    # diario de sesiones, se añaden entradas al INICIO (solo append)
└── agenda.json    # agenda de repasos espaciados (lectura y escritura)
```

Si la carpeta no existe, créala con los archivos semilla de `assets/perfil-inicial.md`.

---

## `perfil.md`

```markdown
# Perfil de aprendizaje

## Metas
- <meta principal del usuario y horizonte temporal>

## Temas

### Java
- Nivel global: 4 (avanzado) — verificado: 2026-09-29
- Sub-áreas:
  - Core / colecciones: 4
  - Concurrencia (JMM, virtual threads): 3
  - JVM / GC / rendimiento: 2
  - Ecosistema Spring: 3
- Notas: <años de experiencia, contexto laboral, qué hace a diario>

### Arquitectura de software
- Nivel global: 3
- Sub-áreas:
  - Patrones y principios (SOLID): 3
  - Sistemas distribuidos: 2
  - Arquitectura de microservicios: 2

### Inglés
- Nivel global: 2
- Sub-áreas:
  - Reading / vocabulario técnico: 3
  - Listening: 2
  - Speaking: 1
  - Writing profesional: 2

### Rust
- Nivel global: 1 (principiante)
- Notas: solo conoce un par de declaraciones de variables
```

Reglas:

- El **nivel global** es una referencia rápida; quien manda es el nivel de la **sub-área** al elegir micro-temas.
- Anota `verificado: <fecha>` en el nivel global: es cuándo se calibró por última vez con preguntas reales, no cuándo se escribió.
- No borres notas históricas; añade líneas nuevas con fecha.

---

## `progreso.md`

Diario en orden inverso (lo más reciente arriba). Cada sesión genera una entrada:

```markdown
## 2026-09-29 — Sesión 12 (~20 min)
- Frentes: Java (concurrencia), Inglés
- Repaso activo: happens-before (bien, 3/3), phrasal "get" (dudas, 2/4 → reprogramado a 1 día)
- Micro-tema nuevo: Java — "CompletableFuture vs. virtual threads: cuándo usar cada uno"
- Producción: reescribió un código con virtual threads; lo explicó con sus palabras (consolidado)
- Cambios de nivel: Concurrencia 2 → 3
- Pendiente: repasar composición de CompletableFuture (exceptionally, thenCompose)
- Estado emocional/energía: normal; pidió sesión más corta la próxima vez
```

Reglas:

- Entradas al inicio del archivo (las recientes primero).
- "Cambios de nivel" es la sección clave para reportar la evolución: sin ella no hay trayectoria que mostrar.
- Registra también lo que **no** salió bien y lo que el usuario pidió: la próxima sesión empieza ahí.

---

## `agenda.json`

```json
{
  "actualizado": "2026-09-29",
  "escalera_dias": [1, 3, 7, 15, 30, 60, 90],
  "items": [
    {
      "id": "java-concurrencia-happens-before",
      "tema": "Java",
      "subarea": "Concurrencia",
      "titulo": "Happens-before y visibilidad entre hilos",
      "nivel_item": 3,
      "estado": "activo",
      "confianza": "media",
      "ultima_revision": "2026-09-29",
      "proxima_revision": "2026-10-02",
      "intervalo_dias": 3,
      "historial": [
        {"fecha": "2026-09-28", "resultado": "acierta_esfuerzo"},
        {"fecha": "2026-09-29", "resultado": "acierta_esfuerzo"}
      ]
    }
  ]
}
```

Campos:

| Campo | Descripción |
|---|---|
| `id` | Estable y único: `<tema>-<subarea>-<slug-del-tema>`, en minúsculas y con guiones. No lo cambies entre sesiones. |
| `estado` | `activo`, `consolidado` (dominado tras varios repasos exitosos; sale de la rotación) o `pausado`. |
| `confianza` | `alta` / `media` / `baja`, según el desempeño acumulado. Define cuánto dura su repaso. |
| `intervalo_dias` | Intervalo actual dentro de la escalera. |
| `historial` | Resultado de cada repaso: `acierta_rapido`, `acierta_esfuerzo`, `falla`. Máximo 6 entradas; recorta las más viejas. |

Reglas de mantenimiento:

- Cada concepto nuevo de la sesión = un ítem nuevo con `proxima_revision` en 1 día (y 3 días si el usuario lo dominó al instante).
- Tras cada repaso, actualiza `ultima_revision`, `proxima_revision`, `intervalo_dias` y `confianza` según la tabla de ajuste de `SKILL.md`.
- `actualizado` refleja la última escritura: es el atajo para saber si la agenda está viva.
- Varios ítems pueden vencer el mismo día; si se acumulan más de ~5 vencidos, prioriza los de `confianza: baja` y los más antiguos, y dilo al usuario ("la agenda está densa hoy") en lugar de hacer un repaso maratónico.
