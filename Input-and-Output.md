## Input and Output
Reading from and writing to different formats is an active area for development. These operations can be found in [`Thermochemistry.io_`](https://github.com/VlachosGroup/Thermochemistry/tree/master/io_). We will discuss reading DFT data via Excel.

### Excel
A spreadsheet with DFT data can be read using [`Thermochemistry.io_.excel.read_excel`](https://github.com/VlachosGroup/Thermochemistry/blob/master/io_/excel.py) function. It uses the Pandas function [`pandas.read_excel`](https://pandas.pydata.org/pandas-docs/version/0.23/generated/pandas.read_excel.html) to facilitate flexible reading options (such as rows to skip or what to recognize as a NaN).

Below, we show the contents of the references.xlsx spreadsheet found in [`Thermochemistry.examples.VASP_to_thermdat.example1`](https://github.com/VlachosGroup/Thermochemistry/tree/master/examples/VASP_to_thermdat/example1) (the description of the fields have been omitted here due to difficult of formatting). The first row corresponds to the field name and the second row by default is ignored so comments can be inputted here. Some fields do not require any additional processing, like `name`, `potentialenergy`, and `geometry`. However, in some cases the field does need further processing, like `atoms` (the value is only the location to find a file to read and not the actual atoms object) or `elements~H` (in this case, the field name needs to be processed to show this header represents hydrogen atoms in a formula unit). Special parsing instructions can be found and added to the [`Thermochemistry.io_.excel.read_excel`](https://github.com/VlachosGroup/Thermochemistry/blob/master/io_/excel.py#L45) function.


| name | phase | elements~H | elements~O | thermo_model | T_ref | HoRT_ref | potentialenergy | geometry  | atoms         | symmetrynumber | spin | vib_wavenumber~1 | vib_wavenumber~2 | vib_wavenumber~3 |
|------|-------|------------|------------|--------------|-------|----------|-----------------|-----------|---------------|----------------|------|------------------|------------------|------------------|
| H2   | G     | 2          | 0          | IdealGas     | 298   | 0        | -6.7598         | linear    | .\H2\CONTCAR  | 2              | 0    | 4306.1793        |                  |                  |
| H2O  | G     | 2          | 1          | IdealGas     | 298   | -97.606  | -14.2209        | nonlinear | .\H2O\CONTCAR | 2              | 0    | 3825.434         | 3710.2642        | 1582.432         |

The `Thermochemistry.io_.excel.read_excel` function returns a list of dictionaries. The dictionaries contain field-to-value pairings that can be used to initilize objects using the keyword argument syntax (**kwargs). This is shown in code below:

```python
from pprint import pprint
from Thermochemistry.io_.excel import read_excel
from Thermochemistry.models.empirical import BaseThermo
from Thermochemistry.models.empirical.references import References

refs_path = './references.xlsx'
refs_input = read_excel(io=refs_path)
refs = References([BaseThermo(**ref_input) for ref_input in refs_input])

#Printing out refs_input to ensure data was read correctly.
pprint(refs_input)
```

The printout shown by `pprint(refs_input)` is shown here:
```
[{'HoRT_ref': 0.0,
  'T_ref': 298,
  'atoms': Atoms(symbols='H2', pbc=True, cell=[20.0, 21.0, 22.0]),
  'elements': {'H': 2, 'O': 0},
  'geometry': 'linear',
  'name': 'H2',
  'phase': 'G',
  'potentialenergy': -6.7598,
  'spin': 0,
  'symmetrynumber': 2,
  'thermo_model': <class 'Thermochemistry.models.statmech.idealgasthermo.IdealGasThermo'>,
  'vib_energies': [0.5338981843116086]},
 {'HoRT_ref': -97.60604333597571,
  'T_ref': 298,
  'atoms': Atoms(symbols='OH2', pbc=True, cell=[20.0, 21.0, 22.0]),
  'elements': {'H': 2, 'O': 1},
  'geometry': 'nonlinear',
  'name': 'H2O',
  'phase': 'G',
  'potentialenergy': -14.2209,
  'spin': 0,
  'symmetrynumber': 2,
  'thermo_model': <class 'Thermochemistry.models.statmech.idealgasthermo.IdealGasThermo'>,
  'vib_energies': [0.47429336414391626,
                   0.460014128927786,
                   0.19619656143825398]}]
```
