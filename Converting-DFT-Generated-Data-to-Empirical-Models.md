# Outline to convert DFT-generated data to empirical models
*Sample code here can be found in [Thermochemistry.examples.VASP_to_thermdat.example1](https://github.com/VlachosGroup/Thermochemistry/tree/master/examples/VASP_to_thermdat/example1)*

![Flowchart of DFT data to empirical](https://github.com/VlachosGroup/Thermochemistry/blob/master/docs/flowchart_dft_to_empirical.png)

1. **(Optional) Read the Reference data.** Reference data is needed to adjust DFT enthalpies to real-world enthalpies. It is typical to use gas-phase molecules since experimental data is readily available. The number of references should be greater than or equal to the number of elements. 

For this example, our references are specified in the Excel file, [`references.xlsx`](https://github.com/VlachosGroup/Thermochemistry/blob/master/examples/VASP_to_thermdat/example1/references.xlsx). The file contains all the data we need for referencing, including:
   * `name` (identify the molecule being described)
   * `elements~x` (number of element x in the formula unit)
   * `thermo_model` (statistical thermodynamic model to use. In this case, we use IdealGas)
   * `T_ref` (reference temperature corresponding to `HoRT_ref` in K)
   * `HoRT_ref` (experimental dimensionless enthalpy of formation)
   * `potentialenergy` (electronic energy in eV), 
   * `geometry` (linear, nonlinear, monatomic), 
   * `atoms` (the location of the CONTCAR files),
   * `symmetrynumber` (symmetry number of molecule),
   * `spin` (number of unpaired electrons)
   * `vib_wavenumber` (vibrational frequencies in 1/cm), 

`BaseThermo` is the parent class of empirical classes. For referencing, `BaseThermo` is sufficient but any empirical model could have been used.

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

2. **(Optional) Calculate offset between reference DFT data and experimental data.** This is done automatically be the References object using the `References.calc_offset()`. The offset is calculated for each element. Therefore, the element composition should be specified in the Excel file. [Read the referencing page if you're interested on how referencing is done](https://github.com/VlachosGroup/Thermochemistry/wiki/Referencing).

3. **Read the DFT-generated data for the interested species.** This is similar to Step 1 but the `T_ref` and `HoRT_ref` fields are not required. Also, the statistical thermodynamic model may require different inputs. For example, `geometry` is not required for the `HarmonicThermo` model.

```python
species_path = './thermdat_input.xlsx'
species_input = read_excel(io=species_in_path)
species = [Nasa(references=refs, T_low=T_low, T_high=T_high, T_ref=c.T0('K'), **specie_input) for specie_input in species_input]

#Printing out species_data to ensure data was read correctly.
pprint(species_input)
```

Similarly to step 1, the printout of `pprint(species_input)` is shown below. Note that the surface species do not contain all the same fields as the gas species.
```
[{'atoms': Atoms(symbols='OH2', pbc=True, cell=[20.0, 21.0, 22.0]),
  'elements': {'H': 2, 'O': 1, 'Pt': 0},
  'geometry': 'nonlinear',
  'name': 'H2O',
  'phase': 'G',
  'potentialenergy': -14.2209,
  'spin': 0.0,
  'symmetrynumber': 2.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.idealgasthermo.IdealGasThermo'>,
  'vib_energies': [0.47429336414391626,
                   0.460014128927786,
                   0.19619656143825398]},
 {'atoms': Atoms(symbols='H2', pbc=True, cell=[20.0, 21.0, 22.0]),
  'elements': {'H': 2, 'O': 0, 'Pt': 0},
  'geometry': 'linear',
  'name': 'H2',
  'phase': 'G',
  'potentialenergy': -6.7598,
  'spin': 0.0,
  'symmetrynumber': 2.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.idealgasthermo.IdealGasThermo'>,
  'vib_energies': [0.5338981843116086]},
 {'atoms': Atoms(symbols='O2', pbc=True, cell=[20.0, 20.0, 20.0]),
  'elements': {'H': 0, 'O': 2, 'Pt': 0},
  'geometry': 'linear',
  'name': 'O2',
  'phase': 'G',
  'potentialenergy': -9.86,
  'spin': 1.0,
  'symmetrynumber': 2.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.idealgasthermo.IdealGasThermo'>,
  'vib_energies': [0.2733851552365915]},
 {'elements': {'H': 0, 'O': 1, 'Pt': 1},
  'name': 'MO(S)',
  'phase': 'S',
  'potentialenergy': 0.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': [0.07025434894614345,
                   0.06873635809621279,
                   0.034434367577936324]},
 {'elements': {'H': 0, 'O': 0, 'Pt': 1},
  'name': 'MO(B)',
  'phase': 'S',
  'potentialenergy': 0.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': [0.07025434894614345,
                   0.06873635809621279,
                   0.034434367577936324]},
 {'elements': {'H': 0, 'O': 0, 'Pt': 1},
  'name': 'V-MO(S)',
  'phase': 'S',
  'potentialenergy': 7.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': []},
 {'elements': {'H': 0, 'O': 1, 'Pt': 1},
  'name': 'MO_bulk(S)',
  'phase': 'S',
  'potentialenergy': 0.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': [0.07025434894614345,
                   0.06873635809621279,
                   0.034434367577936324]},
 {'elements': {'H': 0, 'O': 0, 'Pt': 1},
  'name': 'MO_bulk(B)',
  'phase': 'S',
  'potentialenergy': 0.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': [0.07025434894614345,
                   0.06873635809621279,
                   0.034434367577936324]},
 {'elements': {'H': 0, 'O': 0, 'Pt': 1},
  'name': 'V-MO_bulk(S)',
  'phase': 'S',
  'potentialenergy': 7.0,
  'thermo_model': <class 'Thermochemistry.models.statmech.harmonicthermo.HarmonicThermo'>,
  'vib_energies': []}]
```

4. **(Optional) Adjust DFT energy based on References offset.** This is done automatically if `references` is passed when initiliazing Nasa objects. 

5. **Fit to desired empirical formula.** The Nasa object does this automatically using the `Nasa.fit()` method.

6. **Write to desired file format.** Here we write to the thermdat format.

```python
from Thermochemistry.io_.thermdat import write_thermdat

thermdat_path = './thermdat'
write_thermdat(nasa_spcies=species, filename=thermdat_path)
```

The thermdat file created is shown below:
```
THERMO ALL
       100       500      1500
H2O                     H   2O   1          G200.0     1100.0    493.9         1
 3.65264072E+00 1.06108515E-03 3.83455580E-08 3.84923664E-10-2.13953966E-13    2
-3.02204928E+04 1.60236266E+00 3.99524709E+00 5.18551442E-04-5.53026360E-06    3
 1.85895538E-08-1.55138452E-11-3.02807840E+04-7.89384507E-02                   4
H2                      H   2               G200.0     1100.0    677.6         1
 3.47458128E+00 3.33323856E-04-1.07413869E-06 1.23229932E-09-3.87505553E-13    2
-1.04411622E+03-4.17284186E+00 3.50368711E+00-5.09520583E-05 2.59076698E-07    3
-5.76347123E-10 4.75276554E-13-1.04320885E+03-4.26615761E+00                   4
O2                      O   2               G200.0     1100.0    604.1         1
 3.81428705E+00-2.43962827E-03 5.76514137E-06-4.29570548E-09 1.11527700E-12    2
-5.09263346E+03 3.47144761E+00 3.42023428E+00 1.11878623E-03-5.58175407E-06    3
 1.12396705E-08-6.69234827E-12-5.06166125E+03 5.03398906E+00                   4
MO(S)                   O   1Pt  1          S200.0     1100.0    604.1         1
 7.58148263E-01 6.93537690E-03-9.09332498E-06 5.64388225E-09-1.36222297E-12    2
 5.46713976E+04-4.75898748E+00-1.85092759E+00 2.48466946E-02-5.62021000E-05    3
 6.17887348E-08-2.68761443E-11 5.49823404E+04 6.44810333E+00                   4
MO(B)                   Pt  1               S200.0     1100.0    604.1         1
 7.58148263E-01 6.93537690E-03-9.09332498E-06 5.64388225E-09-1.36222297E-12    2
 7.87256857E+02-4.75898748E+00-1.85092759E+00 2.48466946E-02-5.62021000E-05    3
 6.17887348E-08-2.68761443E-11 1.09819962E+03 6.44810333E+00                   4
V-MO(S)                 Pt  1               S200.0     1100.0    659.2         1
 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00    2
 8.12316548E+04 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00    3
 0.00000000E+00 0.00000000E+00 8.12316548E+04 0.00000000E+00                   4
MO_bulk(S)              O   1Pt  1          S200.0     1100.0    604.1         1
 7.58148263E-01 6.93537690E-03-9.09332498E-06 5.64388225E-09-1.36222297E-12    2
 5.46713976E+04-4.75898748E+00-1.85092759E+00 2.48466946E-02-5.62021000E-05    3
 6.17887348E-08-2.68761443E-11 5.49823404E+04 6.44810333E+00                   4
MO_bulk(B)              Pt  1               S200.0     1100.0    604.1         1
 7.58148263E-01 6.93537690E-03-9.09332498E-06 5.64388225E-09-1.36222297E-12    2
 7.87256857E+02-4.75898748E+00-1.85092759E+00 2.48466946E-02-5.62021000E-05    3
 6.17887348E-08-2.68761443E-11 1.09819962E+03 6.44810333E+00                   4
V-MO_bulk(S)            Pt  1               S200.0     1100.0    659.2         1
 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00    2
 8.12316548E+04 0.00000000E+00 0.00000000E+00 0.00000000E+00 0.00000000E+00    3
 0.00000000E+00 0.00000000E+00 8.12316548E+04 0.00000000E+00                   4
END
```

7. **(Optional) Benchmark empirical model with thermodynamic model.** The ```BaseThermo``` class has the ```plot_thermo_model_and_empirical``` method for this purpose.
```python
from matplotlib import pyplot as plt

for specie in species:
	specie.plot_thermo_model_and_empirical(Cp_units='J/mol/K', H_units='kJ/mol', S_units='J/mol/K', G_units='kJ/mol')
plt.show()
```

Note the overlap between the two models.
![H2 Plot Comparing Empirical Model to Statistical Thermodynamic Model](https://github.com/VlachosGroup/Thermochemistry/blob/master/docs/H2_plot_thermo_model_and_empirical.png)
