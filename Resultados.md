# 4. Resultados y Pruebas
## 4.1 Validación del Sistema

Una vez completada la implementación, se realizaron múltiples pruebas funcionales para verificar la correcta comunicación entre los dos microcontroladores y la transmisión de datos hacia la plataforma ThingSpeak.
El sistema logró mantener una comunicación estable mediante el bus I2C y una actualización de datos cada segundo, sin pérdida de información entre los módulos.

Durante las pruebas se comprobó que:

El sensor TMP36 entregó lecturas coherentes con la temperatura ambiente.

El Arduino esclavo envió los valores de temperatura correctamente al maestro cada ciclo de lectura.

El Arduino maestro respondió de forma inmediata al umbral configurado, activando el LED cuando la temperatura superó los 30 °C.

El script en Python recibió y procesó las lecturas sin interrupciones, realizando el envío continuo de los datos a ThingSpeak.

## 4.2 Resultados en ThingSpeak

En el canal de ThingSpeak se visualizaron los datos en tiempo real, confirmando la correcta integración del sistema con la nube.
El panel final incluyó los siguientes elementos:

Gráfica de línea: mostró la evolución de la temperatura en función del tiempo, evidenciando los incrementos y descensos naturales durante la prueba.

Display digital: presentó la temperatura actual capturada por el sensor, actualizada cada segundo.

Indicador LED virtual: reflejó el estado del sistema (encendido cuando la temperatura ≥ 30 °C, apagado cuando < 30 °C).

Estas visualizaciones permitieron verificar de manera remota la respuesta del sistema ante los cambios térmicos y la correcta transmisión de información desde el Arduino maestro hacia la nube.

## 4.3 Comportamiento Observado

Durante las pruebas controladas se generaron variaciones de temperatura al aplicar calor directo al sensor TMP36, lo que permitió validar la respuesta dinámica del sistema:

Temperatura < 30 °C: el LED físico permaneció apagado y el indicador en ThingSpeak mostró “0”.

Temperatura ≥ 30 °C: el LED físico se encendió y ThingSpeak registró un “1” en el campo de estado, activando el LED virtual en la interfaz.

El retardo promedio entre la medición local y la actualización en la nube fue de aproximadamente 1 a 2 segundos, resultado adecuado para un entorno IoT doméstico.


![WhatsApp Image 2025-11-05 at 09 04 37_ee05eb6a](https://github.com/user-attachments/assets/b087383d-eaaf-45dc-8719-553ed6182c15)

_Figura 5. Interfaz de ThingSpeak con alerta encendida por superar los 30°C_

## 4.4 Conclusión de las Pruebas

El sistema cumplió con todos los objetivos planteados para la fase experimental.
Se validó la correcta integración entre los subsistemas de adquisición, control y comunicación IoT.
Los resultados demuestran la viabilidad de utilizar una arquitectura de dos capas con Arduinos comunicados por I2C y un enlace a la nube mediante Python y ThingSpeak, como solución funcional para monitoreo ambiental doméstico.
