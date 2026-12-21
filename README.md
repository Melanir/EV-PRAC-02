Melanie Michelle Muñoz Vera
7mo sofware B
21/12/2026

## Compilación del documento

**Compilador** — pdfLaTeX (`pdflatex`), disponible en TeX Live o MiKTeX. Comprueba que el comando esté disponible en la terminal con `pdflatex --version`.

**Archivo principal** — `Examen_U1_U2_Pregunta1_Plantilla_B.tex` contiene las preguntas P1 a P4. Incluye el diagrama en TikZ, el contrato OpenAPI y las referencias dentro del documento. La compilación solo requiere este archivo fuente. Los PDF de las semanas son material de consulta.

**Dependencias** — La clase es `article`. La distribución debe incluir los siguientes paquetes:

- Idioma y fuentes: `babel` con español, `inputenc`, `fontenc`, `lmodern` y `microtype`.
- Diseño: `geometry`, `xcolor`, `graphicx`, `booktabs`, `array`, `tabularx`, `enumitem`, `fancyhdr`, `lastpage` y `needspace`.
- Recuadros y diagramas: `tcolorbox` con las bibliotecas `skins` y `breakable` y PGF/TikZ (paquete `tikz`) con las bibliotecas `positioning`, `arrows.meta` y `shapes.geometric`.
- Enlaces: `hyperref`.

En una instalación básica de TeX Live, instala también `tikzfill` y `pdfcol` para las bibliotecas de `tcolorbox`, y `hyphen-spanish` para la separación silábica en español.

**Orden de compilación** — Abre PowerShell o una terminal en la raíz del repositorio y ejecuta estas dos pasadas:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error "Examen_U1_U2_Pregunta1_Plantilla_B.tex"
pdflatex -interaction=nonstopmode -halt-on-error "Examen_U1_U2_Pregunta1_Plantilla_B.tex"
```

La primera pasada genera el PDF y los datos auxiliares. La segunda resuelve la referencia a la última página para el pie «Página X de Y». Si la primera pasada da error, consulta `Examen_U1_U2_Pregunta1_Plantilla_B.log` antes de repetirla.

**Salida** — `Examen_U1_U2_Pregunta1_Plantilla_B.pdf` queda en la carpeta del repositorio. Las referencias están escritas en el `.tex`, por lo que el flujo solo usa pdfLaTeX.
