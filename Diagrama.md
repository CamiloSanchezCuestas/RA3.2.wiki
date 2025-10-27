# 6. Diagrama de Actividad

```mermaid
flowchart TD
A[Inicio] --> B[Periférico lee temperatura]
B --> C[Enviar dato al controlador (I2C)]
C --> D[Controlador recibe temperatura]
D --> E{Temp > 30°C?}
E -- Sí --> F[Encender LED]
E -- No --> G[Apagar LED]
F --> H[Enviar datos a ThingSpeak]
G --> H[Enviar datos a ThingSpeak]
H --> I[Actualizar dashboard en tiempo real]
I --> B
