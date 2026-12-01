# YAML

Originalmente, cuando se diseñó en 2001, YAML era el acrónimo de *Yet Another Markup Language*. Poco después, sus creadores cambiaron el significado para subrayar que su propósito es estructurar y serializar datos, y no dar formato o marcar documentos de texto como hacen HTML o XML.

Actualmente YAML es el acrónimo de *YAML Ain't Markup Language* siendo un formato de serialización de datos diseñado para ser fácilmente legible y editable por personas. En entornos de ingeniería y flujos de trabajo *Docs-as-Code*, los archivos .yml o .yaml se emplean para definir configuraciones de proyecto (como *\_quarto.yml*), automatizar tareas en GitHub, almacenar parámetros de ensayo y estructurar los metadatos en la cabecera de documentos Markdown.

## Reglas fundamentales de escritura

La estructura de un archivo YAML se apoya en tres normas estrictas:

* Pares clave-valor. La unidad básica de información sigue la forma `clave: valor`. Es obligatorio incluir al menos un espacio después de los dos puntos (:).

* Jerarquía mediante espacios. La anidación entre bloques se define exclusivamente con espacios en blanco (por convención, 2 espacios por nivel).

* Comentarios. Cualquier texto precedido por el símbolo # se ignora durante el procesado.

## Tipos de datos

YAML infiere automáticamente el tipo de cada dato según la @tbl-yaml-tipos.

{{< pagebreak >}}

| Elemento | Sintaxis YAML | Descripción |
| :--- | :--- | :--- |
| **Cadena de texto** | `nombre: Sensor NTC` | No requiere comillas salvo que incluya caracteres especiales (`:`, `#`, `{`). |
| **Número** | `muestras: 1024` \newline `tensión: 3.3` | Enteros o decimales (separados siempre por punto). |
| **Booleano** | `activo: true` \newline `debug: false` | Valores lógicos binarios (`true` o `false`). |
| **Lista (bloque)** | `- elemento 1` \newline `- elemento 2` | Secuencia ordenada donde cada ítem comienza con un guion y un espacio. |
| **Lista (en línea)** | `ejes: [X, Y, Z]` | Formato compacto delimitado por corchetes y separado por comas. |
| **Diccionario anidado** | `red:` \newline `  ip: 192.168.1.10` | Agrupación de claves subordinadas mediante sangría uniforme. |

: Tipos de datos en YAML {#tbl-yaml-tipos}

## Ejemplo aplicado a documentación técnica

Cuando YAML se utiliza como bloque de metadatos al inicio de un archivo Markdown o Quarto, se delimita mediante tres guiones (`---`) al principio y al final:

```markdown
---
title: "Práctica 3: Documentación técnica"
lang: es
number-sections: true

# Configuración de salida por formato
format:
  pdf:
    documentclass: scrartcl
    fontsize: 11pt
    toc: true

# Lista de palabras clave del documento
keywords:
  - Markdown
  - LaTeX
  - YAML
---
```

::: {.callout-note appearance="minimal"}
\color{blue}

Ejercicio. Configuración de metadatos YAML.

1. Abra en Visual Studio Code el archivo de configuración del proyecto (*\_quarto.yml*) e identifique los diferentes campos. 
2. Modifique algunos aspectos de la configuración del formato del documento y compruebe que se han producido los cambios al compilar.
:::