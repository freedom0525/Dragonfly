# Dragonfly Quick Reference Guide

## Essential Component Workflow

```
1. DF Dragonfly (Initialize)
2. DF Building Typology (Create building types)
3. DF Traffic Parameters (Define traffic heat)
4. DF City (Combine into urban model)
5. DF Run Urban Weather Generator (Execute simulation)
```

## Component Inputs Quick Lookup

### DF Building Typology
```
Required:
├── _geo: Building geometry (closed breps)
├── _program: Building type (see programs below)
├── _age: Building age (Pre-1980's | 1980's-Present | New Construction)
└── _run: True

Optional:
├── _flr_to_flr_: Floor height (default varies by program)
└── _fract_canyon_: Heat rejection to canyon (0-1, default: 0.5)
```

### DF City
```
Required:
├── _typologies: Building typology objects
├── _terrain: Terrain surface (not closed solid)
├── _climate_zone: ASHRAE zone (e.g., "5A")
├── _traffic_par: Traffic parameter object
└── _run: True

Optional:
├── trees_: Tree coverage (geometry or 0-1 fraction)
├── grass_: Grass coverage (geometry or 0-1 fraction)
├── vegetation_par_: Vegetation parameters
└── pavement_par_: Pavement parameters
```

### DF Run Urban Weather Generator
```
Required:
├── _epw_file: Rural EPW file path
├── _city: City object
├── _write: True (to generate UWG object)
└── run_: True (to execute simulation)

Optional:
├── epw_site_par_: EPW site parameters
├── bnd_layer_par_: Boundary layer parameters
├── _analysis_period_: Analysis period (default: full year)
├── _sim_timestep_: Timestep in seconds (default: 300)
├── _folder_: Output directory
└── _name_: Output filename
```

## Building Programs
```
Commercial:
├── FullServiceRestaurant
├── LargeOffice
├── MediumOffice
├── SmallOffice
├── StandAloneRetail
└── StripMall

Residential:
├── MidRiseApartment

Healthcare:
├── Hospital
└── OutPatient

Hospitality:
├── LargeHotel
└── SmallHotel

Education:
├── PrimarySchool
└── SecondarySchool

Other:
├── QuickServiceRestaurant
├── SuperMarket
└── Warehouse
```

## Climate Zones
```
Hot:      1A, 1B, 2A, 2B
Warm:     3A, 3B, 3C
Mixed:    4A, 4B, 4C
Cool:     5A, 5B, 5C
Cold:     6A, 6B
Subarctic: 7A, 7B
Arctic:   8A
```

## Typical Parameter Ranges

### Urban Geometry
```
Building Density:     0.2 - 0.8
Building Height:      5 - 100 m
Vertical to Horizontal: 0.5 - 3.0
Tree Coverage:        0.0 - 0.5
Grass Coverage:       0.0 - 0.4
```

### Material Properties
```
Albedo:
├── Asphalt:      0.05 - 0.15
├── Concrete:     0.20 - 0.40
├── Cool Roof:    0.60 - 0.80
├── Vegetation:   0.15 - 0.30
└── Water:        0.03 - 0.10

Thermal Conductivity (W/m·K):
├── Concrete:     1.0 - 2.0
├── Insulation:   0.02 - 0.05
├── Steel:        45 - 50
├── Wood:         0.1 - 0.2
└── Soil:         0.5 - 2.0
```

### HVAC Parameters
```
Cooling Setpoints:    22 - 26°C (295 - 299K)
Heating Setpoints:    18 - 22°C (291 - 295K)
COP (Cooling):        2.5 - 4.5
Heating Efficiency:   0.8 - 0.95
Infiltration (ACH):   0.1 - 1.0
```

## Common Python Snippets

### Basic UWG Setup
```python
from uwg import uwg

# Create UWG object
uwg_model = uwg(
    epwFileName="rural.epw",
    epwDir="C:/weather/",
    destinationDir="C:/urban/",
    destinationFileName="urban.epw"
)

# Run simulation
uwg_model.run()
```

