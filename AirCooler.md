## DESCRIPTION:
Class to create object which represents an Air Cooler. All the properties associated with an Air Cooler used in the process industry to analyse can be accessed as object property. 

## SAMPLE USE CASES:
```
# Importing and setting basic properties.
from propylean.instruments.exchangers import AirCooler
from propylean import properties as prop
ac_1 = AirCooler(tag="AC-101", temperature_change=prop.Temperature(40, "C"))
print(ac_1)
ac_1.inlet_temperature = prop.Temperature(100, "C")

# Connecting with MaterialStream.
from propylean.streams import MaterialStream
condensate = MaterialStream(tag="condensate")
condensate.components = prop.Components(fractions={"water": 1}, type="mass")
ac_1.connect_stream(condensate, "in", stream_governed=False) 

# Get Outlet temperature.
print(ac_1.outlet_temperature)

# Set series of data with property.
import pandas as pd
ac_1.temperature_change.df = pd.read_csv("condensate_cooler_temperature_change.csv")
```

## Input Parameters and properties
```       
       PARAMETERS:
           pressure_drop:
               Required: No
               Type: int or float or property.Pressure(recommended)
               Acceptable values: Non-negative values
               Default value: None
               Description: Pressure drop accross the air cooler.
            
           temperature_change:
               Required: No
               Type: int or float or property.Temperature(recommended)
               Acceptable values: Non-negative values
               Default value: None
               Description: Temperature change accross the air cooler.
           
           fan_power/energy_in:
               Required: No
               Type: int or float or property.Power(recommended)
               Acceptable values: Non-negative values
               Default value: None
               Description: Fan power requirement.
       
      
       PROPERTIES:
          Properties can be accessed using the dot '.' operator. 
          For e.g. `condensate_cooler.inlet_pressure`

          inlet_pressure
             Type: Pressure
             Description: Suction pressure of the pump.

          outlet_pressure
            Type: Pressure
            Description: Discharge pressure of the pump.

         inlet_temperature
            Type: Temperature
            Description: Inlet temperature of the pump.

         outlet_temperature
            Type: Temperature
            Description: Outlet temperature of the pump.

         inlet_mass_flowrate
            Type: MassFlowRate
            Description: Inlet temperature of the pump.
      
         outlet_mass_flowrate
            Type: MassFlowRate
            Description: Outlet temperature of the pump.
         
         pressure_drop
            Type: Pressure
            Description: Pressure drop in the AirCooler.


       RETURN VALUE:
           Type: AirCooler
           Description: Returns an object of type AirCooler with all properties of
                        an air cooler used in process industry.
 