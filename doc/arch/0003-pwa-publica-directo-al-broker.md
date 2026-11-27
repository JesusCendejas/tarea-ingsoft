# ADR-0003 · La PWA publica directo al broker; el backend no enruta comandos

| Campo | Valor |
|---|---|
| **Estado** | Aceptada |
| **Fecha de la decisión** | 2026-09-17 |
| **Fecha del registro** | 2026-11-24 |
| **Decide** | Jesus Cendejas |
| **Afecta a** | Contenedores *App web*, *API de la cuenta* y *Broker*; RF-011, RNF-REN-001, RNF-SEG-001 |

## Contexto

Con el broker ya elegido (ADR-0002), quedaba una pregunta de frontera: ¿todo comando pasa por el backend, o el navegador le habla al broker directamente?

Los números del caso son concretos. El streaming publica **30 mensajes por segundo por dispositivo**. Una escena se aplica a **todos los dispositivos de una habitación** de una sola vez. Y el requisito de latencia es de **500 ms de punta a punta**.

## Decisión

El camino de control va **del navegador al broker, sin pasar por el backend**. El backend conserva solo lo que no es tiempo real: cuentas, dispositivos vinculados, animaciones guardadas, escenas, habitaciones y colores favoritos.

## Alternativas consideradas

1. **Todo comando a través de la API.** El backend autoriza, valida y republica. Da control y auditoría central, pero cada frame cruza dos saltos y una validación: a 30 fps por dispositivo, la API carga con el tráfico de control y el requisito de latencia queda a merced del servidor.
2. **Todo directo al broker.** El sistema no escala con los frames y el camino es el más corto posible, pero el backend deja de ver lo que ocurre en la casa.
3. **Híbrido: comandos directos y streaming por la API.** Dos caminos para el mismo tipo de mensaje, dos formas de autorizar y dos formas de fallar. Se descarta por duplicación, no por rendimiento.

**Elegida: la 2**, con la autorización delegada al broker mediante ACL por topic en la fase de producción (RNF-SEG-001).

## Consecuencias

### Lo que se gana

- Un salto menos en cada comando y ningún servidor propio en el camino crítico.
- El backend escala con el número de usuarios, no con el número de frames. Activar el streaming en un dispositivo multiplica por 30 el tráfico de control y no cambia una línea del backend.
- Una escena de ocho dispositivos son ocho publicaciones, no ocho peticiones HTTP encadenadas.
- El backend puede dormir, desplegarse o caerse y las luces siguen respondiendo.

### Lo que se pierde

- **El backend no ve el tráfico de control.** No puede auditar quién encendió qué, no puede limitar la tasa de comandos y no puede bloquear uno que ya salió. Toda política de uso vive en el cliente y en el broker, no en el servidor.
- **La autorización depende de una pieza que todavía no existe.** Hoy el broker es el público de HiveMQ y no autentica: quien conozca la MAC de un dispositivo puede publicar en su topic. La decisión es correcta y **hoy es insegura**; se sostiene solo si el Sprint 5 entrega el broker propio con ACL por topic y credenciales por dispositivo. Si ese sprint no se hace, este ADR deja de ser defendible.
- **El estado que muestra la app no es verificable.** Viene del propio dispositivo y no hay una segunda fuente con la que contrastarlo. Un dispositivo que miente o que publica mal se ve en la interfaz como si estuviera bien.
- **Las reglas que dependen del orden de los comandos se resuelven en el cliente.** "El último comando gana" (RF-011) es una regla del navegador. Si dos personas de la misma cuenta tocan a la vez, nadie arbitra: gana el último que publicó, y el otro usuario no se entera. Es una consecuencia directa de no tener un punto central, y está aceptada a cambio de la latencia.
- **Cada cliente repite la lógica de topics y payloads.** Se contiene con una sola pieza en el cliente —el Cliente MQTT del diagrama de componentes— que es el único lugar que conoce la forma de los mensajes.

### Lo que queda pendiente

Las ACL por topic y las credenciales por dispositivo son requisito imprescindible de la fase de producción, no una mejora. Están en el Sprint 5 y este ADR queda condicionado a ellas.

## Referencias

- `docs/diagramas-moonlight.md` — diagrama 2 (contenedores), diagrama 3 (componentes) y diagrama 5 (secuencia).
- `docs/especificacion-requisitos.md` — RF-011, RNF-REN-001, RNF-SEG-001, RNF-SEG-002.
- `docs/vision-del-producto.md` — sección 5, plan de sprints.
