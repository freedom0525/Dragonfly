# Dragonfly API Documentation

## Overview

Dragonfly is a plugin for Climate Data Generation that enables modeling of large-scale climate phenomena such as urban heat island effects. It integrates with the Urban Weather Generator (UWG) to morph rural weather data to reflect urban microclimate conditions.

## Architecture

The Dragonfly ecosystem consists of two main components:

1. **Dragonfly Core** - Grasshopper components for urban climate modeling
2. **Urban Weather Generator (UWG)** - Python library for weather morphing calculations

---

## Urban Weather Generator (UWG) Library

### Core Classes

#### uwg

The main UWG class for morphing rural EPW files to urban conditions.

```python
from uwg import uwg

# Initialize UWG object
uwg_obj = uwg(
    epwFileName="rural_weather.epw",        # Rural EPW file name
    uwgParamFileName=None,                  # Optional UWG parameter file
    epwDir="/path/to/epw/",                # EPW file directory
    uwgParamDir=None,                      # UWG parameter directory
    destinationDir="/output/path/",        # Output directory
    destinationFileName="urban_weather.epw" # Output file name
)

# Run the simulation
uwg_obj.run()
```

**Key Methods:**
- `run()` - Execute the complete UWG simulation
- `simulate()` - Run the core simulation loop
- `read_epw()` - Read and parse EPW weather data
- `write_epw()` - Write morphed EPW file
- `set_input()` - Configure simulation parameters

**Key Properties:**
- `newClimateFile` - Path to generated urban EPW file
- `epwFileName` - Input EPW file name
- `destinationDir` - Output directory path

#### Weather

Handles EPW weather file reading and data extraction.

```python
from uwg import Weather

# Read weather data for specific period
weather = Weather(
    climate_file="weather.epw",
    HI=0,    # Start hour index
    HF=8759  # End hour index (full year)
)

# Access weather data
print(f"Location: {weather.location}")
print(f"Temperature range: {min(weather.staTemp)-273.15}°C to {max(weather.staTemp)-273.15}°C")
```

**Properties:**
- `location` - Weather station location name
- `staTemp` - Air temperature [K] (list)
- `staTdp` - Dewpoint temperature [°C] (list)
- `staRhum` - Relative humidity [%] (list)
- `staPres` - Air pressure [Pa] (list)
- `staInfra` - Horizontal infrared radiation [W/m²] (list)
- `staHor` - Horizontal radiation [W/m²] (list)
- `staDir` - Direct normal radiation [W/m²] (list)
- `staDif` - Diffuse horizontal radiation [W/m²] (list)
- `staUdir` - Wind direction [°] (list)
- `staUmod` - Wind speed [m/s] (list)
- `staRobs` - Precipitation [mm/h] (list)
- `staHum` - Specific humidity [kg/kg] (list)

#### Material

Defines thermal properties of building materials.

```python
from uwg import Material

# Create concrete material
concrete = Material(
    thermalCond=1.4,    # Thermal conductivity [W/m·K]
    volHeat=2.0e6,      # Volumetric heat capacity [J/m³·K]
    name="concrete"
)

# Create insulation material
insulation = Material(
    thermalCond=0.04,
    volHeat=1.0e5,
    name="insulation"
)
```

**Properties:**
- `thermalCond` - Thermal conductivity [W/m·K]
- `volHeat` - Volumetric heat capacity [J/m³·K]
- `_name` - Material name (internal use)

#### Element

Represents building envelope elements (walls, roofs, floors).

```python
from uwg import Element, Material

# Define materials
concrete = Material(1.4, 2.0e6, "concrete")
insulation = Material(0.04, 1.0e5, "insulation")

# Create wall element
wall = Element(
    alb=0.3,                           # Albedo
    emis=0.9,                          # Emissivity
    thicknessLst=[0.15, 0.1],         # Layer thicknesses [m]
    materialLst=[concrete, insulation], # Materials
    vegCoverage=0.0,                   # Vegetation coverage [0-1]
    T_init=293.15,                     # Initial temperature [K]
    horizontal=0,                      # 0=vertical, 1=horizontal
    name="exterior_wall"
)
```

