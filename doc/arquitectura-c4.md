# Arquitectura de MoonLight · modelo C4

| Campo | Valor |
|---|---|
| **Sistema** | MoonLight — PWA de control de iluminación sobre MQTT |
| **Autor** | Jesus Cendejas |
| **Versión** | 1.0 |
| **Fecha** | 2026-11-24 |
| **Niveles cubiertos** | C4 nivel 1 (contexto), nivel 2 (contenedores), nivel 3 (componentes) |
| **Fuentes** | `docs/vision-del-producto.md`, `docs/especificacion-requisitos.md`, `doc/arch/` |
| **Diagramas** | Los bloques de Mermaid son los mismos de `docs/diagramas-moonlight.md` §1 a §3; ese archivo es el índice de diagramas, este es el documento de arquitectura. |

Este documento no repite los requisitos. Explica **por qué la estructura es esta y no otra**, qué patrón se reconoce en el dibujo y qué cuesta sostenerla. Los tres diagramas van acompañados de la decisión que representan, porque un diagrama sin la decisión detrás es un dibujo.

---

## 1 · Nivel 1 · Contexto

Quién usa el sistema y con qué sistemas externos habla. Sin una sola tecnología a propósito: es el diagrama que se le puede enseñar al usuario sin explicarle nada.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#fff8f4','primaryBorderColor':'#ff5d00'}}}%%
flowchart TD
    cons([Consumidor plug-and-play])
    maker([Maker / DIY])
    sis[Sistema MoonLight]
    disp[Dispositivos de iluminación]

    cons -->|elige un efecto o un color| sis
    maker -->|diseña animaciones frame a frame| sis
    sis -->|envía comandos de luz| disp
    disp -->|reporta que está encendido y en línea| sis

    style sis fill:#ff5d00,color:#fff
```

**Lo que está afuera y por qué.** Un solo sistema externo: los dispositivos. No son parte del sistema porque tienen firmware propio, su propio repositorio y su propio ciclo de vida; MoonLight los trata como aparatos que hablan un protocolo documentado. Esa frontera es la decisión **ADR-0004** y es la que permite que el mismo sistema sirva para la luna, para una lámpara y para la tira que arme un maker.

**Los dos actores no son decorativos.** Son el conflicto que definió el producto: el consumidor entra por un efecto en tres toques (RNF-USA-001) y el maker por la capa de edición. Ese conflicto es la razón de que el editor de animaciones sea una pantalla aparte y no un panel de la pantalla principal.

**Lo que no aparece aquí.** El micrófono de la propuesta SC-001 no sería un sistema externo: es hardware del cliente. La música tampoco: viene de otra aplicación que no es parte de este sistema.

---

## 2 · Nivel 2 · Contenedores

Las piezas que se despliegan y se ejecutan por separado. Aquí sí aparece la tecnología de cada una.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#fff8f4','primaryBorderColor':'#ff5d00'}}}%%
flowchart TD
    cons([Consumidor plug-and-play])
    maker([Maker / DIY])

    subgraph moon[MoonLight]
        web[App web<br/>PWA · React + MQTT.js]
        api[API de la cuenta<br/>Node.js + Express]
        db[(Base de datos<br/>PostgreSQL)]
        brk[Broker MQTT<br/>HiveMQ]
    end

    disp[Dispositivos de iluminación]

    cons -->|usa| web
    maker -->|usa| web
    web -->|HTTPS/JSON · cuentas y dispositivos| api
    api -->|lee y escribe| db
    web <-->|WSS · comandos y estado| brk
    brk <-->|MQTT · comandos y estado| disp

    style brk fill:#ff5d00,color:#fff
```

| Contenedor | Tecnología | Responsabilidad | Lo que **no** hace |
|---|---|---|---|
| App web (PWA) | React + MQTT.js sobre HTTPS/WSS | Interfaz, estado que muestra, publicación de comandos | No persiste nada propio: lo guardado vive en la cuenta y en el dispositivo |
| API de la cuenta | Node.js + Express | Cuentas, dispositivos vinculados, escenas, animaciones, favoritos | **No enruta comandos de control** |
| Base de datos | PostgreSQL | Persistencia de todo lo anterior | No guarda el flujo de frames |
| Broker MQTT | HiveMQ (público en desarrollo, propio con ACL en producción) | Enrutar comandos y estado; presencia con última voluntad | No conoce usuarios ni permisos hoy: eso llega en el Sprint 5 |

**La flecha que importa es la que no pasa por la API.** El camino de control va del navegador al broker y de ahí al dispositivo. Esa ausencia es una decisión registrada en **ADR-0003**, no un descuido de dibujo: si cada frame tuviera que pasar por el backend, el streaming a 30 fps no existiría.

**El broker va adentro de la frontera** aunque hoy sea un servicio de terceros. Es parte del contrato del sistema: la app y los dispositivos lo usan como punto de encuentro, y sustituirlo por uno propio no cambia ni una flecha del diagrama.

---

## 3 · Nivel 3 · Componentes

Lo que hay dentro del contenedor *App web*, que es lo que se construye en este proyecto.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#fff8f4','primaryBorderColor':'#ff5d00'}}}%%
flowchart TD
    subgraph pwa[App web · PWA]
        ses[Sesión<br/>registro e inicio]
        dis[Dispositivos<br/>vincular y listar]
        efe[Efectos<br/>panel principal]
        str[Streaming<br/>frames RGBA]
        edi[Editor<br/>cuadrícula y línea de tiempo]
        esc[Escenas<br/>multi-dispositivo]
        hab[Habitaciones<br/>organización]
        cli[Cliente MQTT<br/>transporte]
    end

    api[API de la cuenta]
    brk[(Broker MQTT)]
    disp[Dispositivos]

    ses -->|correo y contraseña| api
    dis -->|vincula una MAC| api
    efe -->|colores favoritos| api
    edi -->|guarda la animación| api
    dis -->|se suscribe al estado| cli
    efe -->|comando de efecto y brillo| cli
    str -->|frames a 30 fps| cli
    edi -->|prueba en el dispositivo| str
    esc -->|pide la configuración| dis
    esc -->|aplica a cada dispositivo| cli
    hab -->|agrupa| dis
    cli <-->|topic moon/MAC/...| brk
    brk <-->|comandos y estado| disp

    style cli fill:#ff5d00,color:#fff
