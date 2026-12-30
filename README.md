# amigos-del-futbol-ui

Overlays propios del live de TikTok de Amigos del Fútbol (@cj.soccer7), cargados como fuente «Enlace» en TikTok LIVE Studio. Se relaciona con `amigos-del-futbol-content` (marca, piezas y documentación del canal).

## Cómo funciona
- Páginas HTML estáticas, sin dependencias ni servidor: GitHub Pages solo las sirve.
- Los datos del live llegan por la API de eventos de **TikFinity Desktop** (`ws://localhost:21213/`), que corre en el mismo Mac. Si TikFinity no está abierto, la página no muestra datos.
- No guardan nada fuera del navegador de LIVE Studio (solo `localStorage` para no perder el ranking si la fuente se recarga).

## Páginas
| Página | Tamaño de la fuente | Qué hace |
|---|---|---|
| `top3.html` | 900×80 | Top 3 de likes del live con la marca |

Parámetros: `?debug=1` (estado de la conexión), `?demo=1` (datos falsos para probar el diseño), `?reset=1` (empieza de cero).

## Seguridad
- Sin secretos ni identificadores de cuenta en el código.
- Todo lo que viene del live se inserta con `textContent`; fotos solo desde dominios de TikTok; CSP en cada página.
- En pantalla solo salen nombres de usuario y palabras de listas cerradas, nunca el texto libre del chat.

## Convenciones
Proyecto `amigos-del-futbol` · capa `ui`. Convenciones de la organización: repo `playbook`, archivo `CONVENCIONES.md`. Los issues del proyecto van en `amigos-del-futbol-content`.

## Fuente
`top3.html` lleva embebida la tipografía **Anton** (Copyright 2020 The Anton Project Authors), con licencia SIL Open Font License 1.1: ver `OFL-Anton.txt`.
