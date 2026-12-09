# protocolo-meridiano-
## Descripción General  **Octant-Sync** es una arquitectura experimental de red y protocolo de comunicación binario ultra-compacto diseñado para la sincronización determinista de dispositivos heterogéneos (IoT, vehículos autónomos, satélites LEO, nodos de cómputo en el borde) hacia nodos centrales de Inteligencia Artificial
# Octant-Sync: Protocolo de Convergencia Polar en Fase

**Autor:** Eduardo Cáceres (Posadas, Misiones, Argentina)  
**Co-creación y asistencia de arquitectura:** Titan-O & Gemini (Google AI)  
**Licencia:** Apache License 2.0

---

## Descripción General

**Octant-Sync** es una arquitectura experimental de red y protocolo de comunicación binario ultra-compacto diseñado para la sincronización determinista de dispositivos heterogéneos (IoT, vehículos autónomos, satélites LEO, nodos de cómputo en el borde) hacia nodos centrales de Inteligencia Artificial.

En lugar de procesar paquetes de forma asíncrona a medida que llegan, Octant-Sync utiliza la física geoespacial real de la Tierra (radio terrestre, velocidad de la luz en el aire y en fibra óptica) para calcular el tiempo de vuelo de cada señal y aplicar un **retardo de fase compensatorio**. De este modo, flujos de datos originados en puntos opuestos del planeta impactan en las terminales de IA en el **mismo instante exacto**.

---

## Arquitectura del Sistema

### 1. Topología de 8 Tajadas Meridianas + Polos
* **Octantes Geográficos (T0 – T7):** El planeta se divide en 8 sectores longitudinales de 45° cada uno.
* **Enrutamiento Polar:** Según el hemisferio de origen (Norte o Sur), las señales convergen sobre los meridianos hacia dos concentradores globales (`POLO_NORTE` y `POLO_SUR`), actuando como tensores de entrada unificados para modelos de IA.

### 2. Código Base Canónico (Trama Binaria de 25 Bytes)
Para operar en enlaces de ultra bajo ancho de banda (radio, onda corta, LoRa o satélites LEO), cualquier métrica nativa se normaliza al rango seguro `[0.0, 1.0]` y se empaqueta en una estructura fija *Big-Endian* (`!HB4ffH`) de **25 bytes exactos**:

| Campo | Formato | Tamaño | Descripción |
| :--- | :---: | :---: | :--- |
| `dispositivo_id` | `H` | 2 bytes | Identificador único del nodo (0 – 65535) |
| `tajada_polo` | `B` | 1 byte | Bits 0–6: ID de tajada (0–7) \| Bit 7: Flag de Polo (1=Norte, 0=Sur) |
| `vector_estado` | `4f` | 16 bytes | Vector normalizado de 4 dimensiones (telemetría universal) |
| `retardo_sincro` | `f` | 4 bytes | Pausa calculada en milisegundos para sincronización de fase |
| `crc16` | `H` | 2 bytes | Suma de verificación de integridad contra ruido electromagnético |

### 3. Sincronización Determinista de Fase
1. Cada nodo calcula su distancia geodésica al polo correspondiente mediante la fórmula de Haversine.
2. Se estima el tiempo de vuelo físico según el medio (`~299.79 km/ms` por aire/satélite o `~204.0 km/ms` por fibra óptica).
3. El nodo más distante fija la ventana de convergencia; los nodos más cercanos aplican una espera matemática (`t_max - t_vuelo`) antes de emitir para lograr **convergencia simultánea**.

---

## Requisitos y Ejecución

El proyecto está desarrollado en Python puro (3.10+) utilizando únicamente la librería estándar (`asyncio`, `struct`, `zlib`, `math`), sin dependencias externas.

```bash
# Clonar el repositorio
git clone https://github.com
cd octant-sync

# Ejecutar la simulación global asíncrona de 12 nodos en las 8 tajadas
python src/octant_sync.py
```

---

## Licencia y Derechos de Autor

Copyright © 2026 **Eduardo Cáceres** (Posadas, Misiones, Argentina).  
Desarrollado en colaboración con **Titan-O** y **Gemini**.

Distribuido bajo la licencia **Apache License, Version 2.0**. Consulte el archivo `LICENSE` para más detalles.
