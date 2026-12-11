# Proyecto KiCad

Abrir el [proyecto `dci-replica-ft232h`](dci-replica-ft232h/dci-replica-ft232h.kicad_pro) con KiCad 10. El directorio incluye el [esquemático](dci-replica-ft232h/dci-replica-ft232h.kicad_sch), el [PCB](dci-replica-ft232h/dci-replica-ft232h.kicad_pcb), las [reglas personalizadas](dci-replica-ft232h/dci-replica-ft232h.kicad_dru) y las bibliotecas específicas del proyecto.

## Características del PCB

| Parámetro | Valor |
| --- | --- |
| Dimensiones | 41 × 32 mm |
| Material y espesor | FR-4, 1,60 mm |
| Capas de cobre | 2, de 35 µm cada una |
| Terminación superficial | ENIG |
| Fabricante de referencia | JLCPCB |
| Montaje | Mixto SMD y TH, con los componentes en la cara superior |
| Serigrafía | Ambas caras |
| Agujeros de montaje | 4, no metalizados, de Ø2,7 mm |
| Anchos de pista usados | 0,20 mm, 0,25 mm y 0,40 mm |
| Vías pasantes | Ø0,60 mm con taladro de Ø0,30 mm |
| Grillas | 0,50 mm para el contorno, 0,50 y 0,10 mm para posicionar, 0,05 mm para rutear |

## Conectores dedicados

| Pin | J5 — I²C (2×2) | J6 — SPI (2×3) |
| --- | --- | --- |
| 1 | GND | GND |
| 2 | 3,3 V | 3,3 V |
| 3 | SDA | SCK |
| 4 | SCL | MOSI |
| 5 | — | MISO |
| 6 | — | CS |

Las señales se nombran desde el FT232H, que actúa como maestro. Para I²C, `SW1` une `D1` y `D2` y forma la línea `SDA`. Para SPI, se dejan separados y se usan como `MOSI` y `MISO`.

Para visualizar el montaje en 3D, instalá la biblioteca estándar de modelos 3D de KiCad 10. El modelo del switch está incluido en el proyecto.

### Excepciones de DRC en el conector USB-C J3

- **Separación entre los pads y los agujeros de posicionamiento.** KiCad mide 0,1944 mm entre los agujeros no metalizados (NPTH) y los pads `A1`, `A12`, `B1` y `B12`. Esta distancia viene de la geometría de la huella. La regla general exige 0,20 mm y la excepción local admite 0,19 mm solo para esos pares. Queda pendiente confirmar con JLCPCB la separación NPTH–pad antes de fabricar.
- **Alivio térmico.** En `F.Cu`, el relleno de GND llega a `A1` y `B12` con un solo radio térmico por el espacio disponible. La regla general pide dos radios y la excepción admite uno únicamente en esos dos pads de `J3`.
