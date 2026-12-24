# fingerprint-zigbee

Lector de huellas dactilares R503 conectado a un ESP32-C6 que funciona como dispositivo Zigbee. Se integra en Home Assistant a través de Zigbee2MQTT y se programa con ESPHome.

## Material necesario

1. ESP32-C6
2. Lector de huellas R503

## Esquema de cableado

![Esquema de cableado](ESQUEMA-FINGERPRINT.jpg)

El ESP32-C6 debe flashearse con [este YAML](fingerprint-zigbee.yaml) siguiendo las instrucciones de la sección siguiente.

## Flashear el ESP32-C6 como dispositivo Zigbee

1. En ESPHome Builder de Home Assistant, pulsa **New Device**.
2. En el asistente, selecciona **Empty configuration**. Un asistente normal añadiría `wifi:`, `api:` y `ota:`, pero al ser un dispositivo Zigbee no son necesarios.
3. Ponle el nombre `fingerprint-zigbee` (o el que prefieras) y pulsa **Edit**.
4. Borra todo el contenido generado por defecto y pega el YAML completo. Si usas otro nombre, cambia `name:` y `friendly_name:` al principio del archivo.
5. Pulsa **Install**, elige **Manual download** y después **Factory format**. Espera a que compile y descarga el archivo `.bin`.
6. Conecta el ESP32-C6 por USB al ordenador.
7. Abre [web.esphome.io](https://web.esphome.io) con Chrome o Edge, pulsa **Connect**, elige el puerto y selecciona el `.bin`.
8. Cuando termine de flashearse, el dispositivo entra solo en modo emparejamiento. Ve a Zigbee2MQTT en Home Assistant y pulsa **Permit join** para añadirlo a tu red Zigbee.

## Uso

Los usuarios corresponden a los slots de huella 1 a 4 (Usuario1 a Usuario4). Para registrar una huella, elige el slot con la entidad `Fingerprint slot` y activa `Enroll`.

## Limitaciones conocidas

### Límite de entidades

ESPHome limita el número de entidades que puede exponer por Zigbee a 16. Tal y como está configurado este proyecto, solo permite tener sensores binarios para 4 usuarios, que se encienden y se apagan en el momento de leer su huella.

### Contador de huellas

El sensor `Fingerprint count` no se actualizaba correctamente cuando su valor cambiaba de uno en uno. Para evitarlo, el contador cambia de diez en diez, de modo que cada cambio siempre se reporta. Por eso la entidad se llama `Fingerprint count x10`.

Opcionalmente, puedes crear un ayudante de tipo **Plantilla** (sensor) en Home Assistant que muestre el valor real:

```
{{ (states('sensor.<IEEE>_analog_input_1') | float(0) / 10) | round(0) | int }}
```