**Key Properties:**
- `albedo` - Outer surface albedo [0-1]
- `emissivity` - Outer surface emissivity [0-1]
- `layerThickness` - Layer thicknesses [m] (list)
- `layerThermalCond` - Layer thermal conductivities [W/m·K] (list)
- `layerVolHeat` - Layer volumetric heat capacities [J/m³·K] (list)
- `vegCoverage` - Surface vegetation coverage [0-1]
- `layerTemp` - Layer temperatures [K] (list)
- `horizontal` - Surface orientation (0=vertical, 1=horizontal)

**Key Methods:**
- `SurfFlux()` - Calculate surface heat flux
- `Conduction()` - Solve heat conduction through layers

#### Building

Defines building energy characteristics and HVAC systems.

```python
from uwg import Building

# Create building type
building = Building(
    floorHeight=3.0,              # Floor height [m]
    intHeatNight=2.0,            # Nighttime internal gains [W/m²]
    intHeatDay=8.0,              # Daytime internal gains [W/m²]
    intHeatFRad=0.3,             # Radiant fraction of gains
    intHeatFLat=0.3,             # Latent fraction of gains
    infil=0.5,                   # Infiltration [ACH]
    vent=0.0,                    # Ventilation [ACH]
    glazingRatio=0.4,            # Window-to-wall ratio
    uValue=2.5,                  # Window U-value [W/m²·K]
    shgc=0.6,                    # Solar heat gain coefficient
    condType='AIR',              # Cooling system type
    cop=3.0,                     # Coefficient of performance
    coolSetpointDay=297.15,      # Cooling setpoint day [K]
    coolSetpointNight=297.15,    # Cooling setpoint night [K]
    heatSetpointDay=291.15,      # Heating setpoint day [K]
    heatSetpointNight=291.15,    # Heating setpoint night [K]
    coolCap=100.0,               # Cooling capacity [W/m²]
    heatEff=0.9,                 # Heating efficiency
    initialTemp=293.15           # Initial temperature [K]
)
```

**Key Properties:**
- `floorHeight` - Floor height [m]
- `intHeatNight/Day` - Internal heat gains [W/m²]
- `intHeatFRad/FLat` - Radiant/latent fractions
- `infil`, `vent` - Infiltration/ventilation [ACH]
- `glazingRatio` - Window-to-wall ratio [0-1]
- `uValue` - Window U-value [W/m²·K]
- `shgc` - Solar heat gain coefficient [0-1]
- `coolSetpointDay/Night` - Cooling setpoints [K]
- `heatSetpointDay/Night` - Heating setpoints [K]
- `coolCap` - Cooling capacity [W/m²]
- `heatEff` - Heating system efficiency [0-1]

**Key Methods:**
- `BEMCalc()` - Calculate building energy model

#### UCMDef (Urban Canopy Model)

Defines urban geometry and surface properties.

```python
from uwg import UCMDef

ucm = UCMDef(
    bldHeight=20.0,          # Average building height [m]
    bldDensity=0.4,          # Building density [0-1]
    verToHor=1.5,            # Vertical to horizontal urban area ratio
    treeCoverage=0.1,        # Tree coverage [0-1]
    sensAnthrop=20.0,        # Sensible anthropogenic heat [W/m²]
    latAnthrop=2.0,          # Latent anthropogenic heat [W/m²]
    T_init=293.15,           # Initial temperature [K]
    initialTemp=293.15,      # Initial temperature [K]
    charLength=1000.0,       # Characteristic length [m]
    albRoad=0.15,            # Road albedo
    dRoad=0.5,               # Road thickness [m]
    kRoad=1.0,               # Road conductivity [W/m·K]
    cRoad=1.6e6,             # Road heat capacity [J/m³·K]
    sensHeat=0.3,            # Sensible heat fraction from road
    latHeat=0.1,             # Latent heat fraction from road
    albWall=0.25,            # Wall albedo
    wallGrid=[],             # Wall grid (list)
    roadGrid=[],             # Road grid (list)
    rural=None               # Rural reference (RSMDef object)
)
```

### Utility Functions

#### psychrometrics

Psychrometric calculation functions.

```python
from uwg.psychrometrics import saturation_pressure, moist_air_density, HumFromRHumTemp

# Calculate saturation pressure
psat = saturation_pressure(25.0)  # Temperature in °C

# Calculate moist air density
density = moist_air_density(
    P=101325,    # Pressure [Pa]
    Tdb=25.0,    # Dry bulb temperature [°C]
    H=0.012      # Humidity ratio [kg/kg]
)

# Calculate humidity from relative humidity and temperature
humidity = HumFromRHumTemp(
    RH=60.0,     # Relative humidity [%]
    T=25.0,      # Temperature [°C]
    P=101325     # Pressure [Pa]
)
```

