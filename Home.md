# Workshop: Diseño e Implementación de un Controlador de 2 Capas e Integración con Ecosistema IoT
**Contexto del Proyecto**

El proyecto forma parte del desarrollo de un sistema inteligente de monitoreo ambiental para hogares. El objetivo es implementar un sistema de monitoreo y alerta de temperatura, capaz de comunicarse en tiempo real mediante el Internet de las Cosas (IoT).

El sistema cuenta con una arquitectura de dos capas:

Una capa periférica, responsable de medir la temperatura ambiente mediante un sensor analógico (TMP36 o LM35).

Una capa controladora, encargada de recibir los datos del periférico a través del protocolo I2C y activar un actuador (LED) cuando la temperatura supere los 30 °C.

Además, los datos son enviados a la nube mediante ThingSpeak, permitiendo la supervisión remota, la visualización en tiempo real y el análisis histórico.
