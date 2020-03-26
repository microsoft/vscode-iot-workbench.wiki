# PnP CodeGen Limitation
Currently the PnP CodeGen doesn't support generating code for the following complex schemas, which is used to define the device capabilities (telemetry/property/command):
- Array
- Map
- Complex object, the schema of an object field cannot be:
  - a Map.
  - an Array.
  - an Object.
- Geospacial Type