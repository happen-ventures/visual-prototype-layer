# Brief: Capa de Visualización para el Bot Intake Pipeline
**Propuesto por:** Dario Arteaga  
**Fecha:** 27 de mayo, 2026  
**Audiencia:** Jessica Gonzalez, Farid Casir  
**Propósito:** Exponer una capa adicional de output para el flujo de traducción de ideas a specs técnicos, plantear las tensiones de arquitectura identificadas, y ofrecer propuestas tentativas para su conciliación con el desarrollo existente.

---

## Contexto

Durante el Daily Huddle del 27 de mayo se alineó el equipo en torno a tres cosas:

1. El **Bot Intake Pipeline** (Rafa) como sistema estandarizado para capturar ideas de bots en 11 campos estructurados vía Airtable.
2. Un **Brain Dump Translator** en prototipado — una herramienta que convierte el lenguaje natural de Jess y Farid directamente a esos 11 campos, eliminando la necesidad de conocimiento técnico en la entrada.
3. Un protocolo de handoff basado en la skill interna de HV + video Loom.

Lo que este brief propone es una **tercera capa de output** que complementa — sin reemplazar — lo anterior.

---

## El Flujo Propuesto

El flujo actual tiene dos capas operativas:

```
[Idea de Jess/Farid]
        ↓
[Bot Intake Pipeline — 11 campos en Airtable]
        ↓
[Brain Dump Translator — lenguaje natural → spec estructurado]
        ↓
[Spec listo para el equipo de desarrollo]
```

La propuesta agrega una **Capa 3** al output del Translator:

```
[Brain Dump Translator]
        ↓
        ├── [Spec estructurado — 11 campos listos para Airtable / dev team]  ← ya existe
        │
        └── [Prototipo visual — Figma / Claude Design — navegable e iterable]  ← NUEVO
                        ↓
              [Jess/Farid iteran en vivo sobre su idea]
                        ↓
              [Spec refinado entra al pipeline de aprobación]
```

### ¿Qué resuelve esta capa?

Hoy el output del Translator es texto — campos llenados, lógica descrita en prosa. Eso es suficiente para el equipo técnico, pero no necesariamente para quien originó la idea. La capa visual propone que **Jess o Farid puedan ver su idea materializada como prototipo navegable** antes de que entre formalmente al pipeline de desarrollo, permitiendo:

- Validar que la idea fue interpretada correctamente
- Iterar sobre el flujo o la experiencia sin costo técnico
- Reducir back-and-forth entre quien propone y quien construye

---

## Tensiones de Arquitectura

Estas son preguntas abiertas que el equipo técnico — particularmente Daniel, Rafa y Farid — deberán resolver con base en el estado actual del desarrollo. Se presentan sin tomar postura, ya que no se cuenta con visibilidad completa de las decisiones arquitectónicas en curso.

---

### Tensión 1 — Punto de generación del prototipo

**La pregunta:** ¿El prototipo visual se genera *a partir del spec ya estructurado* (11 campos → visual), o *en paralelo* con él (brain dump → spec + prototipo simultáneamente)?

**Por qué importa:** Si el prototipo depende del spec, la Capa 3 es un paso posterior y opcional dentro del mismo flujo. Si se genera en paralelo, ambos outputs son independientes del mismo input — lo que cambia cómo se conectan las capas y qué sistema los orquesta.

**Implicación práctica:** En el primer caso, el prototipo es una consecuencia del spec. En el segundo, es una herramienta de generación del spec — y eso los hace igualmente importantes en el proceso.

---

### Tensión 2 — Naturaleza del prototipo

**La pregunta:** ¿Qué representa visualmente el prototipo?

Hay al menos tres interpretaciones válidas:

| Tipo | Qué muestra | Para quién es útil |
|---|---|---|
| UI del bot | Cómo lo ve el usuario final (pantallas, mensajes, flujos de conversación) | Jess — para validar la experiencia |
| Flujo lógico del workflow | Cómo opera el bot internamente (triggers, condiciones, outputs) | Farid, Daniel — para validar la lógica |
| Experiencia del operador | Cómo interactúa el equipo con el bot desde el Hub | Rafa — para validar la integración |

**Por qué importa:** Cada tipo implica un nivel de fidelidad diferente y, potencialmente, una herramienta distinta. Definir esto antes de construir evita generar un prototipo que sea útil para unos pero no para los que toman la decisión de aprobar.

---

### Tensión 3 — Posición del loop de iteración

**La pregunta:** ¿La iteración sobre el prototipo ocurre *antes* de que el spec entre a Airtable, o *después* de que esté aprobado?

**Por qué importa:** Esto define el rol del prototipo dentro del pipeline existente:

