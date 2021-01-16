### Table-of-contents
1. [Sucrose by polarimetry](#Sucrose-by-polarimetry)
1. [ICUMSA colour](#ICUMSA-colour)
1. [Sucrose by Fehlings method](#Sucrose-by-fehlings-title)

### Sucrose-by-polarimetry
This function calculates the percentage of sugar (p/v) in a sugar sample using polarimetry. The program will ask the user:

* Alfa
* Volume in ml
* Tube length (dm)
* Solution concentration (%(g/ml))

#### Equations
_sample sucrose mass = (alfa * volume) / (66.5 * tube length)_

_expected sucrose grams = (solution concentration * volume) / 100_

_sucrose percentage = (sample sucrose mass * 100) / expected sucrose grams_

#### Code
```Python
from Essentials import getPercentage
def sucroseByPolarimetry (alfa, volume, tube_length, solution_concentration):
    """
    Function to calculate the % of sucrose in the analysed sucrose via polarimetry
    """
    sample_sucrose_mass = (alfa * volume) / (66.5 * tube_length) ## 66.5 is a constant
    expected_sucrose_grams = (solution_concentration * volume) / 100
    sucrose_percentage = getPercentage (sample_sucrose_mass, expected_sucrose_grams)
    return sucrose_percentage
```
[Back to the top](#Table-of-contents)

### ICUMSA-colour
This function calculates the sugar ICUMSA colour. The program will ask the user:

* Solution concentration
* Absorbance at 420nm
* Optical length

#### Equation
_ICUMSA colour = (absorbance 420nm * 1000) / ((solution concentration / 100) * optical length)_

#### Code
```Python
def icumsaColour (solution_concentration, absorbance_420nm, optical_length):
    """
    Function to calculate the ICUMSA colour of the sucrose
    """
    ICUMSA_colour = (absorbance_420nm * 1000) / ((solution_concentration / 100) * optical_length)
    return ICUMSA_colour
```

[Back to the top](#Table-of-contents)

### Sucrose-by-fehlings-title
This function calculates the percentage of sugar (p/v) using the Fehling's method. The program will ask the user:

* Fehlings title
* Expended solution in ml 
* Solution percentage in %(g/ml)

#### Equations
_inverted sugar in the expended solution = (fehlings title * 100) / expended solution_

_percentage of inverted sugar = inverted sugar in the expended solution * 100 / solution percentage_

_sucrose percentage = (342 * percentage of inverted sugar) / 360_

#### Code
```Python
def sucrosePercentage (fehlings_title, expended_solution, solution_percentage):
    """
    Function to calculate sucrose percentage in sucrose samples in %(p/v)
    """
    inverted_sugar_in_the_expended_solution = getPercentage(fehlings_title , expended_solution)
    percentage_of_inverted_sugar = getPercentage(inverted_sugar_in_the_expended_solution, solution_percentage)
    sucrose_percentage = (342 * percentage_of_inverted_sugar) / 360 ## 342 and 360 are constants
    return sucrose_percentage
```

[Back to the top](#Table-of-contents)