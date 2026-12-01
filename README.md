# PR3_Alejandro_Bermudez_de_Leon

Práctica 3 de PIEE (*Docs as Code*): resolución de los ejercicios de Markdown, ecuaciones LaTeX, Mermaid, JSON y YAML. Cada ejercicio está en su propia carpeta.

## Estructura

| Carpeta | Contenido |
|:--------|:----------|
| [Ejercicio_Markdown](Ejercicio_Markdown/) | `ej_markdown.md`: texto y ecuaciones de *Nodo_Sensor_IoT.pdf* en Markdown y LaTeX, con el diagrama `nodo_iot.jpg` |
| [Ejercicio_Mermaid](Ejercicio_Mermaid/) | `ej_mermaid.md` y los diagramas `telemetria_wifi.mmd` (Figura 3) y `desarrollo_hw.mmd` (Figura 4), junto a las imágenes originales |
| [Ejercicio_JSON](Ejercicio_JSON/) | `ej_json.md` con los tres ejercicios, `telemetria.json` (base) y `telemetria2.json` (ampliado). `prueba_rf.json` está ignorado por Git, como pide el enunciado |
| [Ejercicio_YAML](Ejercicio_YAML/) | `ej_yaml.md` con los campos y cambios explicados, y un mini proyecto Quarto (`_quarto.yml` + `documento.qmd`) para comprobarlos |

## Compilar el ejercicio YAML

```bash
cd Ejercicio_YAML
quarto render
```
