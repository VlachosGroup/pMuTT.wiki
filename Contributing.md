# Contributing

## Adding a Statistical Thermodynamic Model
The overall goal is to create a framework that allows models to be added quickly and easily. For this page, we will be using the Harmonic Thermo model (located in `Thermochemistry.models.statmech.harmonicthermo`) as an example. The only requirement for a class is to have the methods: get_CpoR, get_HoRT, get_SoR, and get_GoRT. `Ts` must be an argument and represents the temperature(s) in K. The initialization of the HarmonicThermo class is as follows:

```python
from ase import thermochemistry

def __init__(self, vib_energies, potentialenergy=0.0):
	self.model = thermochemistry.HarmonicThermo(
		vib_energies = vib_energies,
		potentialenergy = potentialenergy)
```
Objects made from this class hold an [`ase.thermochemistry.harmonicthermo`](https://wiki.fysik.dtu.dk/ase/ase/thermochemistry/thermochemistry.html#ase.thermochemistry.HarmonicThermo) object and uses it to calculate the enthalpy and entropy. In this case, `calc_HoRT` calls the `get_internal_energy` method in the ASE object.

```python
from Thermochemistry import constants as c

def get_HoRT(self, Ts, verbose = False):
	"""
	Returns the dimensionless enthalpy at a given temperature

	Parameters
		Ts - float or (N,) ndarray
			Temperature(s) in K
		verbose - bool
			Whether a table breaking down each contribution should be printed
	Returns
		float or (N,) ndarray
			Dimensionless heat capacity (H/RT) at the specified temperature
	"""
	#Testing if Ts is a single value or an array
	try:
		iter(Ts)
	except TypeError:
		#Cannot be iterated over and therefore is a single value
		HoRT = self.model.get_internal_energy(temperature=Ts, verbose=verbose)/(c.kb('eV/K') * Ts)
	else:
		#Can be iterated over and therefore is an array
		HoRT = np.zeros_like(Ts)
		for i, T in enumerate(Ts):
			HoRT[i] = self.model.get_internal_energy(temperature=T, verbose=verbose)/(c.kb('eV/K') * T)
	return HoRT
```

However, ASE's HarmonicThermo object does not have a method to calculate heat capacity so we have have to implement it ourselves.

```python
from Thermochemistry.models.statmech.heat_capacity import get_CvoR_vib

def get_CpoR(self, Ts):
	"""
	Calculates the dimensionless heat capacity (Cp/R) at a given temperature.
	If you would like to use different behavior from the default, the
	thermo_model used must have the method 'get_CpoR'.

	Parameters
		Ts - float or (N,) ndarray
			Temperature(s) in K
	Returns
		float or (N,) ndarray
			Dimensionless heat capacity (Cp/R)
	""" 
	return get_CvoR_vib(vib_energies=self.model.vib_energies, Ts=Ts)
```

___

## Adding an Empirical Model
The empirical models are a child class of the `BaseThermo` class (located in `Themochemistry.models.empirical.BaseThermo`). First, we will discuss the `BaseThermo` class. Second, we will show the `Nasa` class (located in `Thermochemistry.models.empirical.nasa.Nasa`) that builds on it.

### BaseThermo
`BaseThermo` has several attributes that will be applicable to many thermodynamic problems. The initialization is shown below:

```python
import inspect
from Thermochemistry import _pass_expected_arguments

class BaseThermo:
	"""
	The Thermodynamic Parent class. Holds properties of a specie, the 
	statistical-mechanical thermodynamic model.

	Attributes
		name - str
			Name of the specie
		phase - str
			Phase of the specie
				G - gas
				S - surface
		elements - dict
			Composition of the species. Keys of dictionary are elements, 
			values are stoichiometric values in a formula unit
			e.g. CH3OH can be represented as:
			{
				'C': 1,
				'H': 4,
				'O': 1,
			}
		thermo_model - Thermochemistry.thermo_model class or custom class
			Class should have the following methods:
				get_CpoR
				get_HoRT
				get_SoR
				get_GoRT
		T_ref - float
			Reference temperature. Only used for reference species.
		HoRT_ref - float
			Reference dimensionless enthalpy corresponding to T_ref. Only used 
			for reference species.
		notes - str
			Any additional details you would like to include such as source of the data.
	"""

	def __init__(self, name, phase, elements, thermo_model = None, T_ref = None, HoRT_ref = None, notes = None, **kwargs):
		self.name = name
		self.phase = phase
		self.elements = elements
		self.T_ref = T_ref
		self.HoRT_ref = HoRT_ref
		self.notes = notes
		if inspect.isclass(thermo_model):
			#If you're passing a class. Note that the required arguments will be guessed.
			self.thermo_model = _pass_expected_arguments(thermo_model, **kwargs)
		else:
			#If it's an object that has already been initialized
			self.thermo_model = thermo_model
```

### Nasa
Since the `Nasa` class is a child of the `BaseThermo` class, it has all the attributes as `BaseThermo`. It also has other parameters related to NASA polynomials. The initialization is shown below:

```python
class Nasa(BaseThermo):
	"""
	Stores the information for an individual nasa specie
	Inherits from Thermochemistry.models.empirical.BaseThermo

	The thermodynamic properties are calculated using the following form:
	Cp/R = a[0] + a[1]*T + a[2]*T^2 + a[3]*T^3+a[4]*T^4
	H/RT = a[0] + a[1]*T/2 + a[2]*T^2/3 + a[3]*T^3/4 + a[4]*T^4/5 + a[5]/T
	S/R = a[0]*ln(T) + a[1]*T + a[2]*T^2/2 + a[3]*T^3/3 + a[4]*T^4/4 + a[6]

	Attributes
		T_low - float
			Lower temperature bound (in K)
		T_mid - float
			Middle temperature bound (in K)
		T_high - float
			High temperature bound (in K)
		a_low - (7,) ndarray
			NASA polynomial to use between T_low and T_mid
		a_high - (7,) ndarray
			NASA polynomial to use between T_mid and T_high
	"""
	def __init__(self, T_low=None, T_mid=None, T_high=None, a_low=np.zeros(7), a_high=np.zeros(7), **kwargs):
		super().__init__(**kwargs)
		self.T_low = T_low
		self.T_mid = T_mid
		self.T_high = T_high
		self.a_low = a_low
		self.a_high = a_high
```

Similarly to the [statistical thermodynamic models](#adding-a-statistical-thermodynamic-model), the empirical models have the methods `get_CpoR`, `get_HoRT`, `get_SoR`. As an example, `get_CpoR` is shown below:

```python
def get_CpoR(self, Ts):
	"""
	Calculate the dimensionless heat capacity

	Parameters
		Ts - float or (N,) ndarray
			Temperature(s) in K
	Returns
		float or (N,) ndarray
			Dimensionless heat capacity
	"""
	#Testing if Ts is a single value or an array
	try:
		iter(Ts)
	except TypeError:
		#Cannot be iterated over and therefore is a single value
		a = self.get_a(T=Ts) #Determines whether to use a_low or a_high
		CpoR = get_nasa_CpoR(a=a, T=Ts)
	else:
		#Can be iterated over and therefore is an array
		CpoR = np.zeros_like(Ts)
		for i, T in enumerate(Ts):
			a = self.get_a(T) #Determines whether to use a_low or a_high
			CpoR[i] = get_nasa_CpoR(a=a, T=T)
	return CpoR
```

## Testing
In order to reduce errors, unit tests should be written for any new code created. Write tests you create in the tests folder using the [unittest library](https://docs.python.org/3/library/unittest.html). Before pushing, you can run all the unit tests by typing `python -m unittest` in a command line prompt when the current working directory is the tests folder. A sample output is shown below.

```
python -m unittest
.........................
----------------------------------------------------------------------
Ran 25 tests in 0.020s

OK
```