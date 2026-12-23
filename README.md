# fingerprint-zigbee

Se crea un dispositivo nuevo en ESPHome Builder de Home Assistant y se flashea por USB con el YAML.

**<ins>[FLASHEAR ESP32-C6 COMO DISPOSITIVO ZIGBEE]</ins>**

En ESPHome Builder se pulsa en New Device.  Saltará el asistente. Se selecciona Empty configuration. Un asistente normal añadiría wifi:, api: y ota:, pero al ser un dispositivo zigbee no es necesario.

Se le pone el nombre fingerprint-zigbee (o el que prefieras) y se pulsa Edit.

Borra todo el contenido que genere por defecto y se pega el YAML completo. Si el nombre del dispositivo es otro, cambia name: y friendly_name: al principio.

Pulsa Install. Elige Manual download y luego Factory format. Espera a que compile y descarga el .bin.

Conecta el segundo C6 por USB al ordenador. Abre web.esphome.io con Chrome o Edge, pulsa Connect, elige el puerto y selecciona el .bin.

En cuanto el dispositivo termina de flashearse se pondrá solo en modo emparejamiento, por lo que hay que ir a Zigbee2MQTT del Home Assistant y seleccionar "Permit join" para que se pueda integrar en tu red zigbee.
