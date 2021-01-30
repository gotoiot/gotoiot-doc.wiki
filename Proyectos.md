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

### Aplicaciones IoT

* [Application MQTT](https://github.com/hello-iot/application-mqtt): Aplicacion integral IoT sobre MQTT que se compone de un broker, un cliente web y un cliente embebido, y utiliza Docker Compose.
* [Application BLE](https://github.com/hello-iot): Aplicacion integral IoT sobre BLE (**Próximamente disponible**).
* [Application WoT](https://github.com/hello-iot): Aplicacion integral IoT sobre WoT (**Próximamente disponible**).

### Proyectos Web

* [Web MQTT Client](https://github.com/hello-iot/web-mqtt-client): Single Page Application de cliente web MQTT.
* [Web BLE Terminal](https://github.com/hello-iot): Single Page Application de terminal web BLE (**Próximamente disponible**).
* [Web WoT Terminal](https://github.com/hello-iot): Single Page Application de terminal web WoT (**Próximamente disponible**).

### Proyectos Embebidos

* [Embedded MQTT Client](https://github.com/hello-iot/embedded-mqtt-cliente): Firmware basado en Arduino para comunicación con un broker remoto utilizando PlatformIO.
* [Embedded BLE Broadcaster](https://github.com/hello-iot): Firmware de envío de tramas BLE (**Próximamente disponible**).
* [Embedded WoT Server](https://github.com/hello-iot): Firmware de servidor WoT basado en Arduino (**Próximamente disponible**).

### Servicios

* [Service BLE Beacons](https://github.com/hello-iot): Servicio que se encarga de leer las tramas de diferentes tipos de beacons y las reporta mediante HTTP. Soporta diversas configuraciones (**Próximamente disponible**).


