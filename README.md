# SMALC AD26 — Programación de drones Tello

Material del curso de programación con drones **DJI Tello** de **SMALC** (Sin Miedo A La Corriente), el programa de divulgación de ciencia y tecnología de [VANTTEC](https://www.vanttec.com/#/smalc), Tec de Monterrey.

## ¿Qué es este curso?

Un curso práctico en Python donde el dron pasa de "despegar y aterrizar" a **ver, corregirse solo y tomar decisiones**: leer sus sensores, usar la cámara con OpenCV, controlar su movimiento con control proporcional (P), seguir objetos, reconocer marcadores ArUco, organizar su comportamiento con máquinas de estados y, al final, rescatar a Blu en un rally.

Está pensado para niñas y niños de alrededor de 12 años. Cada sesión trae presentación, actividades con partes por completar (busca **✏️** o `TODO`) y, casi siempre, un simulador o una webcam para practicar antes de volar de verdad.

## Sesiones

| Carpeta | Tema | Qué se construye |
|---|---|---|
| `sesion-02-vscode-git-opencv-yolo` | VSCode, Git, GitHub, OpenCV y YOLO | Tu entorno de trabajo, tu primer commit y demos de visión por computadora |
| `sesion-03-que-es-un-dron` | ¿Qué es un dron? | Primeros scripts del Tello: despegar, aterrizar y leer sus sensores |
| `sesion-04-opencv-rally` | OpenCV desde cero | 7 mini-lecciones y un rally de 6 retos de visión |
| `sesion-05-pid-dron` | Control proporcional (P) | Un dron que mantiene altura, vuela derecho, recorre una distancia exacta y se mantiene a distancia de un ArUco |
| `sesion-06-visual-servoing` | Visual servoing | Encontrar el centro de la imagen, medir el error y centrar un objeto con el dron |
| `sesion-07-maquinas-de-estados` | Máquinas de estados | El "cerebro" del dron: 5 lecciones y una misión propia de cada equipo |
| `sesion-08a-arucos-gates` | ArUcos y gates | Leer ArUcos con la cámara del Tello y un explorador que atraviesa gates |
| `sesion-08b-integracion` | Integración: la gate azul | Juntar visión, control, movimientos y cerebro para cruzar la gate azul |
| `sesion-10-integracion-final` | Integración final | Entender un zigzag de ArUcos y completar el rescate de Blu |
| `sesion-11-rally-general` | Rally general | 6 retos de todo el curso en el simulador, con marcador en vivo |

Cada carpeta tiene su propio `README.md` con los pasos y la explicación de cada archivo.

## Requisitos

- **Python 3.10 o superior** (con `pip`).
- **[Visual Studio Code](https://code.visualstudio.com/)** con la extensión de Python.
- **[Git](https://git-scm.com/downloads)** y una cuenta de GitHub.
- **Un dron DJI Tello** (para las sesiones de vuelo; varias actividades corren en simulador o con webcam).
- **WiFi**: para volar, la computadora se conecta a la red del dron (`TELLO-XXXXX`). Eso significa que mientras vuelas no tendrás internet, así que instala todo antes.

Instala las librerías de Python (una sola vez):

```bash
pip install -r requirements.txt
```

## Cómo bajar el material

La primera vez, clona el repositorio:

```bash
git clone https://github.com/DiegoGalloM/SMALC-AD26.git
```

Después abre la carpeta `SMALC-AD26` en VSCode. Cuando el staff agregue una sesión nueva o corrija algo, entra a la carpeta del repo y actualiza:

```bash
git pull
```

## Estructura

```
SMALC-AD26/
├── README.md
├── requirements.txt
├── sesion-02-vscode-git-opencv-yolo/   # presentación, demos en vivo, código del Tello, actividad del primer commit
├── sesion-03-que-es-un-dron/           # scripts del Tello (tello/)
├── sesion-04-opencv-rally/             # lecciones, rally de retos, herramientas, demo y presentación
├── sesion-05-pid-dron/                 # actividades de control P (demos/)
├── sesion-06-visual-servoing/          # lecciones (lecciones/) y presentación (presentacion/)
├── sesion-07-maquinas-de-estados/      # lecciones (con dron.py) y presentación
├── sesion-08a-arucos-gates/            # lecciones, herramientas, marcadores imprimibles y presentación
├── sesion-08b-integracion/             # reto de la gate azul (reto_gate/) y presentación
├── sesion-10-integracion-final/        # actividades 1 y 2, blu_funciones.py y dron.py
└── sesion-11-rally-general/            # rally/ (retos) y marcador/ (marcador en vivo)
```

Cada sesión vive en su propia carpeta. Si agregas una sesión o reto nuevo, crea una carpeta nueva a este mismo nivel, con su propio `README.md` en el mismo formato.

## Créditos

Mantenido por el equipo de VANTTEC como parte de SMALC.
