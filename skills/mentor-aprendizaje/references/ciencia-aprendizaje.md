# La ciencia detrás del método

Resumen de la evidencia de la que salen las reglas de `SKILL.md`, y la estrategia derivada. Léela cuando el usuario pregunte "¿por qué funciona así?" o cuando necesites justificar un ajuste del plan.

## 1. Cómo aprende el cerebro una habilidad

### Adquisición en tres fases (Fitts & Posner; Anderson)
1. **Cognitiva**: se entienden las reglas, todo es lento y consciente (mirar la documentación para escribir un `for`).
2. **Asociativa**: la práctica hace la ejecución más rápida y con menos errores.
3. **Automática**: la habilidad está procedimentalizada; se ejecuta casi sin recursos cognitivos (hablar sin traducir, depurar por intuición).

El rendimiento sigue una **ley de potencia**: mejora muy rápido al inicio y con rendimientos decrecientes después. Implicación: al principio da la sensación de volar y luego de estancarse; eso es normal, no es señal de fracaso.

### Chunking
El experto no retiene más piezas sueltas: las agrupa en unidades con significado. Un programador ve "búsqueda binaria", no 20 líneas; un hablante ve "¿me pasas la sal?", no 5 palabras. Más conocimiento previo → chunks mayores → mayor capacidad efectiva de memoria de trabajo. Implicación: los micro-temas deben construir chunks ("este patrón", "esta estructura"), nunca listas de hechos sueltos.

### Curva del olvido (Ebbinghaus, replicada en 2015 por Murre & Dros)
Sin repaso, la mayor parte de lo aprendido se pierde en horas/días. La caída es exponencial y la más fuerte justo después de aprender. Implicación: la agenda de repasos no es opcional; es el mecanismo central.

## 2. Las dos palancas con mejor evidencia

### Espaciamiento (Carpenter, Pan & Butler, Nature Reviews Psychology 2022)
Repartir el estudio en intervalos crecientes produce retención drásticamente superior al estudio masado ("atracón"). El mejor momento para repasar es **justo antes de olvidar**. Implicación: escalamos `1 → 3 → 7 → 15 → 30 → 60 → 90` días.

### Recuperación activa / efecto testing (Roediger & Karpicke, 2011)
**Intentar recordar** fortalece más la memoria que re-leer o re-escuchar. La prueba no solo mide el aprendizaje: lo produce. El esfuerzo de recordar ("punta de la lengua") es literalmente el proceso que consolida. Implicación: en cada repaso, la pregunta va **antes** que la explicación. Re-leer notas es la estrategia más popular y una de las menos eficaces.

Combinadas (recuperación espaciada) son más fuertes que cualquiera de las dos por separado — Bahrick & Phelps (1993) mostraron retención de vocabulario extranjero **5 años** después con esta combinación.

## 3. Práctica deliberada y nivel `i+1`

- **Ericsson**: la experiencia acumulada por sí sola no produce expertise (las "10.000 horas" malinterpretadas). Lo que cuenta es práctica deliberada: objetivos específicos, dificultad **justo por encima** del nivel actual, feedback inmediato y corrección de errores. Sin feedback, la repetición consolida malos hábitos.
- **Krashen (input comprensible, i+1)**: en idiomas se progresa con input ligeramente por encima del nivel actual. La hipótesis "adquisición vs. aprendizaje" es influyente pero discutida (McLaughlin 1987): la evidencia posterior también le da peso a la **producción** y a la corrección de errores, que Krashen minimizaba. Implicación: input comprensible + producción obligatoria, no solo exposición pasiva.
- **Filtro afectivo (Krashen)**: ansiedad, vergüenza y frustración bloquean el aprendizaje. Implicación: corregir con suavidad, dosificar la dificultad, celebrar el progreso.

## 4. Idioma natural vs. lenguaje de programación

Evidencia neurocientífica reciente que justifica tratar ambos frentes con el mismo método, pero sin confundirlos:

| Estudio | Hallazgo |
|---|---|
| MIT / Fedorenko (2020, eLife) | Leer código **no activa la red lingüística** (Broca/Wernicke), sino la red frontoparietal de demanda múltiple (razonamiento y memoria de trabajo). |
| U. Washington (2024) | Los marcadores de errores N400 (semántica) y P600 (sintaxis) al leer código se parecen a los del lenguaje natural. Aprender a programar *se siente* como aprender un idioma. |
| Liu & Bedny (Johns Hopkins, J. Neuroscience 2025) | La red frontoparietal izquierda ya representa algoritmos (`for`, `if`) **antes de la instrucción**: programar "recicla" circuitos preexistentes de razonamiento lógico. |
| Hishikawa (2023) | Aprender a programar induce plasticidad en el giro frontal inferior derecho. |
| Mechelli et al. | Los bilingües muestran mayor densidad de materia gris en áreas de control ejecutivo. |

Implicaciones prácticas:

- **Programación**: la sintaxis se aprende por exposición y repetición (como un idioma), pero la lógica se entiende por abstracción (como las matemáticas). En el nivel avanzado (Java, arquitectura) el trabajo real es de **trade-offs y modelos mentales**, no de sintaxis: ahí el micro-tema debe forzar justificación de decisiones.
- **Inglés**: el orden natural de adquisición existe; no fuerces estructuras avanzadas antes de tiempo. El vocabulario técnico del usuario se ancla mejor si sale de su dominio (Java/arquitectura).
- No hace falta talento especial para ninguna de las dos cosas: ambas se apoyan en capacidades cognitivas generales que todo el mundo tiene.

## 5. Mecanismos transversales

- **Consolidación y sueño**: la memoria de largo plazo se consolida durante el descanso y el sueño. El tiempo entre sesiones es parte del aprendizaje, no un paréntesis. Implicación: nunca propongas sesiones maratónicas "para recuperar tiempo perdido".
- **Interleaving**: alternar temas distintos en la misma semana se siente más difícil pero mejora la capacidad de elegir la herramienta correcta en cada situación.
- **Elaboración**: explicar con las propias palabras y conectar con lo previo multiplica la retención frente a la relectura. Por eso el cierre de sesión pide 3 puntos en palabras del usuario.
- **Motivación y progreso visible**: la sensación de avance sostiene la cadencia. Por eso el informe de trayectoria cada 4-5 sesiones no es decorativo: es combustible.

## 6. La estrategia derivada (resumen ejecutivo)

1. Sesiones de **15-25 min, 1 micro-tema** (chunking + dosificación de dificultad).
2. **Recuperación activa primero**, explicación después (efecto testing).
3. **Repaso espaciado** con escalera `1→3→7→15→30→60→90` días y ajuste por desempeño (espaciado + recuperación).
4. El intervalo desde la última sesión **cambia el tipo de refuerzo** (tabla de arranque de sesión): 2 horas ≠ 1 semana.
5. Micro-temas calibrados al nivel `i+1` del sub-área, con **calibración periódica** por diagnóstico.
6. **Producción obligatoria** en cada sesión (ejercicio, explicación, uso del idioma).
7. **Persistencia total**: todo lo aprendido, su nivel y sus fechas quedan registrados; sin memoria no hay evolución.
8. **Feedback suave y selectivo**, sobre todo en idioma (filtro afectivo).
9. **Interleaving y conexión entre frentes** (Java ↔ arquitectura ↔ inglés).
10. **Revisión de trayectoria** periódica para mantener motivación y recalibrar metas.
