# Análisis de impacto de SC-001

> Plantilla de análisis de impacto · Ingeniería de Software I · SIS3407
> Documento del dueño del sistema sobre la solicitud de su dupla de revisión.

| Campo | Valor |
|---|---|
| **Sistema** | MoonLight |
| **Solicitud analizada** | SC-001 · Sincronización de luces con música en tiempo real |
| **Autor del análisis** | Jesus Cendejas |
| **Fecha** | 2026-11-17 |
| **Base del análisis** | `docs/especificacion-requisitos.md` v1.2 (2026-10-01) · `docs/diagramas-moonlight.md` v1.0 (2026-10-27) · CU-01 a CU-16 · `docs/vision-del-producto.md` |

---

## Solicitud que se analiza

`sc-001-sincronizacion-luces-con-musica.md`, entregada por **Luz Yanelly Garduño Paniagua** como dupla de revisión del sistema, el **13 de noviembre de 2026**.

Tipo de mantenimiento declarado por la solicitante: **perfectivo**. Prioridad sugerida: **media**. Estoy de acuerdo con ambas clasificaciones y con la razón que da: MoonLight ya controla color, brillo y efectos, y esto agrega una forma distinta de gobernarlos. No es un defecto ni un cambio de entorno.

La solicitud incluye seis criterios de aceptación. Los reviso al final, porque dos de ellos no son verificables tal como están escritos y eso condiciona la recomendación.

---

## Traducción a términos del sistema

La solicitud habla de "sincronizar las luces con la música". En MoonLight eso significa, con los nombres que ya tienen las piezas:

- **"Un modo llamado Sincronizar con música"** → un componente nuevo, **Sincronización musical**, dentro del contenedor *App web (PWA)* y hermano de Efectos, Streaming y Escenas en el diagrama de componentes (C4 nivel 3). No aparece ningún contenedor nuevo, ningún servicio nuevo y ningún topic nuevo.

- **"Detectar el ritmo de la canción"** → dos clases en el cliente: **FuenteDeAudio** (permiso y captura del micrófono vía `getUserMedia`) y **AnalizadorRitmo** (ventana FFT, energía por bandas, detección de pulsos y estimación de BPM sobre la señal capturada).

- **"Que las luces cambien de color o intensidad con el ritmo"** → el componente traduce las características del audio a comandos que **ya existen**: los frames del modo Streaming (`cmd/frame`, RF-010) o el efecto parametrizado (`cmd/effect` con velocidad, intensidad, brillo y paleta, RF-007) y el brillo (RF-008). Todo sale por el **Cliente MQTT**, igual que Efectos y Streaming.

- **"Tres estilos: tranquilo, dinámico y fiesta"** → una clase **EstiloIluminacion** con parámetros (suavizado de ataque y caída, sensibilidad, paleta, rango de brillo, tasa de respuesta). Los tres estilos del criterio 3 son **tres instancias de esa clase, no tres funciones del sistema**. Es la diferencia entre un requisito de configuración y tres requisitos.

- **"Avisar cuando no hay permiso o no se detecta audio"** → dos estados de error del modo (PermisoDenegado, SinAudio) con su mensaje en la interfaz. No son estados del dispositivo.

**La decisión que la solicitud no menciona y que gobierna todo lo demás:** dónde ocurre el análisis de audio. Si ocurre en el navegador, el cambio vive entero en el cliente y no toca el contrato con el dispositivo. Si ocurriera en el firmware, el cambio cruza el límite del sistema (el firmware está fuera del alcance declarado), deja de servir para dispositivos no propietarios y obliga a flashear hardware en cada iteración. Este análisis asume **análisis en el navegador** y lo registra como ADR-0005 (ver impacto directo).

### Supuestos declarados

1. **La fuente de audio es el micrófono del equipo donde corre la PWA**, captando el sonido ambiente. MoonLight no reproduce la música: viene de otra aplicación, así que el micrófono es la única fuente universal. Si lo que la dupla espera es que las luces sigan el audio que **reproduce la propia Luna**, el análisis cambia (alternativa 3).
2. **La sincronización se aplica a un dispositivo seleccionado**, igual que Efectos y Streaming. Si debe aplicarse a toda una habitación o a una escena completa, se suma el camino de Escenas y el esfuerzo sube ~3 h.
3. **No se persiste el estilo elegido** en la cuenta. Si se persiste, entra el modelo de datos y el backend.

