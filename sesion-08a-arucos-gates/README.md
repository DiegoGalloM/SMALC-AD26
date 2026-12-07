# Sesión 8a — ArUcos y gates

Un **ArUco** es un cuadro blanco y negro que la cámara puede reconocer: cada uno tiene un **ID** y, como su tamaño real es fijo, mientras más pequeño se ve, más lejos está. En esta sesión el dron aprende a **leer ArUcos con su cámara** y a usarlos como **gates** (puertas) para saber hacia dónde ir. La parte que sigue (cruzar la gate azul) está en `sesion-08b-integracion`.

## Para los participantes

1. En VSCode abre la carpeta `sesion-08a-arucos-gates/lecciones` (si no la tienes, `git pull`).
2. Instala lo necesario (una sola vez):
   ```bash
   pip install opencv-contrib-python djitellopy
   ```
3. Imprime los marcadores de `marcadores/` (`aruco_id_0.png`, `aruco_id_1.png` y `aruco_id_2.png`). Son del diccionario `DICT_4X4_50`.
4. Conecta tu computadora al WiFi del Tello (aparece como `TELLO-XXXXX`).
5. Córrelo con **▶**. En las ventanas de cámara presiona **q** para salir.

### Lecciones

| Archivo | Qué aprendes | ¿Vuela? |
|---|---|---|
| `lecciones/01_ver_marcadores.py` | Ver con la cámara del Tello los ArUcos: su **ID**, su centro y el **tamaño de su lado en píxeles**. | No |
| `lecciones/02_explorador_de_gates.py` | **Proyecto final**: una máquina de estados que busca los ArUcos de la ruta en orden (`RUTA_IDS`), se alinea con cada uno, se acerca y lo cruza. | Solo con el staff |

**Teclas en la lección 2:** **t** = iniciar la misión · **q** = detener y aterrizar.

**Seguridad:** la lección 2 arranca con `MODO_VUELO = False`, en modo de prueba: muestra en pantalla las órdenes que mandaría, pero no despega. Solo el staff cambia `MODO_VUELO` a `True` después de revisar el espacio y el equipo.

### Archivos de la carpeta

| Archivo | Qué hace |
|---|---|
| `lecciones/aruco_utils.py` | Funciones compartidas: `crear_detector()` y `detectar_marcadores()`, que regresan el ID, el centro y el lado en píxeles de cada marcador. No necesitas modificarlo. |
| `lecciones/01_ver_marcadores.py` | Lección 1 (ver los IDs). |
| `lecciones/02_explorador_de_gates.py` | Lección 2 (explorador de gates). |
| `herramientas/generar_marcadores.py` | Genera las imágenes imprimibles de los ArUcos 0, 1 y 2 en `marcadores/`. Solo hace falta si quieres volver a crearlas. |
| `marcadores/` | Imágenes de los ArUcos con ID 0, 1 y 2, listas para imprimir. |
| `presentacion/arucos-gates.html` | Presentación de la sesión. |

### Para pensar

1. ¿Qué dos datos de un ArUco usa el dron para decidir hacia dónde moverse?
2. ¿Por qué la lección 2 usa una tolerancia mayor para "reajustar" que para "centrado"?
3. ¿Qué estados tiene la máquina de estados del explorador y qué hace el dron si pierde el ArUco?

## Para el staff

- **Presentación:** abre `presentacion/arucos-gates.html` en el navegador.
- Antes de habilitar el vuelo real (`MODO_VUELO = True`) revisa el espacio, la batería y los ajustes de montaje de la sección `AJUSTES PARA EL MONTAJE` (por ejemplo `TAMANO_PARA_CRUZAR`, que depende de la cámara y la gate).
