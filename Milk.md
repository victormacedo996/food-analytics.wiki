### Table-of-contents
1. [Lactose](#Lactose)
1. [Acidity](#Acidity)
1. [Fat percentage](#Fat-percentage)
1. [Total soluble solids](#Total-soluble-solids)
1. [Non fat solids](#Non-fat-solids)

### Lactose
This function calculates the percentage of lactose in grams per 100ml of milk using the Fehling's method. The program will ask the user:

* Fehlings title
* Milk solution percentage 
* Solution spent in ml

#### Equations
_inverted sugar in the expended solution = (fehlings title * 100) / solution spent_

_percentage of inverted sugar = (inverted sugar in the expended solution * 100) / milk solution percentage_

_lactose percentage =  percentage of inverted sugar * 1.39_

#### Code
```Python
def lactose (fehlings_title, milk_solution_percentage, solution_spent):
    """
    This function return the percentage of lactose
    """
    inverted_sugar_in_the_expended_solution = getPercentage(fehlings_title, solution_spent)
    percentage_of_inverted_sugar = getPercentage(inverted_sugar_in_the_expended_solution, milk_solution_percentage)
    lactose_percentage =  percentage_of_inverted_sugar * 1.39 # 1.39 is the convertion factor of glicose for lactose
    return lactose_percentage
```

[Back to the top](#Table-of-contents)

### Acidity
This function calculates the milk acidity in Dornic degrees or in percentage of lactic acid. The program will ask the user:

* NaOH_molarity
* NaOH correction factor
* NaOH volume spent
* Milk volume in ml

#### Equations
_mol lactic acid = (NaOH molarity * NaOH correction factor * NaOH volume spent) / 1000_

_grams of latic acid = mol lactic acid * 90_

_percentage of latic acid = (grams of latic acid * 100) / milk volume_

_dornic degree = ((percentage of latic acid * 10) / 100) * 1000_

#### Code
```Python
def acidity (NaOH_molarity, NaOH_fc, NaOH_volume_spent, milk_volume):
    """
    This fuction calculates the milk acidity in ºDornic
    Function usage: x, y = acidity (0.1, 1.0233, 9.7, 50)
    x = 17.866818000000002 dornic degrees
    y = 0.17866818 percentage of latic acid (g/100ml)
    """
    mol_lactic_acid = (NaOH_molarity * NaOH_fc * NaOH_volume_spent) / 1000 # mmol to mol convertion
    grams_of_latic_acid = mol_lactic_acid * 90 # 90 is the molecular weight of the lactic acid
    percentage_of_latic_acid = getPercentage(grams_of_latic_acid, milk_volume)
    dornic_degree = ((percentage_of_latic_acid * 10) / 100) * 1000 # Dornic degree is mg/10ml
    return dornic_degree, percentage_of_latic_acid 
```
[Back to the top](#Table-of-contents)

### Fat-percentage
This function determines the fat content by the Gerber tactobutirometer in percentage of fat. The program will ask the user:

* Tactobutirometer reading
* Sample weight

#### Equations
_lipids percentage = (tactobutirometer reading * 11.3) / sample weight_

#### Code
```Python
def fatpercentage (tactobutirometer_reading, sample_weight):
    """
    Determination of the fat content by the Gerber tactobutirometer
    This function returns the percentage of lipids
    """
    lipids_percentage = (tactobutirometer_reading * 11.3) / sample_weight # 11.3 is a constant
    return lipids_percentage
```

[Back to the top](#Table-of-contents)

### Total-soluble-solids
This function calculates the total soluble solids using the Fleishmann formula. The program will ask the user:

* Percentage of fat
* Density

#### Equations
_total soluble solids = (1.2 * percentage of fat) + 2.665 * ((100 * density) - 100)_

#### Code
```Python
def totalSolubleSolids (percentage_of_fat, density):
    """
    This function return the total soluble solids using the Fleishmann formula
    """
    total_soluble_solids = (1.2 * percentage_of_fat) + 2.665 * ((100 * density) - 100)
    return total_soluble_solids
```

[Back to the top](#Table-of-contents)

### Non-fat-solids
This function calculates the percentage of non fat solids. The program will ask for the user:

* Percentage of total soluble solids
* Fat percentage

#### Equations
_percentage of non fat solids = percentage of total soluble solids - fat percentage_

#### Code
```Python
def nonFatSolids (percentage_of_total_soluble_solids, fat_percentage):
    """
    This function return the percentage of non fat solids
    """
    percentage_of_non_fat_solids = percentage_of_total_soluble_solids - fat_percentage
    return percentage_of_non_fat_solids
```
[Back to the top](#Table-of-contents)