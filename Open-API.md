Gravity Mix & Master ofrece una Open API (Open Application Programming Interface) para que cualquiera pueda conectarse remotamente al dispositivo y controlarlo como si estuviese físicamente frente a él.

Esta Open API está basada en el intercambio de mensajes en formato JSON a través de un WebSocket HTTPS.

En adelante, al dispositivo software o hardware que se conecte remotamente a un GMM a través de la Open API lo llamaremos 'Plugin'.

## Formato de los mensajes

Los mensajes representan comandos (peticiones) y resultados (las respuestas a dichas peticiones) que intercambia GMM con uno o varios Plugins a la vez.

Todo mensaje debe incluir, al menos, un campo de tipo texto (de hasta 32 caracteres) llamado _'command'_, independientemente de que la petición enviada sea una solicitud o una respuesta a una solicitud.

## Parámetros de los mensajes

Todos los mensajes pueden incluir parámetros que deben ir estructurados dentro del objeto _'data'_.

Este campo _'data'_ tiene un formato variable, puesto que su contenido y estructura dependerán del tipo de petición o de respuesta que se realice en cada momento.

## Gestión de errores

Hay un tipo especial de comando llamado _'error'_.

Los commandos de tipo _'error'_ contendrán siempre un campo _'code'_ y un campo _'message'_ en el objeto _'data'_.

Estos son los posibles códigos de error:

* **1**: Not auth.
* **2**: Memory error.
* **3**: Bad data parameter.
* **4**: Bad API version.
* **5**: Bad PIN number.
* **6**: Bad security token.
* **7**: Bad message format.
* **8**: Bad command.
* **9**: Unknown connection error.

## Comandos disponibles

### 'init'

Inicia una nueva conexión desde un Plugin hacia el GMM. **NUNCA AL CONTRARIO**.

**Petición** (_Plugin --> GMM_)

```json
{
    "command": "init",
    "data": {
        "api_version": 1,
        "plugin_type": "plugin-vst",
        "plugin_version": 1,
        "system": "windows"
        "pin": 678934,
        "sync_mode": 0
    }
}
```

**Respuesta exitosa** (_GMM --> Plugin_)

```json
{
    "command": "init-success",
    "data": {
        "token": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "device": {
            "api_version": 1,
            "model": "TA-DEV-009-001",
            "name": "Gravity Mix & Master",
            "firmware_version": 5,
            "serial_number": "XXXX-XXXX-XXXX-XXXX-XXXX",
            "mac_address": {
                "eth": "11:22:33:44:55:66",
                "wifi_sta": "11:22:33:44:55:66",
                "wifi_ap": "11:22:33:44:55:66",
                "bt": "11:22:33:44:55:66"
            }
        },
        "config": {
            "ping_interval": 30
        },
        "status": {},
        "pulse": {}
    }
}
```

**Respuesta fallida** (_GMM --> Plugin_)

```json
{
    "command": "error",
    "data": {
        "code": 5,
        "message": "Auth error. Bad PIN number.",
        "extra": {}
    }
}
```

### 'ping'

Este comando sirve para mantener abierto el canal de comunicación. Los Plugins deben enviar comandos de tipo 'Ping' en un intervalo máximo que el GMM indicará como parámetro 'ping_interval' dentro del objeto 'config' de la respuesta 'init-success'.

```json
{
    "command": "ping",
    "data": {
        "token": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    }
}
```

**Respuesta exitosa**
```json
{
    "command": "pong",
    "data": {
        "token": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    }
}
```

**Respuesta fallida**

Si hemos excedido el tiempo del ping, nos devolverá que no estamos autenticados.

```json
{
    "command": "error",
    "data": {
        "code": 1,
        "message": "Not auth",
        "extra": {}
    }
}
```

### 'get-state'

Solicita al GMM o al Plugin que le devuelva un comando 'set-state'.

```json
{
    "command": "get-state",
    "data": {
        "token": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    }
}
```

**Valores opcionales**
* mode: devuelve solo el status del modo indicado. Si no se indica este parámetro, devuelve el modo seleccionado.

### 'set-state'

Envía al GMM o al Plugin el estado actual del dispositivo a nivel de parámetros de audio.

