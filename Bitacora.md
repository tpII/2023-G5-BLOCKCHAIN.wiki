<h1 align="center"> SSCS BLOCKCHAIN WIKI </h1>

# 27 de Agosto de 2023

* Formación del grupo
  * Ercoli Juan Martín, Llamocca Brian, Matto Joaquín, Stella Joaquín
* Investigacion y recopilación de información de proyectos similares previos
* Creación del repostorio en github
  * https://github.com/Juanercoli/2023-G5-BLOCKCHAIN/
* Creación de la bitacora en github wiki
* Elección del nombre de proyecto y logo
* Elección de Discord como medio de comunicación
  * Pedir link de invitación a los autores
* Inicio del plan de proyecto
  * Se inicia la escritura del plan de proyecto 2023 con basamiento en el plan de proyecto del año 2020 llamado 2020-ps-6-BLOCKCHAIN (https://github.com/tpII/2020-ps-6-blockchain)
  * Pedir link del informe a los autores

# 29 de Agosto de 2023

* Lectura de cómo se crea una Blockchain básica con Python
  > https://recursospython.com/guias-y-manuales/aplicacion-blockchain-desde-cero/

# 31 de Agosto de 2023

* Lectura del informe
  > https://riunet.upv.es/handle/10251/153090
* Dudas
  * ¿Hardware? 
  * ¿Qué es blockchain? ¿Cómo es la busqueda de un producto?
  * ¿Que es una cadena de suministro? ¿Cómo es una cadena de suministro?
    * ¿Que beneficios trae al metodo tradicional de seguimiento de la cadena de suministro?
    * ¿Cómo aseguramos la seguridad?
  * ¿Simularlo en una blockchain armada?
  * ¿Impacto energetico?
  * ¿Cómo se piensa descentralizar?
  * ¿Escalabilidad?
  * Visibilidad de datos: ¿Quién los puede ver? ¿Cómo los puede ver? ¿Seguridad?
  * Cada agente participante de la cadena de suministro: ¿Posee un dispositivo de entrada de datos? ¿Es un nodo? ¿De qué depende? En caso que los agentes no tengan nodos ¿La solución se da con servidores?

# 4 de Septiembre de 2023

## Conceptos básicos
A continuación, se realizan breves definiciones de los principales conceptos básicos del proyecto.

### Cadena de Suministro
> Una cadena de suministro es un sistema que abarca todas las actividades, personas, entidades, recursos y tecnología involucrados en la creación y entrega de un producto o servicio, desde el proveedor inicial hasta el cliente final. Esto incluye la adquisición de materias primas, la producción, el almacenamiento y la distribución.

### Blockchain
> Blockchain es una tecnología de registro distribuido que permite la creación de registros inmutables y transparentes de transacciones. En lugar de tener una sola autoridad central que controle la información, los datos se almacenan en una cadena de bloques descentralizada que se comparte entre múltiples participantes de la red.

## Ejemplo de objetivos

* **Mejorar la trazabilidad:** Hacer que los productos sean completamente rastreables a lo largo de la cadena de suministro para garantizar la autenticidad y la calidad.

* **Reducir fraudes:** Identificar y reducir la posibilidad de fraudes o productos falsificados en la cadena de suministro.

* **Mejorar la eficiencia:** Optimizar la gestión de inventario y la logística para reducir costos y tiempo de entrega.

* **Aumentar la transparencia:** Hacer que la información de la cadena de suministro esté disponible de forma transparente para todas las partes involucradas.

* **Cumplimiento normativo:** Garantizar que la cadena de suministro cumpla con regulaciones y estándares específicos de la industria.

* **Reducción de errores humanos:** Minimizar los errores humanos en la gestión de la cadena de suministro mediante la automatización y la verificación en la cadena de bloques.

# 6 de Septiembre de 2023

* Se finaliza el informe de plan de proyecto; Se avanza en la creación de la presentación.
* Se visualizo el siguiente video que explica los conceptos de Hyperledger Fabric: https://www.youtube.com/watch?v=rwKPXHUlmks
* Se descarta el uso de Raspberry Pi 3 como nodo de la blockchain (al menos en las plataformas Hyperledger).
* Se descarta el uso de una placa Arduino para la comunicación de los datos con el servidor (gasto innecesario).
* Se discutio las posibles implementaciones de la blockchain, teniendo en cuenta que se pondera usar las tecnologias Fabric, Sawtooth o directamente una implementación desde cero.
* Se plantea utilizar docker para representar cada nodo de la blockchain.
* Se discutio utilizar un servidor cloud, físico o local para la realización del proyecto.

# 14 de Septiembre de 2023

* Se decide realizar una implementación de cero de la blockchain.
* Se utilizará una metodología de trabajo adaptada a las necesidades.
  * Se dividen los temas d
e trabajo en ramas, cada rama tendrá una wiki dedicada
  * Se divide el grupo en 2 subgrupos:
    * Subgrupo A: Joaquín Stella y Juan Ercoli 
      * Horarios fijos: Martes 17HS y Viernes 17HS
    * Subgrupo B: Brian Llamocca y Joaquín Matto
      * Horarios fijos: Viernes 17HS y Sabado 17HS
    * Horario fijo para el grupo: Viernes 17HS
* Se trabajó con python y flask para aprender a armar una plataforma web 
  * https://www.youtube.com/watch?v=TK6DlBl63aI&t

# 15 de Septiembre de 2023
* Integración de Ngrok a la plataforma web desde vs code para obtener una URL pública
  * https://www.geeksforgeeks.org/how-to-run-python-flask-app-online-using-ngrok/
  * https://ngrok.com/blog-post/integrating-vscode-and-ngrok

* Lectura de documentación previa del proyecto

# 17 de Septiembre de 2023
<img align="right" width="300" src="https://github.com/tpII/2023-G5-BLOCKCHAIN/assets/47442578/60f34bea-5def-422d-9681-a3bb84396cbe"> 
<img align="center" width="575" src="https://github.com/tpII/2023-G5-BLOCKCHAIN/assets/47442578/485c7c2c-626b-4ee1-8ec8-bd50afe3968e"> 

---

* Pruebas sobre placa ESP32
  * Se prueba el escáner RFID-RC522 de Juan
    * No se encontraba información sobre el pinout, se utilizo el siguiente programa para ver los pines de comunicación PSI
      * https://bit.ly/SPI-comunicacion
     * No funcionó, se revisará en la semana con el módulo provisto por la cátedra 
  * Lograda la comunicación entre 2 hosts (siendo uno el esp32) en una red privada
    * Una hora para resolver el problema: https://stackoverflow.com/questions/49389535/problems-with-flask-and-bad-request
    * Objetivo pendiente: establecer la comunicación via internet

# 18 de septiembre de 2023
<img align="right" width="300" src="https://i.imgur.com/n1aJTyi.jpg">

* Se recibió la placa Wemos D1 R2 (placa de desarrollo para ESP8266). Datasheet: https://www.handsontec.com/dataspecs/module/WeMos%20D1%20WiFi.pdf
* Pruebas sobre placa Wemos D1 R2 del escáner RFID-RC522 proporcionado por la cátedra
  * Se desarrolló un programa para lectura de código RFID/NFC: https://codeshare.io/pq37M6 
  * Se realizó una prueba utilizando distintas tarjetas NFC (exitosa): https://youtu.be/dn4zwQ7NQm8 
  * Probable causa de fallos en las pruebas anteriores: alimentación del sensor RC522. (solución: https://stackoverflow.com/questions/35754757/rfid-rc522-not-reading-different-card-accept-those-card-which-is-comes-along-wit)
* Se comenzó a investigar el uso de FL0 (https://www.fl0.com/) como plataforma para el despliegue de aplicaciones en la nube

# 23 de septiembre de 2023

* Se realizó una videollamada grupal para ponernos al tanto:
  * Se va a tomar en cuenta hyperledger fabric para la implementación de la blockchain
    * Se testeo un ejemplo de network simple con docker donde se puedieron conectar peers de dos organizaciones distintas y crear un canal para ellos
  * Se comienza la planificación del informe avance con la división de tareas
  * Se decide utilizar la computadora de Brian para montar la implementación de blockchain debido a los recursos necesarios
  
# 27 de septiembre de 2023

* Comienza la implementación de la aplicación web con Flask
  * Se trabajó con los enrutamientos
  * Se trabajó en la documentación de la app web

# 29 de Septiembre de 2023

* Se implementa sistema de autenticación de usuarios básico
  * Base de datos PostgreSQL
* Comienzo del informe de avance 1

# 2 de Octubre de 2023

* Se trabaja para vincular al esp8266 con la aplicación web

# 4 de Octubre de 2023

* Se vincula al esp8266 con la aplicación web (protocolo MQTT)

# 7 de Octubre de 2023

* Se entrega el informe de avance 1
* Se trabajó con ejemplos de hyperledger fabric
* Se comenzó con el informe de avance 2

# 7 de octubre al 9 de noviembre

* Se realizó una investigación y documentación exhaustiva del funcionamiento de hyperledger fabric

# 4 de diciembre de 2023

* Se realizó una revisión general del funcionamiento de la plataforma SSCS con los distintos roles de usuario
* Se realizó la última revisión y entrega del informe final del proyecto
