# Atlas CWE

Mapa interactivo de todas las debilidades del catálogo **CWE (Common Weakness Enumeration)** de MITRE. Cada CWE es un círculo agrupado por su pilar de la vista 1000. Al hacer clic se ve su descripción, los CVE reales asociados y sus relaciones con otras CWE, dibujadas sobre el mapa.

**OWASP Top 10:2025:** la pestaña «OWASP Top 10» de la leyenda resalta y etiqueta en el mapa las CWE de cada categoría (A01–A10), según la lista oficial «Mapped CWEs» de OWASP. Cada ficha indica su categoría con enlace a la página de OWASP. También se puede buscar `A05` u `owasp`, o enlazar directamente con `#owasp-A05` (o `#owasp` para todas).

**Idioma:** español por defecto, con selector **ES / EN** en la cabecera. La elección se guarda en el navegador; también se puede forzar con `?lang=en` o `?lang=es` en la URL.

Es una web estática: no necesita servidor, base de datos ni proceso de compilación.

## Contenido

| Fichero | Qué es |
|---|---|
| `index.html` | La aplicación completa (HTML, CSS y JavaScript) |
| `core.json` | Estructura común: posiciones, relaciones, CVE enlazados, categoría OWASP Top 10:2025 y nombre oficial en inglés (~220 KB) |
| `texts-es.json` | Nombres, descripciones y ejemplos CVE en español (~1 MB) |
| `texts-en.json` | Los mismos textos en inglés (oficiales de MITRE, ~0,9 MB) |
| `vendor/d3.min.js` | d3 v7.9.0, incluido para no depender de un CDN |
| `vendor/LICENSE-d3.txt` | Licencia ISC de d3 |
| `favicon.svg` | Icono de la pestaña |
| `.nojekyll` | Indica a GitHub Pages que sirva los ficheros tal cual |
| `NOTICE.md` | Atribución a MITRE y OWASP, y nota sobre la traducción |

## Actualizar tu despliegue (https://elcybercurioso.github.io/cwe-map)

Sustituye en tu repositorio `cwe-map` el contenido por el de esta carpeta. Si aún conservas el antiguo `cwe-data.json`, bórralo (ya no se usa):

```bash
cd cwe-map
git rm --ignore-unmatch cwe-data.json
# copia aquí el contenido de esta carpeta (index.html, core.json, texts-*.json, vendor/, ...)
git add -A
git commit -m "Correspondencia con OWASP Top 10:2025"
git push
```

Tras el push, GitHub Pages tarda uno o dos minutos. Si ves la versión antigua, recarga sin caché (Ctrl+Shift+R).

## Desplegar desde cero

1. Crea un repositorio (público; si es privado, Pages requiere plan de pago).
2. Sube **el contenido** de esta carpeta a la raíz (`index.html` en la raíz; `.nojekyll` está oculto en algunos sistemas).
3. **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/ (root)`.

## Probarlo en local

La página carga los JSON con `fetch`, así que **no funciona con doble clic** (`file://`):

```bash
python3 -m http.server 8000   # y abre http://localhost:8000
```

## Uso rápido

- **Buscar:** por número (`89`, `CWE-918`), por término (con o sin acentos, en el idioma activo y también por el nombre oficial en inglés), por CVE o por categoría OWASP (`A05`).
- **Enlace directo:** `https://<usuario>.github.io/<repo>/#cwe-89` o `#owasp-A01`
- **Teclado:** `/` enfoca el buscador; `Esc` cierra la ficha.
