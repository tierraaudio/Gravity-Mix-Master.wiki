Gravity Mix & Master ofrece una Open API (Open Application Programming Interface) para que cualquiera pueda conectarse remotamente al dispositivo y controlarlo como si estuviese físicamente frente a él.

Esta Open API está basada en el intercambio de mensajes en formato JSON que pueden ser transportados a través de redes cableadas (Ethernet y USB) e inalámbricas (WiFi y Bluetooth).

Al dispositivo software o hardware que se conecta remotamente a un GMM a través de la Open API lo llamamos 'Plugin'.

## Formato de los mensajes

Los mensajes representan comandos (peticiones) y resultados (las respuestas a dichas peticiones) que intercambia GMM con uno o varios Plugins a la vez.

Todo mensaje debe incluir, al menos, un campo de tipo texto (hasta 32 caracteres) llamado 'command' o 'result', en función de si es una petición (un comando), o una respuesta (el resultado de haber llamado a un comando).

## Parámetros de los mensajes

Todos los mensajes, tanto _'command'_ como _'result'_, pueden incluir parámetros o contenido que debe ir estructurado dentro del objeto _'data'_.

Este campo tiene un formato totalmente abierto, pues su contenido y estructura dependerán del tipo de petición o de respuesta que se realice en cada momento.

## Gestión de errores

Hay un tipo especial de resultado llamado 'error'.

## Comandos disponibles

### Comando 'init'

Inicia una nueva conexión desde un plugin hacia el GMM.

**Petición** (_Plugin --> GMM_)

```json
{
    "command": "init",
    "data": {
        "procotol": 1,
        "device_type": "plugin-vst"
    }
}
```

**Respuesta** (_GMM --> Plugin_)

```json
{
    "result": "init",
    "data": {
        "procotol": 1,
        "device": "gmm",
        "sn": "11:22:33:44:55:66"
    }
}
```

### Comando 'set-state'

_GMM --> Plugin_

```json
{
  "command": "set-state",
  "data": {
    "config": {
      "protocol": 1,
      "device_name": "Gravity Mix & Master"
    },
    "state": {
      "mode": 0,
      "link_type": 0,
      "channel": 0,
      "channels": [
        {
          "id": 0,
          "role": "Left",
          "name": "Channel 1",
          "color": "FF0000",
          "fast_preset": 0,
          "threshold": 100,
          "makeup": 0,
          "blend": 100,
          "attack": 0,
          "release": 5,
          "ratio": 3,
          "expander": 0,
          "expander_ratio": 0,
          "knee": 2,
          "filters_muted": 0,
          "sc_ext": 0,
          "lpf": 0,
          "lpf_f": 0,
          "notch": 0,
          "notch_f": 127,
          "notch_g": 255,
          "notch_q": 60,
          "vu": 0
        }
      ],
      "bypass": [ false, false],
      "mute": [false, false],
      "vu_mapping": 2,
      "vu_mode": 0,
      "vu_seconds": 2,
      "vu_state": [
        [
          0,
          0
        ],
        [
          0,
          0
        ],
        [
          0,
          0
        ],
        [
          0,
          0
        ],
        [
          0,
          0
        ]
      ]
    }
  }
}
```

**Valores posibles**
* mode: 0 = stereo | 1 = dual | 2 = ms | 3 = serial | 4 = parallel
* link_type: 0 = absolute | 1 = relative | 2 = elastic
* channel: 0 = left/mid/s1 | 1 = right/side/s2
