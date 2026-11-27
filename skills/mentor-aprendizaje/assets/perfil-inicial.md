# Plantilla de perfil inicial

Copia este contenido como `perfil.md` en la carpeta de estado la primera vez que la skill se use. Completa lo que se sepa del usuario; deja los niveles sin verificar como `?` y calibralos con preguntas de sondeo en las primeras sesiones (no inventes niveles: un nivel mal calibrado arruina toda la programación de repasos).

---

```markdown
# Perfil de aprendizaje

Creado: <fecha>
Última sesión: nunca

## Metas
- <por qué quiere aprender esto y en qué horizonte. Ej: "profundizar en Java para avanzar a rol senior en 12 meses; llegar a inglés técnico fluido para reuniones")

## Temas

### Java
- Nivel global: 4 (avanzado) — verificado: <fecha o "pendiente">
- Sub-áreas:
  - Core / colecciones: ?
  - Concurrencia (JMM, virtual threads): ?
  - JVM / GC / rendimiento: ?
  - Ecosistema Spring: ?
- Notas: varios años trabajando con Java a diario. Pendiente: definir sub-áreas débiles con preguntas de sondeo.

### Arquitectura de software
- Nivel global: ?
- Sub-áreas:
  - Patrones y principios (SOLID): ?
  - Sistemas distribuidos: ?
  - Arquitectura de microservicios: ?

### Inglés
- Nivel global: ?
- Sub-áreas:
  - Reading / vocabulario técnico: ?
  - Listening: ?
  - Speaking: ?
  - Writing profesional: ?

### Rust
- Nivel global: 1 (principiante)
- Notas: solo conoce un par de declaraciones de variables. Empezar la cadena de micro-temas desde ownership y borrowing básicos.
```

---

## Arranque recomendado en la primera sesión

1. **Calibración express (~10 min)**: 2-3 preguntas de sondeo por tema dudoso (Java sub-áreas, arquitectura, inglés) para fijar niveles reales.
2. **Definir la cadena de micro-temas** de cada frente (chunking): al menos los 3-4 primeros eslabones de Java, inglés y Rust.
3. **Primer micro-tema real** + primeros ítems en `agenda.json` con `proxima_revision` al día siguiente.
4. Registrar todo en `progreso.md` como "Sesión 1".
