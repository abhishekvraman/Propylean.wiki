# Introduction
A chemical plant is a complex system of different type of Streams flowing from one end to another. Streams can be of solid, liquid or gas. Or it can be Energy flowing in form of electricity, steam or hot heat transfer medium. These streams have associated physical properties which governs their physical interactions with other systems.
Simluation softwares often have stream objects as way to describe the fluid flowing and also serves as a means to connect one equipmnet object with another, with property of that stream changing as it moves forward in the system. Taking the similar approch, Propylean has Stream class which has two derived classes, MaterialStream and EnergyStream for users to simulate material flow and energy flow in a system.
 
## MaterialStream
MaterialStream is a class which is used to define a material fluid flowing through equipments in a process plant. Currently, we only support gas and liquids only. Users can set values of property manually or let Propylean set the values. Propylean uses the [thermo package](https://github.com/CalebBell/thermo) to derive the properties. 

## Properties
User can set or get the properties of below described properties as demonstrated as follows:
```
from propylean.streams import MaterialStream
from propylean import properties as prop
sour_gas = MaterialStream(tag="sour_gas_from_fields")
sour_gas.temperature =  prop.Temperature(25, "C)
sour_gas.pressure = prop.Pressure(75, "bar")
mol_fractions = {"methane": 0.95, "Ethane": 0.2, "Butane": 0.1, "Propane": 0.05, "water":0.05, "Hydrogen Sulphide": 0.01}
sour_gas.components = prop.Components(mol_fractions, type="mol")
```

### mol_flowrate
T
  
vol_flowrate
  
Pc
 
Psat
 
Z_g
 
Z_l
 
components
 
d_viscosity
  
d_viscosity_g
  
d_viscosity_l
  
density
  
density_g
  
density_l
  
density_s
  
isentropic_exponent
  
mass_flowrate
  
molecular_weight
  
phase
  
pressure
  
temperature
  
# EnergyStream
Text to be added.