#### readDOE

Read DOE reference building data.

```python
from uwg import readDOE

# Load DOE reference building database
doe_data = readDOE(serialize_output=True)
```

---

## Dragonfly Grasshopper Components

### Main Components

#### DF Dragonfly

Core component that initializes the Dragonfly library.

**Inputs:**
- `default_folder_` - Optional default folder path

**Outputs:**
- `report` - Status and initialization messages

**Usage:**
1. Place component on canvas
2. Optionally set default folder
3. Component must run before using other Dragonfly components

#### DF Run Urban Weather Generator

Main component for running UWG simulations.

**Inputs:**
- `_epw_file` - Rural EPW file path
- `_city` - Dragonfly City object
- `epw_site_par_` - Optional EPW site parameters
- `bnd_layer_par_` - Optional boundary layer parameters
- `_analysis_period_` - Optional analysis period
- `_sim_timestep_` - Simulation timestep [seconds] (default: 300)
- `_folder_` - Optional output folder
- `_name_` - Optional output file name
- `_write` - Generate UWG object
- `run_` - Execute simulation

**Outputs:**
- `readMe!` - Status messages
- `urban_epw` - Path to morphed EPW file
- `uwg_object` - Python UWG object

**Example Workflow:**
1. Connect rural EPW file path
2. Connect Dragonfly City object
3. Set simulation parameters
4. Set `_write` to True to generate UWG object
5. Set `run_` to True to execute simulation

#### DF City

Creates city objects from building typologies and terrain.

**Inputs:**
- `_typologies` - Building typology objects
- `_terrain` - Terrain surface geometry
- `trees_` - Tree coverage (geometry or fraction)
- `grass_` - Grass coverage (geometry or fraction)
- `_climate_zone` - ASHRAE climate zone (e.g., "5A")
- `_traffic_par` - Traffic parameters
- `vegetation_par_` - Optional vegetation parameters
- `pavement_par_` - Optional pavement parameters
- `_run` - Execute component

**Outputs:**
- `read_me` - Status messages
- `city` - Dragonfly City object
- `tree_proj` - Projected tree geometry
- `grass_proj` - Projected grass geometry
- `terrain_proj` - Projected terrain geometry

#### DF Building Typology

Creates building typology objects.

**Inputs:**
- `_geo` - Building geometry (closed breps)
- `_program` - Building program type
- `_age` - Building age category
- `_flr_to_flr_` - Floor-to-floor height
- `_fract_canyon_` - Canyon heat rejection fraction
- `_run` - Execute component

**Outputs:**
- `read_me` - Status messages
- `typology` - Building typology object
- `footprints` - Building footprints
- `floors` - Floor geometry
- `facades` - Facade geometry

**Available Programs:**
- FullServiceRestaurant
- Hospital
- LargeHotel
- LargeOffice
- MediumOffice
- MidRiseApartment
- OutPatient
- PrimarySchool
- QuickServiceRestaurant
- SecondarySchool
- SmallHotel
- SmallOffice
- StandAloneRetail
- StripMall
- SuperMarket
- Warehouse

**Age Categories:**
- Pre-1980's
- 1980's-Present
- New Construction

### Parameter Components

#### DF Traffic Parameters

Defines traffic-related anthropogenic heat parameters.

**Inputs:**
- Various traffic intensity parameters

**Outputs:**
- `traffic_par` - Traffic parameter object

#### DF Vegetation Parameters

Defines vegetation characteristics.

**Inputs:**
- Vegetation albedo, latent fractions, activity periods

**Outputs:**
- `vegetation_par` - Vegetation parameter object

#### DF Pavement Parameters

Defines pavement thermal properties.

**Inputs:**
- Pavement material properties

**Outputs:**
- `pavement_par` - Pavement parameter object

#### DF Boundary Layer Parameters

Defines atmospheric boundary layer parameters.

**Inputs:**
- Boundary layer height and characteristics

**Outputs:**
- `bnd_layer_par` - Boundary layer parameter object

#### DF Reference EPW Parameters

Defines rural reference site parameters.

**Inputs:**
- Reference site characteristics

**Outputs:**
- `epw_site_par` - EPW site parameter object

---

## Complete Workflow Example

### 1. Basic UWG Python Workflow