---

## Impacto directo

Lo que hay que tocar para que el cambio exista.

| Artefacto | Unidad | Qué hay que cambiar |
|---|---|---|
| `docs/vision-del-producto.md` | 1 documento, 2 secciones | Agregar la sincronización con música a "Dentro del alcance" y la privacidad del audio a los atributos de calidad. Sube a v1.1. |
| Requisitos funcionales nuevos (RF) | 3 | **RF-026** Activar y desactivar la sincronización con música · **RF-027** Elegir estilo de iluminación (tranquilo, dinámico, fiesta) · **RF-028** Avisar cuando no hay permiso de micrófono o no se detecta audio. |
| Requisitos no funcionales nuevos (RNF) | 2 | **RNF-REN-004** Reacción al pulso < 150 ms (el de 500 ms de RNF-REN-002 no alcanza para "va con la música") · **RNF-PRI-001** El audio no sale del navegador: no se transmite ni se almacena. |
| `docs/especificacion-requisitos.md` | 1 documento, 6 secciones | 3.1 y 3.2 (fichas de los RF nuevos), 4.1 y 4.2 (fichas de los RNF nuevos), 5 (+CU-17), 6 (trazabilidad de los 5 requisitos), 7 (registro de cambios, v1.3). |
| Casos de uso | 1 | **CU-17 · Sincronizar las luces con la música.** Escenario principal más cuatro flujos alternos: permiso denegado, no se detecta audio, dispositivo desconectado, comando manual durante la sincronización. |
| Diagrama de casos de uso (`casos-uso.drawio`) | 1 | Agregar CU-17. El micrófono **no** es actor: es hardware del cliente. No se agrega actor nuevo. |
| Diagrama de componentes (C4 nivel 3) | 1 | Caja nueva **Sincronización musical** con flechas hacia **Cliente MQTT** (publica) y desde **Streaming** (reutiliza el envío de frames). La captura del micrófono se dibuja fuera de la frontera. Regla que el dibujo debe respetar: la caja nueva **no publica por su cuenta**, igual que Efectos y Escenas. |
| Diagrama de clases (modelo de dominio) | 4 clases, 2 relaciones | Nuevas: **FuenteDeAudio**, **AnalizadorRitmo**, **EstiloIluminacion**, **ServicioSincronizacionMusical**. Relaciones: ServicioSincronizacionMusical 1→1 Dispositivo (el modo gobierna un dispositivo) y 1→1 EstiloIluminacion. **`Dispositivo` no gana métodos**: si el diseño obliga a que el dispositivo sepa que existe la música, la solución está mal ubicada. |
| Diagrama de secuencia | 1 nuevo | **Activar la sincronización y responder a un pulso**: Usuario → App web (micrófono, analizador) → Cliente MQTT → Broker → Dispositivo. El diagrama existente (activar un efecto) **no se modifica**. |
| Máquina de estados | 1 nueva (recomendada) | Ciclo del modo: Inactivo → PidiendoPermiso → Analizando → Activo → Detenido, con salidas a PermisoDenegado y SinAudio. La máquina del dispositivo (diagrama 7) **no cambia**. |
| Registro de decisiones (ADR) | 1 | **ADR-0005 · El análisis de audio ocurre en el navegador.** El repositorio no tenía ningún ADR; este cambio se registra como el quinto, junto a los cuatro que documentan las decisiones ya tomadas, porque esa decisión es la que mantiene el cambio barato o lo vuelve carísimo. |
| Prototipo (Figma) | 1 pantalla | Control de activación, selector de los tres estilos y los dos avisos de error. |
| Matriz de trazabilidad (sección 6) | 5 filas | Una por requisito nuevo, con su elemento del prototipo. Sin estas filas, el cambio queda documentado pero no verificable. |

---

## Impacto indirecto

Lo que deja de ser cierto por culpa del cambio directo, aunque la solicitud no lo mencione.

