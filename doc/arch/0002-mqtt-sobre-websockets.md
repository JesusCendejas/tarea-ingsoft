# ADR-0002 · MQTT sobre WebSockets como canal de control

| Campo | Valor |
|---|---|
| **Estado** | Aceptada |
| **Fecha de la decisión** | 2026-09-10 |
| **Fecha del registro** | 2026-11-24 |
| **Decide** | Jesus Cendejas |
| **Afecta a** | Contenedor *App web*, contenedor *Broker*, RNF-REN-001, RNF-REN-002, ADR-0003 |

## Contexto

El sistema manda tres clases de tráfico muy distintas por el mismo camino: comandos de un solo disparo (un efecto, un brillo, un detener), un flujo continuo de frames a 30 por segundo y el estado que el dispositivo reporta por su cuenta. Además tiene que saber si un dispositivo está en línea sin preguntárselo: el usuario necesita ver el estado, no solo los controles.

Cualquier solución de tipo petición-respuesta obliga a preguntar. A 30 fps, preguntar significa 30 peticiones por segundo por dispositivo activo, y cada petición paga el costo de abrir, autenticar y cerrar.

## Decisión

El canal de control es **MQTT 3.1.1 sobre WebSockets (WSS)**, con un broker como intermediario. Los comandos viajan a topics con la forma `moon/{MAC}/cmd/*` y el dispositivo reporta en `moon/{MAC}/status`. Se usa QoS 1, mensajes retenidos para el estado y un mensaje de última voluntad que marca al dispositivo como desconectado.

## Alternativas consideradas

1. **REST contra el backend con sondeo periódico.** Simple y conocido, pero cada frame es una petición y el estado se descubre con retraso. Incumple RNF-REN-001 y RNF-REN-002 por diseño.
2. **WebSocket propio contra el backend.** Resuelve la latencia, pero obliga a construir a mano el enrutamiento por dispositivo, la presencia, la reconexión y la entrega garantizada: es reimplementar un broker sin llamarlo así.
3. **MQTT sobre WebSockets.** El dispositivo ya implementa MQTT, el broker ya resuelve enrutamiento, presencia, reconexión y última voluntad, y el navegador puede hablar el protocolo por WSS con una librería. **Elegida.**

## Consecuencias

### Lo que se gana

- Latencia de un salto y sin sondeo: el comando llega al dispositivo y el estado regresa por el mismo canal.
- La presencia del dispositivo sale gratis: el mensaje de última voluntad marca `online: false` cuando el dispositivo se cae, sin que el backend lo vigile.
- Un dispositivo nuevo se integra si implementa el protocolo, sin tocar el sistema (RNF-INT-001).
- Los 30 fps no atraviesan el backend ni una sola vez.

### Lo que se pierde

- **El navegador no habla MQTT nativo.** Todo pasa por una librería en el cliente (`MQTT.js`) y por WebSockets, que es el único transporte que el navegador permite. Si la librería cambia o se abandona, el cambio es del cliente entero.
- **No hay confirmación de entrega hacia el usuario.** MQTT publica y olvida: el emisor no recibe un acuse de que el dispositivo aplicó el comando. Esto es exactamente el dolor que el usuario describió en la entrevista —"¿llegó o no llegó?"— y la única respuesta honesta es que la app infiere el resultado del estado que el dispositivo reporta después.
- **QoS 1 puede duplicar.** Los comandos tienen que ser idempotentes: reenviar el mismo efecto dos veces no debe producir un parpadeo. Es una restricción de diseño que se hereda a todo comando nuevo.
- **El identificador del dispositivo viaja en el topic.** La MAC es el identificador y también la dirección. Quien conozca la MAC conoce el topic, y en el broker público de desarrollo eso significa poder publicar en él. Se mitiga en el Sprint 5 con broker propio y ACL (RNF-SEG-001, RNF-SEG-002), no antes.
- **Dependencia de un tercero en desarrollo.** El broker público de HiveMQ no ofrece garantías, no está autenticado y puede cambiar sus condiciones. Es aceptable para el curso y **no** para producción, y así está escrito en el plan de sprints.

## Referencias

- `docs/especificacion-requisitos.md` — RF-007 a RF-012, RNF-REN-001, RNF-REN-002, RNF-INT-001.
- `docs/diagramas-moonlight.md` — diagrama 2 (contenedores) y diagrama 5 (secuencia).
- ADR-0003 — dónde vive la autorización de los comandos, como consecuencia de esta decisión.
