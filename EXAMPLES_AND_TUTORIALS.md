# Dragonfly Examples and Tutorials

## Tutorial 1: Basic Urban Heat Island Analysis

### Objective
Learn how to set up a basic urban microclimate simulation to assess urban heat island effects for a simple city block.

### Prerequisites
- Grasshopper with Dragonfly installed
- Rural EPW weather file
- Basic Rhino modeling skills

### Step-by-Step Instructions

#### Step 1: Prepare Geometry
```rhino
# In Rhino, create simple building geometry:
1. Create boxes representing buildings (use Box command)
   - Building 1: 30m x 20m x 25m (Large Office)
   - Building 2: 20m x 15m x 15m (Medium Office)
   - Building 3: 40m x 30m x 30m (Large Office)

2. Create terrain surface:
   - Use Rectangle command: 200m x 200m
   - Place at Z=0
   - The buildings should sit on this surface
```

#### Step 2: Initialize Dragonfly
```grasshopper
1. Place "DF Dragonfly" component
2. Right-click and set "Preview" off
3. No inputs required - just run the component
4. Verify "report" shows successful initialization
```

#### Step 3: Create Building Typologies
```grasshopper
# For each building type:
1. Place "DF Building Typology" component
2. Connect building geometry to "_geo"
3. Set inputs:
   - _program: "LargeOffice" or "MediumOffice"
   - _age: "1980's-Present"
   - _flr_to_flr_: 3.5 (meters)
   - _run: True
4. Note the output "typology" for later use
```

#### Step 4: Create Traffic Parameters
```grasshopper
1. Place "DF Traffic Parameters" component
2. Set inputs:
   - _district_type: "Commercial"
   - Leave other inputs default
3. Note the output "traffic_par"
```

#### Step 5: Create City Object
```grasshopper
1. Place "DF City" component
2. Connect inputs:
   - _typologies: [All building typologies]
   - _terrain: [Terrain surface from Rhino]
   - _climate_zone: "5A" (adjust for your location)
   - _traffic_par: [From traffic parameters]
   - _run: True
3. Note the output "city" object
```

#### Step 6: Run UWG Simulation
```grasshopper
1. Place "DF Run Urban Weather Generator"
2. Set inputs:
   - _epw_file: "C:\Path\To\Rural_Weather.epw"
   - _city: [From DF City component]
   - _sim_timestep_: 300 (5 minutes)
   - _write: True
   - run_: True
3. Wait for simulation to complete
4. Check outputs:
   - urban_epw: Path to morphed weather file
   - uwg_object: UWG object for analysis
```

#### Step 7: Analyze Results
```grasshopper
# Compare rural vs urban temperatures:
1. Use Ladybug components to import both EPW files
2. Extract hourly temperature data
3. Calculate temperature differences
4. Create visualization of urban heat island intensity
```

### Expected Results
- Urban temperatures typically 1-4°C warmer than rural
- Greatest temperature differences during night and summer
- Heat island effects vary by season and time of day

---

## Tutorial 2: Advanced Multi-District Analysis

### Objective
Model a complex urban area with multiple building types, vegetation, and district characteristics.

### Scenario
Mixed-use development with:
- Residential district (apartments and houses)
- Commercial district (offices and retail)
- Industrial district (warehouses)
- Parks and green spaces

### Advanced Techniques

#### Custom Material Properties
```python
# Use Python component for custom materials:
import uwg

# High-performance concrete
hp_concrete = uwg.Material(
    thermalCond=2.1,
    volHeat=2.4e6,
    name="high_performance_concrete"
)

# Green roof substrate
green_substrate = uwg.Material(
    thermalCond=0.4,
    volHeat=1.5e6,
    name="green_roof_substrate"
)

# Output materials for use in Element definitions
```

#### Multiple Vegetation Scenarios
```grasshopper
# Scenario A: Current conditions (10% tree coverage)
DF City A:
├── trees_: 0.10
├── grass_: 0.15
└── vegetation_par_: [Standard parameters]

# Scenario B: Enhanced greening (25% tree coverage)
DF City B:
├── trees_: 0.25
├── grass_: 0.30
└── vegetation_par_: [Enhanced latent cooling]

# Scenario C: Minimal vegetation (5% tree coverage)
DF City C:
├── trees_: 0.05
├── grass_: 0.05
└── vegetation_par_: [Reduced cooling]
```

#### Parametric Sensitivity Analysis
```grasshopper
# Use data tree management for multiple scenarios:
1. Create range of building densities: 0.3, 0.4, 0.5, 0.6
2. Create range of tree coverages: 0.1, 0.2, 0.3, 0.4
3. Use "Cross Reference" to create all combinations
4. Run multiple UWG simulations in parallel
5. Analyze results to identify optimal configurations
```

---