| Artefacto | Unidad | Por qué se ve afectado |
|---|---|---|
| RF-011 · El último comando gana | 1 | La sincronización publica frames cada ~33 ms. Con el modo activo, cualquier comando manual del usuario (efecto, brillo, Detener) queda sobrescrito en el siguiente frame y el usuario lo percibe como que la app no responde. **Hay que decidir la regla antes de implementar**: un comando manual saca del modo (mi recomendación) o el modo se pausa. Sin esa regla, RF-011 pasa de ser una garantía a ser un defecto. |
| RF-009 / CU-07 · Detener | 1 | El botón Detener tal como está descrito deja de funcionar con el modo activo. Mismo origen que el renglón anterior; se corrige con la misma decisión. |
| RNF-REN-001 · Streaming a 30 fps | 1 | Los 30 fps ahora compiten con el análisis de audio en el hilo del navegador. La métrica debe medirse **con la sincronización activa**, no solo en streaming puro, y en un teléfono real, no solo en escritorio. |
| RNF-REN-002 · Latencia < 500 ms | 1 | No alcanza como criterio para este modo: 500 ms entre el pulso y el cambio de luz se lee como "las luces van tarde". De ahí RNF-REN-004 (< 150 ms), que es más estricto y obliga a decidir si el análisis corre en el hilo principal o en un `AudioWorklet`. |
| RNF-POR-001 · Navegadores modernos | 1 | `getUserMedia` y `AudioContext` no se comportan igual en todas partes: Safari en iOS exige un gesto del usuario para reanudar el contexto de audio y la PWA instalada en iOS ha tenido restricciones de micrófono. La matriz de pruebas del Sprint 6 crece con una fila por navegador en modo música. |
| RNF-USA-001 · Efecto en máximo 3 toques | 1 | Si el botón de sincronización se coloca en la pantalla principal, compite con el flujo casual y puede empujar el efecto fuera de 3 toques. Ubicación: dentro de la pantalla del dispositivo. |
| Modelo de datos / diagrama ER | sin impacto **con el supuesto 3** | No se persiste el estilo. Si se persistiera, habría que agregar tabla o columna (como ESCENA_DISPOSITIVO) y entra el backend. |
| Diagrama de contexto (C4 nivel 1) | sin impacto | El micrófono es hardware del cliente, no un sistema externo. Los dos actores siguen siendo los mismos. |
| Diagrama de contenedores (C4 nivel 2) | sin impacto estructural | No hay contenedor nuevo. A lo sumo se anota "Web Audio" en la etiqueta del contenedor App web. |
| Backend (Node.js + Express) | sin impacto | El audio no sale del navegador (RNF-PRI-001). Si alguien propone "guardar el análisis" o "detectar el género en el servidor", el contenedor API entra al cambio y con él la privacidad. Es una trampa de alcance, no una mejora. |
| Base de datos PostgreSQL | sin impacto | No hay migración ni tabla nueva por el supuesto 3. |
| Broker MQTT y topics | sin impacto | No se agrega ningún topic: se usan `cmd/frame`, `cmd/effect`, `cmd/brightness`, que ya existen. |
| Firmware y protocolo del dispositivo | sin impacto | Es la consecuencia principal de ADR-0005. Ningún dispositivo ya vinculado necesita actualización. |
| RNF-INT-001 · Dispositivo nuevo sin modificar el sistema | sin impacto | Se cumple igual que hoy: el modo solo emite comandos del protocolo documentado. Es el argumento más fuerte a favor de esta solución. |
| RNF-SEG-001 y RNF-SEG-002 · Aislamiento por topic | sin impacto | No hay topics nuevos que autorizar; las reglas del Sprint 5 cubren el modo sin cambios. |
| Criterio 2 de aceptación de SC-001 | 1 | "Que las luces cambien de acuerdo con el ritmo" no es medible: no dice cuánto, ni con qué tolerancia, ni con qué señal de prueba. Se reescribe con la métrica de RNF-REN-004 antes de aceptar la entrega. |
| Plan de sprints (visión del producto, sección 5) | 1 | Aparece trabajo no planeado. Necesita ubicación explícita (mi recomendación: Sprint 7) o los sprints 3 a 5 se desplazan sin decirlo. |
| Aviso de privacidad en la interfaz | 1 | La app va a captar audio de una habitación. Aunque no se guarde ni se transmita, el usuario tiene que saber qué se hace con ese audio. Es parte del criterio 6 y de RNF-PRI-001. |

---

## Lo que queda sin tocar

