# Casos de uso · MoonLight

| Campo | Valor |
|---|---|
| **Sistema** | MoonLight (PWA de control de iluminación sobre MQTT) |
| **Autor** | Jesus Cendejas |
| **Versión** | 1.0 |
| **Fecha** | 2026-11-24 |
| **Fuente** | `docs/especificacion-requisitos.md` §5 |
| **Diagrama canónico** | `docs/diagramas/casos-uso.drawio` |

El diagrama de casos de uso también vive como texto, igual que el resto del modelo. **Mermaid no tiene notación UML de casos de uso**, así que se usa `flowchart` con la convención de la casa: elipse para el caso de uso, hexágono para el actor, y una flecha del actor al caso de uso que ejerce. El archivo `.drawio` se conserva como versión de lámina; este documento es la versión que se revisa en un diff.

Hay dos bloques por una razón: **el núcleo** es lo que se enseña y se explica en voz alta —el recorrido que define el producto—, y **el inventario completo** es lo que existe y se mantiene. Quien llega por primera vez no puede leer dieciséis elipses y salir sabiendo de qué va el sistema.

---

## 1 · Núcleo: el recorrido que define el producto

Cinco casos de uso y dos actores. Si un usuario nuevo solo pudiera hacer esto, el sistema ya tendría sentido: entrar, dar de alta su dispositivo, ver qué está haciendo y hacer que haga algo distinto.

El detalle que el diagrama deja ver: **CU-04 "Consultar el estado" no es un caso de uso de consulta cualquiera.** La entrevista lo puso en el centro del producto, y por eso el consumidor lo ejerce desde la pantalla principal, no desde un menú secundario.

```mermaid
flowchart LR
    cons{{Consumidor<br/>plug-and-play}}
    maker{{Maker / DIY}}

    subgraph nucleo[MoonLight]
        cu01([CU-01<br/>Registrar una cuenta])
        cu02([CU-02<br/>Iniciar sesión])
        cu03([CU-03<br/>Vincular un dispositivo])
        cu04([CU-04<br/>Consultar el estado])
        cu06([CU-06<br/>Activar un efecto])
        cu07([CU-07<br/>Detener])
    end

    cons --- cu03
    cons --- cu04
    cons --- cu06
    cons --- cu07
    maker --- cu06
    cu01 -.->|«include»| cu02
    cu03 -.->|«include»| cu02
    cu06 -.->|«include»| cu03
    cu07 -.->|«include»| cu04
```

---

## 2 · Inventario completo: dieciséis casos de uso

Agrupados por el módulo de la interfaz que los ejerce, que es también el módulo del diagrama de componentes (C4 nivel 3). Tres cosas que el dibujo hace evidentes:

- **Cuenta y dispositivos** son la puerta: casi todo lo demás pasa por `«include»` de una sesión iniciada.
- **Control** (efectos, streaming, detener) es el único grupo que habla con el dispositivo en tiempo real.
- **OTA** es el único caso de uso del consumidor que **no** aplica a dispositivos de terceros, y por eso aparece separado del resto del control.

```mermaid
flowchart LR
    cons{{Consumidor<br/>plug-and-play}}
    maker{{Maker / DIY}}

    subgraph cuenta[Cuenta]
        cu01([CU-01<br/>Registrar cuenta])
        cu02([CU-02<br/>Iniciar sesión])
    end

    subgraph disp[Dispositivos]
        cu03([CU-03<br/>Vincular dispositivo])
        cu04([CU-04<br/>Consultar estado])
        cu05([CU-05<br/>Actualizar información])
    end

    subgraph ctrl[Control en tiempo real]
        cu06([CU-06<br/>Activar efecto])
        cu07([CU-07<br/>Detener])
        cu08([CU-08<br/>Streaming en vivo])
    end

    subgraph anim[Animaciones]
        cu09([CU-09<br/>Crear animación])
        cu10([CU-10<br/>Enviar animación guardada])
    end

    subgraph esc[Escenas]
        cu11([CU-11<br/>Consultar escenas])
        cu12([CU-12<br/>Crear escena])
    end

    subgraph org[Organización]
        cu13([CU-13<br/>Colores favoritos])
        cu14(["CU-14<br/>Actualizar firmware · OTA"])
        cu15([CU-15<br/>Agregar habitación])
        cu16([CU-16<br/>Ubicar dispositivo])
    end

    cons --- cu01
    cons --- cu03
    cons --- cu04
    cons --- cu06
    cons --- cu07
    cons --- cu11
    cons --- cu12
    cons --- cu13
    cons --- cu14
    cons --- cu15
    cons --- cu16
    maker --- cu06
    maker --- cu08
    maker --- cu09
    maker --- cu10
    maker --- cu05

    cu03 -.->|«include»| cu02
    cu04 -.->|«include»| cu03
    cu05 -.->|«include»| cu03
    cu06 -.->|«include»| cu03
    cu07 -.->|«include»| cu04
    cu08 -.->|«include»| cu03
    cu10 -.->|«include»| cu09
    cu12 -.->|«include»| cu04
    cu14 -.->|«include»| cu04
    cu16 -.->|«include»| cu15
```

---

## 3 · Los dos actores

No son decorativos: son el conflicto que definió el diseño. **El mismo sistema tiene que servir sin estorbar a quien quiere un efecto en tres toques y a quien quiere dibujar una animación cuadro por cuadro.** Ese conflicto está en RNF-USA-001 (tres toques) y es la razón por la que el editor de animaciones es una pantalla aparte y no un panel de la pantalla principal.

| Actor | Qué viene a hacer | Casos de uso que ejerce |
|---|---|---|
| **Consumidor plug-and-play** | Encender, cambiar de color, apagar. No quiere aprender nada. | CU-01 a CU-07, CU-11 a CU-16 |
| **Maker / DIY** | Diseñar sus propias animaciones y mandarlas a cualquier tira que hable el protocolo. | CU-05, CU-06, CU-08, CU-09, CU-10 |

El dispositivo **no** es un actor: es un sistema externo con el que el sistema habla, y aparece como tal en el diagrama de contexto (C4 nivel 1). Confundirlos haría que el diagrama dijera que el aparato "usa" el sistema, cuando en realidad obedece comandos.
