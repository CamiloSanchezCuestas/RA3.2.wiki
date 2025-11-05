# 2. Diseño del Sistema

## 2.1 Arquitectura de Dos Capas
El sistema implementa una arquitectura de control en dos capas, compuesta por un controlador maestro y un dispositivo periférico esclavo, comunicados mediante el protocolo I2C. Esta estructura permite la separación funcional entre la adquisición de datos y la toma de decisiones.

Controlador (Master): recibe los datos enviados por el periférico, ejecuta la lógica de control, determina si la temperatura supera el umbral de 30 °C y, en caso afirmativo, activa el actuador (LED de alerta).

![WhatsApp Image 2025-11-05 at 08 19 17_c5b6b41bytutyut](https://github.com/user-attachments/assets/7dd321b4-6416-4419-827f-45c35c28809f)
_Figura 1. Microcontrolador Maestro_


Periférico (Slave): realiza la lectura periódica (cada 1 s) de la temperatura ambiente a través del sensor TMP36 y transmite el valor digitalizado al controlador maestro.

![WhatsApp Image 2025-11-05 at 08 19 17_c5b6b41b](https://github.com/user-attachments/assets/fd9517cc-b76e-44b2-ae35-c188f5c63bb3)
_Figura 2. Microcontrolador Esclavo_

Esta arquitectura modular facilita la escalabilidad del sistema, permitiendo la incorporación de nuevos sensores o actuadores en futuras versiones.

## 2.2 Elementos Utilizados
1. Arduino UNO (x2): Implementación del rol de controlador maestro y periférico esclavo con comunicación I2C.
2. Sensor TMP36: Captura la temperatura analógica y la convierte a señal de voltaje proporcional.
3. LED de alerta: Indica visualmente cuando la temperatura excede los 30 °C.
4. PC con Python: Ejecuta un script que recibe los datos del Arduino maestro por puerto serial y los envía a la nube mediante la API de ThingSpeak.
5. Cableado y Protoboard: Interconexión física del sistema y montaje de los circuitos.

## 2.3 Flujo General de Operación
1. El dispositivo periférico (slave) mide la temperatura ambiente utilizando el sensor TMP36.
2. El valor leído es enviado mediante I2C al controlador maestro (master).
3. El controlador evalúa el dato recibido:
- Si la temperatura es mayor a 30 °C, enciende el LED de alerta.
- Si está por debajo del umbral, mantiene el LED apagado.
4. De forma simultánea, el Arduino maestro transmite los datos por puerto serial hacia un script en Python, el cual los envía al canal correspondiente en ThingSpeak, donde se almacenan, grafican y analizan en tiempo real.