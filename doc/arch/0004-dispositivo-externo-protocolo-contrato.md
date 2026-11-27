# ADR-0004 · El dispositivo es un sistema externo y el protocolo es el contrato

| Campo | Valor |
|---|---|
| **Estado** | Aceptada |
| **Fecha de la decisión** | 2026-09-24 |
| **Fecha del registro** | 2026-11-24 |
| **Decide** | Jesus Cendejas |
| **Afecta a** | Frontera del sistema, RNF-INT-001, CU-14 (OTA), ADR-0005 |

## Contexto

Los dispositivos de iluminación son productos con firmware propio: la luna Moon con su firmware de AirPlay y las tiras LED de terceros que un maker arme en su casa. MoonLight es el sistema de software de este curso; el firmware tiene su propio repositorio, su propio ciclo de compilación y su propio hardware.

La tentación es acoplarlos: agregar un endpoint HTTP a la medida del firmware, o una función que solo funcione si el dispositivo tiene cierta versión. Eso convierte cada mejora de la app en un flasheo de hardware y deja fuera a cualquier dispositivo que no sea nuestro.

## Decisión

El dispositivo queda **fuera de la frontera del sistema**. MoonLight no compila, no flashea ni conoce el interior del aparato. La frontera es el **protocolo documentado**: seis topics (`cmd/frame`, `cmd/stream`, `cmd/stop`, `cmd/effect`, `cmd/brightness`, `status`) y sus payloads. Si un dispositivo implementa el protocolo, el sistema lo controla; si no, no existe para el sistema.

## Alternativas consideradas

1. **Controlar el firmware y acoplarlo a la app.** Permite funciones que ningún protocolo abierto permite, pero ata cada iteración a un flasheo, rompe RNF-INT-001 y deja el proyecto a merced de un hardware que puede cambiar de versión a mitad del semestre.
2. **Protocolo abierto y documentado.** Restringe lo que se puede pedir, pero desacopla los dos mundos y permite que el día de mañana aparezca un dispositivo que nadie programó para MoonLight. **Elegida.**

## Consecuencias

### Lo que se gana

- Un dispositivo nuevo entra sin modificar el sistema (RNF-INT-001). Es el requisito que sostiene toda la propuesta multi-producto: la misma webapp sirve para la luna, para una lámpara y para una tira genérica.
- El equipo de software no espera al equipo de hardware, y viceversa.
- El cambio SC-001 de la dupla se vuelve barato justamente por esto: se resuelve dentro del navegador sin tocar un solo dispositivo vinculado.
- El protocolo es texto y vive en el repositorio, así que se puede revisar en un diff como cualquier otro contrato.

### Lo que se pierde

- **No se puede garantizar nada que dependa del firmware.** La latencia real, el suavizado de las transiciones y el orden de los frames son del aparato. La app solo puede prometer lo que el protocolo entrega.
- **El estado depende de la buena voluntad del dispositivo.** Si un dispositivo no publica `status`, la app no tiene forma de saber qué está pasando; no hay sondeo de respaldo.
- **Una función que exija cambiar el protocolo deja de ser un cambio de un sistema.** Se vuelve un cambio de dos, con dos repositorios y dos calendarios.
- **No hay suite de conformidad.** Nada verifica que un dispositivo de terceros cumpla el protocolo; se descubre cuando falla en la casa del usuario.
- **Convivien dos clases de dispositivo.** La actualización de firmware por aire (RF-016, CU-14) solo aplica a los propietarios, así que la interfaz tiene que distinguirlos y el usuario tiene que entender por qué a uno sí se le puede actualizar y al otro no.

## Referencias

- `docs/vision-del-producto.md` — alcance: el firmware queda fuera.
- `docs/especificacion-requisitos.md` — RNF-INT-001, RF-016.
- `docs/cambios/ai-001-sincronizacion-luces-con-musica.md` — el cambio que este ADR mantiene barato.