- **Antes de Airtable** → el prototipo es una herramienta de *refinamiento*. Jess/Farid usan el visual para afinar su idea antes de que sea formal. El spec que entra a Airtable ya viene validado visualmente.
- **Después de aprobación** → el prototipo es una herramienta de *confirmación*. El spec ya está en el sistema y el visual sirve para alinear expectativas antes del build.

La primera opción agrega valor más temprano. La segunda es más compatible con el flujo de aprobación ya implementado (6-action pattern del Hub).

---

### Tensión 4 — Plataforma de salida

**La pregunta:** ¿Figma vía MCP o Claude Design — o alguna otra superficie?

**Por qué importa:** Esta no es una decisión de diseño sino de infraestructura. Figma tiene MCP disponible y el equipo ya trabaja con él. Claude Design (artifacts interactivos en claude.ai) no requiere integraciones adicionales pero vive fuera del stack de HV. La decisión depende de:

- ¿Qué herramientas ya están conectadas en el stack actual?
- ¿El prototipo necesita persistir (Figma) o solo servir como vista rápida (Claude artifact)?
- ¿Quién necesita acceder al prototipo después de generado?

---

### Tensión 5 — Ownership del prototipo

**La pregunta:** ¿Quién itera sobre el prototipo generado?

**Por qué importa:** Si solo Jess/Farid iteran, el prototipo es un artefacto interno de clarificación — algo que usan para pensar antes de hablar con el equipo técnico. Si Rafa o Daniel también participan en esa iteración, el prototipo se convierte en un entregable formal del proceso de intake — lo que implica un flujo de revisión adicional.

Definir el ownership evita que el prototipo se convierta en un cuello de botella o en un paso que duplica trabajo ya hecho en el pipeline de aprobación.

---

## Propuestas Tentativas

Las siguientes propuestas se ofrecen como punto de partida para discusión. **No buscan reemplazar ni refactorizar el desarrollo existente** — parten del supuesto de que el Bot Intake Pipeline y el Brain Dump Translator continúan como están, y proponen formas de conectar la capa visual de manera aditiva.

---

### Propuesta A — Prototipo como paso previo al Airtable form

El prototipo se genera junto con el spec, antes de que el form sea enviado. Jess/Farid ven el visual, lo ajustan, y solo cuando están conformes el spec entra al pipeline de Rafa.

**Ventaja:** Mayor claridad antes de comprometer el spec al flujo de aprobación.  
**Consideración:** Requiere definir cómo se sincroniza el prototipo con los cambios que Jess/Farid hagan al spec durante la iteración.  
**Compatibilidad con lo existente:** Alta — no toca el pipeline de aprobación, solo agrega un paso anterior a él.

---

### Propuesta B — Prototipo como output adicional del Translator, sin bloquear el flujo

El Translator genera el spec y el prototipo en paralelo. El spec entra a Airtable normalmente. El prototipo se genera como referencia visual para el equipo de desarrollo — no como paso de validación de Jess/Farid, sino como contexto adicional para quien construye.

**Ventaja:** No agrega fricción al flujo de aprobación existente.  
**Consideración:** El valor para Jess/Farid es menor — el prototipo llega al dev team, no a quien originó la idea.  
**Compatibilidad con lo existente:** Muy alta — es completamente aditivo y no requiere cambios en el pipeline.

---

### Propuesta C — Prototipo como artifact inline en Claude (fase exploratoria)

Antes de conectar con Figma o cualquier plataforma externa, el Translator genera un prototipo visual directamente en claude.ai como artifact interactivo. Esto permite validar la utilidad de la capa visual con costo técnico mínimo, usando la infraestructura que ya existe (Claude + Anthropic API).

**Ventaja:** Implementable sin esperar decisiones de infraestructura. Sirve como prueba de concepto con un caso real (ej. Gabrielle bot).  
**Consideración:** El artifact vive en claude.ai y no persiste en el stack de HV. Es una herramienta de pensamiento, no un entregable almacenable.  
**Compatibilidad con lo existente:** Máxima — no requiere ninguna integración nueva.

---

## Recomendación de punto de entrada

Sin conocer el estado exacto del desarrollo actual, la secuencia que genera mayor aprendizaje con menor riesgo es:

1. **Validar el concepto con Propuesta C** — un caso real, artifact inline, sin infraestructura adicional.
2. **Con base en eso, resolver las tensiones 1, 2 y 3** — qué tipo de prototipo genera valor real para Jess/Farid.
3. **Luego decidir plataforma y ownership** (tensiones 4 y 5) con evidencia de uso real, no supuestos.

Este orden evita invertir en integración técnica antes de confirmar que la capa visual resuelve el problema que se busca resolver.

---

## Notas finales

Este brief es una propuesta de exploración, no un plan de implementación. Las decisiones finales sobre arquitectura, plataforma y ownership corresponden al equipo técnico con visibilidad completa del desarrollo existente. El objetivo es abrir la conversación con contexto suficiente para que esas decisiones puedan tomarse informadas.

