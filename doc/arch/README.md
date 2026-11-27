# Registros de decisión de arquitectura · MoonLight

Una decisión por archivo, numerada, en Markdown y versionada junto al código. El formato es el de un ADR corto: contexto, decisión, alternativas y consecuencias. La sección de **consecuencias** incluye siempre lo que se pierde, no solo lo que se gana: un registro que solo enumera ventajas no es un registro, es publicidad.

| # | Decisión | Estado | Fecha de la decisión |
|---|---|---|---|
| [0001](0001-pwa-sin-app-nativa.md) | PWA en el navegador, sin app nativa | Aceptada | 2026-09-03 |
| [0002](0002-mqtt-sobre-websockets.md) | MQTT sobre WebSockets como canal de control | Aceptada | 2026-09-10 |
| [0003](0003-pwa-publica-directo-al-broker.md) | La PWA publica directo al broker; el backend no enruta comandos | Aceptada | 2026-09-17 |
| [0004](0004-dispositivo-externo-protocolo-contrato.md) | El dispositivo es un sistema externo y el protocolo es el contrato | Aceptada | 2026-09-24 |
| [0005](0005-analisis-de-audio-en-el-navegador.md) | El análisis de audio ocurre en el navegador | Aceptada, implementación aplazada al Sprint 7 | 2026-11-17 |

## De dónde salen

Los ADR 0001 a 0004 documentan decisiones que ya estaban tomadas y aplicadas en el sistema; el registro se escribió después, a partir de lo que quedó escrito en `docs/vision-del-producto.md`, en `docs/especificacion-requisitos.md` y en `docs/diagramas-moonlight.md`. El ADR 0005 nace de la solicitud de cambio SC-001 de la dupla de revisión y de su análisis de impacto en `docs/cambios/ai-001-sincronizacion-luces-con-musica.md`.

Cada archivo declara por separado la fecha en que se tomó la decisión y la fecha en que se registró.

## Cómo se leen

- **Contexto**: la fuerza que obliga a decidir. Si no hay tensión, no hay decisión.
- **Decisión**: una frase en presente, en voz activa, que se pueda citar.
- **Alternativas**: las que se consideraron de verdad, con la razón por la que se descartaron.
- **Consecuencias**: qué se gana, qué se pierde, qué queda pendiente y qué se vuelve más caro después.
