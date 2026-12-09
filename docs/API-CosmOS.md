# API CosmOS : ce qu'en utilise PrintBar

Relevé sur les machines du réseau (déc. 2026). `/api/version` renvoie `1.2.0` sur toutes : la version d'API ne distingue **pas** les générations de logiciel, il faut tester ce que chaque machine expose.

## Endpoints

| Endpoint | Usage | Remarques |
|---|---|---|
| `GET /api/version` | détection d'une machine CosmOS (scan réseau) | `{"version":"1.2.0","auth":["mtls"]}` |
| `GET /api/printer/stats` | état, fichier, progression, couche, temps, températures | interrogé toutes les 2 s |
| `GET /api/job/` | dernier job : statut, début, fin, durée | « terminé / annulé » pendant 10 min après la fin, temps écoulé |
| `GET /api/machine/device` | modèle, SN, logiciel | **logiciel 2.x seulement** (404 sur 1.5.x) |
| `GET /api/machine/profile` | `serial_number`, `model`, `equipment_properties.manager.firmware.version` | repli pour le logiciel 1.5.x |
| `http://<ip>/mission-control-viewer/` | page ouverte au clic | |

## `/api/printer/stats`

```json
{
  "status": "operational",
  "job": { "filename": "piece.gcode", "total_layers": 210, "layer": 88,
           "progress": 42.0, "eta": 43, "print_time": 30.0 },
  "temperature": { "bed": 21.1, "nozzles": [24.9], "cpu": null, "enclosure": null },
  "heaters": [ { "name": "T0", "actual": 24.89, "target": 0.0 },
               { "name": "Bed", "actual": 21.19, "target": 0.0 },
               { "name": "Chamber", "actual": 24.3, "target": 0.0 } ]
}
```

- `progress` : 0 à 100 (pas 0 à 1) ; `null` au repos sur 1.5.x.
- `print_time` et `eta` : **minutes** (vérifié : `print_time` 68 pour un job de 4362 s). PrintBar le confirme en comparant à `start` du job.
- `job` vaut `null` sur une machine sans historique d'impression.
- `status` : `operational` au repos ; les autres états sont reconnus par mot-clé (`print…`, `paus…`, `cancel…`, `error`/`fail`, `offline`/`disconnect`).
- `heaters` : absent sur 1.5.x (seulement `temperature.bed` / `temperature.nozzles`, sans consignes, donc pas d'état « Chauffe »).
- `Chamber` peut renvoyer une valeur aberrante (-91,8 °C) si la sonde est absente : ignorée hors de -40…400 °C.

## Générations observées

| Machine | Modèle | Logiciel | SN via |
|---|---|---|---|
| 10.0.0.221 | SuperNova | 2.2.0 | `/api/machine/device` (`serial`) |
| 10.0.0.145 | SuperNova | 2.2.0 | `/api/machine/device` |
| 10.0.0.233 | Nova | 1.5.11-rc3 | `/api/machine/profile` (`serial_number`) |
| 10.0.0.166 | SuperNova | 1.5.11-rc3 | `/api/machine/profile` |

Libellé par défaut d'une machine sans nom : `IP · <partie du SN après le dernier tiret>` (ex. `10.0.0.221 · 00033`).
