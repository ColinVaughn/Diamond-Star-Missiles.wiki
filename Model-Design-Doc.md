# Diamond Star Missile Model Structure

The **Diamond Star Missile** is divided into several key segments, each of which is modeled and configured through JSON files. These segments include the **Engine Section**, **Body Section**, and **Payload Section**. Each section has its own unique characteristics and parameters.

## Engine Section

The **Engine Section** contains different types of engines, each with varying specifications. These engines define the primary propulsion of the missile. JSON files for the engine section allow flexibility in defining the number, size, type, and thrust capacity of engines.

### Example Engine Section JSON
```json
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

### Key Parameters:
- **name**: The identifier for the engine or stage.
- **amount_of_engines**: Number of engines in the segment.
- **height/diameter**: Physical dimensions of the engine segment.
- **mass**: Weight of the engine (in kilograms).
- **total_thrust**: Thrust generated (in MN or equivalent unit).
- **engine_type**: Type of propulsion used (liquid, aerospike, xenon, nuclear, cold gas, etc.).

## Body Section

The **Body Section** includes components such as **Fuel Tanks**, **Separators**, **Fairings**, and **Adaptors**. These elements define the structure, fuel storage, and separation mechanisms of the missile.

### Example Body Section JSON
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
    },
    {
      "name": "Fairing1",
      "type": "fairing",
      "diameter": 2.0,
      "height": 3.0,
      "mass": 50000,
      "fairing_type": "standard"
    },
    {
      "name": "Adaptor1",
      "type": "adaptor",
      "bottom_diameter": 2.0,
      "top_diameter": 6.0,
      "height": 2.0,
      "mass": 100000
    }
  ]
}
```

### Key Parameters:
- **name**: Identifier for the body segment (fuel tank, separator, etc.).
- **type**: Type of the segment (fuel_tank, separator, fairing, adaptor).
- **diameter/height**: Dimensions of the segment.
- **mass**: Weight of the body segment.
- **volume** (for fuel tanks): Fuel capacity.
- **fuel_type** (for fuel tanks): Specifies whether it carries oxidizer, fuel, or both.
- **separator_type** (for separators): Defines the separation type (horizontal or vertical).
- **fairing_type** (for fairings): Specifies the fairing design.
- **bottom_diameter/top_diameter** (for adaptors): Diameter measurements to connect different stages.

---