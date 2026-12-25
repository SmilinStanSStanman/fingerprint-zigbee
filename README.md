# fingerprint-zigbee

Lector de huellas dactilares R503 conectado a un ESP32-C6 que funciona como dispositivo Zigbee. Se integra en Home Assistant a través de Zigbee2MQTT y se programa con ESPHome.

## Material necesario

1. Seeed Studio XIAO ESP32-C6 (en ESPHome se usa como placa `esp32-c6-devkitc-1`).
2. Lector de huellas R503.
3. Antena externa para el XIAO ESP32-C6 (el YAML la activa por defecto, con GPIO3 en nivel bajo y GPIO14 en nivel alto).
4. Cables de conexión.

## Esquema de cableado

![Esquema de cableado](ESQUEMA-FINGERPRINT.jpg)

Las líneas de datos van cruzadas: el TX de un dispositivo se conecta al RX del otro.

| Pin del R503 | Nombre | Se conecta al XIAO ESP32-C6 |
|---|---|---|
| 1 | Alimentación 3,3 V | 3V3 |
| 2 | GND | GND |
| 3 | TXD (salida de datos) | GPIO17 (D7, RX del ESP32) |
| 4 | RXD (entrada de datos) | GPIO16 (D6, TX del ESP32) |
| 5 | WAKEUP (detección de dedo) | GPIO2 (D2) |
| 6 | 3.3VT (alimentación del sensor táctil) | 3V3 |

El ESP32-C6 debe flashearse con [este YAML](fingerprint-zigbee.yaml) siguiendo las instrucciones de la sección siguiente.

## Flashear el ESP32-C6 como dispositivo Zigbee

1. En ESPHome Builder de Home Assistant, pulsa **New Device**.
2. En el asistente, selecciona **Empty configuration**. Un asistente normal añadiría `wifi:`, `api:` y `ota:`, pero al ser un dispositivo Zigbee no son necesarios.
3. Ponle el nombre `fingerprint-zigbee` (o el que prefieras) y pulsa **Edit**.
4. Borra todo el contenido generado por defecto y pega el YAML completo. Si usas otro nombre, cambia `name:` y `friendly_name:` al principio del archivo.
5. Pulsa **Install**, elige **Manual download** y después **Factory format**. Espera a que compile y descarga el archivo `.bin`.
6. Conecta el ESP32-C6 por USB al ordenador.
7. Abre [web.esphome.io](https://web.esphome.io) con Chrome o Edge, pulsa **Connect**, elige el puerto y selecciona el `.bin`.
8. Cuando termine de flashearse, el dispositivo busca red Zigbee al arrancar. Antes de reiniciarlo, ve a Zigbee2MQTT en Home Assistant y pulsa **Permit join**. Si no se empareja, reinicia el ESP32-C6 con el modo Permit join ya activo.
9. Cuando termine la entrevista, ejecuta **Reconfigure** sobre el dispositivo en Zigbee2MQTT.

Si más adelante cambias el YAML, borra la flash completa del ESP32-C6 antes de flashear, elimina el dispositivo en Zigbee2MQTT y vuelve a emparejarlo. Así se evita que queden restos del firmware anterior.

## Memorizar usuarios

1. Pon `Fingerprint slot` en la posición (slot) que quieras usar, de 1 a 200. Si eliges, por ejemplo, la 1, el lector identificará después a ese usuario con ese número.
2. Pulsa `Enroll`.
3. Pon la huella en el lector dos veces. Con cada lectura correcta, parpadeará con luz azul. Cuando haya terminado, `Enroll` se desactivará solo y la huella quedará memorizada en el slot seleccionado.

Para borrar una huella, selecciona su slot en `Fingerprint slot` y activa `Delete fingerprint`. `Delete all fingerprints` borra todas las huellas del lector.

## Entidades expuestas

| Entidad | Descripción |
|---|---|
| `Fingerprint OK` | Pasa a Encendido durante un segundo cuando se reconoce una huella. |
| `Fingerprint Not Recognized` | Pasa a Encendido durante un segundo cuando la huella no se reconoce. |
| `Fingerprint Registered` | Pasa a Encendido durante un segundo cuando termina un registro. |
| `Acquiring fingerprint` | Indica que el lector está capturando una huella. |
| `Fingerprint count x10` | Número de huellas memorizadas, multiplicado por 10. |
| `Last fingerprint ID x10` | Slot de la última huella reconocida, multiplicado por 10. |
| `Reliability of last fingerprint` | Fiabilidad de la última lectura. |
| `Reader status` | Estado del lector. |

Solo hay 4 sensores binarios para no superar el límite de 16 bindings de Zigbee, por lo que no hay un sensor por cada usuario. Para saber qué usuario ha sido, usa el ID de la última huella.

## Notas de funcionamiento

Los sensores `Fingerprint count x10` y `Last fingerprint ID x10` se publican multiplicados por 10 (por ejemplo, el slot 3 llega como 30). Con valores que cambian de uno en uno, Zigbee2MQTT no recibía las actualizaciones de forma fiable; multiplicar por 10 y usar `report: force` en los sensores del lector hace que cada cambio se envíe.

Tras emparejar el dispositivo, ejecuta **Reconfigure** en Zigbee2MQTT. Puede aparecer el aviso `Value is not a number, got number (NaN)` si el lector aún no ha leído ninguna huella; es normal.

El ID llega antes que `Fingerprint OK`. Usa `Fingerprint OK` (paso a Encendido) como disparador de las automatizaciones y lee el ID en ese momento. Si repites la misma huella, el ID no cambia, pero `Fingerprint OK` se enciende igualmente.

## Valores reales en Home Assistant (opcional)

Puedes crear ayudantes de tipo **Plantilla** (sensor) en Home Assistant que muestren el valor real, sin multiplicar por 10. Cambia `sensor.<IEEE>_analog_input_1` y `sensor.<IEEE>_analog_input_2` por los entity_id del `Fingerprint count x10` y del `Last fingerprint ID x10` de tu dispositivo.

### Plantilla para `Fingerprint count`

```
{% set v = states('sensor.<IEEE>_analog_input_1') | float(none) %}
{% if v is none %}
  unknown
{% else %}
  {{ (v / 10) | round(0) | int }}
{% endif %}
```

### Plantilla para `Last fingerprint ID`

```
{% set v = states('sensor.<IEEE>_analog_input_2') | float(none) %}
{% if v is none or v > 2000 %}
  unknown
{% else %}
  {{ (v / 10) | round(0) | int }}
{% endif %}
```
