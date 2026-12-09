# Crear un visor con MapLibre y teselas vectoriales

MapLibre dibuja en el navegador teselas vectoriales: pequeños paquetes de geometrías y atributos que se solicitan según el área y el zoom. Martin y TileServer GL Light pueden servir esas teselas. En esta guía probarás la fuente de Martin publicada en la UAB y la fuente de TileServer GL Light local usada en las prácticas de SDis.

> **Importante:** una tabla de PostGIS no aparece automáticamente en el servidor UAB. Martin muestra las tablas espaciales que el equipo ha publicado y a las que se han dado permisos. Comprueba primero el catálogo.

## Qué necesitas

- Un navegador moderno con WebGL.
- Un editor de texto y una terminal.
- Internet para MapLibre y el estilo de mapa base del ejemplo.
- Para la opción local: los archivos MBTiles y `config.json` de la práctica de SDis, y Node.js/npm preparado según esa guía.

## Paso 1. Elige dónde se sirve la capa

### Opción A: Martin de la UAB

Abre el catálogo de Martin:

```text
http://158.109.149.79/martin/catalog
```

Busca una fuente de tu grupo. El ejemplo que aparece en la guía del servidor es:

```text
http://158.109.149.79/martin/grup1.public.barris.geom
```

La URL de la fuente devuelve un TileJSON, un documento JSON con información de la capa. Si tu grupo tiene otro prefijo o tabla, copia el identificador exacto del catálogo. También puedes abrir la URL de la fuente en el navegador y confirmar que devuelve JSON. En `vector_layers`, anota el valor `id`; ese será `source-layer`.

### Opción B: TileServer GL Light en tu equipo

Sigue la guía de SDis para colocar los MBTiles y `config.json` en una carpeta de trabajo. Abre una terminal en esa carpeta y ejecuta:

```bash
npx tileserver-gl-light --config config.json --port 8081
```

Deja la terminal abierta. Para la práctica de SDis, comprueba estos TileJSON:

```text
http://localhost:8081/data/puntos.json
http://localhost:8081/data/accidentes.json
```

Deben devolver JSON. Si el servidor dice que falta un MBTiles, comprueba que los archivos declarados por `config.json` están en la carpeta correcta. Si el puerto 8081 está ocupado, elige otro puerto y cambia también el número en las URL del visor.

## Paso 2. Selecciona la fuente en el visor

Descarga [el ejemplo MapLibre](descargas/visor-maplibre.html) y guárdalo como `maplibre.html` en una carpeta de trabajo. Si solo quieres verlo, puedes [abrir el HTML en el navegador](descargas/visor-maplibre.html). Abre el archivo descargado en el editor. En las primeras líneas del módulo verás las URL de los dos servidores. Para usar Martin, deja activa esta línea y comenta la de TileServer:

```js
const tileJSON = martinTileJSON;
// const tileJSON = 'http://localhost:8081/data/puntos.json';
```

Para usar TileServer GL Light, haz lo contrario y elige `puntos` o `accidentes`:

```js
// const tileJSON = martinTileJSON;
const tileJSON = 'http://localhost:8081/data/puntos.json';
```

En JavaScript no puede haber dos constantes activas con el mismo nombre. Asegúrate de que solo una línea `const tileJSON = ...` quede sin `//`.

> Si usas `localhost`, el navegador y TileServer GL Light deben estar en el mismo equipo. Para abrir el visor desde otro equipo, sustituye `localhost` por la IP/nombre del equipo que ejecuta TileServer y asegúrate de que permite conexiones en el puerto elegido.

## Paso 3. Sirve y abre el HTML

Desde la carpeta del proyecto, inicia un servidor web para la página:

```bash
python -m http.server 8000
```

Si es necesario, prueba `python3 -m http.server 8000`. Deja la terminal abierta y visita:

```text
http://localhost:8000/maplibre.html
```

No abras el archivo con doble clic (`file://`): la página consulta servicios web y el navegador puede bloquear esas peticiones.

## Paso 4. Entiende el código que conecta la fuente

El archivo se divide en cuatro partes: `<head>` configura idioma, título, móvil y la hoja de estilos MapLibre; `<style>` da tamaño al encabezado y al `#map`; `<body>` contiene el encabezado, aviso de error y el `div` donde aparece el mapa; y `<script type="module">` importa MapLibre y ejecuta el visor. El `id="map"` debe coincidir con `container: 'map'`.

### A. Importar MapLibre y elegir el TileJSON

```js
import * as maplibregl from 'https://unpkg.com/maplibre-gl@6.21.0/dist/maplibre-gl.mjs';
const martinTileJSON = 'http://158.109.149.79/martin/grup1.public.barris.geom';
const tileJSON = 'http://localhost:8081/data/puntos.json';
```

La primera línea carga la biblioteca. Las otras son direcciones de texto. Deja activa una sola asignación `const tileJSON`: Martin para la fuente UAB, o la URL de TileServer para los datos locales. El TileJSON es un documento JSON que describe cómo pedir las teselas.

### B. Solicitar metadatos de la fuente

