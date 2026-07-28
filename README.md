# Club Zegucom Landing

Landing estatica para Club ZG con un minijuego de ZUMI.

## Listo para Vercel

Subir esta carpeta completa a Vercel.

Vercel debe tomar `index.html` como entrada principal. No necesita build ni dependencias.

Archivos importantes:

- `index.html`: version lista para publicar.
- `club-zegucom-propuesta.html`: copia de trabajo con el mismo contenido.
- `src/img/cb_logo.png`: logo local usado en la pagina.
- `vercel.json`: configuracion minima para URLs limpias.

## Antes de publicar

Revisar que exista:

- `index.html`
- `vercel.json`
- carpeta `src/img`

Tambien revisar que las imagenes externas de `zegucom.com.mx` carguen bien.

## Juego

Controles en PC:

- Flechas o `A/D` para moverte.
- Espacio o flecha arriba para saltar.

En movil/tablet aparecen controles tactiles dentro del juego y boton de pantalla completa.

El juego tiene 4 niveles largos. En cada nivel hay que recoger todas las monedas y llegar a la meta para desbloquear un beneficio. El boton del beneficio avanza al siguiente nivel.

Ambientes del juego:

- nivel 1: dia
- nivel 2: noche
- nivel 3: cueva
- nivel 4: lava

Al morir se reinicia el intento del nivel actual:

- monedas a `0/4`
- ZUMI vuelve al inicio

## Sprites

El sprite sheet esta embebido en el HTML.

La cuadricula actual usa:

- 4 columnas
- 6 filas
- fila 1: idle izquierda
- fila 2: idle derecha
- fila 3: salto derecha
- fila 4: salto izquierda
- fila 5: correr derecha
- fila 6: correr izquierda

Si se cambia el sprite, mantener esa distribucion o ajustar `spriteGrid` dentro del script.

## Editar rapido

Todo vive en el HTML:

- beneficios
- membresias
- marcas
- imagenes
- monedas
- plataformas
- peligros del nivel
