# ADR-0005 · El análisis de audio ocurre en el navegador

| Campo | Valor |
|---|---|
| **Estado** | Aceptada; implementación aplazada al Sprint 7 |
| **Fecha de la decisión** | 2026-11-17 |
| **Fecha del registro** | 2026-11-24 |
| **Decide** | Jesus Cendejas |
| **Origen** | Solicitud de cambio SC-001 de la dupla de revisión |
| **Afecta a** | Contenedor *App web*; RF-026 a RF-028, RNF-REN-004, RNF-PRI-001; ADR-0004 |

## Contexto

La solicitud SC-001 pide un modo que sincronice las luces con la música, con tres estilos y detección de ritmo. La solicitud no dice **dónde** se analiza el audio, y esa omisión es la decisión que gobierna todo lo demás: si el análisis ocurre en el navegador, el cambio vive entero en el cliente; si ocurre en el firmware, cruza la frontera del sistema definida en ADR-0004.

## Decisión

El análisis de audio ocurre **en el navegador**, con Web Audio sobre el micrófono del equipo donde corre la PWA. El audio **no se transmite ni se almacena**: se analiza en memoria y se descarta (RNF-PRI-001). Las luces se gobiernan con los comandos que ya existen, publicados por el Cliente MQTT.

## Alternativas consideradas

1. **Análisis en el firmware del dispositivo.** Rompe el límite de ADR-0004, incumple RNF-INT-001 porque deja de servir para dispositivos no propietarios, acopla la detección al altavoz que reproduce la música —el micrófono oiría su propia salida— y obliga a flashear hardware en cada iteración. Descartada.
2. **Captura del audio del sistema o de la pestaña (`getDisplayMedia`).** Señal limpia, sin sala ni eco. Pero MoonLight no reproduce la música: viene de otra aplicación y el navegador no la captura de forma portable. Queda como fuente opcional, no como fuente principal.
3. **Análisis en el navegador con el micrófono.** Universo de dispositivos completo, cero cambios en firmware y backend, privacidad por construcción. **Elegida.**
4. **Tres estilos fijos sin análisis** (tres efectos que el usuario pone a mano, ~4 h). No cumple el criterio 2 de la solicitud. Se conserva como plan B si el análisis resulta inestable en móvil.

## Consecuencias

### Lo que se gana

- Cero cambios en firmware, backend, base de datos y topics. Ningún dispositivo ya vinculado necesita actualización.
- Funciona con cualquier dispositivo que hable el protocolo, incluidos los de terceros.
- El audio nunca sale del navegador, así que la privacidad es una propiedad de la arquitectura y no una promesa de la política de datos.
- El transporte ya está construido: el modo reutiliza `cmd/frame`, `cmd/effect` y `cmd/brightness` del streaming que ya existe.

### Lo que se pierde

- **La calidad depende del micrófono y de la sala.** Bajos saturados, eco del propio altavoz y ruido ambiente degradan la detección justo en el escenario donde más se usa: música alta en una habitación.
- **No se identifica la canción ni se integra con ningún servicio de música.** "Sigue el ritmo" no es "sabe qué suena". Cualquier expectativa de integración con Spotify queda fuera del alcance por escrito, y hay que decirlo antes de empezar.
- **Compite por el hilo del navegador con los 30 fps.** El análisis tiene que correr por debajo de la tasa de publicación (20-30 Hz) y probablemente en un `AudioWorklet`, o RNF-REN-001 se incumple cuando el modo está activo. La métrica de streaming ahora se mide en un escenario más difícil.
- **La latencia de 500 ms ya no alcanza.** Un pulso que llega 500 ms tarde se lee como "las luces van tarde"; de ahí RNF-REN-004 (< 150 ms), un requisito más estricto que el que el sistema ya cumplía.
- **El permiso del micrófono es un obstáculo de adopción, no un detalle.** Agrega dos estados de error con acciones distintas para el usuario (sin permiso / sin audio) y un aviso de privacidad obligatorio en la interfaz.
- **Safari en iOS restringe el audio y el micrófono.** Exige un gesto del usuario para reanudar el contexto y ha limitado el micrófono en PWA instalada. RNF-POR-001 se vuelve una fila más de la matriz de pruebas, con riesgo real de que el modo no funcione en iPhone.
- **Arranque en frío.** La estimación de BPM necesita uno o dos segundos de audio; los primeros segundos hay que responder por energía o el usuario cree que no funciona.

### Lo que queda pendiente

La solicitud se acepta pero **no se implementa todavía**: es perfectiva, de prioridad media, y los sprints 3 a 5 sostienen requisitos imprescindibles. Se retoma en el Sprint 7 cuando (a) los criterios 2 y 6 de SC-001 estén reescritos en términos medibles, (b) RNF-PRI-001 esté aprobado y (c) el streaming sea estable en un teléfono real.

## Referencias

- `docs/cambios/ai-001-sincronizacion-luces-con-musica.md` — análisis de impacto completo, estimación de 33 h y recomendación.
- `docs/especificacion-requisitos.md` — RF-026 a RF-028, RNF-REN-004, RNF-PRI-001.
- ADR-0004 — por qué el firmware no puede ser el lugar del análisis.
