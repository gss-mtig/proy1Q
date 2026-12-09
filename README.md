# Visores web para el proyecto del primer cuatrimestre

Guías paso a paso para crear visores con Leaflet y MapLibre. Explican las partes principales del código y cómo elegir los servicios locales o los publicados en el servidor UAB.

## Documentación

- [Inicio y descarga de ejemplos](docs/index.md)
- [Leaflet + QGIS Server (WMS)](docs/leaflet-qgis-server.md)
- [MapLibre + Martin o TileServer GL](docs/maplibre-martin-tileserver.md)

Los HTML descargables están en `docs/descargas/`. Las versiones del directorio raíz (`index.html` y `maplibre.html`) son copias de esos ejemplos para abrirlos directamente desde el repositorio.

## Documentación con Zensical

La documentación se genera con [Zensical](https://zensical.org/) desde `docs/`, configurada en `zensical.toml`.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
zensical serve
```

Abre la dirección local que muestra el comando para leer las guías con recarga automática. Para generar el sitio estático en `site/`:

```bash
zensical build
```

El workflow de GitHub Actions compila y publica el sitio en GitHub Pages al actualizar `main` o `master`. En GitHub, configura **Settings → Pages → Build and deployment → Source → GitHub Actions** para activar la publicación.

## Abrir los visores

Los ejemplos cargan Leaflet o MapLibre desde Internet. Desde la carpeta donde guardaste los archivos, ejecuta:

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000/` para `index.html` o `http://localhost:8000/maplibre.html`. Si descargaste los archivos con sus nombres de ejemplo, abre la ruta correspondiente, por ejemplo `http://localhost:8000/visor-leaflet.html`.
