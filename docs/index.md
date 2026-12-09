# Visores web para el proyecto del primer cuatrimestre

Estas guías te acompañan desde un visor mínimo hasta una primera versión adaptada a tu proyecto. No necesitas experiencia previa programando: sigue los pasos en orden, copia el ejemplo y cambia una cosa cada vez.

El visor forma parte de un proyecto geográfico más amplio. Antes de programar, define el tema, la pregunta que quieres responder, quién usará el mapa y qué datos y análisis sostienen la respuesta. El diseño debe ayudar a entender esos resultados.

## Elige una guía

- [Crear un visor con Leaflet y QGIS Server](leaflet-qgis-server.md): muestra mapas servidos por WMS. Puedes conectar QGIS Server en tu equipo o el servidor compartido de la UAB.
- [Crear un visor con MapLibre y teselas vectoriales](maplibre-martin-tileserver.md): dibuja datos vectoriales desde Martin en la UAB o desde TileServer GL Light en tu equipo.

## Descarga los ejemplos HTML

Descarga el archivo, guárdalo en una carpeta de trabajo y ábrelo con un editor de texto para personalizarlo. Los ejemplos cargan Leaflet/MapLibre desde Internet; para ver el mapa, sigue los pasos de la guía correspondiente y sírvelo desde HTTP.

- <a href="descargas/visor-leaflet.html" download="visor-leaflet.html">Descargar visor Leaflet</a> · <a href="descargas/visor-leaflet.html">Ver el HTML</a>
- <a href="descargas/visor-maplibre.html" download="visor-maplibre.html">Descargar visor MapLibre</a> · <a href="descargas/visor-maplibre.html">Ver el HTML</a>

## Local o servidor de la UAB

| Opción | ¿Dónde están los datos? | Dirección típica | ¿Cuándo elegirla? |
| --- | --- | --- | --- |
| Local | En el equipo donde se ejecuta QGIS Server o TileServer GL | `http://localhost:...` | Para aprender, probar cambios y trabajar sin publicar datos. |
| UAB | En el servidor común, si el proyecto o la tabla ya está publicado | `http://158.109.149.79/...` | Para compartir el visor con el grupo y usar las capas publicadas allí. |

`localhost` siempre significa “este mismo equipo”. Si abres el visor en otro ordenador, `localhost` apuntará al otro ordenador y no al servidor de tu compañero. El servidor UAB contiene solo los proyectos y capas que se han publicado; guardar un proyecto en tu ordenador no lo publica automáticamente.

## Antes de comenzar

1. Elige una pregunta concreta que el mapa ayude a responder.
2. Identifica los datos, su fuente, fecha, escala y posibles limitaciones.
3. Decide qué extensión, nivel de zoom y simbología comunican mejor el resultado.
4. Comprueba que tienes permiso para publicar los datos y que no contienen información personal o sensible.

Los ejemplos cargan bibliotecas desde Internet (CDN) y usan servicios que pueden tener interrupciones. Para entregar el trabajo, incluye atribución y fuentes de datos y prueba el visor desde el mismo tipo de alojamiento donde lo compartirás.
