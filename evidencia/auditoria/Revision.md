# AquaSave · Revisión de la entrega del 4 de diciembre de 2026

AquaSave ayuda a principiantes y expertos a cuidar plantas domésticas. Los clientes Flutter comparten una API de cuentas, plantas, alertas, historial y orientación. Un ESP32 mide condiciones del kit y controla la bomba. El puente EdgeAPI intercambia mensajes con el dispositivo mediante MQTT. El volumen de agua se estima a partir del caudal nominal y la duración. El ahorro real sigue requiriendo una comparación con una línea base.

## Estado de las observaciones

| N.º | Estado en la entrega revisada | Comprobación |
|---:|---|---|
| 1 | Concordancia revisada, con brechas declaradas | Se corrigieron las afirmaciones sobre caudal, catálogo y suscripciones, navegación, pruebas y publicación. Los anexos documentan discrepancias del software que continúan en el producto. |
| 2 | Resuelta antes de la revisión | La carátula de la rama develop ya decía «Diciembre de 2026». |
| 3 | Fuera del alcance de las correcciones | Las cinco fichas del informe contienen nombre, apellido y carrera. La presentación final original no estaba en los repositorios revisados. |
| 4 | Resuelta | §6.3 muestra wireframe y mock-up de la landing para escritorio y para navegador móvil de 390 px. |
| 5 | Resuelta para las pantallas principales revisadas | Se verificaron los diseños editables de Figma y se complementaron en §6.4.3 con diseños de recuperación, alertas y planes en escritorio y móvil. |
| 6 | Resuelta para los tres objetivos descritos | Las figuras actualizadas de §6.4.4 incluyen decisiones y rutas alternativas. Se alinearon también las referencias visuales de §6.4.2. |
| 7 | Resuelta | §6.5 contiene una captura y una grabación independiente del reproductor de Figma por plataforma. Web recorre seis pantallas, y móvil recorre cinco estados del asistente. |
| 8 | Resuelta para la suite presentada | Dos archivos Gherkin en español, steps de Cucumber y ejecución local de nueve escenarios con 39 pasos. La suite cubre los recorridos identificados en §7.2.1.4. |
| 9 | Evidencia vigente de despliegue digital | GitHub Pages, Firebase Hosting, Render y Fly.io respondieron. El workflow de distribución Android terminó con éxito. Quedan por comprobar la instalación en un teléfono autorizado y el recorrido de una orden en el kit físico. |
| 10 | Parcial | §7.2.1.8 ahora cubre los cinco repositorios de código y detalla la evidencia por integrante. En la ventana del Sprint 1 hay 30 commits de código atribuibles a un autor. La implementación individual de tres integrantes requiere evidencia adicional del equipo. |
| 11 | Resuelta en la versión revisada | §7.4 contiene Stream, YouTube, dos intervalos y el testimonio desde 01:02. Se comprobó el título publicado en YouTube, la grabación de Stream de 101 s y el fotograma de entrevista a 01:08. |
| 12 | Resuelta en la versión revisada | La pauta del equipo cubre apertura y cinco intervenciones en hh:mm:ss, con Stream y YouTube. Se comprobó el título publicado en YouTube y una duración de 474 s en Stream. |

El nuevo apartado de [Design Purpose](../../README.md#411-design-purpose) explica el papel del IoT y de Gemini y propone avisos críticos con n8n. La propuesta cuenta con una lámina y una pauta para exposición y video. Su incorporación al montaje definitivo depende de la edición final del equipo.

## Qué sostiene el dictamen

El inventario inicial reunió **564 rutas versionadas** en los seis repositorios. Se compararon las fechas del último commit de todas las ramas remotas. Frontend tenía el mismo commit en main y develop. En Windows las dos grafías de canvas.png comparten un único archivo físico y el mismo contenido en Git. [Ramas de partida](Ramas.csv) · [Inventario original](Inventario.csv)

Se inspeccionaron **185 rutas de imagen** del informe original (182 contenidos distintos) y **55 imágenes externas** incrustadas. Estas últimas incluyen el logo, los mapas de eventos, los cinco canvases y capturas de ejecución de la landing. Los mapas de diseño mencionan, por ejemplo, Stripe, SMTP y OpenWeatherMap. El código de la versión revisada usa Open-Meteo. La pasarela de pago, las funciones de correo y las propuestas de los mapas no constituyen evidencia de servicios desplegados. [Revisión visual](Revision-visual.md) · [Fuentes externas con huellas y líneas de la revisión de partida](Figuras-externas.csv)

La evidencia de consola comprende 61 pruebas del backend, nueve escenarios Cucumber, once pruebas Flutter y compilaciones de EdgeAPI y del firmware ESP32. En pruebas separadas se comprobó la disponibilidad pública de servicios. El contacto del relé o la cantidad de agua efectivamente suministrada requieren observar el hardware. [Servicios, firmware y comprobaciones](Servicios.md) · [Aplicaciones y landing](Aplicaciones.md) · [Consultas públicas del 4 de diciembre](../despliegue-2026-12-04.json)

## Puntos que aún afectan la entrega

- En pantallas estrechas, tres etiquetas de la barra Flutter abren destinos diferentes a los indicados. Además, la ficha puede mostrar 0 % sin telemetría y una lista vacía de alertas puede interpretarse como evidencia de bienestar. Mantener visibles estas limitaciones al presentar la demo.
- La landing publicada contiene textos de una fase previa y dos botones de tiendas que llevan al cliente web. El flujo real de distribución de Android es Firebase App Distribution.
- Registrar una orden y recibir un acuse acredita el intercambio de mensajes. Una validación física debería documentar el identificador del kit, la hora de la orden, la respuesta del dispositivo, el estado de la bomba y el volumen observado. Las entrevistas efectuadas sin kit siguen siendo evidencia de usabilidad.
- Para completar la observación 10 faltan aportes individuales rastreables del sprint para Maylhy Gutiérrez, Sandra Luyo y Luis Piero Rodríguez. El historial consultado confirma 13 commits de Frontend y 17 de Backend de Steven Roca, y 46 del informe de Luis Gustavo Román. Los roles planificados y las cantidades de commits no equivalen a horas trabajadas. [Detalle por commit](../commits-sprint-1.csv)
