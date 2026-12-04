# Propuesta de n8n para avisos críticos

[Lámina para proyectar o insertar en el video](aviso-critico.png) · [Original vectorial](aviso-critico.svg)

## Pauta oral y de video · 42 segundos estimados

| Tiempo | En pantalla | Locución sugerida |
|---|---|---|
| 00:00:00–00:00:11 | Mostrar «Hoy en AquaSave». | «El ESP32 mide humedad y temperatura. Si el sensor de suelo falla, las reglas de AquaSave generan una alerta crítica. Gemini puede explicar el diagnóstico.» |
| 00:00:11–00:00:24 | Señalar los pasos 1 y 2. | «Proponemos usar n8n para consultar cada quince minutos las alertas abiertas de la cuenta. Seleccionaría las críticas y revisaría el identificador para evitar repetir el aviso.» |
| 00:00:24–00:00:35 | Señalar el paso 3. | «La persona recibiría un mensaje en el canal que autorizó, con un enlace a su planta para revisar el sensor. Este flujo no accionaría la bomba.» |
| 00:00:35–00:00:42 | Mostrar la franja inferior. | «En un piloto mediríamos cuánto tarda en llegar el aviso y cuántas alertas se notifican más de una vez.» |

## Referencia para preguntas

El backend ya permite consultar las alertas de la cuenta autenticada mediante `GET /api/alerts?open=true`. La consulta devuelve los campos de la alerta, entre ellos `id`, `deviceId`, `severity` y `createdAt`. Las reglas distinguen una lectura inválida (`sensor-error`) de una humedad baja. Una lectura inválida del sensor de suelo no constituye una medición de sequedad. [Consulta de alertas](https://github.com/EcoDrop-Org/AquaSave-Backend/blob/dcfe8dbf61c9260fb27faa1a58187adaf0eadbae/src/contexts/monitoring-alerts/interfaces/http/alert.routes.ts) · [Reglas de clasificación](https://github.com/EcoDrop-Org/AquaSave-Backend/blob/dcfe8dbf61c9260fb27faa1a58187adaf0eadbae/src/contexts/monitoring-alerts/domain/alert-rules.ts)

La consulta periódica, la deduplicación por cuenta e identificador, el envío al canal autorizado y el enlace que abra la planta correspondiente son parte de la **propuesta**. En el piloto, la demora se calcularía desde la creación de la alerta hasta la entrega confirmada por el canal. Si el canal solo confirmara la aceptación del mensaje, esa medición se rotularía como tiempo hasta la aceptación. Se contarían los envíos adicionales para un mismo identificador y las alertas abiertas que se quedaron sin aviso. No hay resultados de piloto que presentar.