```json
{
    "command": "set-state",
    "data": {
        "operation_mode": 0,
        "active_channel": 0,
        "fast_presets": [
            0,
            0
        ],
        "link_type": 0,
        "bypass": [
            false,
            false
        ],
        "mute": [
            false,
            false
        ],
        "channels": [
            {
                "id": 0,
                "role": "Left",
                "name": "Channel 1",
                "color": 16711680,
                "threshold": 100,
                "threshold_value": 0.0,
                "threshold_bypass": false,
                "threshold_resolution": 3,
                "makeup": 0,
                "makeup_value": 0.0,
                "makeup_bypass": false,
                "makeup_resolution": 3,
                "auto_gr_active": false,
                "auto_gr_value": 0.0,
                "blend": 100,
                "blend_bypass": false,
                "blend_resolution": 3,
                "attack": 0,
                "attack_value": 30,
                "release": 2,
                "release_value": 1800.0,
                "ratio": 0,
                "ratio_value": "1:1.5",
                "expander_active": false,
                "expander_ratio": 0,
                "expander_ratio_value": "1.5:1",
                "knee": 2,
                "filters_bypass": false,
                "sc_ext": false,
                "hpf_active": true,
                "hpf_f": 10,
                "hpf_f_value": 200.0,
                "lpf_active": false,
                "lpf_f": 125,
                "lpf_f_value": 20000.0,
                "notch_active": false,
                "notch_f": 127,
                "notch_f_value": 0.0,
                "notch_f_left_value": 1000.0,
                "notch_f_right_value": 20000.0,
                "notch_g": 255,
                "notch_g_value": -45.0,
                "notch_q": 90,
                "notch_q_value": 0.22,
                "vu_mapping": 2,
                "vu_mode": 0,
                "vu_seconds": 2
            }
        ]
    }
}
```

**Valores posibles**
* operation_mode: 0 = stereo | 1 = dual | 2 = ms | 3 = serial | 4 = parallel
* link_type: 0 = absolute | 1 = relative | 2 = elastic
* active_channel: 0 = left/mid/s1 | 1 = right/side/s2


### 'set-channel'

Envía al GMM o al Plugin el estado actual de un canal de audio para el _operation_mode + active_channel + fast_preset_ indicado.

```json
{
    "command": "set-channel",
    "data": {
        "operation_mode": 0,
        "channel": 0,
        "fast_preset": 0,
        "channel": [
            {
                "id": 0,
                "role": "Left",
                "name": "Channel 1",
                "color": 16711680,
                "threshold": 100,
                "threshold_value": 0.0,
                "threshold_bypass": false,
                "threshold_resolution": 3,
                "makeup": 0,
                "makeup_value": 0.0,
                "makeup_bypass": false,
                "makeup_resolution": 3,
                "auto_gr_active": false,
                "auto_gr_value": 0.0,
                "blend": 100,
                "blend_bypass": false,
                "blend_resolution": 3,
                "attack": 0,
                "attack_value": 30,
                "release": 2,
                "release_value": 1800.0,
                "ratio": 0,
                "ratio_value": "1:1.5",
                "expander_active": false,
                "expander_ratio": 0,
                "expander_ratio_value": "1.5:1",
                "knee": 2,
                "filters_bypass": false,
                "sc_ext": false,
                "hpf_active": true,
                "hpf_f": 10,
                "hpf_f_value": 200.0,
                "lpf_active": false,
                "lpf_f": 125,
                "lpf_f_value": 20000.0,
                "notch_active": false,
                "notch_f": 127,
                "notch_f_value": 0.0,
                "notch_f_left_value": 1000.0,
                "notch_f_right_value": 20000.0,
                "notch_g": 255,
                "notch_g_value": -45.0,
                "notch_q": 90,
                "notch_q_value": 0.22,
                "vu_mapping": 2,
                "vu_mode": 0,
                "vu_seconds": 2
            }
        ]
    }
}
```

**Valores posibles**
* operation_mode: 0 = Stereo | 1 = Dual Mono | 2 = Mid/Side | 3 = Serial Mono | 4 = Parallel Mono
* channel: 0 = Left/Mid/S1 | 1 = Right/Side/S2
* fast_preset: 0 = None | 1 = A | 2 = B | 3 = C


### 'get-fullstate'

Solicita al GMM o al Plugin que le devuelva un comando 'set-fullstate'.

```json
{
    "command": "get-fullstate",
    "data": {
        "token": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    }
}
```

### 'set-fullstate'

Envía al GMM o al Plugin el estado **COMPLETO** actual del dispositivo a nivel de parámetros de audio. No envía datos del dispositivo (get-device) ni de su configuración (get-config).

```json
{
    "command": "set-fullstate",
    "data": {
        "operation_mode": 0,
        "link_type": 0,
        "active_channel": 0,
        "fast_presets": [
            [0, 0],
            [0, 0],
            [0, 0],
            [0, 0],
            [0, 0]
        ],
        "bypass": [
            false,
            false
        ],
        "mute": [
            false,
            false
        ],
        "channels": [
            [ // Stereo
                [
                    {None State},
                    {A State},
                    {B State},
                    {C State}
                ]
            ], 
            [ // Dual
                [
                    {None State},
                    {A State},
                    {B State},
                    {C State}
                ],
                [
                    {None State},
                    {A State},
                    {B State},
                    {C State}
                ]
            ],
            [ms],
            [serial],
            [parallel]
        ],
        "vu": [
            [
                {"value": 100, "peak": false },
                {"value": 90, "peak": true }
            ],
            [
                {"value": 100, "peak": false },
                {"value": 90, "peak": true }
            ],
            [
                {"value": 100, "peak": false },
                {"value": 90, "peak": true }
            ],
            [
                {"value": 100, "peak": false },
                {"value": 90, "peak": true }
            ],
            [
                {"value": 100, "peak": false },
                {"value": 90, "peak": true }
            ]           
        ]
    }
}
```