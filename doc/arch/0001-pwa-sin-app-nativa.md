# ADR-0001 · PWA en el navegador, sin app nativa

| Campo | Valor |
|---|---|
| **Estado** | Aceptada |
| **Fecha de la decisión** | 2026-09-03 |
| **Fecha del registro** | 2026-11-24 |
| **Decide** | Jesus Cendejas |
| **Afecta a** | Contenedor *App web*, RNF-POR-001, RNF-USA-002, ADR-0002 |

## Contexto

MoonLight controla dispositivos de iluminación que ya existen en la casa del usuario y que ya hablan un protocolo de red. El usuario entrevistado venía de dos experiencias distintas —un programa de escritorio con cable para la luna y una app móvil llena de anuncios y en inglés para la lámpara— y el valor que reconoció de inmediato fue abrir una página y tener ahí todo, sin instalar nada.

Al mismo tiempo, el requisito de usabilidad pide que la persona vea su primer efecto en menos de cinco minutos (RNF-USA-002). Instalar, crear cuenta en una tienda y aceptar permisos del sistema consume ese presupuesto antes de que el usuario toque una luz.

## Decisión

MoonLight se entrega como **una aplicación web progresiva**: un solo código base en React servido por HTTPS, instalable desde el navegador y sin paso por tiendas de aplicaciones.

## Alternativas consideradas

1. **App nativa para iOS y Android.** Mejor acceso al hardware, pero dos código base, dos revisiones de tienda y un ciclo de publicación que no cabe en un sprint. Además el usuario tendría que instalarla antes de ver el primer efecto.
2. **Aplicación de escritorio.** Es exactamente lo que el usuario venía sufriendo: requiere una máquina concreta y un cable, y no acompaña al usuario cuando se mueve por la casa.
3. **PWA.** Un código base, despliegue inmediato, enlace directo y accesible desde cualquier dispositivo con navegador. **Elegida.**

## Consecuencias

### Lo que se gana

- Un solo código base para escritorio, tableta y teléfono; un solo despliegue.
- Cero fricción de instalación: cumple RNF-USA-002 sin gastar el presupuesto de cinco minutos.
- Cada corrección llega al usuario al recargar, sin versión mínima ni actualización forzada.
- El enlace se comparte y el sistema se abre; no hay tienda en medio.

### Lo que se pierde

- **Sin acceso a hardware de bajo nivel.** Sin Bluetooth ni puertos serie desde el navegador. La consecuencia es estructural: el control **tiene que** viajar por red, lo que empuja el sistema hacia el broker de ADR-0002 y hace imposible un modo de configuración local por BLE.
- **El rendimiento no es nuestro.** Los 30 fps del streaming (RNF-REN-001) corren en el hilo del navegador del usuario, no en un hilo que controlemos. Un teléfono lento o una pestaña de fondo incumplen la métrica sin que el código esté mal.
- **El almacenamiento local es del navegador.** El almacenamiento de una PWA se puede borrar por el sistema operativo bajo presión de disco. Por eso las animaciones y los favoritos **no** viven en el navegador: se persisten en la cuenta y en el dispositivo. Esa restricción define la sección de persistencia del alcance.
- **Las APIs del navegador no son iguales en todas partes.** Safari en iOS impone un gesto del usuario para reanudar el contexto de audio y ha restringido el micrófono en PWA instalada. Eso no rompe este ADR, pero sí condiciona RNF-POR-001 y el ADR-0005.
- **Sin notificaciones push confiables en iOS.** Cualquier función futura que dependa de avisar al usuario cuando la app está cerrada nace coja.

### Lo que queda pendiente

La medición de RNF-REN-001 y RNF-POR-001 tiene que hacerse en un teléfono real, no en escritorio. Está anotado como fila obligatoria de la matriz de pruebas del Sprint 6.

## Referencias

- `docs/vision-del-producto.md` — alcance y decisión de producto.
- `docs/especificacion-requisitos.md` — RNF-POR-001, RNF-USA-002.
- `docs/guion-entrevista.md` — evidencia del usuario sobre instalación y programas de escritorio.
