# Introduction
Properties in Propylean package is a helper class which define value and unit of physical of chemical property. As many properties are assiciated with unit and unit can be of any system, Propylean allow users to use any available unit. We recommend to use SI system for better results.
All the available properties can be used as generalized by below example:
```
from propylean import properties as prop
some_property = prop._Property(Value, Unit)
print(some_property)
# Change value of some_property
some_property.value = some_other_value_as_float_or_int
# Change unit of some_property
some_property.unit = "some_other_unit_as_string"
```