## Tutorial 3: Climate Change Adaptation Study

### Objective
Assess urban microclimate under future climate scenarios and evaluate adaptation strategies.

### Methodology

#### Step 1: Prepare Future Weather Data
```python
# Use climate change projection tools or:
# 1. Download future climate EPW files
# 2. Apply temperature morphing to existing EPW
# 3. Consider changing precipitation patterns

# Example temperature adjustment:
def adjust_for_climate_change(epw_file, temp_increase=3.0):
    """Add temperature increase to EPW file"""
    # Load EPW data
    # Apply uniform temperature increase
    # Save modified EPW file
    pass
```

#### Step 2: Define Adaptation Scenarios
```grasshopper
# Baseline (Current)
City_Baseline:
├── Standard building materials
├── Current vegetation levels
└── Existing pavement

# Cool Roofs Strategy
City_CoolRoofs:
├── High-albedo roof materials (albedo: 0.7)
├── Same vegetation
└── Same pavement

# Green Infrastructure Strategy  
City_Green:
├── Standard building materials
├── Increased vegetation (trees: +50%)
└── Permeable pavement

# Combined Strategy
City_Combined:
├── High-albedo materials
├── Increased vegetation
└── Permeable pavement
```

#### Step 3: Cool Material Implementation
```python
# Custom cool materials in Python component:
import uwg

# Cool roof membrane
cool_roof = uwg.Material(
    thermalCond=0.16,
    volHeat=0.9e6,
    name="cool_roof_membrane"
)

# Create cool roof element
cool_roof_element = uwg.Element(
    alb=0.7,  # High albedo
    emis=0.9,
    thicknessLst=[0.02, 0.1, 0.15],
    materialLst=[cool_roof, insulation, concrete],
    vegCoverage=0.0,
    T_init=293.15,
    horizontal=1,  # Horizontal roof
    name="cool_roof"
)
```

#### Step 4: Comparative Analysis
```grasshopper
# Run all scenarios for multiple climate projections:
For each climate scenario (2030, 2050, 2080):
├── Run baseline city
├── Run cool roof strategy
├── Run green infrastructure strategy
└── Run combined strategy

# Analyze outputs:
├── Peak temperature reduction
├── Cooling degree days reduction
├── Energy demand impacts
└── Thermal comfort improvements
```

---

## Tutorial 4: Energy Performance Integration

### Objective
Connect urban microclimate results with building energy modeling to assess district-level energy impacts.

### Workflow

#### Step 1: Generate Urban EPW Files
```grasshopper
# Create urban weather files for each building location:
1. Define multiple points within urban area
2. For each point, create representative urban conditions
3. Generate location-specific urban EPW files
4. Account for building height and local density effects
```

#### Step 2: Building Energy Model Setup
```python
# Example integration with energy modeling:
def create_energy_model(urban_epw, building_geometry):
    """
    Create building energy model using urban weather
    """
    # Load urban weather data
    weather = load_epw(urban_epw)
    
    # Set up building model
    model = BuildingEnergyModel()
    model.geometry = building_geometry
    model.weather = weather
    
    # Configure HVAC systems based on urban conditions
    model.cooling_setpoint = adjust_setpoint_for_UHI(weather)
    
    return model

# Run energy simulations
results = []
for building, urban_epw in zip(buildings, urban_epws):
    model = create_energy_model(urban_epw, building)
    result = model.run_annual_simulation()
    results.append(result)
```

#### Step 3: District Energy Analysis
```grasshopper
# Aggregate building-level results:
1. Sum cooling energy across all buildings
2. Calculate peak demand impacts
3. Assess infrastructure requirements
4. Evaluate grid impacts during heat events
```

---

## Tutorial 5: Real-World Case Study Replication

### Objective
Replicate published urban microclimate research using Dragonfly to validate methods and results.

### Case Study: Chicago Urban Heat Island
Based on research by [Example Research Group]

#### Step 1: Study Area Definition
```grasshopper
# Define Chicago downtown district:
Study_Area:
├── Bounds: 1km x 1km area
├── Building density: 0.6
├── Average height: 45m
├── Tree coverage: 8%
├── Traffic: Heavy commercial
```

#### Step 2: Calibration Against Measured Data
```python
# Load measurement data:
measured_temps = load_measured_data("chicago_temp_stations.csv")
modeled_temps = []

# For each weather station location:
for station in weather_stations:
    # Create local urban configuration
    local_city = create_local_city(station.urban_params)
    
    # Run UWG for station location
    uwg_result = run_uwg(rural_epw, local_city)
    
    # Extract temperatures
    modeled_temps.append(uwg_result.urban_temps)

# Compare and calibrate:
calibration_error = calculate_rmse(measured_temps, modeled_temps)
```

