# Paola · Moto Run
Juego de saltos en una moto roja y blanca para iPhone y PC.

- Toca o pulsa espacio/↑ para saltar; un segundo toque permite doble salto.
- La velocidad aumenta al superar obstáculos, con un límite y espacios jugables.
- Ambas ruedas giran según la velocidad, también en el aire. Horquilla, escape, frenos y basculante permanecen fijos.
- Paola tiene imágenes distintas para conducir, saltar y caer de la moto.
- Pausa con el botón, P o Escape. Salir de la pestaña pausa automáticamente.
- Sonido opcional, récord local, galería para ver las poses y reinicio.
- Motor con paso fijo de 120 Hz, independiente de la frecuencia de pantalla.

## Ejecutar y probar
`python -m http.server 8000`, luego abrir http://localhost:8000.
`npm test` ejecuta las pruebas de física.

## Arte
Imágenes de Paola creadas con ImageGen integrado usando el sprite original como referencia: conserva físico, rostro, cabello castaño, chaqueta y pantalón denim, blusa amarilla y tenis verdes. La moto es roja y blanca. Sprites detallados de 1536 × 1024 píxeles con transparencia, convertidos a WebP.

Prompts: conducir montada en moto roja y blanca, vista lateral derecha; saltar manteniendo mujer y moto con la rueda delantera elevada y una pose distinta; caer fuera del asiento junto a la moto de lado, sin heridas gráficas. Conservación estricta de identidad, físico y ropa entre poses.

Los seis obstáculos son cono, barrera, goma, caja, piedras y zafacón, generados como atlas ilustrado de carretera. Las imágenes anteriores de patineta se conservan en el historial y como recursos anteriores.

## Icono y pantalla de inicio en iPhone
Abre https://fravier3.github.io/JuegoPao/ en Safari, pulsa Compartir y elige **Añadir a pantalla de inicio**. El acceso se llama Moto Run y usa el icono de la moto roja y blanca. Si ya tenías un acceso con el icono anterior, elimínalo de la pantalla de inicio y vuelve a añadirlo desde Safari.

Icono creado con ImageGen integrado. Prompt: icono cuadrado de juego móvil con una moto deportiva roja y blanca en perspectiva de tres cuartos, render 3D pulido, fondo azul profundo, silueta legible a tamaño pequeño, sin piloto, texto ni marcas. PNG opaco a sangre, sin esquinas redondeadas incorporadas.

Archivos: `icons/moto-1024.png` (original), `icons/moto-180.png` (iPhone), `icons/moto-192.png`, `icons/moto-512.png` y `icons/moto-32.png`. El manifiesto abre el juego en modo independiente.
