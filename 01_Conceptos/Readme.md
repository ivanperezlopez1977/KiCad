# 01_Conceptos

Primer ejercicio de KiCad: una **placa mínima para microcontrolador PIC**, pensada para las prácticas de PIC y para aprender el flujo completo de diseño de un PCB.

## Objetivo

Recorrer el proceso entero, del esquemático a la placa fabricada:

- [x] Crear el proyecto y rellenar el cajetín (título, revisión, fecha)
- [x] Esquemático
- [x] ERC (comprobación eléctrica) sin errores
- [ ] Asignación de huellas
- [ ] Colocación de componentes en el PCB
- [ ] Rutado de pistas
- [ ] DRC (reglas de diseño) sin errores
- [ ] Revisión en el visor 3D e impresión a escala 1:1
- [ ] Exportar Gerbers y taladros a `fabricacion/`

## Especificaciones

- **Microcontrolador:** PIC16F877A (DIP-40, en zócalo)
- **Programador:** PICkit 2 por ICSP
- **Alimentación:** USB, 5 V
- Todos los componentes son *through-hole* (de patitas), para que sean fáciles de soldar.

## Lista de componentes (BOM)

| Ref. | Valor | Función | Huella KiCad (orientativa) |
|---|---|---|---|
| J2 | USB-B | Entrada de 5 V | `Connector_USB:USB_B_*_Horizontal` |
| F1 | PTC 500 mA | Fusible rearmable | `Fuse:Fuse_*` (radial THT) |
| C5 | 100 µF / 16 V | Condensador de entrada (electrolítico) | `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` |
| C1, C2 | 100 nF | Desacoplo (uno por cada pareja VDD/VSS) | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` |
| C3, C4 | 22 pF | Condensadores del cristal | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` |
| Y1 | 4 MHz | Cristal (modo XT) | `Crystal:Crystal_HC49-U_Vertical` |
| U1 | PIC16F877A-I/P | Microcontrolador | `Package_DIP:DIP-40_W15.24mm_Socket` |
| R1 | 10 kΩ | Pull-up de MCLR | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| R2 | 470 Ω | Serie del pulsador de reset | ídem |
| R3 | 10 kΩ | Pull-down de RB3/PGM | ídem |
| R4 | 1 kΩ | LED de encendido | ídem |
| R5, R6 | 330 Ω | LEDs de prueba | ídem |
| R7 | 10 kΩ | Pull-up del pulsador de RB0 | ídem |
| D1 | LED verde | Encendido | `LED_THT:LED_D3.0mm` |
| D2, D3 | LED rojo | Prueba en RD0 y RD1 | `LED_THT:LED_D3.0mm` |
| SW1 | Pulsador | Reset | `Button_Switch_THT:SW_PUSH_6mm` |
| SW2 | Pulsador | Entrada de prueba en RB0/INT | `Button_Switch_THT:SW_PUSH_6mm` |
| J1 | Tira 1×6 | ICSP para PICkit 2 | `Connector_PinHeader_2.54mm:PinHeader_1x06_P2.54mm_Vertical` |

## Conexiones clave del PIC16F877A

| Pin | Señal | Conexión |
|---|---|---|
| 1 | MCLR/Vpp | R1 a VDD · R2 → SW1 → GND · J1 pin 1 |
| 11, 32 | VDD | +5 V (C1 y C2 de desacoplo entre +5 V y GND) |
| 12, 31 | VSS | GND |
| 13 | OSC1 | Y1 + C3 a GND |
| 14 | OSC2 | Y1 + C4 a GND |
| 33 | RB0/INT | SW2 a GND + R7 pull-up |
| 36 | RB3/PGM | R3 pull-down a GND |
| 39 | RB6/PGC | J1 pin 5 |
| 40 | RB7/PGD | J1 pin 4 |
| 19 | RD0 | R5 → D2 → GND |
| 20 | RD1 | R6 → D3 → GND |

## Conector ICSP (J1), orden del PICkit 2

| Pin | Señal |
|---|---|
| 1 (flecha ▲) | MCLR/Vpp |
| 2 | VDD |
| 3 | VSS (GND) |
| 4 | PGD (RB7) |
| 5 | PGC (RB6) |
| 6 | PGM, sin conectar |

> ⚠️ Con la placa alimentada por USB, deja desactivado **"VDD PICkit 2 On"** en el software del PICkit 2.

## Estructura

```
01_Conceptos/
├── 01_Conceptos.kicad_pro   ← proyecto
├── 01_Conceptos.kicad_sch   ← esquemático
├── 01_Conceptos.kicad_pcb   ← placa
├── fabricacion/             ← Gerbers y taladros
└── README.md
```

## Notas de aprendizaje

- **Símbolo ≠ huella**: el símbolo es el dibujo del esquemático y la huella es la forma física en la placa.
- **ERC** revisa el esquemático y **DRC** revisa la placa.
- **PWR_FLAG**: le dice al ERC dónde entra la alimentación cuando llega a través de componentes pasivos (como el fusible F1). No es un componente real.
- Los pines VDD/VSS del PIC son *entradas de alimentación*: si ninguna *salida de alimentación* o PWR_FLAG alimenta su red, el ERC da error.
- Tecla **`**: resalta toda la red bajo el cursor. Muy útil para comprobar conexiones.