```

**Dos cosas que el dibujo deja ver.** Efectos, Streaming y Escenas **no publican por su cuenta**: todas pasan por el Cliente MQTT, que es el único que conoce topics y payloads. Y el Editor no habla con el dispositivo: manda sus frames al Streaming, que ya sabe cómo se reproduce una animación.

---

## 4 · El estilo arquitectónico

**Cliente ligero con un broker de mensajes en medio.** La interfaz corre entera en el navegador del usuario; el estado compartido viaja por un intermediario de publicación y suscripción; y un backend pequeño se ocupa de lo que no es tiempo real.

### Por qué, con dos datos de este caso

1. **30 mensajes por segundo por dispositivo** en modo streaming (RNF-REN-001). Si cada frame tuviera que pasar por el backend, la API pagaría treinta validaciones por segundo por cada usuario con el streaming encendido, y el presupuesto de latencia de 500 ms (RNF-REN-002) quedaría gastado en un salto que no aporta nada.
2. **Una escena se aplica a todos los dispositivos de una habitación de golpe** (RF-020). Con el backend en medio serían N peticiones encadenadas; con el broker son N publicaciones, y el dispositivo que no responde no bloquea a los demás.

### Lo que se descartó y por qué

| Alternativa | Por qué no |
|---|---|
| Cliente–servidor clásico (REST + sondeo) | El estado llega tarde por construcción: incumple RNF-REN-002 sin margen de mejora |
| WebSocket propio contra el backend | La latencia sí se resuelve, pero hay que construir a mano enrutamiento, presencia, reconexión y entrega: es reimplementar un broker sin llamarlo así |
| Aplicación nativa | Dos código base, dos tiendas y una instalación antes de ver el primer efecto (ADR-0001) |

### Las decisiones que la sostienen

`doc/arch/0001` PWA sin app nativa · `doc/arch/0002` MQTT sobre WebSockets · `doc/arch/0003` la PWA publica directo al broker · `doc/arch/0004` el dispositivo es externo. Cada una incluye sus consecuencias negativas, que en conjunto son el precio de esta arquitectura.

---

## 5 · Patrones, y dónde están

| Patrón | Dónde | Qué resuelve |
|---|---|---|
| **Adapter** | Componente *Cliente MQTT* (nivel 3) y clase `ClienteMqtt` (§6 del modelo de dominio) | Aísla el protocolo. Efectos, Streaming y Escenas no conocen topics ni payloads; cambiar del broker público al propio con ACL es un cambio en una pieza |
| **Publish–Subscribe** | El broker (nivel 2) | El emisor no sabe quién escucha. Permite que el estado del dispositivo llegue a cualquier cliente abierto sin que nadie pregunte |
| **Última voluntad (presencia)** | Topic `moon/{MAC}/status` | El dispositivo se declara desconectado al caerse, sin que el backend lo vigile |
| **Strategy** | Tres estilos de iluminación de SC-001, si se implementa | Los tres estilos son tres configuraciones del mismo algoritmo, no tres funciones |
| **Facade** | El Cliente MQTT frente al resto de la interfaz | Una operación (`enviarEfecto`) oculta topic, formato y serialización |

---

## 6 · Atributos de calidad y qué los atiende

| Atributo | Requisito | Mecanismo en la arquitectura |
|---|---|---|
| Rendimiento | RNF-REN-001 (30 fps) | El camino de control no cruza el backend; el broker no transforma los frames |
| Rendimiento | RNF-REN-002 (< 500 ms) | Un solo salto entre el navegador y el dispositivo |
| Usabilidad | RNF-REN-003 (estado visible < 30 s) | Suscripción al topic `status`; el estado llega, no se consulta |
| Interoperabilidad | RNF-INT-001 (dispositivo nuevo sin tocar el sistema) | La frontera es el protocolo (ADR-0004) |
| Seguridad | RNF-SEG-001 y 002 | Broker propio con ACL por topic y credenciales por dispositivo — **pendiente, Sprint 5** |
| Portabilidad | RNF-POR-001 | PWA instalable, sin tiendas (ADR-0001) |

---

## 7 · Lo que cuesta esta arquitectura

Está en las consecuencias de los ADR y se resume así: **el backend no ve el tráfico de control**, así que no audita, no limita la tasa y no bloquea comandos; la autorización depende de un broker propio que todavía no existe; la concurrencia entre usuarios de una misma cuenta no la arbitra nadie; y el rendimiento del streaming depende del navegador del usuario, no de un servidor que podamos escalar.

Ninguna de esas cuatro cosas es un defecto del dibujo: son el precio de la latencia. Están aceptadas a cambio de que un comando tarde un salto y de que el backend no sea el cuello de botella de un flujo de 30 mensajes por segundo.

---

## 8 · Qué no está en este documento

El **nivel 4 (código)** no se modela: no aporta a la evaluación de arquitectura y cambia en cada sprint. La estructura interna del contenedor *App web* se documenta con el modelo de dominio y los diagramas de secuencia y de estados, en `docs/diagramas-moonlight.md` §5 a §7.
