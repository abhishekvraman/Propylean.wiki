# Getting started with Propylean
## Installation
To install Propylean run the following command:
```
pip install propylean
```
## Start importing Propylean supported objects and start analyzing
You can import each object independently and start your analysis using input and output attributes if the object.

Supported objects that can be imported:
* equipments.rotary
    1. CentrifugalPump
    2. PositiveDisplacementPump
    3. CentrifugalCompressor
* equipments.static
    1. PipeSegment
* instruments
    1. ControlValve
    2. FlowMeter
* streams
    1. MaterialStream
    2. EnergyStream
* properties
    1. Pressure
    2. Temperature
    3. MassFlowRate
    4. Components (Molecular components)
    5. And many more..

## Connect each objects
Using `connect_stream()` method of each equipment or instrument object, connet them with a MaterialStream object to connect everythin together.
       
## Sample Models
To help you get started, have a look at sample pump circuit model.

https://github.com/abhishekvraman/Propylean/blob/main/Models/pump_circuit.ipynb
 