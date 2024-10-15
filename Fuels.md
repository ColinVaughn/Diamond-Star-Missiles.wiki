We will support Liquid Fuels, Hypergolic, Solid, and Hybrid

```json
"fuels": [
    {
      "name": "Kerosene (RP-1)",
      "type": "Liquid fuel",
      "isp_sea_level": 250,
      "isp_vacuum": 300,
      "oxidizer": "LOX",
      "density": 810,
      "specific_energy": 43.1,
      "toxicity": "Low",
      "storage_requirements": "Stored at ambient temperature, no special cryogenic handling required",
      "burn_rate": "N/A for liquid fuel",
      "pressure_at_storage": "N/A for liquid",
      "mixture_ratio": 2.56,
      "thrust_coefficient": "1.8 to 2.0",
      "cost": "Low",
      "environmental_impact": "Moderate CO2 emissions",
      "material_compatibility": "Requires oxygen-safe materials for oxidizer tanks",
      "properties": {
        "liquid_point": -60,
        "boiling_point": 150,
        "freeze_point": -60,
        "flash_point": 38
      }
    },
    {
      "name": "Liquid Hydrogen (LH2)",
      "type": "Liquid fuel",
      "isp_sea_level": 360,
      "isp_vacuum": 440,
      "oxidizer": "LOX",
      "density": 70,
      "specific_energy": 120,
      "toxicity": "Low",
      "storage_requirements": "Cryogenic, stored at -253°C",
      "burn_rate": "N/A for liquid fuel",
      "pressure_at_storage": "1 atm at boiling point (-252.9°C)",
      "mixture_ratio": 5.5,
      "thrust_coefficient": "1.5 to 1.9",
      "cost": "High",
      "environmental_impact": "Low (H2O as the main byproduct)",
      "material_compatibility": "Requires cryogenic materials, hydrogen embrittlement-resistant alloys",
      "properties": {
        "liquid_point": -253,
        "boiling_point": -252.9,
        "freeze_point": -259,
        "flash_point": "Highly flammable"
      }
    },
    {
      "name": "Monomethyl Hydrazine (MMH)",
      "type": "Hypergolic liquid fuel",
      "isp_sea_level": 260,
      "isp_vacuum": 300,
      "oxidizer": "Nitrogen Tetroxide (N2O4)",
      "density": 880,
      "specific_energy": 35.7,
      "toxicity": "Extremely toxic",
      "storage_requirements": "Pressure vessels required, stored as a liquid",
      "burn_rate": "N/A for liquid fuel",
      "pressure_at_storage": "N/A for liquid",
      "mixture_ratio": 2.4,
      "thrust_coefficient": "1.7 to 1.9",
      "cost": "High",
      "environmental_impact": "High, due to toxicity",
      "material_compatibility": "Requires corrosion-resistant materials",
      "properties": {
        "liquid_point": -52,
        "boiling_point": 87,
        "freeze_point": -52,
        "flash_point": 61
      }
    },
    {
      "name": "Liquid Methane (CH4)",
      "type": "Liquid fuel",
      "isp_sea_level": 300,
      "isp_vacuum": 360,
      "oxidizer": "LOX",
      "density": 422,
      "specific_energy": 55.5,
      "toxicity": "Low",
      "storage_requirements": "Cryogenic storage required",
      "burn_rate": "N/A for liquid fuel",
      "pressure_at_storage": "4.6 atm at -161.5°C",
      "mixture_ratio": 3.5,
      "thrust_coefficient": "1.8 to 2.1",
      "cost": "Moderate",
      "environmental_impact": "Moderate (CO2 emissions)",
      "material_compatibility": "Cryogenic materials required",
      "properties": {
        "liquid_point": -161.5,
        "boiling_point": -161.5,
        "freeze_point": -182.5,
        "flash_point": -188
      }
    },
    {
      "name": "Ammonium Perchlorate Composite Propellant (APCP)",
      "type": "Solid fuel",
      "isp_sea_level": 230,
      "isp_vacuum": 280,
      "oxidizer": "Ammonium Perchlorate",
      "density": 1700,
      "specific_energy": 8.5,
      "toxicity": "Low",
      "storage_requirements": "Stored in solid form, stable",
      "burn_rate": "5-15 mm/s depending on formulation",
      "pressure_at_storage": "N/A for solid",
      "mixture_ratio": 0.85,
      "thrust_coefficient": "1.6 to 1.8",
      "cost": "Low",
      "environmental_impact": "Produces HCl as byproduct",
      "material_compatibility": "Solid fuel, requires chemical resistance to HCl",
      "properties": {
        "liquid_point": "N/A",
        "boiling_point": "Decomposes",
        "freeze_point": "N/A",
        "flash_point": "N/A"
      }
    },
    {
      "name": "Double-Base Propellant (Nitroglycerin/Nitrocellulose)",
      "type": "Solid fuel",
      "isp_sea_level": 180,
      "isp_vacuum": 220,
      "oxidizer": "Self-oxidizing",
      "density": 1600,
      "specific_energy": 6.4,
      "toxicity": "Low",
      "storage_requirements": "Stable solid but highly flammable",
      "burn_rate": "10-25 mm/s",
      "pressure_at_storage": "N/A for solid",
      "mixture_ratio": "N/A (self-oxidizing)",
      "thrust_coefficient": "1.5 to 1.7",
      "cost": "Low",
      "environmental_impact": "Moderate",
      "material_compatibility": "Solid, minimal material compatibility issues",
      "properties": {
        "liquid_point": 13,
        "boiling_point": 50,
        "freeze_point": 13,
        "flash_point": 38
      }
    },
    {
      "name": "Zinc-Sulfur (ZS)",
      "type": "Solid fuel",
      "isp_sea_level": 120,
      "isp_vacuum": 150,
      "oxidizer": "Sulfur (self-contained)",
      "density": 3000,
      "specific_energy": 2.7,
      "toxicity": "Low",
      "storage_requirements": "Stable solid",
      "burn_rate": "50 mm/s",
      "pressure_at_storage": "N/A for solid",
      "mixture_ratio": "N/A (self-oxidizing)",
      "thrust_coefficient": "1.3 to 1.5",
      "cost": "Very low",
      "environmental_impact": "Moderate (sulfur dioxide emissions)",
      "material_compatibility": "Solid, high-temperature resistance required",
      "properties": {
        "liquid_point": 419.5,
        "boiling_point": 907,
        "freeze_point": 419.5,
        "flash_point": "Non-flammable"
      }
    },
    {
      "name": "Hydroxyl-Terminated Polybutadiene (HTPB)",
      "type": "Hybrid fuel",
      "isp_sea_level": 200,
      "isp_vacuum": 250,
      "oxidizer": "Nitrous Oxide (N2O)",
      "density": 920,
      "specific_energy": 26.5,
      "toxicity": "Low",
      "storage_requirements": "Stored as a solid",
      "burn_rate": "Varies based on oxidizer flow",
      "pressure_at_storage": "N/A for solid",
      "mixture_ratio": 6.5,
      "thrust_coefficient": "1.7 to 1.9",
      "cost": "Low",
      "environmental_impact": "Low",
      "material_compatibility": "Solid, compatible with nitrous oxide",
      "properties": {
        "liquid_point": "N/A",
        "boiling_point": "N/A",
        "freeze_point": "N/A",
        "flash_point": 260
      }
    }
  ]
```