```python
from uwg import uwg, Material, Element, Building

# Initialize UWG
uwg_model = uwg(
    epwFileName="rural_site.epw",
    epwDir="/weather/data/",
    destinationDir="/output/urban/",
    destinationFileName="urban_site.epw"
)

# Configure urban parameters
uwg_model.bldHeight = 20.0      # Average building height [m]
uwg_model.bldDensity = 0.4      # Building density
uwg_model.verToHor = 1.5        # Vertical to horizontal ratio
uwg_model.charLength = 1000.0   # Characteristic length [m]
uwg_model.treeCoverage = 0.15   # Tree coverage fraction

# Set anthropogenic heat
uwg_model.sensAnthrop = 20.0    # Sensible heat [W/m²]
uwg_model.latAnthrop = 2.0      # Latent heat [W/m²]

# Run simulation
uwg_model.run()

print(f"Urban EPW generated: {uwg_model.newClimateFile}")
```

### 2. Grasshopper Workflow

1. **Initialize Dragonfly**
   - Place "DF Dragonfly" component
   - Run to initialize library

2. **Define Building Typologies**
   - Create building geometry (closed breps)
   - Use "DF Building Typology" component
   - Set program type (e.g., "LargeOffice")
   - Set age category (e.g., "1980's-Present")
   - Set floor-to-floor height

3. **Create Parameters**
   - Use "DF Traffic Parameters" for anthropogenic heat
   - Optionally use vegetation, pavement, boundary layer parameters

4. **Define City**
   - Create terrain surface geometry
   - Use "DF City" component
   - Connect typologies, terrain, and parameters
   - Set climate zone

5. **Run UWG Simulation**
   - Connect rural EPW file path
   - Use "DF Run Urban Weather Generator"
   - Connect city object and parameters
   - Set simulation settings
   - Run simulation

### 3. Advanced Material Definition

```python
from uwg import Material, Element

# Define custom materials
brick = Material(
    thermalCond=0.72,
    volHeat=1.92e6,
    name="brick"
)

air_gap = Material(
    thermalCond=0.17,
    volHeat=1.2e3,
    name="air_gap"
)

gypsum = Material(
    thermalCond=0.16,
    volHeat=0.84e6,
    name="gypsum"
)

# Create multi-layer wall
wall = Element(
    alb=0.25,                                    # Brick albedo
    emis=0.9,                                    # Emissivity
    thicknessLst=[0.10, 0.05, 0.013],          # Layer thicknesses
    materialLst=[brick, air_gap, gypsum],       # Materials outside to inside
    vegCoverage=0.0,                            # No vegetation
    T_init=293.15,                              # Initial temperature
    horizontal=0,                               # Vertical surface
    name="brick_wall"
)
```

---

## Best Practices

### Performance Optimization

1. **Simulation Timestep**
   - Use 300-600 second timesteps for good accuracy
   - Smaller timesteps increase computation time
   - Very large timesteps may cause instability

2. **Geometry Simplification**
   - Use simplified building geometry
   - Avoid excessive detail in terrain surfaces
   - Group similar buildings into typologies

3. **Parameter Selection**
   - Use validated building programs when possible
   - Calibrate anthropogenic heat to local conditions
   - Consider seasonal vegetation patterns

### Common Issues and Solutions

1. **Convergence Problems**
   - Reduce simulation timestep
   - Check material property ranges
   - Ensure reasonable building densities

2. **File Path Issues**
   - Use absolute paths when possible
   - Avoid spaces in file paths
   - Ensure proper file permissions

3. **Memory Usage**
   - Limit simulation period for large models
   - Use appropriate material discretization
   - Monitor system resources during long simulations

### Validation Guidelines

1. **Compare Results**
   - Validate against measured urban data when available
   - Compare with other urban climate models
   - Check energy balance closure

2. **Sensitivity Analysis**
   - Test parameter variations
   - Identify most influential inputs
   - Document assumptions and limitations

---

## References

1. Bueno, B., Norford, L., Hidalgo, J., & Pigeon, G. (2013). The urban weather generator. Journal of Building Performance Simulation, 6(4), 269-281.

2. MIT Urban Microclimate Group: http://urbanmicroclimate.scripts.mit.edu/

3. Dragonfly GitHub Repository: https://github.com/chriswmackey/Dragonfly

4. Urban Weather Generator: https://github.com/ladybug-tools/urbanWeatherGen