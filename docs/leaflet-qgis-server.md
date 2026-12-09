# Crear un visor con Leaflet y QGIS Server

Esta guía crea un mapa web sencillo y añade capas WMS de un proyecto de QGIS. QGIS Server prepara las imágenes del mapa; Leaflet las muestra y permite desplazarse, acercar y elegir capas.

Sigue los pasos en orden. Hay dos opciones para el servidor: uno local para practicar, o el servidor compartido de la UAB si el proyecto ya está publicado allí.

## Qué necesitas

- El proyecto QGIS que quieres mostrar y saber qué capas contiene.
- Acceso a un QGIS Server local **o** a un proyecto publicado en el servidor UAB.
- Un editor de texto (por ejemplo, VS Code) y un navegador.
- Conexión a Internet para cargar Leaflet desde su CDN.

No necesitas instalar un servidor web para QGIS Server si usas el de la UAB. Para abrir el HTML como página web, sí conviene usar el servidor local de Python incluido en estos pasos.

## Paso 1. Comprueba la dirección del servicio

### Opción A: QGIS Server local

Usa la URL que te haya preparado el profesor o la que configuraste en la práctica. El ejemplo de Windows que ya aparece en [`index.html`](../index.html) tiene esta forma:

```text
http://localhost/cgi-bin/qgis_mapserv.fcgi.exe?map=D:/SDIS/MyProject2024/mun_com.qgs
```

La parte `map=...` es la ruta del fichero de proyecto **vista por el servidor**. Si tu instalación usa otra dirección, cambia el ejemplo completo por la URL que funcione en tu equipo. El servidor local puede usar `localhost`, una IP o una ruta distinta según la instalación.

### Opción B: QGIS Server de la UAB

El proyecto de ejemplo documentado en el servidor es `municipios.qgz`:

```text
http://158.109.149.79/qgis-server/?MAP=/projects/municipios.qgz
```

Esta URL solo funciona con proyectos que el administrador haya colocado en la carpeta publicada. Para ver los nombres de las capas del proyecto, abre esta dirección en el navegador:

```text
http://158.109.149.79/qgis-server/?MAP=/projects/municipios.qgz&SERVICE=WMS&REQUEST=GetCapabilities
```

Debe aparecer un documento XML. Busca los valores de `Name` de cada capa (no confundas el nombre visible, `Title`, con el identificador `Name`). Si el proyecto de tu grupo tiene otro nombre, sustituye `municipios.qgz` por el nombre/ruta publicada que te haya indicado el profesor. Un proyecto guardado en tu PC no aparece en el servidor UAB por sí solo.

## Paso 2. Abre el ejemplo

Descarga [el ejemplo Leaflet](descargas/visor-leaflet.html) y guárdalo como `index.html` en una carpeta nueva. Si solo quieres verlo, también puedes [abrir el HTML en el navegador](descargas/visor-leaflet.html). En la sección JavaScript verás las dos direcciones. Elige una cambiando esta línea:

```js
const wmsUrl = urlWMSUAB;
```

Para trabajar con QGIS Server local, cámbiala por:

```js
const wmsUrl = urlWMSLocal;
```

Guarda el archivo. No cambies las dos líneas `urlWMSLocal`/`urlWMSUAB`: solo selecciona cuál quieres usar. Si tu servidor local usa otra dirección, edita el valor de `urlWMSLocal`.

## Paso 3. Entiende las partes principales del código

Abre el archivo descargado en un editor de texto. El HTML tiene tres partes:

1. **`<head>`:** define idioma, título de pestaña, adaptación a pantallas y estilos. La regla CSS `#map { height: ... }` da altura al mapa; si falta, el mapa puede no verse aunque JavaScript esté bien.
2. **`<body>`:** contiene el encabezado y `<div id="map">`. Ese `div` es el espacio donde Leaflet dibuja el mapa; el nombre `map` debe coincidir con `L.map('map')` más abajo.
3. **Scripts:** primero se carga la biblioteca Leaflet desde CDN y después se ejecuta el código del visor. El segundo script necesita el primero.

### Crear el mapa

```js
const map = L.map('map').setView([41.34455, 2.038758], 10);
```

`L.map('map')` conecta el mapa al `div` con id `map`. `setView` configura centro y zoom. Leaflet espera `[latitud, longitud]`; modifica esos números para tu área de estudio.

### Seleccionar el servicio

```js
const urlWMSLocal = 'http://localhost/cgi-bin/qgis_mapserv.fcgi.exe?map=...';
const urlWMSUAB = 'http://158.109.149.79/qgis-server/?MAP=/projects/municipios.qgz';
const wmsUrl = urlWMSUAB;
```

Las dos primeras líneas guardan las direcciones local y UAB. `wmsUrl` decide cuál usará el mapa. Cambia la última línea a `const wmsUrl = urlWMSLocal;` para el servidor local. `MAP` selecciona el proyecto publicado en QGIS Server.

### Añadir mapas base y capas WMS

```js
const osm = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '&copy; OpenStreetMap contributors'
}).addTo(map);

const municipios = L.tileLayer.wms(wmsUrl, {
  layers: 'municipios', format: 'image/png', transparent: true
});
```

