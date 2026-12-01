---
title: "Tutorial fórmulas LaTeX en Markdown"
author: "Carlos Betancor Martín"
format:
  html:
    # toc: Table Of Contents
    toc: true
    number-sections: true
  
  pdf: 
    documentclass: article
    toc: true
    number-sections: true

lang: es

crossref:
  eq-prefix: ""
  fig-prefix: "Figura"
  tbl-prefix: "Tabla"
---

# Markdown

Markdown es un lenguaje de marcado, creado por John Gruber y Aaron Swartz en el año 2004, con el que se puede agregar formato a documentos de texto plano. Hoy en día es uno de los lenguajes de marcado más famosos, debido a que es sencillo, ligero y fácil de aprender. Markdown difiere bastante del uso de editores de texto WYSIWYG (What You See Is What You Get), como Microsoft Word, ya que éstos disponen de una interfaz gráfica, por lo que para dar formato al texto basta con hacer clic en los botones correspondientes, pudiéndose percibir en el texto los cambios que se van haciendo. Por el contrario, cuando se crean documentos Markdown, se agrega el formato escribiendo los símbolos que conforman la sintaxis, sin que exista una interfaz gráfica. Cuando el documento se procese mediante una herramienta compatible, el texto junto con la sintaxis Markdown se exportará a otro tipo de archivo, que podrá ser de algún formato como por ejemplo HTML o PDF.

## Sintaxis básica

### Títulos de capítulos, apartados, subapartados

``` markdown
# Nivel 1
## Nivel 2
### Nivel 3
#### Nivel 4
##### Nivel 5
###### Nivel 6
```

Dando como resultado:

# Nivel 1

## Nivel 2

### Nivel 3

#### Nivel 4

##### Nivel 5

###### Nivel 6

### Párrafos

``` markdown
Línea 1 del párrafo 1.··
Línea 2 del párrafo 1.
(línea en blanco)
Línea 1 del párrafo 2.··
Línea 2 del párrafo 2.··
Línea 3 del párrafo 2.··
```

En el código los ·· representan dos espacios en blanco antes de pulsar Enter.

El resultado será:

Línea 1 del párrafo 1.\
Línea 2 del párrafo 1.

Línea 1 del párrafo 2.\
Línea 2 del párrafo 2.\
Línea 3 del párrafo 2.

### Tachado

``` markdown
~~Texto tachado~~
```

Resultado:

~~Texto tachado~~

### Itálica

``` markdown
*Texto en itálica*
_Texto en itálica_
```

Resultado:

*Texto en itálica*\
*Texto en itálica*

### Negrita

``` markdown
**Texto en negrita**  
__Texto en negrita__
```

Resultado:

**Texto en negrita**\
**Texto en negrita**

### Itálica y negrita

``` markdown
***Texto en itálica y negrita***  
___Texto en itálica y negrita___
```

Resultado:

***Texto en itálica y negrita***\
***Texto en itálica y negrita***

### Listas con viñetas

``` markdown
* Item 1
    * Item 1.1
* Item 2
* Item 3

- Item 1
    - Item 1.1
- Item 2
```

Resultado:

- Item 1

  - Item 1.1

- Item 2

- Item 3

- Item 1

  - Item 1.1

- Item 2

### Listas numeradas

``` markdown
1. Item 1
2. Item 2
   1. Item 2.1
   2. Item 2.2
3. Item 3
```

Resultado:

1.  Item 1
2.  Item 2
    1.  Item 2.1
    2.  Item 2.2
3.  Item 3

### Citas

``` markdown
> Texto que se quiere citar. Muy útil para traducciones también.
>
> Texto 2
```

Resultado:

> Texto que se quiere citar. Muy útil para traducciones también.
>
> Texto 2

### Citas anidadas

``` markdown
> Texto 1
>
>> Texto 2
```

Resultado:

> Texto 1
>
> > Texto 2

### Líneas

``` markdown
---
___
***
```

Resultado:

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

### Código

``` markdown
``print("Hola mundo")``
```

``` markdown
<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <h2>Hola Mundo</h2>
  </div>
</div>
```

``` html
<div class="row">
  <div class="col-md-6 col-md-offset-3">
    <h4>Hola Mundo</h4>
  </div>
</div>
```

Resultado:

`print("Hola mundo")`

:::: row
::: {.col-md-6 .col-md-offset-3}
```         
<h2>Hola Mundo</h2>
```
:::
::::

:::: row
::: {.col-md-6 .col-md-offset-3}
```         
<h4>Hola Mundo</h4>
```
:::
::::

### Links

``` markdown
[github.com](https://github.com/)  
<https://github.com/>  
[github.com](https://github.com/ "Plataforma GitHub")  
<example@example.com>
```

Resultado:

[github.com](https://github.com/)\
<https://github.com/>\
[github.com](https://github.com/ "Plataforma GitHub")\
[example\@example.com](mailto:example@example.com){.email}

### Tablas

``` markdown
|Columna 1|Columna 2|Columna 3|
|---------|---------|---------|
|Fila 1.1 |Fila 1.2 |Fila 1.3 |
|Fila 2.1 |Fila 2.2 |Fila 2.3 |
```

Resultado:

| Columna 1 | Columna 2 | Columna 3 |
|-----------|-----------|-----------|
| Fila 1.1  | Fila 1.2  | Fila 1.3  |
| Fila 2.1  | Fila 2.2  | Fila 2.3  |

### Imágenes

![mascota linux](../imagenes/tux.png "Tux")

![Tux, la mascota de Linux](../imagenes/tux.png){#fig-tux}