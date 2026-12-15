# Tooldata API Pública — Documentación

Especificación OpenAPI (`openapi.yaml`) y documentación interactiva de la API pública de Tooldata, publicada en
`https://docs.tooldata.io`.

## Versiones de la API

| Prefijo | Estado |
|---------|--------|
| `https://api.tooldata.io/v2` | Actual y única disponible |
| `https://api.tooldata.io/v1` y sin prefijo | Retiradas: responden **410** `Gone` |

## Publicación

`docs.tooldata.io` se sirve con GitHub Pages desde la raíz de `master`: `index.html` carga Redoc 3.3.0 (fijado con
SRI) y lee `openapi.yaml` del mismo repositorio. Cada push a `master` publica la documentación. `CNAME` fija el
dominio y `.nojekyll` evita el procesado de Jekyll.

## Ver la documentación en local

```bash
python3 -m http.server 8085
open http://localhost:8085
```
