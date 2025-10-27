# 3. Implementación del Prototipo

## 3.1 Comunicación I2C
Se define un **rol Master-Slave**, dirección del esclavo y frecuencia de transmisión (100 kHz).

## 3.2 Controlador
- Solicita los datos al periférico.
- Convierte y evalúa el valor de temperatura.
- Controla el LED y publica en ThingSpeak.

## 3.3 Periférico
- Lee el sensor TMP36/LM35.
- Aplica la fórmula de conversión:
_T(°C) = (Vout - 500) / 10_
- Envía el dato al controlador por I2C.