Revisado renglón por renglón; aquí no se mueve nada:

- **Firmware y protocolo MQTT**: `cmd/effect`, `cmd/frame`, `cmd/stream`, `cmd/stop`, `cmd/brightness`, `status` y el mensaje de última voluntad. Ningún dispositivo vinculado requiere actualización.
- **Broker**: HiveMQ público en desarrollo y el broker propio con ACL del Sprint 5. Sin topics nuevos.
- **Backend, base de datos y autenticación**: ni una línea. El audio no cruza la red hacia el servidor.
- **RF-001 a RF-025 y RNF-REN-001 a RNF-INT-001**: ninguno cambia de valor ni de prioridad. RNF-REN-001 solo se mide en un escenario más exigente.
- **CU-01 a CU-16**: no se editan. El cambio agrega CU-17.
- **Máquina de estados del dispositivo (diagrama 7)** y **diagrama de secuencia existente (diagrama 5)**.
- **OTA (RF-016, CU-14), escenas (RF-019 a RF-021), habitaciones (RF-023 a RF-025), colores favoritos (RF-022), editor de animaciones (RF-013 a RF-015)**.
- **Los criterios de aceptación de los 25 requisitos existentes**, incluidos los seis que la dupla ya revisó.

Consecuencia práctica: un usuario que nunca activa el modo ve exactamente el mismo sistema que hoy. El riesgo de regresión sobre lo que ya funciona es bajo por construcción.

---

## Riesgos

| # | Riesgo | Probabilidad | Efecto | Mitigación |
|---|---|---|---|---|
| 1 | Permiso de micrófono negado, o micrófono ausente | Alta | El modo no arranca y el usuario cree que la app falló | Criterio 6, con mensajes distintos para "sin permiso" y "no se detecta audio" |
| 2 | Latencia perceptible (captura + ventana de análisis + red) | Media-alta | Las luces van tarde: se siente peor que un efecto fijo | RNF-REN-004, medición con el dispositivo real; ante la duda, suavizar antes que reaccionar tarde |
| 3 | Arranque en frío: la estimación de BPM necesita 1-2 s de audio | Media | Los primeros segundos no hay respuesta y el usuario abandona | Arrancar en modo reactivo por energía y pasar a BPM cuando haya confianza |
| 4 | Señal sucia: bajos saturados, ruido de sala, el eco del propio altavoz | Alta | "Fiesta" se satura, "tranquilo" no reacciona | Sensibilidad por estilo, limitador y prueba con tres géneros reales |
| 5 | Comando manual sobrescrito por el siguiente frame | Alta si no se decide la regla | El usuario toca Detener y no pasa nada | La regla "comando manual saca del modo", escrita en RF-011 y en CU-17 |
| 6 | Consumo de CPU y batería en móvil; caída de los 30 fps | Media | Incumple RNF-REN-001 | Analizar a 20-30 Hz y no en cada frame publicado; medir en un teléfono real |
| 7 | Compatibilidad iOS y Safari (gesto, PWA instalada) | Media | Incumple RNF-POR-001 | Probar en iOS antes de prometer; si no se sostiene, documentar el límite |
| 8 | Alcance elástico: "que detecte el género", "que se conecte a Spotify" | Media | El cambio se vuelve otro proyecto | Dejar fuera de alcance por escrito: no se identifica la canción ni se integra con servicios de música |
| 9 | Criterio 2 no verificable | Alta | No se puede aceptar ni rechazar la entrega | Reescribirlo con la métrica de RNF-REN-004 |
| 10 | **Riesgo de no hacerlo** | — | Ninguno funcional: el sistema sigue completo | Se pierde una función perfectiva de prioridad media y la respuesta de la dupla queda sin atender |

---

## Alternativas consideradas

1. **Análisis en el navegador, salida por comandos existentes.** Implica 4 clases nuevas en el cliente, 1 caso de uso, 5 requisitos, 1 ADR; cero cambios en firmware, backend y base de datos. Deja pendiente que la calidad depende del micrófono y de la sala, y que no identifica la canción. **Es por la que me inclino.**

2. **Análisis en el firmware del dispositivo.** Rompe el límite del sistema (el firmware está fuera del alcance declarado en la visión y en la especificación), incumple RNF-INT-001 porque deja de servir para dispositivos no propietarios, acopla la detección al altavoz que reproduce la música (el micrófono oiría su propia salida) y obliga a flashear hardware en cada iteración. Descartada.

