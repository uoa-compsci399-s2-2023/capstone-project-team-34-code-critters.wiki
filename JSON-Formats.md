## Prediction JSON Format
The format consists of a Array of JSON Objects which have a ```String``` ```name``` field followed by a ```pred``` field which consists of a nested Array of predictions which have the format ```[ACCURACY (STRING), LABEL (STRING)]```

```JSON
[
  {
    "name": "__FILENAME_1__",
    "pred": [
      [
        "__PREDICTED_ACCURACY_1__",
        "__PREDICTION_LABEL_1___"
      ],
      [
        "__PREDICTED_ACCURACY_2__",
        "__PREDICTION_LABEL_2___"
      ],
      ...
    ]
  }
]
```
e.g.
```JSON
[
  {
    "name": "Urophora_cardui_wing_dorsal_left.jpg",
    "pred": [
      [
        "0.56861817836761474609",
        "urophora"
      ],
      [
        "0.00000401481065637199",
        "trupanea_vittigera"
      ],
      etc.
    ]
  }
]
```