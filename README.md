# Preguntas Regenera360

Página para que los alumnos de cada clase de Regenera360 dejen sus preguntas y voten por las que comparten.

- **Alumnos:** `https://dsuarezcganregen.github.io/preguntas-regenera360/?c=<clase>`
- **Administración:** `https://dsuarezcganregen.github.io/preguntas-regenera360/admin.html`
- **Pantalla para Zoom:** `https://dsuarezcganregen.github.io/preguntas-regenera360/sesion.html?c=<clase>` (se abre desde la administración)

- **Encuesta de precios de sal (Jauría):** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-sal/`
- **Respuestas de la encuesta:** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-sal/admin.html`

- **Encuesta de cabras (Centauros de Solum):** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-caprinos/`
- **Respuestas de la encuesta de cabras:** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-caprinos/admin.html`

- **Encuesta de salida de El punto del pasto:** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-punto-pasto/`
- **Respuestas de El punto del pasto:** `https://dsuarezcganregen.github.io/preguntas-regenera360/encuesta-punto-pasto/admin.html`

## Cómo funciona

- Cada clase tiene su enlace, fecha de apertura y fecha de cierre. Antes de abrir, el enlace muestra cuándo abre; después de cerrar, queda en solo lectura.
- Los alumnos ponen nombre y pregunta, sin crear cuenta. El voto se cuenta uno por pregunta por navegador.
- Solo daniel@ganaderiaregenerativa.com entra a la administración: crea, archiva y borra clases, marca preguntas como respondidas, marca las que no son del tema, las manda a otra clase, junta las repetidas y descarga en CSV.
- Las preguntas fuera de tema van a la bandeja "Preguntas por ubicar" hasta que se elige su clase. Llegan con sus votos y el alumno ve de dónde venían.
- Cada clase muestra arriba el resumen de su sesión (las clases que cierran a la misma hora son una sola sesión), con orden sugerido por tema y botón para compartirlo por WhatsApp.
- La pantalla para Zoom muestra una pregunta a la vez, juntando todas las clases de la sesión, de la más votada a la menos votada, sin las fuera de tema ni las repetidas.

## Encuesta de precios de sal

Para el taller Saladero Inteligente. Cada ganadero de la Jauría Regenerativa deja su país, la moneda en que paga, cómo da la sal, el precio y el tamaño del costal de su sal mineral y de su sal marina, y dónde las compra. Al enviar, la página le dice cuántas veces más le cuesta el kilo de mineral que el de sal marina. Las respuestas van a la tabla `encuesta_sal`: cualquiera puede responder, solo daniel@ganaderiaregenerativa.com las ve. En la administración salen las medianas por país y se descargan en CSV.

## Encuesta de cabras

Para validar con los Centauros de Solum el curso en línea de cabras con Antonio Tucci, después de la sesión del 6 de diciembre de 2026. Pide nombre, si vieron la sesión (quien no la vio se brinca ese bloque), qué ideas les movieron, qué tanto lo llevan a su rancho, su relación con las cabras, qué les frena, qué curso y qué temas quieren, formato, precio y qué harían si sale. Las respuestas van a la tabla `encuesta_caprinos`: cualquiera puede responder, solo daniel@ganaderiaregenerativa.com las ve. En la administración salen los conteos por pregunta, lo que escribieron y la descarga en CSV.

## Encuesta de salida de El punto del pasto

Para los inscritos del taller en vivo del 10 de diciembre de 2026. Califica el taller, el tema, la presentación (diapositivas, explicación, duración, ritmo, preguntas, audio y video), la inscripción y los avisos (pago, enlace de Zoom, horario) y lo que quieren para el próximo taller, con espacio para un testimonio y permiso para publicarlo. El nombre es opcional. Las respuestas van a la tabla `encuesta_punto_pasto`: cualquiera puede responder, solo daniel@ganaderiaregenerativa.com las ve. En la administración salen los conteos por pregunta, lo que escribieron y la descarga en CSV.

## Tareas automáticas

- **Resumen antes de la sesión** (tarea programada de Claude, todos los días a las 12:05 hora de México): cuando una clase acaba de cerrar, agrupa sus preguntas por tema, sugiere repetidas y fuera de tema (Daniel confirma en la administración), te avisa al teléfono y guarda las preguntas en el "REGENERA360 — Banco de preguntas". Después de la sesión pone al día el banco con las respondidas.
- **Mantener Supabase activo** (`.github/workflows/mantener-activo.yml`): consulta la base dos veces al día para que Supabase no pause el proyecto, y deja una nota mensual para que GitHub no apague la tarea.

## Dónde viven los datos

Supabase, proyecto "Preguntas Regenera360". La clave en `config.js` es la pública y solo permite lo que las reglas de la base dejan.
