# Sesión 3 — ¿Qué es un dron?

En esta sesión conocemos el **Tello** y le damos nuestras primeras órdenes desde Python: conectarse, despegar, subir, esperar y aterrizar. También aprendemos a **leer sus sensores** (batería, altura, orientación, aceleración) para saber qué está pasando mientras vuela.

## Para los participantes

1. En VSCode abre la carpeta `sesion-03-que-es-un-dron/tello` (si no la tienes, `git pull`).
2. Instala lo necesario (una sola vez):
   ```bash
   pip install djitellopy
   ```
3. Enciende el Tello y conecta tu computadora a su WiFi (aparece como `TELLO-XXXXX`).
4. Abre un archivo y córrelo con **▶**. Antes de volar, revisa los números de la sección `# PARAMETROS` del archivo.
5. Vuela siempre con el staff y en un espacio despejado.

### Archivos

Todos están en `tello/`. Cada uno conecta con el dron y usa la librería `djitellopy`.

| Archivo | Qué hace | ¿Vuela? |
|---|---|---|
| `tello_despegue_aterrizaje_altura.py` | Imprime sin parar la altura (calculada, ToF y barómetro), los ángulos (yaw, pitch, roll) y la aceleración. Las líneas de despegue vienen comentadas: sirve para ver los sensores con el dron en la mano. Se detiene con **Ctrl+C**. | No (por defecto) |
| `tello_despegue_aterrizaje_Logger.py` | Despega, sube `ALTURA_ADICIONAL_CM`, espera `SEGUNDOS_EN_EL_AIRE` y aterriza. Activa el *logger* de `djitellopy` para que la telemetría se imprima sola. | Sí |
| `tello_despegue_aterrizaje_Log_Mano.py` | Despega, sube y aterriza, pero tú decides cuándo imprimir: la función `telemetria()` muestra batería, alturas y orientación antes de despegar, después de subir y después de aterrizar. | Sí |
| `tello_despegue_aterrizaje_panel_sensores.py` | Despega y hace un recorrido (arriba, derecha, abajo, izquierda) mientras un **hilo aparte** redibuja un panel con orientación, velocidad, aceleración, altura y estado del dron. | Sí |

### Parámetros que puedes cambiar

- `ALTURA_ADICIONAL_CM`: cuánto sube el dron después de despegar (el comentario del archivo indica el rango válido, 20-500 cm).
- `SEGUNDOS_EN_EL_AIRE`: cuánto tiempo flota antes de aterrizar.
- `INTERVALO_LOG_SEGUNDOS` (solo en el panel de sensores): cada cuánto se actualiza el panel.

### Para pensar

1. ¿Qué diferencia hay entre `get_height()`, `get_distance_tof()` y `get_barometer()`?
2. ¿Qué cambia en los números de yaw, pitch y roll cuando inclinas el dron con la mano?
3. ¿Por qué el panel de sensores necesita un hilo aparte mientras el dron vuela?
