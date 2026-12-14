# Test Óptico-Optometrista

App web para practicar los exámenes tipo test de la oposición de óptico-optometrista. Se instala en el iPhone desde Safari y funciona sin conexión.

## Instalar en el iPhone

1. Abre la dirección de la app en **Safari**.
2. Pulsa el botón **Compartir** y luego **Añadir a pantalla de inicio**.
3. Abre la app desde el icono del foróptero.

## Qué incluye

- 329 preguntas de exámenes oficiales con las respuestas de su plantilla oficial: Murcia (SMS, 2023), Valencia (2023) y Extremadura (SES, 2025). No se incluyen las preguntas anuladas ni las que necesitan una imagen.
- 84 preguntas de repaso redactadas por Claude, que conviene contrastar con el temario.
- Test por tema concreto (1–39 y temario común), por varios temas o de todo el temario.
- Barras de progreso: temario que controlas y preguntas acertadas.
- Modo práctica (corrección al momento) y simulacro (con cronómetro y penalización).
- Diagnóstico por temas tras cada test: aprendido, repasar y no lo controlas.
- Posibilidad de añadir tus propias preguntas.

## Añadir preguntas al banco

Edita `questions.json`. Cada pregunta tiene esta forma:

```json
{"id":"mu1","s":"Murcia (SMS) 2023","n":1,"t":"ref","q":"Enunciado","o":["A","B","C","D"],"a":2}
```

`t` es el código del bloque (ver `blocks`), `a` es la posición de la respuesta correcta empezando en 0.
