## Información contextual

El desarrollo de IoT requiere que se tengan múltiples configuraciones para poder programar distintos Things y dispositivos, así como también diversas herramientas instaladas en el sistema de desarrollo tales como servidores web, compiladores, bases de datos y muchos otros servicios.

En un ambiente de tales circunstancias se debe lograr que la instalación de herramientas y dependencias resulte fácil de realizar sin que se deba caer en guías de instalación y configuración por cada herramienta necesaria. Por ese motivo recomendamos fuertemente tres herramientas clave para el desarrollo de IoT.

* **Visual Studio Code**: Es probablemente el IDE más utilizado en el mundo, y mediante sus extensiones puede utilizarse para diversos propósitos de manera simple e intuitiva, asi como también aprovechando todas las capacidades que posee, tales como la edición de texto, debug, entre otros. 
* **Ecosistema Docker**: El ecosistema Docker (específicamente Docker y Docker Compose) permite desplegar aplicaciones en containers de igual manera en los distintos sistemas operativos, por lo que facilita enormemente el desarrollo y despliegue de aplicaciones productivas.
* **PlatformIO**: PlatformIO es una herramienta muy poderosa para el desarrollo de sistemas embebidos. Permite la compilacion para multiples entornos, placas, framerworks y demás a través de una interfaz simple y unificada. También maneja automáticamente la instalación de librerías dentro de cada aplicación y permite el flasheo del programa, el monitoreo de puerto serie, debug, profiling, testing, entre muchas otras funciones. Además viene disponible como una extensión de Visual Studio Code.

Si bien no es restrictivo, el uso de un sistema Linux para desarrollo es siempre conveniente. Cualquier versión es válida, aunque las basadas en Debian son las más convenientes (Ubuntu, Mint, Debian).

## Instalación

En esta sección se describe de qué manera instalar y configurar cada una de las herramientas más utilizadas enlazando con páginas internas de Goto IoT así como también a páginas externas.

* **Visual Studio Code**: Para instalar VS Code seguir los pasos de instalación oficial desde [este link](https://code.visualstudio.com/download).
* **Docker**: Para instalar Docker seguir el [artículo de instalación](https://www.gotoiot.com/pages/articles/docker_installation/index.html) que se encuentra en nuestra web. En caso de necesitar información complementaria, en la [web oficial](https://docs.docker.com/get-docker/) están todos los detalles necesarios.
* **Docker Compose**: Para instalar Docker Compose seguir el [artículo de instalación](https://www.gotoiot.com/pages/articles/docker_installation/index.html) que se encuentra en nuestra web. En caso de necesitar información complementaria, en la [web oficial](https://docs.docker.com/compose/install/) están todos los detalles necesarios.
* **Ecosistema Docker en Raspberry Pi**: Para los casos donde se desea instalar el ecosistema Docker (Docker y Docker Compose) en una Raspberry Pi, en [este link](https://devdojo.com/bobbyiliev/how-to-install-docker-and-docker-compose-on-raspberry-pi) se encuentra una completa guía para realizar la instalación de ambas herramientas.
* **PlatformIO**: Esta herramienta es extremadamente potente para el desarrollo de sistemas embebidos. Se la puede instalar como una herramienta standalone dentro de cualquier sistema operativo siguiendo la [documentación oficial](https://platformio.org/install), o bien seguir [nuestra guía paso a paso](https://www.gotoiot.com/pages/articles/platformio_vscode_installation/) para instalarlo y configurarlo dentro de Visual Studio Code, que es lo más recomendable.