La primera capa es el mapa base OSM, independiente de QGIS Server. `L.tileLayer.wms` solicita una imagen WMS para el área visible. `layers` contiene el identificador de GetCapabilities; `format` pide PNG y `transparent` permite ver el mapa base por debajo.

### Selector de capas y escala

```js
L.control.layers({ 'OpenStreetMap': osm }, {
  'Municipios (WMS)': municipios,
  'Comarcas (WMS)': comarcas
}, { collapsed: false }).addTo(map);
L.control.scale({ imperial: false }).addTo(map);
```

El primer objeto contiene mapas base (normalmente se elige uno); el segundo contiene capas que pueden superponerse. Los textos entre comillas son los nombres que ve el usuario. Si eliminas una variable de capa, elimina también su entrada del selector.

## Paso 4. Comprueba los nombres de las capas

El ejemplo descargable contiene estos identificadores de capa:

```js
layers: 'municipios'
layers: 'comarcas'
```

`municipios` y `comarcas` son nombres de ejemplo y **pueden no existir en el proyecto de la UAB ni en el tuyo**. Consulta GetCapabilities en el paso 1. Después, en `index.html`, reemplaza el texto de cada propiedad `layers` por el valor `Name` exacto. Respeta mayúsculas, minúsculas y espacios.

Empieza con una sola capa. Cuando ya la veas en el mapa, añade las demás. Si el proyecto solo tiene una capa, elimina o comenta las otras definiciones y sus referencias en el control de capas.

## Paso 5. Inicia una página web local

Abre una terminal en la carpeta del proyecto. En VS Code puedes elegir **Terminal → New Terminal**. Ejecuta:

```bash
python -m http.server 8000
```

Si ese comando no funciona, prueba `python3 -m http.server 8000`. Deja la terminal abierta y visita [http://localhost:8000/](http://localhost:8000/) en el mismo ordenador. El mapa de ejemplo se llama `index.html`, así que debe abrirse como página principal.

Para detener el servidor, vuelve a la terminal y pulsa `Ctrl+C`.

## Paso 6. Personaliza el mapa para tu proyecto

Haz un cambio cada vez y recarga el navegador:

1. Cambia el título por el tema del proyecto.
2. Ajusta el centro y zoom iniciales para que encuadre el área de estudio.
3. Sustituye las capas de ejemplo por las capas de tu proyecto.
4. Organiza el selector por tema y marca inicialmente las capas que ayuden a responder la pregunta.
5. Añade leyenda, escala, fuentes de datos, fecha y atribución.
6. Escoge colores y grosores que permitan distinguir categorías y se lean sobre el mapa base.
7. Comprueba el resultado en distintas anchuras de pantalla.

Leaflet trata WMS como imagen: QGIS Server dibuja la capa y el navegador recibe una imagen por cada vista. Para consultar atributos al pulsar el mapa se necesita configurar la petición WMS `GetFeatureInfo`; no basta con añadir `L.WMS.overlay`.

## Si algo no funciona

- **GetCapabilities no abre:** comprueba primero que la URL escrita funciona y que contiene el `MAP` correcto. El servicio UAB puede requerir conectividad a la red institucional.
- **La respuesta XML abre, pero el mapa no muestra una capa:** revisa que `layers` coincida exactamente con `Name` en GetCapabilities y que la capa esté visible a la escala actual.
- **Error CORS en la consola:** el navegador está impidiendo que una página en un origen consulte otro. Sirve la página bajo un origen/protocolo compatible o pide que se habilite CORS/proxy. No se corrige cambiando el nombre de capa.
- **Contenido mixto:** una página HTTPS no debe intentar cargar un servicio HTTP. Prueba el visor local en HTTP o solicita un endpoint HTTPS si se necesita publicar la página con HTTPS.
- **`localhost` no conecta:** confirma que el servicio está activo en ese mismo equipo. No es la dirección del servidor remoto.
- **Solo ves el mapa base:** abre las herramientas del navegador (F12 → Console/Red) y copia el mensaje de error para diagnosticarlo.

## Prompt para pedir ayuda a un LLM

Copia, completa los corchetes y pega también el bloque de código pertinente. No compartas contraseñas ni datos privados.

> Estoy aprendiendo a crear un visor web para un proyecto geográfico de [tema]. Uso Leaflet y QGIS Server WMS. Mi servidor es [local/UAB] y esta es la URL (sin credenciales): [URL]. La pregunta que quiero responder es [pregunta], el público es [público] y las capas disponibles son [nombres exactos de GetCapabilities y tipo de geometría]. Explícame en español, paso a paso y con lenguaje para principiantes, cómo adaptar mi `index.html` para mostrar estas capas, elegir un centro/zoom y añadir una leyenda y fuentes. Conserva el código sencillo; antes de proponer cambios, indica qué valores debo sustituir y cómo comprobar cada paso. No inventes nombres de capas ni datos.

### Para seguir aprendiendo

Prueba a pedirle que añada una funcionalidad pequeña, por ejemplo una leyenda, un selector de opacidad o una ventana informativa WMS. Pide una sola mejora cada vez y comprueba la consola del navegador después de cada cambio.
