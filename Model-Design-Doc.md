Models for Diamond Star Missile will be separated into sections. Engine Segment, Body (Fuel tanks, Seperators ETC), and payload.


Engine Segment.
This segment can have different amount of engines, cones whatever you will just use a Json to commit it.
```json
  "engine_segments": [
    {
      "name": "S-5 First Stage",
      "amount_of_engines": 5,
      "height": 5.0,
      "diameter": 10.1,
      "total_thrust": 34.5
    }
  ]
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
      "separator_type": "horizontal"
    },
    {
      "name": "Separator2",
      "type": "separator",
      "diameter": 2.0,
      "height": 1.5,
      "separator_type": "vertical"
    }
  ]
}
```