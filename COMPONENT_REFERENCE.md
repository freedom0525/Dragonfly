# Dragonfly Component Reference Guide

## Core Components

### DF Dragonfly
**Category:** Dragonfly > 0 | Dragonfly  
**Version:** 0.0.03

Initializes the Dragonfly library and sets up the computational environment. This component must be run first before using any other Dragonfly components.

**Inputs:**
- `default_folder_` (Optional) - Default folder path for Dragonfly operations. If empty, defaults to C:\ladybug or C:\Users\%USERNAME%\AppData\Roaming\Ladybug\

**Outputs:**
- `report` - Status messages and initialization information

**Usage Notes:**
- Must be placed and run before any other Dragonfly components
- Cannot contain spaces in the default folder path
- Sets up sticky variables for other components to access

---

### DF Run Urban Weather Generator
**Category:** Dragonfly > 1 | Urban Weather  
**Version:** 0.0.03

Morphs a rural or airport EPW file to reflect urban microclimate conditions using the Urban Weather Generator.

**Inputs:**
- `_epw_file` (Required) - Path to rural/airport EPW file to be morphed
- `_city` (Required) - Dragonfly City object from "DF City" component
- `epw_site_par_` (Optional) - Reference EPW Site Parameters from "DF Reference EPW Site Par"
- `bnd_layer_par_` (Optional) - Boundary Layer Parameters from "DF Boundary Layer Par"
- `_analysis_period_` (Optional) - Analysis period from Ladybug Analysis Period component (default: full year)
- `_sim_timestep_` (Optional) - Simulation timestep in seconds (default: 300)
- `_folder_` (Optional) - Output directory (default: same as input EPW directory)
- `_name_` (Optional) - Output filename (default: original name + "_URBAN.epw")
- `_write` (Required) - Set to True to generate UWG object
- `run_` (Required) - Set to True to execute the simulation

**Outputs:**
- `readMe!` - Status messages and simulation information
- `urban_epw` - Path to the generated urban EPW file
- `uwg_object` - Python UWG object for advanced manipulation

**Example Usage:**
```
EPW File: "C:\Weather\Chicago.epw"
City: [Connect from DF City component]
Timestep: 300
Write: True
Run: True
```

---

### DF City
**Category:** Dragonfly > 1 | Urban Weather  
**Version:** 0.0.03

Generates a Dragonfly City object from building typologies, terrain, and urban parameters.

**Inputs:**
- `_typologies` (Required) - One or more building typologies from "DF Building Typology"
- `_terrain` (Required) - Brep representing terrain surface (should not be closed solid)
- `trees_` (Optional) - Tree coverage as geometry (breps) or fraction (0-1)
- `grass_` (Optional) - Grass coverage as geometry (surfaces) or fraction (0-1)
- `_climate_zone` (Required) - ASHRAE climate zone (e.g., "5A", "4C", "7A")
- `_traffic_par` (Required) - Traffic parameters from "DF Traffic Parameters"
- `vegetation_par_` (Optional) - Vegetation parameters from "DF Vegetation Parameters"
- `pavement_par_` (Optional) - Pavement parameters from "DF Pavement Parameters"
- `_run` (Required) - Set to True to execute component

**Outputs:**
- `read_me` - Status messages
- `city` - Dragonfly City object for UWG simulation
- `tree_proj` - Projected tree geometry (if tree breps provided)
- `grass_proj` - Projected grass geometry (if grass breps provided)
- `terrain_proj` - Projected terrain geometry

**Climate Zone Options:**
- 1A, 1B, 2A, 2B, 3A, 3B, 3C, 4A, 4B, 4C, 5A, 5B, 5C, 6A, 6B, 7A, 7B, 8A

---

### DF Building Typology
**Category:** Dragonfly > 1 | Urban Weather  
**Version:** 0.0.03

Creates building typology objects based on DOE reference building types.

**Inputs:**
- `_geo` (Required) - List of closed breps representing building geometry
- `_program` (Required) - Building program type (see options below)
- `_age` (Required) - Building age category (see options below)
- `_flr_to_flr_` (Optional) - Floor-to-floor height in meters (default varies by program)
- `_fract_canyon_` (Optional) - Fraction of waste heat rejected to canyon (0-1, default: 0.5)
- `_run` (Required) - Set to True to execute component

