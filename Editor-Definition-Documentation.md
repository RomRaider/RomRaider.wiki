# Introduction
This page should give you a full overview of how to create definitions for the RR editor. Editor definitions define where tables are located in the binary file and how to convert the raw binary values into their real values. You could define definitions for any binary file, it does not have to be an image from an engine ECU.

# Table Definitions
There are multiple table types to choose from:
* 1D Tables
* 2D Tables
* 3D Tables
* Switches
* BitwiseSwitch
* Masked2DSwitchable Table

1D tables can be seen as a series of data or a single scalar value. They are typically used internally only. A 2D table has an additional Y-Axis on top, which puts the table values in relation to the specified Y-Axis. A 3D table has both an X and a Y-axis. X and Y axis are typically 1D tables themselves (since they are a series of data), but it is also possible to use static X- and Y-axis. A static axis contains hard-coded axis values within the definition, so it does not reference memory locations inside the binary file.

Switches can be used to set specific memory locations to predefined values, where you define data for the enabled and disable state. This is often used to en- or disable specific functions within the ECU, such as OBD trouble codes for example.

Bitwise Switches allow you to toggle specific bits within a byte, this is useful for changing control bits for MS41 for example.

The Masked2DSwitchable table is a special 2D table that allows masking and loading presets. The functionality of this table might be moved into the standard tables in the future.

`Add some fancy example images here`

## General table properties
Name, storage address, type, category, storagetype, userlevel, description
### Scaling
units, expression, to_byte, format, fine_inc, course_inc

## 2D, 3D table properties
### Axis definition
X Axis, Y-Axis, Static X-Axis, Static Y-Axis

## Masked2DSwitchable Table
## Switch Table
## BitwiseSwitch Table

# ROM identification
How to choose the correct definition for a chosen file, general info

Properties: internalidaddress, internalidstring, xmlid, ecuid, year, market, make, model, submodel, transmission, memmodel, filesize

# Checksums
Validation, Correction, different types, etc.

# Inheritance


