# Ejercicio JSON

## 1. Depuración de sintaxis JSON

**Enunciado.** Crear el archivo temporal `prueba_rf.json`, pegar el bloque de código dado y corregir los errores que detecta el validador de Visual Studio Code. El archivo se añade al `.gitignore` para que Git no lo tenga en cuenta.

Código original, con errores:

```text
{
  // Parámetros de configuración del enlace radioeléctrico
  frecuencia_mhz: 868.1,
  "protocolo": 'LoRaWAN',
  "ganancia_antena_dbi": 2,15,
  "sf_permitidos": [7, 9, 12,]
}
```

Errores encontrados:

| Línea | Error | Corrección |
|:------|:------|:-----------|
| `// Parámetros...` | JSON no admite comentarios | Se elimina la línea |
| `frecuencia_mhz: 868.1` | La clave no está entre comillas dobles | `"frecuencia_mhz": 868.1` |
| `'LoRaWAN'` | Las cadenas no pueden ir entre comillas simples | `"LoRaWAN"` |
| `2,15` | El separador decimal es el punto (la coma separa elementos) | `2.15` |
| `[7, 9, 12,]` | Coma sobrante tras el último elemento | `[7, 9, 12]` |

Código corregido:

```json
{
  "frecuencia_mhz": 868.1,
  "protocolo": "LoRaWAN",
  "ganancia_antena_dbi": 2.15,
  "sf_permitidos": [7, 9, 12]
}
```

## 2. Ampliación y modelado del JSON NODO-TELEMETRIA-01

**Enunciado.** Crear `telemetria2.json` a partir del JSON `NODO-TELEMETRIA-01` del capítulo, añadiendo la especificación técnica del nodo:

- Tensión regulada nominal: 3,3 V → `alimentacion.tension_regulada_nominal_v`
- Límite máximo absoluto de alimentación: 3,6 V → `alimentacion.tension_maxima_absoluta_v`
- Velocidad del puerto serie USB-UART: 115200 baudios → `puerto_serie.baudios`
- Array de objetos `perfil_consumo` con los tres estados de operación:

| Estado | Corriente (mA) | Duración (s) |
|:-------|---------------:|-------------:|
| *Deep sleep* | 0,015 | 3590 |
| Lectura de sensores | 12 | 2 |
| Transmisión RF | 120 | 8 |

Los parámetros relacionados se agrupan en objetos anidados (`alimentacion`, `puerto_serie`). Las unidades van en el nombre de la clave (`_v`, `_ma`, `_s`) porque JSON no admite unidades en los valores numéricos.

## 3. Documentación del modelo JSON en Markdown

Contenido de [telemetria2.json](telemetria2.json):

```json
{
  "nodo_id": "NODO-TELEMETRIA-01",
  "ubicacion": "Laboratorio de Electrónica",
  "activo": true,
  "bateria_v": 3.72,
  "alimentacion": {
    "tension_regulada_nominal_v": 3.3,
    "tension_maxima_absoluta_v": 3.6
  },
  "puerto_serie": {
    "interfaz": "USB-UART",
    "baudios": 115200
  },
  "medidas": {
    "temperatura_c": 23.4,
    "humedad_rel": 58.1,
    "historial_5min": [23.1, 23.2, 23.4]
  },
  "perfil_consumo": [
    {
      "estado": "deep_sleep",
      "corriente_ma": 0.015,
      "duracion_s": 3590
    },
    {
      "estado": "lectura_sensores",
      "corriente_ma": 12,
      "duracion_s": 2
    },
    {
      "estado": "transmision_rf",
      "corriente_ma": 120,
      "duracion_s": 8
    }
  ],
  "fallo_sensor": null
}
```