**Outputs:**
- `read_me` - Status messages
- `typology` - Building typology object for "DF City"
- `footprints` - Building footprints projected to XY plane
- `floors` - Floor geometry representation
- `facades` - Exposed facade area geometry

**Building Programs:**
- `FullServiceRestaurant` - Full-service restaurant
- `Hospital` - Hospital facility
- `LargeHotel` - Large hotel (>75 rooms)
- `LargeOffice` - Large office building (>100,000 ft²)
- `MediumOffice` - Medium office building (25,000-100,000 ft²)
- `MidRiseApartment` - Mid-rise apartment building (4+ floors)
- `OutPatient` - Outpatient healthcare facility
- `PrimarySchool` - Primary/elementary school
- `QuickServiceRestaurant` - Quick-service restaurant
- `SecondarySchool` - Secondary/high school
- `SmallHotel` - Small hotel (<75 rooms)
- `SmallOffice` - Small office building (<25,000 ft²)
- `StandAloneRetail` - Standalone retail store
- `StripMall` - Strip mall/shopping center
- `SuperMarket` - Supermarket/grocery store
- `Warehouse` - Warehouse/storage facility

**Age Categories:**
- `Pre-1980's` - Buildings constructed before 1980
- `1980's-Present` - Buildings constructed 1980-2004
- `New Construction` - Buildings constructed after 2004

---

## Parameter Components

### DF Traffic Parameters
**Category:** Dragonfly > 2 | Parameters  
**Version:** 0.0.03

Defines anthropogenic heat parameters from traffic for different urban districts.

**Inputs:**
- `_district_type` (Required) - Type of urban district
- `_traffic_density_` (Optional) - Traffic density modifier
- `_rush_hour_` (Optional) - Rush hour intensity multiplier

**Outputs:**
- `traffic_par` - Traffic parameter object for "DF City"

**District Types:**
- Commercial
- Residential
- Industrial
- Mixed Use

---

### DF Vegetation Parameters
**Category:** Dragonfly > 2 | Parameters  
**Version:** 0.0.03

Defines vegetation characteristics including albedo and latent heat fractions.

**Inputs:**
- `_vegetation_albedo_` (Optional) - Vegetation albedo (0-1, default: 0.25)
- `_tree_latent_fraction_` (Optional) - Tree latent heat fraction (0-1, default: 0.7)
- `_grass_latent_fraction_` (Optional) - Grass latent heat fraction (0-1, default: 0.6)
- `_vegetation_start_month_` (Optional) - Month when vegetation becomes active (1-12)
- `_vegetation_end_month_` (Optional) - Month when vegetation becomes dormant (1-12)

**Outputs:**
- `vegetation_par` - Vegetation parameter object for "DF City"

---

### DF Pavement Parameters
**Category:** Dragonfly > 2 | Parameters  
**Version:** 0.0.03

Defines thermal properties of pavement materials.

**Inputs:**
- `_pavement_albedo_` (Optional) - Pavement albedo (0-1, default: 0.15 for asphalt)
- `_pavement_thickness_` (Optional) - Pavement thickness in meters (default: 0.5)
- `_pavement_conductivity_` (Optional) - Thermal conductivity [W/m·K] (default: 1.0)
- `_pavement_heat_capacity_` (Optional) - Volumetric heat capacity [J/m³·K] (default: 1.6e6)

**Outputs:**
- `pavement_par` - Pavement parameter object for "DF City"

---

### DF Boundary Layer Parameters
**Category:** Dragonfly > 2 | Parameters  
**Version:** 0.0.03

Defines atmospheric boundary layer characteristics.

**Inputs:**
- `_day_boundary_layer_height_` (Optional) - Daytime boundary layer height [m] (default: 1000)
- `_night_boundary_layer_height_` (Optional) - Nighttime boundary layer height [m] (default: 80)
- `_inversion_height_` (Optional) - Temperature inversion height [m] (default: 150)
- `_circulation_coefficient_` (Optional) - Circulation coefficient (default: 1.2)

**Outputs:**
- `bnd_layer_par` - Boundary layer parameter object for "DF Run UWG"

---

### DF Reference EPW Parameters
**Category:** Dragonfly > 2 | Parameters  
**Version:** 0.0.03

Defines characteristics of the rural reference site for the EPW file.

