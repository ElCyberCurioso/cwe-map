# Atlas CWE

Mapa interactivo de todas las debilidades del catálogo **CWE (Common Weakness Enumeration)** de MITRE. Cada CWE es un círculo agrupado por su pilar de la vista 1000. Al hacer clic en uno se ve su descripción, los CVE reales asociados y sus relaciones con otras CWE, dibujadas sobre el mapa.

Es una web estática: no necesita servidor, base de datos ni proceso de compilación.

## Contenido

| Fichero | Qué es |
|---|---|
| `index.html` | La aplicación completa (HTML, CSS y JavaScript) |
| `cwe-data.json` | Catálogo: 959 entradas con descripción, CVEs, relaciones y posición en el mapa (~1 MB) |
| `vendor/d3.min.js` | d3 v7.9.0 (zoom y desplazamiento), incluido para no depender de un CDN |
| `vendor/LICENSE-d3.txt` | Licencia ISC de d3 |
| `favicon.svg` | Icono de la pestaña |
| `.nojekyll` | Indica a GitHub Pages que sirva los ficheros tal cual, sin pasar por Jekyll |
| `NOTICE.md` | Atribución del contenido CWE a MITRE |

## Desplegar en GitHub Pages

### Opción A: desde la web de GitHub

1. Crea un repositorio nuevo, por ejemplo `atlas-cwe`. Puede ser público; si es privado, GitHub Pages requiere un plan de pago.
2. Pulsa **Add file → Upload files** y arrastra **el contenido** de esta carpeta, no la carpeta en sí. `index.html` debe quedar en la raíz del repositorio. El fichero `.nojekyll` está oculto en algunos sistemas: actívalo con «mostrar ocultos» o créalo después con **Add file → Create new file**, con ese nombre y vacío.
3. Ve a **Settings → Pages**.
4. En **Build and deployment → Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y pulsa **Save**.
5. En uno o dos minutos la web estará en `https://<tu-usuario>.github.io/atlas-cwe/`.

### Opción B: desde la terminal

```bash
cd atlas-cwe
git init -b main
git add -A
git commit -m "Atlas CWE"
git remote add origin git@github.com:<tu-usuario>/atlas-cwe.git
git push -u origin main
```

Después, activa Pages como en los pasos 3 y 4 de la opción A.

### Dominio propio (opcional)

Si quieres servirlo, por ejemplo, en `cwe.tudominio.com`, añádelo en **Settings → Pages → Custom domain**. Después crea en tu DNS un registro `CNAME` que apunte a `<tu-usuario>.github.io`.

## Probarlo en local

La página carga `cwe-data.json` con `fetch`, así que **no funciona abriendo `index.html` con doble clic** (`file://`). Hay que servirla con un servidor local:

```bash
cd atlas-cwe
python3 -m http.server 8000
# abre http://localhost:8000
```

## Uso rápido

- **Buscar:** por número (`89`, `CWE-918`), por término en inglés (`deserialization`) o por CVE (`CVE-2021-44228`).
- **Enlace directo a una CWE:** `https://<tu-usuario>.github.io/atlas-cwe/#cwe-89`
- **Teclado:** `/` enfoca el buscador; `Esc` cierra la ficha.
- **Filtros:** nivel de abstracción, Top 25 de 2025 y «Con CVEs».

## Datos y versión

- **Base:** catálogo CWE 4.20 completo (texto oficial de MITRE, en inglés). La jerarquía para la vista 1000 se ha cotejado con el XML oficial de MITRE.
- **Cambios de CWE 5.0 incorporados:**
  - 15 debilidades nuevas, entre ellas la familia de gestión de sesiones CWE-1462 a CWE-1467. Su descripción y sus ejemplos están resumidos en español.
  - CWE-377, CWE-391 y CWE-613 se muestran como deprecadas, con borde discontinuo.
- **Limitación:** la 5.0 modificó muchas fichas existentes, así que alguna descripción o relación puede diferir de la versión vigente. Cada ficha del mapa enlaza a su página oficial en cwe.mitre.org.
- **Top 25:** lista oficial de 2025.

## Licencias

- **Contenido CWE:** © The MITRE Corporation. Consulta `NOTICE.md`.
- **d3:** licencia ISC, en `vendor/LICENSE-d3.txt`.
- **Tipografía:** Hanken Grotesk se carga desde Google Fonts (licencia OFL). Sin conexión, la página usa la fuente del sistema.
