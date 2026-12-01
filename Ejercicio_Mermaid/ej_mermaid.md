# Ejercicio Mermaid

**Enunciado.** Escriba el código necesario para generar con Mermaid los diagramas de la Figura 3 (*Esquema general de telemetría vía WiFi*) y la Figura 4 (*Proceso de desarrollo de hardware*).

El código de cada diagrama está también en un fichero independiente (`.mmd`), para poder abrirlo en <https://mermaid.live/> o versionarlo por separado.

## Figura 3: Esquema general de telemetría vía WiFi

Diagrama original:

![Esquema general de telemetría vía WiFi](fig-flujo2.png)

Código Mermaid ([telemetria_wifi.mmd](telemetria_wifi.mmd)):

```mermaid
flowchart LR
    ST("Sensor temperatura") --> MCU("Microcontrolador")
    SH("Sensor humedad") --> MCU
    SP("Sensor presión") --> MCU
    MCU --> WIFI("WiFi")
    WIFI --> SRV("Servidor")

    classDef bloque fill:#e3f2fd,stroke:#bbdefb,color:#0d47a1,font-weight:bold
    class ST,SH,SP,MCU,WIFI,SRV bloque
```

## Figura 4: Proceso de desarrollo de hardware

Diagrama original:

![Proceso de desarrollo de hardware](fig-flujo3.jpg)

Código Mermaid ([desarrollo_hw.mmd](desarrollo_hw.mmd)):

```mermaid
flowchart TD
    A(["Inicio"]) --> B["Definir requisitos"]
    B --> C["Diseño de circuito y PCB"]
    C --> D["Montaje y programación"]
    D --> E{"¿Funciona?"}
    E -- "No" --> C
    E -- "Sí" --> F["Documentación"]
    F --> G(["Fin"])

    classDef inicio fill:#fdd835,stroke:#fdd835,color:#333333
    classDef diseno fill:#3f7fc4,stroke:#3f7fc4,color:#ffffff
    classDef montaje fill:#43a047,stroke:#43a047,color:#ffffff
    classDef decision fill:#d32f2f,stroke:#d32f2f,color:#ffffff
    classDef cierre fill:#8e44ad,stroke:#8e44ad,color:#ffffff
    class A inicio
    class B,C diseno
    class D montaje
    class E decision
    class F,G cierre
```
