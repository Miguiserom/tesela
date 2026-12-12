# Tesela

Tesela es un generador de patrones repetibles que funciona localmente en el navegador. Crea estampas a partir de una semilla, una familia de formas, una densidad y una paleta; después descarga el módulo cuadrado como PNG.

![Vista previa de Tesela](./captura.png)

## Uso

1. Abre `index.html` en un navegador moderno. No requiere instalación, servidor ni conexión a Internet.
2. Escribe una semilla o pulsa el botón de variación. La misma semilla con los mismos controles reproduce el mismo patrón.
3. Elige una familia —Pétalos, Órbitas, Rombos u Ondas—, una densidad y una paleta.
4. Selecciona el tamaño de salida y pulsa **Descargar patrón PNG**.

El archivo exportado es un módulo cuadrado de 720, 1080 o 1440 píxeles. Al repetirlo, sus bordes coinciden.

## Privacidad

El dibujo se calcula dentro de la página. Tesela no solicita permisos, no carga librerías externas y no envía datos a ningún servidor. Los controles vuelven a sus valores iniciales al recargar la página.

## Archivos

- `index.html`: aplicación completa, estilos y código incluidos.
- `captura.png`: vista previa de la interfaz.
- `PROYECTO.md`: decisiones, investigación, auditoría y estado de construcción.
