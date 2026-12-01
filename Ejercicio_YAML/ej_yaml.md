# Ejercicio YAML

**Enunciado.**

1. Abrir en Visual Studio Code el archivo de configuración del proyecto (`_quarto.yml`) e identificar los diferentes campos.
2. Modificar algunos aspectos de la configuración del formato del documento y comprobar que se han producido los cambios al compilar.

Esta carpeta es un proyecto Quarto independiente. [_quarto.yml](_quarto.yml) tiene la configuración modificada y [documento.qmd](documento.qmd) incluye los capítulos de la práctica (`capitulos/`), con sus recursos en `bibliografia/`, `imagenes/` y `codigos/`. Para compilarlo:

```bash
cd Ejercicio_YAML
quarto render
```

## 1. Campos de `_quarto.yml`

### Proyecto y metadatos generales

| Campo | Tipo YAML | Función |
|:------|:----------|:--------|
| `project.render` | Lista | Documentos que se compilan al ejecutar `quarto render` en la carpeta |
| `bibliography` | Cadena | Fichero `.bib` con las referencias bibliográficas |
| `csl` | Cadena | Estilo de las citas (por ejemplo, IEEE) |
| `link-citations` | Booleano | Convierte las citas del texto en enlaces a la bibliografía |
| `lang` | Cadena | Idioma del documento (`es`): separación silábica y textos automáticos como "Tabla de contenidos" |
| `papersize` | Cadena | Tamaño del papel (`a4`) |
| `geometry` | Lista | Márgenes de la página (`top`, `bottom`, `left`, `right`) |
| `toc` | Booleano | Genera el índice (*Table Of Contents*) |
| `number-sections` | Booleano | Numera las secciones (1, 1.1, 1.1.1...) |

### Formato PDF (`format.pdf`)

| Campo | Tipo YAML | Función |
|:------|:----------|:--------|
| `documentclass` | Cadena | Clase LaTeX del documento (`scrartcl`, de KOMA-Script) |
| `fontsize` | Cadena | Tamaño de la letra del cuerpo |
| `mainfont` | Cadena | Fuente del cuerpo del texto |
| `sansfont` | Cadena | Fuente de los títulos y secciones |
| `monofont` | Cadena | Fuente de los bloques de código y del código en línea |
| `monofontoptions` | Cadena | Opciones de la fuente monoespaciada (`Scale=MatchLowercase` iguala su tamaño visual) |
| `linestretch` | Número | Interlineado |
| `linkcolor` / `urlcolor` | Cadena | Color de los enlaces internos y de las URL |
| `include-in-header.text` | Cadena multilínea (`\|`) | Código LaTeX que se añade al preámbulo: aquí redefine la portada (`\maketitle`) y hace que cada sección empiece en página nueva |

### Formato HTML (`format.html`)

| Campo | Tipo YAML | Función |
|:------|:----------|:--------|
| `embed-resources` | Booleano | Incrusta imágenes, CSS y JS en un único fichero HTML |
| `toc-location` | Cadena | Posición del índice (`left`) |
| `theme` | Cadena | Tema visual de Bootstrap (`cosmo`) |
| `smooth-scroll` | Booleano | Desplazamiento suave al pulsar enlaces internos |
| `link-external-newwindow` | Booleano | Abre los enlaces externos en una pestaña nueva |

### Referencias cruzadas (`crossref`)

| Campo | Tipo YAML | Función |
|:------|:----------|:--------|
| `eq-prefix` | Cadena | Texto delante de la referencia a una ecuación (vacío: solo el número) |
| `fig-prefix` | Cadena | Texto delante de la referencia a una figura ("Figura") |
| `tbl-prefix` | Cadena | Texto delante de la referencia a una tabla ("Tabla") |

## 2. Modificaciones realizadas

Todas están marcadas en [_quarto.yml](_quarto.yml) con un comentario `# MODIFICADO` o `# AÑADIDO`.

| Campo | Antes | Después | Resultado comprobado al compilar |
|:------|:------|:--------|:---------------------------------|
| `project.render` | `practica3.qmd` | `documento.qmd` | Se compila `documento.qmd`, que incluye los capítulos |
| `geometry` → `right` | `2cm` | `2.5cm` | Márgenes izquierdo y derecho iguales |
| `toc-depth` | No existía | `2` | El índice solo llega al segundo nivel: aparece "2.1 Sintaxis básica" pero no los apartados 2.1.1 a 2.1.15 |
| `fontsize` | `12pt` | `11pt` | Letra del cuerpo más pequeña |
| `linestretch` | `1.15` | `1.3` | Más separación entre líneas |
| `linkcolor`, `urlcolor` | `NavyBlue` | `Maroon` | Enlaces en granate |
| `include-in-header` | Sin `\normalfont` | `\normalfont` al final de la portada | El cuerpo sale en Times New Roman. Antes, el `\sffamily` de la portada hacía que el texto siguiera en Arial |
