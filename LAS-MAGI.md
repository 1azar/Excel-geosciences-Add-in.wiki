# About add-in
***las-magi*** add-in is designed to work with Las files. Contains basic functions that provide export and import of data, and also allows you to perform various calculations

# Installation
* Create a folder on drive ```C:\``` called ```Excel-geosciences-Add-in```
* Create a folder ```las_magi``` inside the previous folder
* Download [LasRW_DLL.dll](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/las_magi/LasRW_DLL.dll) and [Las_magi_add-in.xlam](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/las_magi/Las_magi_add-in.xlam) then save them in ```C:\Excel-geosciences-Add-in\las_magi\```
* Open the Excel workbook. In menu bar go to: ```File -> Options -> Add-ins -> Go.. -> Browse``` and select ```C:\Excel-geosciences-Add-in\las_magi\Las_magi_add-in.xlam```
* Make sure the checkbox next to the ```Las_Magi_Add-in``` is enabled and click ```OK```
* At this point, the add-in should be installed and able to work in any open workbook. To check the correctness of the add-in, write ```=Generate_matrix(3;3)``` in any cell, this function will insert 4x4 matrix on the sheet.

# Removal
* In Excels menu bar go to: ```File -> Options -> Add-ins -> Go..``` and unable the check box next to ```Las_Magi_Add-in``` then click ```OK```

# Usage
Add-in functions can be used like normal functions, but called formulas will always be removed from the worksheet. The full list of formulas and examples can be found in the section below.

# Functions

## ```context_las_section_ordered(path)```
#### Description:
Inserts data from all sections of the LAS file except ```~A```.

![demonstration of context_las_section_ordered function](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/wiki_files/las%20magi/demo%20of%20context_las_section_ordered.gif)

#### Arguments:
* ```path``` - path to LAS file (example: ```C:/My_Las/well_12.las``` or ```well_12.las``` if the WorkBook and LAS file are in the same directory).

## ```context_las_curves(path)```
#### Description:
Returns all mnemonics being contained in LAS file.

![demonstration of context_las_curves function](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/wiki_files/las%20magi/demo%20of%20context_las_curves.gif)

#### Arguments:
* ```path``` - path to LAS file (example: ```C:/My_Las/well_12.las``` or ```well_12.las``` if the WorkBook and LAS file are in the same directory)

## ```context_las_curves_matrix(path)```
#### Description:
Inserts a table on sheet containing only ~A section of LAS file.

![demonstration of context_las_curves_matrix function](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/wiki_files/las%20magi/demo%20of%20context_las_curves_matrix.gif)

#### Arguments:
* ```path``` - path to LAS file (example: ```C:/My_Las/well_12.las``` or ```well_12.las``` if the WorkBook and LAS file are in the same directory)

## ```context_las_curves_by_name(path, mnemonic)```
#### Description:
Inserts a column containing curve data for corresponding mnemonic in LAS file.

![demonstration of context_las_curves_by_name function](https://github.com/1azar/Excel-geosciences-Add-in/blob/main/wiki_files/las%20magi/demo%20of%20context_las_curves_by_name.gif)

#### Arguments:
* ```path``` - path to LAS file (example: ```C:/My_Las/well_12.las``` or ```well_12.las``` if the WorkBook and LAS file are in the same directory)
* ```mnemonic``` - mnemonic of the corresponding curve (example: ```IL.mSm/m``` or ```IL```)