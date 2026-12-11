# Protocolo Obligatorio de Publicación de Poemas (IA)

Este documento define las reglas obligatorias que debe seguir cualquier sesión de IA antes, durante y después de publicar un poema en este repositorio.

> Nota: `.github/workflows/deploy.yml` únicamente copia archivos `poemas/*.md` no vacíos hacia `_site/poemas/` y genera `_site/manifest.json` y `_site/index.html`. Este archivo (`PUBLICAR_IA.md`) permanece solo en el repositorio y no se publica en GitHub Pages.

## 1. Sincronización previa obligatoria
Antes de crear, renombrar o editar cualquier archivo, ejecuta siempre:

```powershell
git pull --rebase origin main
```

Esto evita conflictos si previamente se publicó o editó algún poema desde el celular u otro dispositivo.

## 2. Numeración y nombre de archivo
1. Revisa los archivos existentes dentro de `poemas/` para identificar el último número publicado (por ejemplo, `001-primer-poema.md`).
2. Asigna el siguiente número correlativo con relleno de tres dígitos (`002-...`, `003-...`, etc.).
3. El nombre del archivo debe cumplir estrictamente:
   - Formato: `NNN-titulo-corto.md`
   - Solo minúsculas (`a-z`), dígitos (`0-9`) y guiones (`-`).
   - ASCII puro: sin tildes, sin `ñ`, sin espacios ni caracteres especiales.
   - Ejemplo válido: `poemas/002-noche-en-silencio.md`.

## 3. Validación estricta del YAML frontmatter
Todo archivo en `poemas/` debe iniciar con un bloque YAML frontmatter válido y contener exclusivamente los campos permitidos por la aplicación:

| Campo | Requisito / Valores permitidos |
| :--- | :--- |
| `titulo` | Texto entre comillas dobles (no vacío). |
| `fecha` | Fecha en formato `YYYY-MM-DD` entre comillas dobles. |
| `fondo` | Color hexadecimal válido `#RRGGBB` (regex `^#[0-9A-Fa-f]{6}$`). |
| `texto` | Color hexadecimal válido `#RRGGBB` (regex `^#[0-9A-Fa-f]{6}$`). |
| `acento` | Color hexadecimal válido `#RRGGBB` (regex `^#[0-9A-Fa-f]{6}$`). |
| `fuente` | Exactamente uno de: `serif`, `sans`, `mono`. |
| `alineacion` | Exactamente uno de: `left`, `center`. |

Ejemplo válido:

```markdown
---
titulo: "Ejemplo de título"
fecha: "2026-12-11"
fondo: "#0D0C11"
texto: "#F5F2F8"
acento: "#F9A8D4"
fuente: "serif"
alineacion: "center"
---

Cuerpo del poema aquí,
no puede quedar vacío.
```

Reglas adicionales de contenido:
- Verificar antes de hacer commit que el archivo no esté vacío y que todos los colores (`fondo`, `texto`, `acento`) tengan exactamente `#` seguido de 6 dígitos hexadecimales (`#RRGGBB`).
- No agregar claves YAML fuera de la lista permitida.
- Guardar el archivo en codificación UTF-8.

## 4. Publicación y verificación en vivo
1. Añade únicamente el archivo del poema al área de preparación:
   ```powershell
   git add poemas/<archivo>.md
   ```
2. Crea un commit descriptivo (por ejemplo: `git commit -m "Publicar poema 002: <titulo>"`).
3. Sube los cambios a `main` en modo no interactivo:
   ```powershell
   $env:GIT_TERMINAL_PROMPT = "0"
   git push origin main
   ```
4. Espera **35 segundos** para que GitHub Actions construya y despliegue GitHub Pages.
5. Verifica que `https://cifer-turing.github.io/Poemas/manifest.json` responda con **HTTP 200** y contenga el nuevo `id` (`<nombre-sin-md>`):
   ```powershell
   $r = Invoke-WebRequest -Uri "https://cifer-turing.github.io/Poemas/manifest.json" -UseBasicParsing
   $r.StatusCode          # Debe ser 200
   $r.Content             # Debe incluir el nuevo ID del poema
   ```
