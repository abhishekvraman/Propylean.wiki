## DESCRIPTION:
Class to create object which represents a Flow meter. All the properties associated with a flow meter used in the process industry to analyse can be accessed as object property. 

## SAMPLE USE CASES:
```
# Importing and setting basic properties.
from propylean.instruments.measurement import FlowMeter
from propylean import properties as prop
fm_1 = FlowMeter(tag="fm_1", pressure_drop=prop.Pressure(2, "bar"))
print(fm_1)
fm_1.inlet_pressure = prop.Pressure(5, "bar")

# Connecting with MaterialStream.
from propylean.streams import MaterialStream
condensate = MaterialStream(tag="condensate")
condensate.components = prop.Components(fractions={"water": 1}, type="mass")
fm_1.connect_stream(condensate, "in", stream_governed=False) 

# Get pressure drop.
print(fm_1.outlet_pressure)

# Set series of data with property.
import pandas as pd
fm_1.pressure_drop.df = pd.read_csv("condensate_line_control_vale_data.csv")
```
## Input Parameters and properties
Have a look at [sample pump circuit calculations.](https://github.com/abhishekvraman/Propylean/blob/main/Models/pump_circuit.ipynb)

```       
       PARAMETERS:
           pressure_drop:
               Required: No
               Type: int or float or property.Pressure(recommended)
               Acceptable values: Non-negative values
               Default value: None
               Description: Pressure drop accross the control valve.
       
      
       PROPERTIES:
          Properties can be accessed using the dot '.' operator. 
          For e.g. `feed_inlet_valve.inlet_pressure`

          suction_pressure/inlet_pressure
             Type: Pressure
             Description: Suction pressure of the pump.

          discharge_pressure/outlet_pressure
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
            Description: Pressure drop in the pipe segment/fitting.
         
         fm
            Type: float
            Decription: fm of the control valve.
                        NOTE: fm is automatically calculated and cannot be set.
                              Connect FlowMeter with material stream with properties
                              for calulations.

       RETURN VALUE:
           Type: FlowMeter
           Description: Returns an object of type FlowMeter with all properties of
                        a flow meter used in process industry.
 