# RTAL SYNTECH – Hardware & Schematics

### RealTimeAudioLab · RTAL-EAI-015 · V1.0.1 FINAL

This directory contains the system schematic and hardware modification guides for RTAL SYNTECH, based on the Guition JC4827W543 ESP32-S3 platform.

## 1. Hardware documentation

| Document | Language | Description |
|---|---|---|
| [RTAL SYNTECH Schematic V1.0.1](RTAL_Syntech_Schematic_V1.0.1.pdf) | EN / DE | System wiring, audio interfaces and MIDI circuits |
| [JC4827W543 Hardware Modification](RTAL_JC4827W543_HARDWARE_MODIFICATION_EN.pdf) | English | Display reset, GPIO expansion and firmware integration |
| [JC4827W543 Hardware-Modifikation](RTAL_JC4827W543_HARDWARE_MODIFICATION_DE.pdf) | Deutsch | Display-Reset, GPIO-Erweiterung und Umbauanleitung |

## 2. Hardware platform

| Component | Specification |
|---|---|
| Main board | Guition JC4827W543 |
| Microcontroller | ESP32-S3 |
| Display | 480 × 272 pixels, NV3041A, QSPI |
| Touch controller | GT911 |
| Audio DAC | PCM5102A |
| Audio ADC | PCM1808 – optional, project-dependent |
| Preset storage | microSD card |
| MIDI | DIN MIDI input/output and USB MIDI Device |
| Development environment | Arduino IDE 2.3.10 |
| ESP32 Arduino Core | 3.3.11 |

## 3. SYNTECH system schematic

**Page 1 – System architecture:** JC4827W543 main controller, PCM5102A I²S stereo DAC, optional PCM1808 ADC, microSD card, serial MIDI, USB MIDI, GPIO5 display reset and power connections.

**Page 2 – MIDI interface:** alternative optically isolated input circuits using the 6N138 or PC900 optocoupler, and a MIDI output circuit. SYNTECH uses GPIO17 for RX and GPIO18 for TX.

The optional PCM1808 connection includes a signal marked TBD and should not be considered a finalized audio input implementation.

[Open the complete SYNTECH schematic](RTAL_Syntech_Schematic_V1.0.1.pdf).

## 4. JC4827W543 hardware modifications

During development, intermittent display initialization problems were observed, including coloured stripes, black or turquoise areas and a square field with a cross. MIDI and audio could continue to operate. Software initialization changes alone did not provide a reproducible remedy.

### Modification A – Firmware-controlled display reset

The original NV3041A reset circuit uses a passive RC network. Restarting the ESP32-S3 does not necessarily discharge C35 or reset the display controller. The modification allows firmware to issue a defined reset before display initialization. The precise internal cause of the original fault was not proven by measurement.

| Component | Modification |
|---|---|
| R25 | Remove to free GPIO5 |
| GPIO5 | Dedicated open-drain LCD reset output |
| 220 Ω resistor | Connect between GPIO5 and RSTI |
| RSTI | Common connection point of R10 and C35 |
| R10 | Retain original 10 kΩ resistor |
| C35 | Retain original 1 µF capacitor |

```text
                       3.3 V
                         |
                     R10 10 kΩ
                         |
GPIO5 ---- 220 Ω --------+-------- NV3041A RSTI
                         |
                      C35 1 µF
                         |
                        GND

R25: removed
GPIO5: open-drain output
```

GPIO5 pulls RSTI LOW and subsequently releases it, allowing R10 to charge C35. The modification was confirmed working on the RTAL development module on 13 November 2026.

#### Firmware reset sequence

| Phase | Duration |
|---|---:|
| Reset asserted LOW | 50 ms |
| Release and settling | 150 ms |
| Total additional waiting time | 200 ms |
| NV3041A initialization | After reset sequence |

```cpp
#define RTAL_LCD_HW_RESET_ENABLE  1
#define RTAL_LCD_RESET_GPIO       5
#define RTAL_LCD_RESET_LOW_MS     50
#define RTAL_LCD_RESET_RELEASE_MS 150
```

The reset precedes `sGfx->begin(GFX_SPEED)` and runs outside the real-time audio loop. These timings are RTAL reference settings, not universal manufacturer specifications.

### Modification B – GPIO expansion

R20, R21, R22 and R23 were removed to prepare GPIO41 and GPIO42 for future serial communication with additional ESP32-S3 modules. This supports the planned SYNTECH V2.0.0 multi-controller architecture, including distributed polyphony, dedicated effects processing and inter-processor parameter synchronization.

> [!NOTE]
> Modification B is independent of the display reset. UART pin directions, baud rate and protocol must be defined and validated separately. Check remaining circuitry and firmware pin allocation. Use compatible 3.3 V logic, common ground and crossed TX/RX connections.

## 5. Hardware modification status

| Feature | Status |
|---|---|
| GPIO5 display reset | Hardware-confirmed on RTAL development module |
| Original RC reset network | Retained |
| GPIO41 / GPIO42 expansion | Hardware preparation |
| Multi-ESP32-S3 communication | Planned |
| SYNTECH V2.0.0 distributed DSP | Future development |

## 6. Important hardware precautions

> [!CAUTION]
> Disconnect USB, external power and any battery before modifying the board. Use suitable SMD tools and ESD precautions.

- Verify PCB revision, component locations and electrical connections.
- Inspect solder joints and check for shorts to GND and 3.3 V.
- Ensure GPIO5 is not assigned to another firmware function.
- Verify actual flash capacity and matching Arduino IDE settings.
- Check supply voltages and signal levels before connecting external modules.

The guides contain annotated PCB views, electrical explanations, reference firmware code and recommended acceptance tests. The drawn connections are orientation references, not photographs of actual solder joints. Compatibility with every board revision is not guaranteed.

## 7. Recommended reading order

1. Read the hardware modification guide in your preferred language.
2. Review the SYNTECH V1.0.1 schematic.
3. Verify board revision and firmware pin assignments.
4. Perform the required hardware modifications.
5. Connect external audio and MIDI hardware.
6. Compile and upload matching firmware.
7. Verify display, touch, MIDI and audio, including repeated cold boots and warm restarts.

## 8. Shared RealTimeAudioLab hardware platform

The JC4827W543 modification guides are reusable engineering references for RealTimeAudioLab projects. Firmware-controlled display reset provides a defined startup sequence, while optional GPIO expansion prepares future distributed real-time audio systems.

---

**RealTimeAudioLab 2026**

*Embedded Synthesizers · Real-Time DSP · Hardware Engineering · Open Source Development*

[Return to the main project README](../README.md)
