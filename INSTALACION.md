# Instalación — CNC Lab-Volt 5400

Versiones: firmware v7.6 · esp32_eth.py v2 · mi-maquina.hal v7.6 · mi-maquina.ini v2.2 ·
autolevel.py v2 · autolevel_apply.py v2 · ejecutar_autolevel.sh v2 · autolevel_probe.ngc v2

**Esta versión no se ha probado en la máquina.** Si ya tienes una configuración que funciona, haz una copia antes:

```bash
cp -r ~/linuxcnc/configs/mi-maquina ~/linuxcnc/configs/mi-maquina.respaldo
```

En los comandos, `<repo>` es la carpeta donde descargaste o clonaste este repositorio.

## 0. Antes de nada: el paso del tornillo

`mi-maquina.ini` usa `SCALE = 1259.84` (tornillo de 1,27 mm/rev). Con la máquina en marcha, ordena `G1 X10 F60` desde una posición conocida y mide el avance:

| Avance medido | Tornillo | Qué hacer |
| --- | --- | --- |
| 10 mm | 1,27 mm/rev | Nada, el `.ini` es correcto |
| ~15,7 mm | 2 mm/rev | En los 3 ejes `SCALE = 800`; `MAX_VELOCITY` 8.0 en X/Y y 5.0 en Z (también en [TRAJ] y [DISPLAY]) |

## 1. Firmware del ESP32 (carpeta `firmware-esp32/`)

1. Abre la carpeta `firmware-esp32` en VS Code con PlatformIO.
2. Revisa las opciones al principio de `src/main.cpp` según el cableado:
   - `SENSORS_NC`: 0 si los fines de carrera son normalmente abiertos, 1 si son normalmente cerrados.
   - `SPINDLE_RELAY`: 0 si el husillo va por PWM, 1 si va por relé.
   - `PROBE_ACTIVO_BAJO`: 1 (por defecto) con la sonda cableada como en el paso 5. GPIO35 necesita una resistencia de pull-up externa de 10 kΩ a 3,3 V.
   - IP del ESP32 (`ip`, por defecto 192.168.10.2): debe coincidir con `ESP32_IP` en `linuxcnc/esp32_eth.py`.
3. Build y Upload. Si PlatformIO no encuentra el puerto, añade `upload_port` en `platformio.ini`.
4. En el monitor serie (115200 baudios) debe salir `=== CNC ESP32 W5500 v7.6 ===`.

## 2. Archivos de la Raspberry Pi (carpeta `linuxcnc/`)

Las rutas de los archivos suponen el usuario `pi` y la carpeta `~/linuxcnc/configs/mi-maquina`. Si usas otras, cámbialas en `mi-maquina.hal` (línea `loadusr`), `mi-maquina.ini` (secciones [DISPLAY] y [AUTOLEVEL]), `ejecutar_autolevel.sh` y `AutoLevelPCB.desktop`.

```bash
mkdir -p ~/linuxcnc/configs/mi-maquina ~/linuxcnc/nc_files
cd ~/linuxcnc/configs/mi-maquina
cp <repo>/linuxcnc/{esp32_eth.py,mi-maquina.hal,mi-maquina.ini} .
cp <repo>/linuxcnc/{autolevel.py,autolevel_apply.py,ejecutar_autolevel.sh} .
chmod +x ejecutar_autolevel.sh autolevel.py autolevel_apply.py
cp <repo>/linuxcnc/autolevel_probe.ngc ~/linuxcnc/nc_files/
cp <repo>/linuxcnc/AutoLevelPCB.desktop ~/Desktop/
```

La Raspberry Pi debe tener una IP fija en la misma red que el ESP32, por ejemplo 192.168.10.1/24 en el puerto Ethernet.

## 3. Pantalla de QtDragon con el botón Auto Level PCB

QtDragon (LinuxCNC 2.9) no lee `UI_FILE` ni `HANDLER` del `.ini`. Busca la pantalla en `qtvcp/screens/qtdragon/`, dentro de la carpeta de configuración:

```bash
cd ~/linuxcnc/configs/mi-maquina
mkdir -p qtvcp/screens
cp -r /usr/share/qtvcp/screens/qtdragon qtvcp/screens/
cp <tu_pantalla>.ui qtvcp/screens/qtdragon/qtdragon.ui   # .ui con un botón llamado btn_autolevel
```

Después abre `qtvcp/screens/qtdragon/qtdragon_handler.py` y añade el código de `linuxcnc/autolevel_para_qtdragon_handler.py` siguiendo sus pasos A a D. Al arrancar LinuxCNC, la terminal debe mostrar `[autolevel] botón conectado`.

## 4. Comprobaciones en la máquina (en este orden)

```bash
halcmd show pin esp32-eth        # en reposo
```

1. `esp32-eth.connected` = TRUE. Si es FALSE, la máquina no se habilita: revisa el cable y las IP.
2. Pulsa cada fin de carrera: su `limit-?-min` debe pasar a TRUE. Si están al revés, cambia `SENSORS_NC`.
3. Toca la fresa con el cobre: `motion.probe-input` debe pasar a TRUE, y volver a FALSE al separarla. Si está al revés, cambia `PROBE_ACTIVO_BAJO`.
4. Pulsa el E-stop físico con la máquina en ON: LinuxCNC debe pasar a E-stop. Al soltarlo hay que rearmar el E-stop y pulsar Machine ON otra vez (el ESP32 no se rehabilita solo).
5. Haz HOME. Si algún eje termina con el error "on limit", invierte el signo de su `HOME_OFFSET`.
6. Si aparecen errores de seguimiento (*following error*) con la máquina en buen estado, sube `FERROR` a 5.0 y `MIN_FERROR` a 2.0.

## 5. Autonivelado de PCB

1. Haz HOME, lleva X/Y al origen del PCB y haz el cero Z tocando el cobre.
2. Conecta la sonda (fresa → GPIO35, cobre → GND) y, en una terminal:
   ```bash
   cd ~/linuxcnc/configs/mi-maquina
   python3 autolevel.py ~/linuxcnc/nc_files/pcb.gcode          # malla 5 x 5
   ```
   Alternativa sin terminal: ajusta el área en `autolevel_probe.ngc` y ejecútalo en QtDragon.
3. Desconecta la sonda, carga el G-code ORIGINAL en QtDragon y pulsa **Auto Level PCB**. Se carga `pcb_leveled.ngc`.
4. La primera vez, sube el origen Z 1–2 mm y ejecútalo en el aire para comprobar que la fresa sigue la placa.
