# Acta Inicial – Lunes 27 de Octubre de 2025

## Integrantes del grupo:

**Ángel Santiago Neira Mahecha**
**Camilo Sánchez Cuestas**

**Descripción:**
Se da inicio al desarrollo del proyecto correspondiente al Workshop: 2-Layer Controller Design and Implementation and IoT Ecosystem Integration. El grupo conformado por los estudiantes mencionados se compromete a diseñar e implementar un sistema de monitoreo de temperatura basado en comunicación I2C entre dos microcontroladores, integrando el ecosistema IoT mediante la plataforma ThingSpeak para visualización de datos en tiempo real y generación de alertas.

**Distribución de responsabilidades:**

Ángel Neira: Desarrollo de los códigos para los microcontroladores (2 Arduinos UNO), configuración de la comunicación I2C, conexión del sensor de temperatura y envío de datos a ThingSpeak.

Camilo Sánchez: Elaboración de la documentación en la Wiki (actividad, diagramas, pruebas, conclusiones) y edición del video de presentación.

Ambos: Diseño, montaje y pruebas del circuito físico.

**Compromisos:**

* Diseñar el esquema de conexión y probar la comunicación entre los módulos antes del siguiente encuentro.
* Crear la cuenta y canal de ThingSpeak para la integración IoT.
* Registrar el progreso en la Wiki del proyecto.

# Acta Parcial – Sábado 1 de Noviembre de 2025

**Avances a la fecha:**
El grupo ha completado la programación base de los microcontroladores y establecido la comunicación I2C entre los módulos. Se logró capturar y transmitir los valores de temperatura de forma estable cada segundo, y se añadió la lógica para encender el LED cuando la temperatura supera los 30 °C.
La plataforma ThingSpeak fue configurada correctamente y se encuentran publicando los datos de temperatura en tiempo real, incluyendo un gráfico histórico para análisis.

**Actividades realizadas:**

* Pruebas del sensor TMP36 y calibración de lectura analógica.
* Comunicación exitosa entre maestro y esclavo vía I2C.
* Creación del canal en ThingSpeak con campos de temperatura y alertas.
* Documentación parcial del proceso en la Wiki.

**Pendientes:**

* Grabar el video demostrativo.
* Completar la sección de resultados de pruebas y análisis de comportamiento del sistema.

# Acta Final – Martes 4 de Noviembre de 2025

**Resumen general:**
El grupo finaliza satisfactoriamente el desarrollo del proyecto propuesto. El sistema de control de dos capas fue implementado con éxito, integrando lectura de temperatura desde un sensor TMP36, transmisión de datos mediante I2C, y comunicación con la plataforma ThingSpeak para monitoreo remoto y registro histórico.
El LED actuador responde adecuadamente ante temperaturas superiores a 30 °C, y la visualización en el dashboard de ThingSpeak muestra tanto los valores en tiempo real como las alertas generadas.

**Aportes individuales:**

Ángel Neira: Desarrollo de los códigos en Arduino, integración del sistema con ThingSpeak, y ejecución de pruebas funcionales.

Camilo Sánchez: Elaboración de la Wiki técnica, edición y montaje del video final, y redacción de conclusiones.

Ambos: Ensamble del circuito, grabación del video, y validación de resultados finales.
