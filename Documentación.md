# Código del arduino esclavo:

```cpp
#include <Wire.h>               // Librería para comunicación I2C

const int sensorPin = A0;       // Pin analógico conectado al sensor TMP36
const byte SLAVE_ADDR = 8;      // Dirección I2C del esclavo
float lastTemp = 0;             // Última lectura suavizada

void setup() {
  analogReference(DEFAULT);     // Referencia analógica a 5V
  Wire.begin(SLAVE_ADDR);       // Inicializa como esclavo
  Wire.onRequest(sendData);     // Función al ser consultado por el master
}

float getTemperature() {
  const int samples = 10;
  float total = 0;

  for (int i = 0; i < samples; i++) {
    int reading = analogRead(sensorPin);
    float voltage = reading * (5.0 / 1023.0);
    float tempC = (voltage - 0.5) * 100.0;
    total += tempC;
    delay(10);
  }

  float newTemp = total / samples;
  lastTemp = (0.85 * lastTemp) + (0.15 * newTemp);  // Filtro exponencial
  return lastTemp;
}

void sendData() {
  float temperatureC = getTemperature();
  int tempInt = (int)temperatureC;
  int tempDec = (int)((temperatureC - tempInt) * 100);
  Wire.write(tempInt);
  Wire.write(tempDec);
}

void loop() {
  delay(1000);  // Espera pasiva
}
```


# Código del Arduino maestro:

/*
 * ----------------------------------------------------------
 *  Proyecto: 2-Layer Controller Design and IoT Integration
 *  Módulo: Arduino MASTER
 *  Función: Solicita la temperatura al esclavo, controla un LED
 *           si la temperatura excede 30°C y envía los datos por serial.
 * ----------------------------------------------------------
 */

#include <Wire.h>                // Librería para comunicación I2C

const byte SLAVE_ADDR = 8;       // Dirección I2C del Arduino esclavo
const int ledPin = 8;            // Pin digital del LED indicador
float temperature = 0;           // Variable para almacenar la temperatura recibida

void setup() {
  Wire.begin();                  // Inicia el bus I2C como master
  Serial.begin(9600);            // Comunicación serial a 9600 bps
  pinMode(ledPin, OUTPUT);       // Configura el pin del LED como salida
}

void loop() {
  Wire.requestFrom(SLAVE_ADDR, 2);   // Solicita 2 bytes de datos al esclavo (entero + decimal)

  if (Wire.available() >= 2) {       // Verifica si se recibieron los dos bytes
    int tempInt = Wire.read();       // Primer byte = parte entera
    int tempDec = Wire.read();       // Segundo byte = parte decimal
    temperature = tempInt + (tempDec / 100.0); // Reconstruye el valor original

    Serial.println(temperature);     // Envia la temperatura por serial (leída por Python)

    // Lógica de control: enciende el LED si temperatura > 30°C
    if (temperature > 30) {
      digitalWrite(ledPin, HIGH);
    } else {
      digitalWrite(ledPin, LOW);
    }
  }

  delay(1000);                       // Espera 1 segundo antes de la siguiente lectura
}

# Código del script en Python:

"""
----------------------------------------------------------
Proyecto: 2-Layer Controller Design and IoT Integration
Módulo: Comunicación con ThingSpeak
Función: Lee los datos enviados por el Arduino MASTER y
         los publica en ThingSpeak mediante la API REST.
----------------------------------------------------------
"""

import serial     # Librería para comunicación serial con Arduino
import time       # Librería para control de tiempos
import requests   # Librería para enviar solicitudes HTTP

# Configuración del puerto serial (ajustar el nombre según el sistema)
arduino = serial.Serial('COM3', 9600, timeout=1)

# Clave API y URL del canal de ThingSpeak (reemplazar con la propia si cambia)
API_KEY = 'Z29NAPWAP2YJ5VRJ'
URL = 'https://api.thingspeak.com/update'

print("Iniciando transmisión de datos hacia ThingSpeak...\n")

while True:
    try:
        # Si hay datos disponibles en el puerto serial
        if arduino.in_waiting > 0:
            # Leer la línea enviada por el Arduino y decodificarla
            data = arduino.readline().decode(errors='ignore').strip()

            try:
                # Intentar convertir el dato recibido a número flotante
                temperature = float(data)

                # Determinar el estado lógico del LED según la temperatura
                led_status = 1 if temperature > 30 else 0

                # Mostrar datos en consola para verificación
                print(f"Temperatura: {temperature:.2f} °C | LED: {led_status}")

                # Enviar datos a ThingSpeak mediante solicitud HTTP GET
                response = requests.get(URL, params={
                    'api_key': API_KEY,
                    'field1': temperature,
                    'field2': led_status
                })

                # Mostrar la respuesta del servidor (entry ID u error)
                print("Respuesta del servidor:", response.text)

            except ValueError:
                # En caso de recibir texto inválido (línea vacía o ruido)
                print("Dato inválido recibido:", repr(data))

            # Pequeña pausa para evitar saturar la API
            time.sleep(0.2)

    except Exception as e:
        # Captura errores de conexión o comunicación
        print("Error:", e)
        time.sleep(5)
