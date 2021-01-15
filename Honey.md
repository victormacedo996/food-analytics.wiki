### Table of contents
1. [Inverted sugar](#Inverted-sugar)
1. [Sucrose](#Sucrose)
1. [Acidity](#Acidity)
1. [Formol index](#Formol-index)

### Inverted-sugar
This function calculates the percentage (%(g/g)) of inverted sugar in honey using Fehling's method. The program will ask for the variables for the user:

* Fehling's title
* Solution spent
* Solution percentage %(g/g) (ex: 5%(g/g) = 5)

#### Equations

_inverted sugar in the expended solution = (fehlings title * 100) / expended solution_

_percentage of inverted sugar = (inverted sugar in the expended solution * 100 / solution percentage)_

#### Code
```Python
def invertedSugar (fehlings_title, expended_solution, solution_percentage):
    """
    Function to get the percentage of inverted sugar in honey
    """
    inverted_sugar_in_the_expended_solution = getPercentage(fehlings_title , expended_solution)
    percentage_of_inverted_sugar = getPercentage(inverted_sugar_in_the_expended_solution, solution_percentage)
    return percentage_of_inverted_sugar
```

### Sucrose
This function returns the percentage (g/g) of sucrose in honey. The program will ask for the variabes for the user:

* Percentage of inverted sugar pre hidrolisys
* Percentage of inverted sugar post hidrolysis

#### Equations
_inverted sugar from sucrose = inverted sugar post hidrolisys - inverted sugar pre hidrolisys_

_sucrose = inverted sugar from sucrose * 0.95_

0.95 is the convertion factor for inverted sugar to sucrose

#### Code
```Python
def sucrose (inverted_sugar_pre_hidrolisys, inverted_sugar_post_hidrolisys):
    """
    Function to calculate the sucrose percentage in honey
    """
    inverted_sugar_from_sucrose = inverted_sugar_post_hidrolisys - inverted_sugar_pre_hidrolisys
    sucrose = inverted_sugar_from_sucrose * 0.95 ## 0.95 is the convertion factor for inverted sugar to sucrose
    return sucrose
```
### Acidity
This function calculates the acidity in honey in meq/Kg. The program will ask the user:

* NaOH volume in ml
* NaOH molarity
* NaOH correction factor
* honey solution percentage (%(g/ml))
* honey solution volume in ml

#### Equations
_Eqg of NaOH = NaOH volume * NaOH molarity * NaOH correction factor_

_grams of honey = (honey solution percentage * honey solution volume) / 100_

_acidity = (Eqg NaOH * 1000) / grams of honey_

#### Code
```Python
def acidity (NaOH_volume, NaOH_molarity, NaOH_fc, honey_solution_concentration, honey_solution_volume):
    """
    Function to get acidity in honey - meq/kg
    """
    mili_eq_NaOH = NaOH_volume * NaOH_molarity * NaOH_fc
    grams_of_honey = (honey_solution_concentration * honey_solution_volume) / 100
    acidity = (mili_eq_NaOH * 1000) / grams_of_honey
    return acidity
```

### Formol-index

This function calculates the formol index in honey. The program will ask the user:
* NaOH volume in ml
* NaOH molarity
* NaOH correction factor
* Grams of honey

#### Equations
_Number of NaOH mols = NaOH volume * NaOH molarity * NaOH correction factor_

_volume = number of NaOH mols / NaOH molarity_

_formol index = (volume * 1000) / grams of honey_

#### Code
```Python
def formolIndex (NaOH_volume, NaOH_molarity, NaOH_fc, grams_of_honey):
    """
    Function to calculate the formol index in honey
    """
    number_of_NaOH_mols = NaOH_volume * NaOH_molarity * NaOH_fc
    volume = number_of_NaOH_mols / NaOH_molarity
    formol_index = (volume * 1000) / grams_of_honey
    return formol_index
```