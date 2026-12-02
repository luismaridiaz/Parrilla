# Parrilla · Campeonato de carreras

Juego de carreras en un solo HTML (WebGL): campeonato de 8 rondas, daños, desgaste, boxes, clima, fantasma, 2 jugadores (pantalla partida o 2 móviles por WebRTC).

Abrir `index.html` (o publicar en GitHub Pages/Netlify). El modo "2 móviles" necesita servirse desde la propia web, no dentro de un iframe.

## Código fuente
`src/` contiene las partes (`parts/`), los motores (`motores/`) y `build.py`.
Para regenerar el HTML único: `cd src && python3 build.py pub` y copiar `parrilla_pub.html` como `index.html` (sin `pub` incluye depuración: `parrilla.html`).
