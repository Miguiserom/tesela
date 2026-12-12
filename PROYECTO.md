# Tesela — generador local de patrones sin costura

## Qué es

Tesela es una pequeña herramienta de creative coding que genera módulos visuales cuadrados y los exporta como PNG. La aplicación funciona al abrir un único archivo HTML en el navegador.

## Problema que resuelve

Crear un fondo repetible suele exigir una herramienta de diseño más grande o conocimientos de dibujo vectorial. Tesela reduce el proceso a una semilla, una forma, una densidad y una paleta; cada elección produce un módulo reproducible que se puede usar como fondo o estampa.

## Investigación y selección

Se consideraron cuatro ideas construibles en una o dos sesiones:

- **Tesela:** generador de patrones repetibles con exportación PNG. Se eligió por su uso directo en fondos, portadas y materiales gráficos, y porque permite validar la repetición con un prototipo acotado.
- **Conversor de imagen a patrón de cuentas pixelado:** útil para crear gráficos imprimibles, pero la cuantización de colores y las paletas específicas amplían demasiado el alcance inicial.
- **Generador de puntadas ornamentales:** puede producir patrones de bordado atractivos, pero su público y sus convenciones son más especializados.
- **Estudio de arte generativo por capas:** ofrece más variedad, aunque mezcla demasiados efectos y controles para un producto de una sesión.

La elección se apoya en ejemplos de generadores con semillas y exportación de imagen listados en [GitHub Topics: pattern-generator](https://github.com/topics/pattern-generator), en las opciones de dibujo para canvas descritas por [GenerativeArt.io](https://generativeart.io/tooling.html) y en el flujo local con exportación PNG de [Digital Art Center](https://cloudmaking.co.uk/apps/digital-art-app).

## Decisiones de diseño

- **Un solo `index.html`:** mantiene el producto ligero y permite abrirlo sin instalación ni servidor.
- **Aleatoriedad determinista:** una función pseudoaleatoria con semilla reproduce el mismo dibujo cuando los controles no cambian.
- **Cuatro familias:** Pétalos, Órbitas, Rombos y Ondas.
- **Cuatro paletas y densidad variable:** ofrecen combinaciones distintas sin convertir la interfaz en un editor complejo.
- **Repetición por celdas:** cada motivo se mantiene dentro de su celda; el fondo uniforme del perímetro hace que el módulo encaje al repetirse.
- **Exportación independiente de la vista:** el módulo puede descargarse a 720, 1080 o 1440 píxeles sin cambiar la composición visible.
- **Privacidad y acceso:** el dibujo se calcula en el navegador; la interfaz se adapta a móviles y los controles tienen etiquetas y estados accesibles.

## Boceto y problemas resueltos

- El boceto de 288 × 288 píxeles confirmó que una baldosa podía repetirse con los cuatro bordes de píxel coincidentes y descargarse como PNG.
- La primera captura mostró el nombre y la dimensión de la baldosa en una misma línea. Se cambió la tarjeta superpuesta a dos líneas para evitar el solapamiento.
- La familia Ondas repetía trazos demasiado parecidos. Se añadió variación determinista de fase, amplitud y frecuencia para cada celda.
- La densidad alta reduce el tamaño de los motivos; se mantuvo el rango de 3 × 3 a 9 × 9 para conservar control sin añadir parámetros innecesarios.

## Auditoría

- [x] Abre desde `file://` en Chromium sin servidor ni dependencias.
- [x] Las cuatro familias y cuatro paletas conservan los bordes repetibles en densidades 3, 5 y 9 (48 combinaciones comprobadas).
- [x] La misma semilla y los mismos controles producen el mismo PNG; cambiar la semilla cambia el dibujo.
- [x] El archivo descargado tiene firma PNG y dimensiones verificadas de 1440 × 1440 píxeles; el boceto y la prueba previa validaron también 720 × 720.
- [x] La entrada HTML se muestra como texto y no crea elementos; no hubo errores JavaScript.
- [x] En ventanas de 390 y 320 píxeles no aparece desbordamiento horizontal.
- [x] Se revisó la vista por captura de pantalla tras corregir la tarjeta superpuesta.

## Estado

**COMPLETADO.** La aplicación, su guía de uso y esta memoria de construcción están listas en la carpeta `tesela/`.

En la siguiente ejecución, leer `ESTADO.md`. No queda un proyecto activo; empezar por la Fase 1. No subir el proyecto a GitHub ni crear o actualizar una memoria en Notion, de acuerdo con la instrucción vigente.