3. **Capturar el audio del sistema o de la pestaña (`getDisplayMedia`).** Da una señal limpia, sin sala ni eco. Pero MoonLight no reproduce la música: viene de otra aplicación y el navegador no la captura de forma portable. Descartada como fuente principal; puede quedar como fuente opcional para quien escucha desde la misma pestaña.

4. **Tres estilos predefinidos sin análisis** (tres efectos que el usuario pone a mano, ~4 h de trabajo). No cumple el criterio 2. Se descarta, pero es el plan B si el análisis resulta inestable en móvil, y conviene decirlo antes de empezar para no negociarlo a mitad de camino.

---

## Estimación de esfuerzo

| Concepto | Esfuerzo |
|---|---|
| Cambios de diseño y documentación | 9 h |
| Implementación | 18 h |
| Pruebas | 6 h |
| **Total** | **33 h** (≈ 1 sprint de 1-2 semanas de un desarrollador a tiempo parcial) |

**Desglose.** Diseño y documentación: 3 h (3 fichas de RF, 2 de RNF, trazabilidad y registro de cambios), 2 h (CU-17 y diagrama de casos de uso), 2 h (C4 nivel 3, modelo de dominio y diagrama de secuencia), 1 h (ADR-0005), 1 h (visión del producto y "fuera del alcance"). Implementación: 2 h captura y permisos, 6 h analizador (FFT, pulsos, BPM, bandas) — 4 h si se adopta una librería en vez de escribirlo, 4 h los tres estilos y el mapeo a color y brillo, 3 h interfaz y avisos, 3 h integración con el Cliente MQTT y la regla de exclusión con comandos manuales. Pruebas: 2 h del analizador con clips de BPM conocido, 2 h de latencia medida contra el dispositivo real, 2 h de matriz de navegadores y casos de error.

**De dónde sale el número.** Lo comparé con la función más parecida que ya está construida: el streaming RGBA (RF-010, Sprint 2). Ese trabajo ya resolvió el camino de publicación por frames; aquí lo nuevo es solo el origen de los frames, no el transporte. Supuse: analizador escrito con Web Audio sin dependencias externas; cero trabajo de firmware, backend o base de datos; estilo no persistido; el afinado "de oído" de los tres estilos va dentro de implementación. **No incluí**: pruebas en dispositivos distintos a la Luna, rediseño en Figma más allá de una pantalla, una segunda iteración de afinado después de la primera demo, ni el tiempo de revisión de la dupla.

---

## Recomendación

**Aceptar la solicitud como requisito y aplazar su implementación al Sprint 7**, después del Sprint 6.

Por qué aceptar: el cambio es correcto en su forma — vive entero en el cliente, no toca el contrato con el dispositivo, no rompe nada de lo que ya funciona y agrega valor sobre capacidades que el sistema ya tiene. Es exactamente un mantenimiento perfectivo.

Por qué aplazar: (a) es perfectivo y de prioridad media; nada se rompe si espera. (b) Los sprints 3 a 5 (cuentas, backend, ACL por topic) siguen sin construir y sostienen requisitos **imprescindibles**; meter trabajo no planeado ahora los desplaza en silencio. (c) Dos de los seis criterios de aceptación no son verificables como están escritos, y aceptar un criterio que no se puede comprobar garantiza una discusión en la entrega.

**Qué tiene que ocurrir para retomarlo:**
1. Los criterios 2 y 6 reescritos en términos medibles — el 2 con la métrica de RNF-REN-004 (reacción al pulso < 150 ms en al menos el 80 % de los pulsos de un clip de BPM conocido), el 6 separado en "sin permiso" y "sin audio", porque el usuario necesita acciones distintas en cada caso.
2. RNF-PRI-001 aprobado: el audio no se transmite ni se almacena. Sin eso escrito, la función es indefendible.
3. Streaming estable en un teléfono real. Es la base sobre la que se monta el modo; si el streaming todavía se cae en móvil, la sincronización va a heredar el problema y nadie va a poder distinguir de dónde viene.

Si la dupla necesita una respuesta ahora, la respuesta es: **aceptada y programada**, con el análisis de impacto adjunto.