**Inputs:**
- `_average_obstacle_height_` (Optional) - Average obstacle height at rural site [m] (default: 0.1)
- `_vegetation_coverage_` (Optional) - Vegetation coverage fraction at rural site (0-1, default: 0.9)
- `_temp_height_` (Optional) - Temperature measurement height [m] (default: 2.0)
- `_wind_height_` (Optional) - Wind measurement height [m] (default: 10.0)

**Outputs:**
- `epw_site_par` - EPW site parameter object for "DF Run UWG"

---

## Utility Components

### DF Export Dragonfly
**Category:** Dragonfly > 3 | Export  
**Version:** 0.0.03

Exports Dragonfly objects to file formats for external analysis.

**Inputs:**
- `_df_objects` (Required) - Dragonfly objects to export
- `_file_path` (Required) - Output file path
- `_format_` (Optional) - Export format (default: JSON)

**Outputs:**
- `report` - Export status messages

---

### DF Update
**Category:** Dragonfly > 4 | Utilities  
**Version:** 0.0.03

Updates Dragonfly to the latest version from GitHub.

**Inputs:**
- `update_` (Required) - Set to True to check for and install updates

**Outputs:**
- `report` - Update status and version information

---

## Workflow Examples

### Basic Urban Heat Island Study

1. **Setup (Required)**
   ```
   DF Dragonfly
   └── Run first to initialize
   ```

2. **Define Buildings**
   ```
   Building Geometry → DF Building Typology
   ├── _geo: [Building breps]
   ├── _program: "LargeOffice" 
   ├── _age: "1980's-Present"
   └── _run: True
   ```

3. **Create Parameters**
   ```
   DF Traffic Parameters
   ├── _district_type: "Commercial"
   └── Output: traffic_par
   ```

4. **Build City**
   ```
   DF City
   ├── _typologies: [From Building Typology]
   ├── _terrain: [Terrain surface]
   ├── _climate_zone: "5A"
   ├── _traffic_par: [From Traffic Parameters]
   └── _run: True
   ```

5. **Run Simulation**
   ```
   DF Run Urban Weather Generator
   ├── _epw_file: "C:\Weather\Chicago.epw"
   ├── _city: [From DF City]
   ├── _write: True
   └── run_: True
   ```

### Advanced Multi-Typology Study

```
Multiple Building Geometries
├── Residential Buildings → DF Building Typology (MidRiseApartment)
├── Office Buildings → DF Building Typology (LargeOffice)
└── Retail Buildings → DF Building Typology (StandAloneRetail)
     ↓
All Typologies → DF City
├── _typologies: [All three typologies]
├── _terrain: [Large terrain surface]
├── trees_: 0.15 (15% tree coverage)
├── grass_: 0.25 (25% grass coverage)
├── _climate_zone: "4A"
├── _traffic_par: [Mixed Use traffic]
├── vegetation_par_: [Custom vegetation]
└── pavement_par_: [Custom pavement]
     ↓
DF Run Urban Weather Generator
├── _analysis_period_: [Summer months only]
├── _sim_timestep_: 600 (10-minute timestep)
└── run_: True
```

### Sensitivity Analysis Workflow

```
Base Case Parameters
├── Standard Traffic → Traffic Parameters A
├── High Traffic → Traffic Parameters B
└── Low Traffic → Traffic Parameters C
     ↓
Multiple Cities
├── City A (Standard Traffic)
├── City B (High Traffic)  
└── City C (Low Traffic)
     ↓
Multiple UWG Runs
├── UWG Run A → urban_A.epw
├── UWG Run B → urban_B.epw
└── UWG Run C → urban_C.epw
```

## Tips and Best Practices

### Component Sequencing
1. Always run "DF Dragonfly" first
2. Create all parameter components before "DF City"
3. Ensure all required inputs are connected before setting `_run: True`
4. Use data management to organize multiple scenarios

### Performance Optimization
- Use simplified building geometry (boxes work well)
- Group similar buildings into single typologies
- Limit terrain detail to essential features
- Consider shorter analysis periods for initial testing

### Troubleshooting
- Check component error messages in red outputs
- Ensure EPW file paths don't contain spaces
- Verify climate zone format (e.g., "5A" not "5a")
- Confirm building geometry is closed and valid

### Validation
- Compare results with measured urban data when available
- Test sensitivity to key parameters
- Document all assumptions and parameter choices
- Use multiple weather years when possible