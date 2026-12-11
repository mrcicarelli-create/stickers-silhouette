# Hoja de stickers para Silhouette

App web para armar una hoja A4 de stickers para imprimir y cortar con un plotter Silhouette (Silhouette Studio).

**Usala acá:** https://mrcicarelli-create.github.io/stickers-silhouette/

## Qué hace
- Acepta PNG, JPG, WEBP, SVG o PDF (primera página).
- Hojas surtidas: cargá varias imágenes y elegí cuántas querés de cada una (vacío = completar la hoja).
- Formas: redonda, cuadrada, rectangular (con puntas rectas o redondeadas) o siguiendo el contorno de la imagen (con 1 mm de sangrado).
- Nunca deforma la imagen; con una sola medida alcanza (por defecto 4 cm).
- Acomoda la mayor cantidad posible de stickers con 2,5 mm de separación (prueba grilla recta, panal y stickers alternados dados vuelta).
- Marcas de registro Silhouette Tipo 1: largo 20 mm, grosor 0,5 mm, inset 10 mm.
- Si la imagen tiene poca resolución, la reescala, separa los colores planos y alisa los bordes.
- Descarga: PNG A4 a 300 dpi con y sin marcas, DXF de corte (mm, origen abajo a la izquierda) y vista previa, sueltos o en un ZIP.

Todo se procesa en el navegador: las imágenes no se suben a ningún servidor.

## En Silhouette Studio
1. Diseño de página: A4.
2. Marcas de registro: Tipo 1, largo 20 mm, grosor 0,5 mm, inset 10 mm.
3. Importar el PNG y ponerle 210 × 297 mm en la posición 0, 0.
4. Importar el DXF y ubicarlo en la posición X, Y que indica la app (Studio lo acomoda por sus líneas, no por la hoja, así que no va en 0, 0).
5. Imprimir al 100 %.
6. Cortar solo las líneas del DXF (la imagen, "Sin corte").
