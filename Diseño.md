# 2. Diseño del Sistema

## 2.1 Arquitectura de Dos Capas
- **Controlador (Master):** recibe datos, procesa la lógica y controla el actuador (LED).
- **Periférico (Slave):** mide la temperatura con un sensor TMP36/LM35 y la envía cada segundo por I2C.

## 2.2 Elementos Utilizados
- Dos microcontroladores (ESP32 o Arduino).
- Sensor TMP36 o LM35.
- LED de alerta.
- Conexión WiFi para envío de datos a ThingSpeak.

## 2.3 Flujo General
1. El periférico mide la temperatura.
2. Envía el dato al controlador.
3. El controlador compara el valor y activa el LED si supera 30 °C.
4. Los datos se publican en ThingSpeak para su monitoreo remoto.
