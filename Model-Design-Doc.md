Models for Diamond Star Missile will be separated into sections. Engine Segment, Body (Fuel tanks, Seperators ETC), and payload.


Engine Segment.
This segment can have different amount of engines, cones whatever you will just use a Json to commit it.
```json
{
{
  "engine_segments": [
    {
      "name": "S-5 First Stage",
      "amount_of_engines": 5,
      "height": 5.0,
      "diameter": 10.1,
      "mass": 200000,
      "total_thrust": 34.5,
      "engine_type": "liquid"
    },
    {
      "name": "A-2 Aerospike",
      "amount_of_engines": 3,
      "height": 4.5,
      "diameter": 8.2,
      "mass": 200000,
      "total_thrust": 29.0,
      "engine_type": "aerospike"
    },
    {
      "name": "X-100 Xenon Drive",
      "amount_of_engines": 1,
      "height": 3.0,
      "diameter": 2.0,
      "mass": 200000,
      "total_thrust": 5.0,
      "engine_type": "xenon"
    },
    {
      "name": "N-1 Nuclear Drive",
      "amount_of_engines": 2,
      "height": 6.0,
      "diameter": 4.0,
      "mass": 200000,
      "total_thrust": 50.0,
      "engine_type": "nuclear"
    },
    {
      "name": "C-3 Cold Gas Thruster",
      "amount_of_engines": 4,
      "height": 2.5,
      "diameter": 1.5,
      "mass": 200000,
      "total_thrust": 2.5,
      "engine_type": "cold gas"
    }
  ]
}

```
Body.
```json
{
  "body_segments": [
    {
      "name": "FuelTank1",
      "type": "fuel_tank",
      "diameter": 2.0,
      "height": 5.0,
      "mass": 200000,
      "volume": 500.0,
      "fuel_type": {
        "oxidizer": true,
        "fuel": false
      }
    },
    {
      "name": "FuelTank2",
      "type": "fuel_tank",
      "diameter": 2.5,
      "height": 6.0,
      "mass": 200000,
      "volume": 600.0,
      "fuel_type": {
        "oxidizer": false,
        "fuel": true
      }
    },
    {
      "name": "Separator1",
      "type": "separator",
      "diameter": 2.0,
      "height": 1.5,
      "mass": 200000,
      "separator_type": "horizontal"
    },
    {
      "name": "Separator2",
      "type": "separator",
      "diameter": 2.0,
      "height": 1.5,
      "mass": 200000,
      "separator_type": "vertical"
    }
  ]
}

```