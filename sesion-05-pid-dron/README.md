# Sesión 5 — Control proporcional (P) del dron

Hasta ahora le dábamos órdenes al dron "a ojo" (avanza 2 segundos y ojalá llegue). En esta sesión el dron **mide, compara y corrige**: calcula el **error** entre lo que quiere y lo que tiene, y mueve los motores en proporción a ese error. Eso es un **controlador P**:

```
error  = lo que quiero - lo que mido
salida = KP * error
```

Mientras más lejos de la meta, más rápido se mueve; al acercarse, baja solo la velocidad.

## Para los participantes

1. En VSCode abre la carpeta `sesion-05-pid-dron/demos` (si no la tienes, `git pull`).
2. Instala lo necesario (una sola vez):
   ```bash
   pip install djitellopy opencv-contrib-python matplotlib
   ```
   (`opencv-contrib-python` solo se usa en la actividad 05 y `matplotlib` solo para graficar.)
3. Conecta tu computadora al WiFi del Tello (aparece como `TELLO-XXXXX`).
4. En los archivos con actividad busca **`TODO`**: son las partes que tú completas. Cada archivo explica arriba la idea y qué espacio necesitas libre.
5. Vuela siempre con el staff.

### Archivos

| Archivo | Qué aprendes | Qué sensor usa |
|---|---|---|
| `01_Dron_RC_Movement.py` | Mover el dron con `send_rc_control` y por qué hay que mandarle un "detente". Ejemplo completo. | ninguno (por tiempo) |
| `06_Dron_Altura_Simple.py` | Tu primer control P: mantener una altura. Ya funciona completo; solo cambias `ALTURA_QUE_QUIERO_CM` y `KP` y observas. Termina con preguntas para pensar. | ToF (hacia abajo) |
| `02_Dron_Linea_Recta_P.py` | Volar derecho corrigiendo el giro según el error de ángulo. Incluye un "empujón" artificial para ver cómo reacciona tu control. | yaw |
| `03_Dron_Un_Metro_P.py` | Avanzar una distancia exacta integrando la velocidad (odometría). Trae un modo de calibración sin volar. | velocidad en x |
| `04_Dron_Altura_P.py` | Mantener una altura y reaccionar cuando la meta cambia a mitad del vuelo (escalón). | ToF (hacia abajo) |
| `05_Dron_Aruco_P.py` | Mantener una distancia fija a un ArUco usando la cámara y la fórmula pinhole. Trae un modo de calibración sin volar. | cámara |
| `ejercicio_P.py` | Ejemplo corto de control P para subir a una altura objetivo. | ToF (hacia abajo) |
| `graficar_csv.py` | Dibuja el CSV que dejan las actividades 02 a 05. | — |

### Actividades 02 a 05: qué completas

Cada actividad tiene sus `TODO` numerados dentro del archivo; síguelos en orden. En general:

- **Parámetros:** `KP` empieza en `0.0` (sin control). Pruébalo con distintos valores y compara.
- **Cálculos:** el error y la salida P.
- **Calibración:** en la 03 y la 05 hay un `MODO_CALIBRACION`. Con `True` el dron **no vuela**: sirve para medir con el dron en la mano.

Los límites de seguridad (alturas límite, tiempo máximo, velocidad máxima) ya vienen escritos. **No los quites.**

### Graficar tus resultados

Cada actividad de la 02 a la 05 guarda un CSV en la carpeta desde la que corres el programa (`log_02_linea_recta.csv`, `log_03_un_metro.csv`, `log_04_altura.csv`, `log_05_aruco.csv`). Para verlo:

```bash
python graficar_csv.py log_02_linea_recta.csv
```

La primera columna es el tiempo y cada columna siguiente sale en su propia gráfica.

### Para pensar

1. ¿Qué pasa si `KP` es muy chico? ¿Y si es muy grande?
2. ¿Por qué un control con `sleep` no se entera cuando algo sale mal?
3. ¿Qué sensor del dron te dice cada cosa: el ángulo, la altura, la velocidad? ¿Y la distancia hacia el frente?
