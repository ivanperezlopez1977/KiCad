# 01_Conceptos

Primer ejercicio de KiCad: una **placa mínima para microcontrolador PIC**, pensada para las prácticas de PIC y para aprender el flujo completo de diseño de un PCB.

## Objetivo

Recorrer el proceso entero, del esquemático a la placa fabricada:

- [ ] Crear el proyecto y rellenar el cajetín (título, revisión, fecha)
- [ ] Esquemático
- [ ] ERC (comprobación eléctrica) sin errores
- [ ] Asignación de huellas
- [ ] Colocación de componentes en el PCB
- [ ] Rutado de pistas
- [ ] DRC (reglas de diseño) sin errores
- [ ] Revisión en el visor 3D e impresión a escala 1:1
- [ ] Exportar Gerbers y taladros a `fabricacion/`

## Bloques del circuito

| Bloque | Descripción |
|---|---|
| Alimentación | Entrada de alimentación + regulación a 5 V + LED de encendido |
| Microcontrolador | PIC en zócalo DIP, con condensador de desacoplo de 100 nF |
| Reloj | Cristal + 2 condensadores |
| Reset | Pulsador en MCLR con resistencia de pull-up |
| Programación | Conector ICSP para PICkit |
| Pruebas | Un par de LEDs en salidas del PIC |

> Todos los componentes son *through-hole* (de patitas), para que sean fáciles de soldar.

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