#### Step 3: Parameter Sensitivity
```grasshopper
# Test sensitivity to key parameters:
Parameters_To_Test:
├── Building density (±20%)
├── Tree coverage (±50%)
├── Traffic heat (±30%)
├── Building height (±25%)
└── Wall albedo (±0.1)

# Run factorial analysis:
For each parameter combination:
├── Modify city parameters
├── Run UWG simulation
├── Calculate UHI intensity
└── Record results
```

#### Step 4: Validation Metrics
```python
# Calculate validation metrics:
def validate_results(measured, modeled):
    """Calculate validation statistics"""
    rmse = np.sqrt(np.mean((measured - modeled)**2))
    mae = np.mean(np.abs(measured - modeled))
    r2 = np.corrcoef(measured, modeled)[0,1]**2
    
    return {
        'RMSE': rmse,
        'MAE': mae,
        'R²': r2,
        'Bias': np.mean(modeled - measured)
    }

validation_stats = validate_results(measured_UHI, modeled_UHI)
```

---

## Common Workflows and Patterns

### Pattern 1: Parametric Design Exploration
```grasshopper
# Use for design optimization:
1. Create parameter ranges (sliders)
2. Connect to Dragonfly components
3. Use "Galapagos" for optimization
4. Objective: Minimize UHI while maintaining density
```

### Pattern 2: Seasonal Analysis
```grasshopper
# Analyze seasonal variations:
For each season:
├── Extract seasonal EPW data
├── Run UWG with seasonal parameters
├── Compare urban heat island intensity
└── Identify critical periods
```

### Pattern 3: Extreme Event Analysis
```grasshopper
# Focus on heat wave conditions:
1. Identify heat wave periods in EPW
2. Extract heat wave weather data
3. Run UWG for extreme conditions
4. Assess peak temperature impacts
5. Evaluate cooling strategies
```

### Pattern 4: Neighborhood Comparison
```grasshopper
# Compare different urban typologies:
Neighborhoods:
├── Dense Urban Core (high-rise, minimal vegetation)
├── Suburban Residential (low-rise, high vegetation)
├── Mixed-Use Transit (medium-rise, moderate vegetation)
└── Industrial District (low-rise, minimal vegetation)

# Run identical weather for all neighborhoods
# Compare UHI intensity and patterns
```

---

## Best Practices for Different Applications

### Research Applications
- Document all assumptions and parameter sources
- Perform sensitivity analysis on key parameters
- Validate against measured data when available
- Use multiple weather years for robustness
- Consider uncertainty in climate projections

### Design Applications
- Focus on achievable parameter ranges
- Consider cost-effectiveness of strategies
- Integrate with other sustainability metrics
- Communicate results clearly to stakeholders
- Consider maintenance and implementation challenges

### Policy Applications
- Use conservative assumptions
- Consider regional climate variations
- Assess multiple development scenarios
- Include economic impact assessment
- Account for implementation timelines

---

## Troubleshooting Guide

### Common Issues and Solutions

#### Simulation Convergence Problems
```
Problem: UWG simulation fails to converge
Solutions:
1. Reduce simulation timestep (try 60-120 seconds)
2. Check material property ranges
3. Verify building geometry is valid
4. Ensure reasonable urban parameter values
```

#### Memory and Performance Issues
```
Problem: Long simulation times or memory errors
Solutions:
1. Reduce simulation period (test with 1 week first)
2. Simplify building geometry
3. Use appropriate material discretization
4. Close unnecessary Rhino/Grasshopper files
```

#### Results Validation Issues
```
Problem: Unrealistic temperature differences
Solutions:
1. Check urban parameter reasonableness
2. Verify climate zone selection
3. Compare with literature values for similar cities
4. Check for data input errors
```

### Performance Optimization Tips

1. **Start Small**: Begin with simple geometry and short periods
2. **Iterate Gradually**: Add complexity incrementally
3. **Profile Performance**: Identify bottlenecks in your workflow
4. **Use Parallel Processing**: Run multiple scenarios simultaneously
5. **Archive Results**: Save intermediate results to avoid re-computation

---

## Further Reading and Resources

### Academic References
- Bueno, B., et al. (2013). The urban weather generator. Journal of Building Performance Simulation.
- Santamouris, M. (2014). On the energy impact of urban heat island and global warming on buildings.
- Stewart, I.D. & Oke, T.R. (2012). Local climate zones for urban temperature studies.

### Online Resources
- MIT Urban Microclimate Group: http://urbanmicroclimate.scripts.mit.edu/
- Dragonfly Tutorials: https://github.com/chriswmackey/Dragonfly/wiki
- EPW Weather Data: https://energyplus.net/weather

### Related Tools
- EnergyPlus for detailed building energy modeling
- OpenStudio for building energy workflows  
- SUMO for traffic modeling integration
- ENVI-met for microclimate CFD analysis