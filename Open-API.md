// Plugin --> GMM
{
    command: "init",
    data: {
        procotol: 1,
        device_type: "plugin-vst"
    }
}

// GMM --> Plugin
{
  "command": "current-state",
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