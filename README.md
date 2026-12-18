# Modernización de la fresadora CNC Lab-Volt 5400

Sistema de control para la fresadora didáctica Lab-Volt 5400, cuyo controlador original quedó obsoleto. Una Raspberry Pi 5 con LinuxCNC 2.9 y la interfaz QtDragon planifica las trayectorias. Un ESP32 DevKit, conectado por Ethernet con un módulo W5500, genera los pulsos de paso y dirección para tres drivers DM542 y lee los sensores. Ambos niveles intercambian paquetes UDP a 1 kHz verificados con CRC-16.

![Diagrama de bloques](docs/diagrama-bloques.png)

## Estado de esta versión

> **Las correcciones de esta versión no se han probado en la máquina.**
> Incluyen la generación simultánea de pulsos en los tres ejes, el uso de los dos núcleos del ESP32, los nuevos límites de velocidad, la cadena de habilitación con E-stop físico y pérdida de conexión, y el flujo completo de autonivelado de PCB.
> Sigue los pasos de comprobación de [INSTALACION.md](INSTALACION.md) antes de mecanizar.

## Contenido

| Carpeta | Contenido |
|---|---|
| `firmware-esp32/` | Firmware v7.6 en C++ (PlatformIO, Arduino-ESP32 2.0.x, FreeRTOS) |
| `linuxcnc/` | Componente HAL `esp32-eth` (Python), archivos `mi-maquina.hal` y `mi-maquina.ini`, scripts de autonivelado y código para el botón de QtDragon |
| `docs/` | Diagrama de bloques y esquema de conexiones del ESP32 |

## Hardware

| Componente | Modelo |
|---|---|
| Computadora de control | Raspberry Pi 5 con LinuxCNC 2.9 (QtDragon) |
| Controlador de movimiento | ESP32 DevKit (doble núcleo) |
| Interfaz de red | Módulo W5500 por SPI |
| Drivers | 3 × DM542, 1600 pasos/vuelta |
| Motores | NEMA 23: 1,8 N·m 3 A (X, Y) y 2,4 N·m 4 A (Z) |
| Husillo | Motor CC de 60 W con controlador KBIC-240D, consigna por PWM |
| Tornillos de avance | 20 hilos/pulgada (1,27 mm/rev), escala 1259,84 pasos/mm |

### Pines del ESP32

| Señal | GPIO | Señal | GPIO |
|---|---|---|---|
| X PUL / DIR | 16 / 17 | Fin de carrera X / Y / Z | 26 / 13 / 27 (pull-up interno) |
| Y PUL / DIR | 32 / 14 | Paro de emergencia | 36 (pull-up externo 10 kΩ) |
| Z PUL / DIR | 33 / 21 | Puerta | 34 (pull-up externo 10 kΩ) |
| ENA (común) | 25 | Sonda | 35 (pull-up externo 10 kΩ) |
| W5500 CS / SCK / MISO / MOSI | 5 / 18 / 19 / 23 | Husillo (PWM 5 kHz) / Lámpara | 22 / 4 |

![Conexiones del ESP32](docs/conexiones-esp32.png)

## Protocolo

| Paquete | Sentido | Tamaño | Contenido |
|---|---|---|---|
| Comando | Raspberry Pi → ESP32 (puerto 8888) | 26 bytes | secuencia, marca de tiempo, posición objetivo X/Y/Z en pasos, rpm del husillo, habilitación, banderas (E-stop, husillo, lámpara), CRC-16 |
| Estado | ESP32 → Raspberry Pi (puerto 8889) | 22 bytes | secuencia, posición X/Y/Z en pasos, límites, home, estado (E-stop, puerta, conexión, sonda), CRC-16 |

Los campos van en *little-endian*. El CRC-16 usa el polinomio 0xA001 con valor inicial 0xFFFF, igual que Modbus RTU. Direcciones por defecto: ESP32 en 192.168.10.2/24.

El sistema funciona en lazo abierto: la posición que devuelve el ESP32 es la cuenta de pasos emitidos, no una medición del eje.

## Instalación

Ver [INSTALACION.md](INSTALACION.md).

## Autores

Juan Obando — Escuela Politécnica Nacional, Quito, Ecuador.

## Licencia

[MIT](LICENSE)
