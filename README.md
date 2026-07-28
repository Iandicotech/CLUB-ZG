# Club Zegucom Landing

Landing en un solo HTML para presentar Club ZG y un minijuego simple de ZUMI.

## Archivos

- `club-zegucom-propuesta.html`: página completa, estilos y juego.
- `src/img/cb_logo.png`: logo/escudo usado por la landing, si se mantiene esa ruta.
- Las imágenes de marcas y secciones se cargan desde `zegucom.com.mx`.

## Cómo abrirlo

Abrir `club-zegucom-propuesta.html` directo en el navegador.

Si algo no carga por rutas locales, levantar una vista rápida con cualquier servidor estático, por ejemplo:

```bash
npx serve .
```

## Juego

Controles en PC:

- Flechas o `A/D` para moverte.
- Espacio o flecha arriba para saltar.

En móvil/tablet aparecen controles táctiles dentro del juego y botón de pantalla completa.

Al morir se reinicia el intento:

- monedas a `0/4`
- beneficios bloqueados
- ZUMI vuelve al inicio

## Sprites

El sprite sheet está embebido en el HTML. La cuadrícula actual usa:

- 4 columnas
- 6 filas
- fila 1: idle izquierda
- fila 2: idle derecha
- fila 3: salto derecha
- fila 4: salto izquierda
- fila 5: correr derecha
- fila 6: correr izquierda

Si se cambia el sprite, debe respetar esa misma distribución o ajustar `spriteGrid` en el script.

## Para editar

Lo más probable que se cambie seguido:

- textos de beneficios
- precios de membresías
- links de marcas
- imagen de capacitaciones
- posiciones de monedas, plataformas y peligros del nivel

Todo eso está dentro del mismo HTML.