### Custom Materials
```python
from uwg import Material

# Concrete
concrete = Material(1.4, 2.0e6, "concrete")

# Insulation  
insulation = Material(0.04, 1.0e5, "insulation")

# Cool roof
cool_roof = Material(0.16, 0.9e6, "cool_roof")
```

### Temperature Analysis
```python
# Calculate UHI intensity
rural_temps = weather_rural.staTemp
urban_temps = weather_urban.staTemp
uhi_intensity = [u - r for u, r in zip(urban_temps, rural_temps)]

# Daily maximum UHI
daily_max_uhi = max(uhi_intensity)
```

## Simulation Performance

### Recommended Timesteps
```
Quick Test:    600 - 1800 seconds (10-30 min)
Standard:      300 - 600 seconds (5-10 min)
High Accuracy: 60 - 300 seconds (1-5 min)
Research:      60 - 120 seconds (1-2 min)
```

### Typical Simulation Times
```
1 Day:     1-5 minutes
1 Week:    5-20 minutes
1 Month:   15-60 minutes
1 Year:    30-180 minutes
```

## Error Diagnosis

### Common Error Messages
```
"White space in path": Remove spaces from file paths
"Failed to converge": Reduce timestep, check parameters
"Geometry not closed": Verify building brep validity
"Climate zone error": Use format "5A" not "5a"
"Material property out of range": Check thermal values
```

### Quick Fixes
```
Simulation too slow:
├── Increase timestep to 600s
├── Reduce simulation period
├── Simplify geometry
└── Check for infinite loops

Unrealistic results:
├── Verify climate zone
├── Check building density (0.2-0.8)
├── Validate material properties
└── Compare with literature

Memory issues:
├── Close unused files
├── Reduce simulation period
├── Restart Grasshopper
└── Check system RAM
```

## File Formats and Paths

### Input Files
```
EPW Files:     .epw (EnergyPlus Weather)
UWG Parameters: .uwg (Optional parameter file)
Geometry:      Rhino .3dm or Grasshopper
```

### Output Files
```
Urban EPW:     Original_name_URBAN.epw
Log Files:     Various .log files
Backup:        .uwg parameter files
```

### Path Requirements
```
✓ Absolute paths (C:\folder\file.epw)
✓ Forward slashes (C:/folder/file.epw)
✗ Spaces in paths
✗ Special characters
✗ Very long paths (>260 chars)
```

## Units Summary

### Temperatures
```
Input:  Kelvin (K) for calculations
        Celsius (°C) for user interface
Output: Kelvin (K) in weather files
        Celsius (°C) in reports
```

### Dimensions
```
Length:    meters (m)
Area:      square meters (m²)
Volume:    cubic meters (m³)
Time:      seconds (s)
```

### Energy and Power
```
Power:     Watts (W)
Energy:    Joules (J)
Power/Area: W/m²
Energy/Volume: J/m³
```

### Material Properties
```
Thermal Conductivity:    W/(m·K)
Heat Capacity:          J/(m³·K)
Density:                kg/m³
Specific Heat:          J/(kg·K)
```

## Validation Checklist

### Before Running
```
□ EPW file path is valid
□ Building geometry is closed
□ Climate zone format is correct (e.g., "5A")
□ Building density is reasonable (0.2-0.8)
□ Material properties are within ranges
□ Terrain surface is not closed solid
```

### After Running
```
□ UHI intensity is 1-8°C (typical range)
□ Peak UHI occurs at night
□ Summer UHI > Winter UHI
□ Results match expected patterns
□ No convergence warnings in log
□ Output EPW file was created
```

## Typical UHI Magnitudes
```
Climate Zone | Typical UHI (°C)
-------------|------------------
Hot (1-2)    | 2-6
Warm (3)     | 2-5  
Mixed (4-5)  | 1-4
Cool (6)     | 1-3
Cold (7-8)   | 0.5-2
```

## Memory Requirements
```
Short simulation (1 week):   < 1 GB RAM
Medium simulation (1 month): 1-2 GB RAM
Long simulation (1 year):    2-4 GB RAM
Multiple scenarios:          4-8 GB RAM
```