```js
const response = await fetch(tileJSON);
const metadata = await response.json();
const sourceLayer = metadata.vector_layers?.[0]?.id;
```

`fetch` consulta el servicio, `await` espera la respuesta, y `response.json()` la convierte en datos que JavaScript puede leer. `vector_layers[0].id` obtiene el nombre interno de la capa. Si no se recibe un TileJSON válido, el ejemplo presenta un mensaje de error.

### C. Crear el mapa y registrar los datos

```js
const map = new maplibregl.Map({
  container: 'map',
  style: 'https://tiles.openfreemap.org/styles/positron',
  center: [2.15, 41.38],
  zoom: 10
});
map.addSource('datos', { type: 'vector', url: tileJSON });
```

`container` enlaza el mapa con el `div`. `style` define el mapa base; es independiente de los datos. MapLibre usa `[longitud, latitud]` para `center` (Leaflet usa el orden contrario). `addSource` registra las teselas con el nombre local `datos`.

### D. Dibujar y dar estilo a la capa

```js
map.addLayer({
  id: 'datos-puntos', type: 'circle', source: 'datos',
  'source-layer': sourceLayer,
  paint: { 'circle-radius': 5, 'circle-color': '#d1495b' }
});
```

`id` identifica esta capa en el visor. `type` decide cómo se dibuja: `circle` para puntos, `line` para líneas o `fill` para polígonos. `source` enlaza con la fuente registrada antes. `source-layer` debe coincidir con el valor `id` de `vector_layers` del TileJSON. `paint` define propiedades visuales como color y tamaño.

### E. Controles, consulta y encuadre

`map.addControl` añade botones de zoom y escala. El bloque `map.on('click', 'datos-puntos', ...)` responde al clic sobre una entidad y muestra algunos atributos en una ventana emergente. El bucle limita el texto a diez atributos. `fitBounds` intenta encuadrar los límites que informa el TileJSON; si no existen, se usa el `center` y `zoom` iniciales.



## Paso 5. Adapta el visor a tu proyecto

1. Cambia la vista inicial para que muestre tu área de estudio. Si el TileJSON incluye `bounds`, el ejemplo intenta encuadrarlos automáticamente.
2. Define una jerarquía: ¿qué capa debe destacar para responder la pregunta del proyecto?
3. Ajusta color, tamaño, opacidad y contorno según el tipo de dato y el fondo.
4. Añade las capas necesarias repitiendo el patrón `addSource` + `addLayer` con IDs distintos.
5. Conserva la consulta al pulsar solo si resulta útil para interpretar atributos; decide qué campos son relevantes y legibles.
6. Añade título, leyenda, fuentes, fecha de los datos y atribución del mapa base.
7. Prueba zooms distintos, pantallas pequeñas y una conexión lenta.

No uses la misma simbología para puntos, líneas y polígonos. Si una tabla contiene polígonos, el ejemplo de círculos no dibujará su forma correctamente: cambia el tipo de capa y los campos de `paint` según la geometría.

## Si algo no funciona

- **El TileJSON no abre:** comprueba si el servidor está activo, la dirección y el puerto. Para UAB, vuelve a abrir el catálogo. Para local, revisa la terminal donde arrancaste TileServer.
- **Error CORS:** el servidor debe permitir que la página solicite TileJSON y teselas desde su origen. Revisa Console/Network; no es un error de estilo.
- **Mapa base visible, datos ausentes:** abre el TileJSON y confirma que `vector_layers` contiene un `id`. Comprueba que el servicio realmente tiene teselas para esa extensión y geometría.
- **Ves puntos para una capa que debería ser poligonal:** cambia `type: 'circle'` por `type: 'fill'` y adapta `paint`.
- **No carga el mapa base:** el estilo del ejemplo procede de OpenFreeMap y es independiente de Martin/TileServer. Sin mapa base, revisa la conexión a Internet o usa un estilo permitido por la práctica.
- **Desde otro ordenador no llega a TileServer:** `localhost` se refiere al ordenador que abre la página. Sustitúyelo por la dirección del equipo que sirve TileServer.

## Prompt para pedir ayuda a un LLM

> Estoy creando para el proyecto [tema] un visor con MapLibre GL JS y teselas vectoriales. La pregunta cartográfica es [pregunta], el público [público]. Uso [Martin UAB/TileServer GL local] y este es mi TileJSON (sin credenciales): [URL]. Su `vector_layers` indica [id y geometría]. Ayúdame a cambiar el ejemplo `maplibre.html` paso a paso para representar esta capa correctamente, con una simbología legible, un encuadre apropiado y una leyenda que explique el mapa. Explica qué líneas cambiar y qué debo comprobar tras cada cambio. No inventes campos ni asumas que los datos son puntos; pregunta si falta información. Mantén las atribuciones y no incluyas secretos.

### Usa la IA como apoyo, no como sustituto

Pide mejoras concretas y pequeñas. Si el LLM devuelve una página completa, compárala con el ejemplo, identifica qué cambió y prueba una parte cada vez. Contrasta los nombres de capa, atributos y fuentes con el catálogo/TileJSON y los datos reales del proyecto.
