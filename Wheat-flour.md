### Table of content
1. [Fixed mineral waste](#Fixed-mineral-waste)
1. [Acidity](#Acidity)
1. [Protein](#Protein)


### Fixed-mineral-waste

Formula to calculates the fixed mineral waste in wheat flour. It returns the fixed mineral waste in 100g of dry sample. The program will ask the user for the variables:

* Crucible tare in grams
* Sample weight in grams
* Weight after calcination in grams
* Sample humidity

#### Equations
_FMW in sample = (crucible tare + sample weight) - weight after calcination_

_FMW in 100g = (FMW in sample * 100) / Sample weight_

_FMW percentage in dry sample = (FMW in 100g * 100) / (100 - sample humidity)_

#### Code
``` Python
def fixedMineralWaste (crucible_tare, sample_weight, weight_after_calcination, sample_humidity):
    """
    Function to calculate the fixed mineral waste
    """
    FMW = (crucible_tare + sample_weight) - weight_after_calcination
    FMW_in_100g = getPercentage(FMW, sample_weight)
    FMW_percentage_in_dry_sample = getPercentage(FMW_in_100g, 100 - sample_humidity)
    return FMW_percentage_in_dry_sample
```
### Acidity

This function calculates the acidity in mg of KOH in 100g of sample. The program will ask the user the variables:

* Flour solution percentage %(g/ml) (ex: 10%(g/ml) = 10)
* Volume of flour solution used in ml
* Volume of NaOH spent in ml
* NaOH molarity
* NaOH correction factor

#### Equations
_Grams of sample = (flour solution percentage * volume of flour solution used) / 100_

_Mols of NaOH = volume of NaOH spent * NaOH molarity * NaOH correction factor_

_mg of KOH = Mols of NaOH * 56 (molecular weight of KOH)_

_KOH in 100g = (mg of KOH * 100) / Grams of sample_

#### Code
```Python
def acidity (flour_solution_percentage, volume_of_flour_solution_used, volume_of_NaOH_spent, NaOH_molarity, NaOH_fc):
    """
    Function to calculate the flour acidity in KOH/100g
    """
    quantity_of_sample = flour_solution_percentage / volume_of_flour_solution_used
    NaOH_mols_spent = volume_of_NaOH_spent * NaOH_molarity * NaOH_fc
    mass_of_KOH_mg = NaOH_mols_spent * 56 ## 56 is the molecular weight of KOH
    KOH_in_100g_of_sample = getPercentage (mass_of_KOH_mg, quantity_of_sample)
    return KOH_in_100g_of_sample
```
### Protein

This function calculates the protein in wheat flour using the Kjedahl method. The program will ask the user for the variables:

* Convertion factor for the protein 
* Sample humidity (ex: 10% = 10)
* Sample weight in grams
* Volume of HCl in erlenmayer in ml
* HCl molarity
* HCl correction factor
* Volume of NaOH spent in ml
* NaOH molarity
* NaOH correction factor

#### Equations
_number of HCl = volume of HCl in the erlenmayer * HCl molarity * HCl correction factor_

_number of_NaOH mols = volume of NaOH spent * NaOH molarity * NaOH correction factor_

_number of nitrogen mols = number of HCl mols - number of NaOH mols_

_protein mass = number of nitrogen mols * 14 * convertion factor for the protein_

_percentage of protein = ((protein mass * 100) / sample weight) / 1000_

_protein percentage in dry sample = (percentage of_ rotein * 100) / (100 - sample_humidity)_

#### Code
```Python
def protein (convertion_factor, sample_humidity, sample_weight, volume_of_HCl_in_erlenmayer, HCl_molarity, HCl_fc, volume_of_NaOH_spent, NaOH_molarity, NaOH_fc):
    """
    Function to calculate protein in dry base using kjedahl method
    """
    number_of_mols_of_HCl = volume_of_HCl_in_erlenmayer * HCl_molarity * HCl_fc
    number_of_mols_of_NaOH = volume_of_NaOH_spent * NaOH_molarity * NaOH_fc
    number_of_mols_of_nitrogen = number_of_mols_of_HCl - number_of_mols_of_NaOH
    protein_mass = number_of_mols_of_nitrogen * 14 * convertion_factor
    percentage_of_protein = getPercentage(protein_mass, sample_weight)/ 1000
    protein_percentage_in_dry_sample = (percentage_of_protein * 100) / (100 - sample humidity)
    return protein_percentage_in_dry_sample
```
