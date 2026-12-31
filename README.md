# amigos-del-futbol-ui

Overlays propios del live de TikTok de Amigos del Fútbol (@cj.soccer7), cargados como fuente «Enlace» en TikTok LIVE Studio. Se relaciona con `amigos-del-futbol-content` (marca, piezas y documentación del canal).

## Cómo funciona
- Páginas HTML estáticas, sin dependencias ni servidor: GitHub Pages solo las sirve.
- Los datos del live llegan por la API de eventos de **TikFinity Desktop** (`ws://localhost:21213/`), que corre en el mismo Mac. Si TikFinity no está abierto, la página no muestra datos.
- No guardan nada fuera del navegador de LIVE Studio (solo `localStorage` para no perder el ranking si la fuente se recarga).

## Páginas
| Página | Tamaño de la fuente | Qué hace |
|---|---|---|
| `top3.html` | 900×80 | Top 3 de likes del live con la marca (versión suelta) |
| `live.html` | 1080×1920 (todo el lienzo, «Ajustar») | Todos los módulos, cada uno en su panel del overlay v8 |

### Módulos de `live.html` (`?modulos=top3,batalla,bienvenida,tribuna,golazo`, por defecto todos)
- **top3**: Top 3 de likes en el panel «TOP 3 DEL LIVE».
- **batalla**: el chat comenta un equipo (lista cerrada; dos listas: **clubes** —Real Madrid, Barça, PSG, Arsenal— y **selecciones** —Colombia, Argentina, Brasil, Francia—; la inicial se elige con `?lista=clubes|selecciones`, por defecto clubes) y cada comentario suma 1 punto (máximo uno cada 4 s por persona); cada 10 taps de quien ya eligió suman 1 más. Gana el primero que llega a la meta (`?meta=25`) o, si nadie llega, el que va primero cuando se acaba la ronda (`?ronda=10`, en minutos; corre desde el primer voto y se ve en el reloj). Si al final hay empate, se juega 1 minuto de prórroga. Debajo de los equipos queda siempre una cinta con la consigna y el saludo.
- **bienvenida**: «¡Bienvenido a la cancha, @usuario!» 3 s, una vez por persona, máximo 3 en cola.
- **golazo**: cada vez que una persona junta 300 likes (`?cada=300`, igual que el evento de TikFinity), su foto de perfil entra al arco como balón con la estela de la marca, «¡GOLAZO! @usuario · 300 LIKES ❤» y confeti; 4,5 s, máximo 3 en cola. La voz la sigue poniendo TikFinity.
- **tribuna**: el marco de la barra de gol brilla y los reflectores parpadean según los taps por segundo; corazones suben por la columna derecha, fuera del juego.

### Comandos (solo desde la cuenta `?host=`, por defecto cj.soccer7, escritos en el chat del live)
- `!clubes` / `!selecciones`: cambia a esa lista y reinicia la batalla (para juegos con clubes o solo con selecciones).
- `!reset`: reinicia la batalla.
- `!equipos Nacional, Millonarios, América, Junior`: equipos a mano (2 a 4). Si el nombre está en el catálogo de `live.html` (clubes grandes, colombianos y ~14 selecciones), toma su color y sus apodos (p. ej. «millos», «albiceleste», «brazil»); si no, cuenta el nombre tal cual.
- `!top reset`: reinicia el Top 3 y la cuenta del golazo.

Parámetros: `?debug=1` (estado de la conexión), `?demo=1` (datos falsos para probar el diseño), `?reset=1` (empieza de cero).

## Seguridad
- Sin secretos ni identificadores de cuenta en el código.
- Todo lo que viene del live se inserta con `textContent`; fotos solo desde dominios de TikTok; CSP en cada página.
- En pantalla solo salen nombres de usuario y palabras de listas cerradas, nunca el texto libre del chat.

## Convenciones
Proyecto `amigos-del-futbol` · capa `ui`. Convenciones de la organización: repo `playbook`, archivo `CONVENCIONES.md`. Los issues del proyecto van en `amigos-del-futbol-content`.

## Fuente
`top3.html` y `live.html` llevan embebida la tipografía **Anton** (Copyright 2020 The Anton Project Authors), con licencia SIL Open Font License 1.1: ver `OFL-Anton.txt`.
