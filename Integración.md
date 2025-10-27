# 4. Integración con ThingSpeak

## 4.1 Configuración del Canal
1. Crear una cuenta en [ThingSpeak](https://thingspeak.com/).
2. Crear un canal con:
   - Campo 1: Temperatura actual.
   - Campo 2: Estado de alerta.

## 4.2 Dashboard
El panel muestra:
- Temperatura actual.
- Estado de alerta (>30 °C).
- Gráfico histórico de temperatura.

## 4.3 Envío de Datos
El microcontrolador envía lecturas mediante la API de ThingSpeak usando su Write API Key.
