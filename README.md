# Descargas de Summr

Los instaladores y paquetes de los productos de [summr.cc](https://summr.cc).

Este repositorio no tiene código: existe sólo para alojar los archivos de
descarga en **[Releases](../../releases)**, donde GitHub los sirve por CDN sin
límite de ancho de banda ni cuota de LFS.

| Producto | Archivo | Release |
|---|---|---|
| Cursos 3D (Android) | `cursos-3d.apk` | [cursos-3d-v1](../../releases/tag/cursos-3d-v1) |
| Summr Design (Windows) | `summr-design-setup.exe` | todavía no publicado |

## Publicar una versión nueva

```bash
gh release create cursos-3d-v2 ruta/al/cursos-3d.apk \
  --repo sumerbabel/summr-descargas \
  --title "Cursos 3D — v2" \
  --notes "Qué cambió."
```

Después hay que actualizar el enlace en `cursos/index.html` del sitio (el `href`
del botón y el `downloadUrl` del JSON-LD, que apuntan al tag exacto).
