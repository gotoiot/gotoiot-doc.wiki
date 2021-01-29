# Proyectos

## Clasificación

Los proyectos dentro de [Hello IoT](https://github.com/hello-iot) pueden ser de diferentes tipos:

* **Proyectos Web**: Empiezan con el prefijo `web`. Son generalmente una Single Web Application que provee una interfaz para comunicarse con algún servidor remoto a través de algún protocolo en particular para realizar alguna tarea específica. En otros casos actúan como una terminal para enviar y recibir mensajes.
* **Proyectos Embebidos**: Empiezan con el prefijo `embedded`. Son generalmente una firmware que se encarga de comunicarse con algún cliente o servidor remoto a través de un procotolo en particular para realizar alguna tarea específica.
* **Servicios**: Empiezan con el prefijo `service`. Son generalmente código en algún lenguaje específico que se encarga de realizar una tarea en particular. 
* **Herramientas**: Empiezan con el prefijo `tools`. Mayormente es código que se encarga de realizar alguna tarea específica que es útil para el desarrollo, tal como un parser, un generador, o similares.
* **Aplicaciones**: Empiezan con el prefijo `application`. Son generalmente un proyecto que importan otros proyectos (tales como Web o Embebidos) como submodulos de git. Además, en muchos casos utilizan Docker o Docker Compose para ser desplegados.

## Proyectos disponibles

En esta sección se encuentran todos los proyectos disponibles de Hello IoT, que generalmente mantiene una correlación con la [sección proyectos](https://www.helloiot.net/pages/projects) de nuestra web. En los casos donde es posible se los cataloga según una categoría, y en caso contrario como otros.

### MQTT

MQTT es un protocolo ampliamente utilizado en el mundo de IoT. Para leer material al respecto consultar nuestra [sección artículos](https://www.helloiot.net/pages/articles). Los proyectos disponibles sobre el tema son:

* [Application MQTT](https://github.com/hello-iot/application-mqtt): Aplicacion integral IoT sobre MQTT que se compone de un broker, un cliente web y un cliente embebido, y utiliza Docker Compose.
* [Web MQTT Client](https://github.com/hello-iot/web-mqtt-client): Single Page Application de cliente web MQTT.
* [Embedded MQTT Client](https://github.com/hello-iot/embedded-mqtt-cliente): Firmware basado en Arduino para comunicación con un broker remoto utilizando PlatformIO.

### Bluetooth Low Energy

> Este material estará próximamente disponible.

BLE es un protocolo ampliamente utilizado en el mundo de IoT. Para leer material al respecto consultar nuestra [sección artículos](https://www.helloiot.net/pages/articles). Los proyectos disponibles sobre el tema son:

* [Application BLE](https://github.com/hello-iot): Aplicacion integral IoT sobre BLE.
* [Service BLE Beacons](https://github.com/hello-iot): Servicio que se encarga de leer las tramas de diferentes tipos de beacons y las reporta mediante HTTP. Soporta diversas configuraciones.
* [Web BLE Terminal](https://github.com/hello-iot): Single Page Application de terminal web BLE.
* [Embedded BLE Broadcaster](https://github.com/hello-iot): Firmware de envío de tramas BLE.


### Web of Things

> Este material estará próximamente disponible.

Web of Things (WoT) es un protocolo que adopta las herramientas que le dieron éxito a la World Wide Web y lo traslada al mundo de IoT. Para leer material al respecto consultar nuestra [sección artículos](https://www.helloiot.net/pages/articles). Los proyectos disponibles sobre el tema son:

* [Application WoT](https://github.com/hello-iot): Aplicacion integral IoT sobre WoT.
* [Web WoT Terminal](https://github.com/hello-iot): Single Page Application de terminal web WoT.
* [Embedded WoT Server](https://github.com/hello-iot): Firmware de servidor WoT basado en Arduino.


