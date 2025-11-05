# 3. Implementación
## 3.1 Descripción General

La implementación del sistema se llevó a cabo utilizando dos microcontroladores Arduino UNO, configurados bajo una arquitectura maestro–esclavo mediante el protocolo I2C.
El microcontrolador esclavo se encarga de adquirir la temperatura desde el sensor analógico TMP36, procesar el valor y enviarlo al maestro.
El maestro recibe la lectura, ejecuta la lógica de control y, en función del valor recibido, activa o desactiva un LED indicador cuando la temperatura es mayor o igual a 30 °C.

Además, se desarrolló un script en Python para la conexión entre el Arduino maestro y la plataforma ThingSpeak, permitiendo la transmisión de datos en tiempo real hacia la nube para su monitoreo remoto.

## 3.2 Implementación del Módulo Esclavo (Slave)

El Arduino esclavo recibe la señal analógica proveniente del sensor TMP36, la convierte a grados Celsius y envía el valor al controlador maestro utilizando la comunicación I2C.

El proceso general realizado por el esclavo fue el siguiente:

1. Lectura de la señal analógica del sensor TMP36.
2. Conversión del voltaje a temperatura (°C) utilizando la ecuación de calibración del sensor.
3. Envío del dato procesado al Arduino maestro por I2C cada segundo.

## 3.3 Implementación del Módulo Maestro (Master)

El Arduino maestro recibe los datos del esclavo y realiza la lógica de decisión del sistema.
Si la temperatura es mayor o igual a 30 °C, activa un LED de alerta conectado en uno de sus pines digitales.
Además, el maestro transmite las lecturas de temperatura y el estado del LED a través del puerto serial, para que el programa en Python pueda capturarlas y enviarlas al servicio en la nube.

Flujo de funcionamiento:

1. Recepción de datos por I2C desde el Arduino esclavo.
2. Evaluación del valor recibido.
3. Activación o apagado del LED según la condición.
4. Envío de los datos por puerto serial hacia el script Python.

![WhatsApp Image 2025-11-05 at 08 19 17_bbeba021](https://github.com/user-attachments/assets/9a198fed-2a1b-452e-9d8b-e521d150234d)
_Figura 3. Montaje completo y funcional_

## 3.4 Integración con ThingSpeak mediante Python

Dado que no se utilizó un módulo Wi-Fi, se desarrolló un programa en Python encargado de la comunicación entre el Arduino maestro y ThingSpeak.
Este script lee las lecturas del puerto serial USB y las envía a ThingSpeak utilizando la API Key de escritura del canal.

El flujo general de este proceso es el siguiente:

1. Conexión del script Python al puerto serial del Arduino maestro.
2. Lectura de los datos enviados (temperatura y estado del LED).
3. Envío de los datos al canal de ThingSpeak por medio de solicitudes HTTP cada segundo.
4. Visualización de los valores en tiempo real dentro del panel configurado en la nube.

En el canal de ThingSpeak se crearon los siguientes elementos:

- Campo 1: Temperatura actual (°C).
- Campo 2: Estado del LED (0 = apagado, 1 = encendido).
- Gráficas:
1. Gráfica de líneas para el historial de temperatura a lo largo del tiempo.
2. Indicador tipo display que muestra la temperatura actual.
3. Indicador tipo LED que cambia de estado según el valor recibido del Arduino maestro.

<img width="1364" height="765" alt="image" src="https://github.com/user-attachments/assets/36ea5723-4fe0-4e7a-b9dc-86ca50c07642" />
_Figura 4. Interfaz configurada de ThingSpeak_