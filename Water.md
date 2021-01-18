### Table-of-contents
1. [Alkalinity](#Alkalinity)
1. [Water Hardness](#Water-hardness)
1. [Total soluble solids](#Total-soluble-solids)
1. [Residual chlorine](#Residual-chlorine)
1. [Chloride](#Chloride)
1. [Oxigen consumed](#Oxigen-consumed)

### Alkalinity
This function calculates the water Alkalinity and the Alkalinity provided from hydroxide, carbonate and bicarbonate per litter of water. The program will ask the user:

* H2SO4 molarity
* H2SO4 correction factor
* Volume spent with phenolphthalein in ml
* Volume spent with methyl orange in ml
* Water volume used in ml

#### Equations

_total spent = volume spent with phenolphthalein + volume spent with methyl orange_


| Titulation result | Hydroxide | Carbonate | Bicarbonate |
|-------------------|-----------|-----------|-------------|
| P = 0             | 0         | 0         | T           |
| P < 1/2 T         | 0         | 2P        | T - 2P      |
| P = 1/2 T         | 0         | 2P        | 0           |
| P > 1/2 T         | 2P - T    | 2 (T - P) | 0           |
| P = T             | T         | 0         | 0           |

* P = Volume spent with phenolphthalein
* T = total spent

#### Code
```Python
def alcalinity (H2SO4_concentration, H2SO4_fc, volume_spent_with_phenolphthalein, volume_spent_with_methyl_orange, water_volume_used):
    """
    Function to calculate the water alcalinity in mg of CaCO3/L. The result is a list with
    the alcalinity of carbonate in the 0 position, bicarbonate in the 1 position and 
    hydroxide in position 3
    """
    total_spent = volume_spent_with_phenolphthalein + volume_spent_with_methyl_orange
    if volume_spent_with_phenolphthalein == 0:
        hydroxide = 0
        carbonate = 0
        bicarbonate = total_spent

    elif volume_spent_with_phenolphthalein < (total_spent / 2):
        hydroxide = 0
        carbonate = 2 * volume_spent_with_phenolphthalein
        bicarbonate = total_spent - (2 * volume_spent_with_phenolphthalein)

    elif volume_spent_with_phenolphthalein == (total_spent / 2):
        hydroxide = 0
        carbonate = 2 * volume_spent_with_phenolphthalein
        bicarbonate = 0

    elif volume_spent_with_phenolphthalein > (total_spent / 2):
        hydroxide = (2 * volume_spent_with_phenolphthalein) - total_spent
        carbonate = 2 * (total_spent - volume_spent_with_phenolphthalein)
        bicarbonate = 0

    elif volume_spent_with_phenolphthalein == total_spent:
        hydroxide = total_spent
        carbonate = 0
        bicarbonate = 0


    water_alcalinity = []
    carbonate_alcalinity = ((H2SO4_concentration * H2SO4_fc * carbonate * 100) * 1000) / water_volume_used
    bicarbonate_alcalinity = ((H2SO4_concentration * H2SO4_fc * bicarbonate * 100) * 1000) / water_volume_used
    hydroxide_alcalinity = ((H2SO4_concentration * H2SO4_fc * hydroxide * 100) * 1000) / water_volume_used
    water_alcalinity.append(carbonate_alcalinity)
    water_alcalinity.append(bicarbonate_alcalinity)
    water_alcalinity.append(hydroxide_alcalinity)

    return water_alcalinity
```
[Back to the top](#Table-of-contents)

### Water-hardness
This function calculates the water hardness mg of CaCO3 per litter of water. The program will ask the user:

* EDTA_standard
* Quantity of CaCO3 neutralized by EDTA
* EDTA molatity
* EDTA correction factor
* Volume of EDTA used
* Sample volume in ml

#### Equations
_sample CaCO3 = ((volume of EDTA used * EDTA correction factor) * quantity of CaCO3 neutralized by EDTA) / (EDTA standard * EDTA correction factor)_

_CaCO3 per liter = (sample CaCO3 * 1000) / sample volume)_

#### Code
```Python
def waterHardness (EDTA_standard, quantity_of_CaCO3_neutralized_by_EDTA, EDTA_molatity, EDTA_fc, volume_of_EDTA_used, sample_volume):
    """
    Function to calculate water hardness in mg CaCO3/L of water.
    EDTA_standard = EDTA volume required to complex standard 1g / L CaCO3 solution
    """
    sample_CaCO3 = ((volume_of_EDTA_used * EDTA_fc) * quantity_of_CaCO3_neutralized_by_EDTA) / (EDTA_standard * EDTA_fc)
    CaCO3_per_liter = getPercentage (sample_CaCO3 * 10, sample_volume)
    return CaCO3_per_liter
```
### Total-soluble-solids
This function calculates the total soluble solids in mg per litter of water. The program will ask the user:

* Capsule tare in grams
* Sample volume in ml
* Total weight after dry in mg

#### Equations
_sample soluble solids = total weight after dry - capsule tare_
_soluble solids per liter = (sample soluble solids * 1000) / sample volume)_

#### Code
```Python
def totalSolubleSolids (capsule_tare, sample_volume, total_weight_after_dry):
    """
    This function returns the total sluble solids in mg/L of water
    """
    sample_soluble_solids = total_weight_after_dry - capsule_tare
    soluble_solids_per_liter = getPercentage (sample_soluble_solids * 10, sample_volume)
    return soluble_solids_per_liter
```
[Back to the top](#Table-of-contents)

### Residual-chlorine
this function to calculate the residual chlorine in chlorine grams per liter. The program will ask the user:

* Na2S2O3 molarity
* Na2S2O3 correction factor
* Na2S2O3 volume used in ml
* Sample volume in ml

#### Equations
_Na2S2O3 mols = Na2S2O3 molarity * Na2S2O3 correction factor * Na2S2O3 volume used_

_chlorine mols = Na2S2O3 mols / 2_

_sample chlorine grams = chlorine mols * 70_

_chlorine grams per liter = (sample chlorine grams * 1000) / sample volume_

#### Code
```Python
def residualChlorine (Na2S2O3_molarity, Na2S2O3_fc, Na2S2O3_volume_used, sample_volume):
    """
    Function to calculate the residual chlorine in chlorine grams per liter
    """
    Na2S2O3_mols = Na2S2O3_molarity * Na2S2O3_fc * Na2S2O3_volume_used
    chlorine_mols = Na2S2O3_mols / 2
    sample_chlorine_grams = chlorine_mols * 70 # 70 is the molecular weight of chorine
    chlorine_grams_per_liter = getPercentage(sample_chlorine_grams * 10, sample_volume)
    return chlorine_grams_per_liter
```

[Back to the top](#Table-of-contents)

### Chloride
This function calculates the mg of chloride per litter of water. the program will ask the user:

* AgNO3 molarity
* AgNO3 correction factor
* AgNO3 volume_used in ml
* Sample volume in ml

#### Equations
_mols of AgNO3 = AgNO3 molarity * AgNO3 correction factor * AgNO3 volume used_

_chloride mili grams = mols of AgNO3 * 35.5_

_chloride mili grams per liter = (chloride mili grams * 1000) / sample volume_

#### Code
```Python
def chloride (AgNO3_molarity, AgNO3_fc, AgNO3_volume_used, sample_volume):
    """
    Function to calculate the chloride mili grams per liter
    """
    mols_of_AgNO3 = AgNO3_molarity * AgNO3_fc * AgNO3_volume_used
    chloride_mili_grams = mols_of_AgNO3 * 35.5 # 35.5 is the molecular weight of chloride
    chloride_mili_grams_per_liter = getPercentage (chloride_mili_grams * 10, sample_volume)
    return chloride_mili_grams_per_liter
```
[Back to the top](#Table-of-contents)

### Oxigen-consumed
This function calculates the oxigen consumed in mg of O2 per litter of water. The program will ask the user:

* sample_volume
* KMnO4 molarity
* KMnO4 correction factor
* KMnO4 volume used in ml
* Na2C2O4 molarity
* Na2C2O4 correction factor
* Na2C2O4 volume used in ml
* second KMnO4 molarity
* second KMnO4 correction factor
* second KMnO4 volume used in ml

#### Equations
_mols KMnO4 = KMnO4 molarity * KMnO4 corretion factor * KMnO4 volume used_

_mols Na2C2O4 = Na2C2O4 molarity * Na2C2O4 correction factor * Na2C2O4 volume used_

_second mols KMnO4 = second KMnO4 molarity * second KMnO4 correction factor * second KMnO4 volume used_

_mols of Na2C2O4 neutralized = (5 * second mols KMnO4) / 2_

_mols of Na2C2O4 avalible = mols Na2C2O4 - mols of Na2C2O4 neutralized_

_mols of KMnO4 that reacted with avalible Na2C2O4 = (2 * mols of Na2C2O4 avalible) / 5_

_mols KMnO4 avalible = mols KMnO4 - mols of KMnO4 that reacted with avalible Na2C2O4_

_mols of O2 producted = (mols KMnO4 avalible * 5) / 4_

_O2 miligrams = mols of O2 producted * 32_

_O2 mili grams per liter = (O2 miligrams * 1000) / sample volume_

#### Code
```Python
def consumedOxigen (sample_volume, KMnO4_molarity, KMnO4_fc, KMnO4_volume_used, Na2C2O4_molarity, Na2C2O4_fc, Na2C2O4_volume_used, second_KMnO4_molarity, second_KMnO4_fc, second_KMnO4_volume_used):
    """
    Function to calculate the O2 consume in water in mg/L
    """
    mols_KMnO4 = KMnO4_molarity * KMnO4_fc * KMnO4_volume_used
    mols_Na2C2O4 = Na2C2O4_molarity * Na2C2O4_fc * Na2C2O4_volume_used
    second_mols_KMnO4 = second_KMnO4_molarity * second_KMnO4_fc * second_KMnO4_volume_used
    mols_of_Na2C2O4_neutralized = (5 * second_mols_KMnO4) / 2
    mols_of_Na2C2O4_avalible = mols_Na2C2O4 - mols_of_Na2C2O4_neutralized
    mols_of_KMnO4_that_reacted_with_avalible_Na2C2O4 = (2 * mols_of_Na2C2O4_avalible) / 5
    mols_KMnO4_avalible = mols_KMnO4 - mols_of_KMnO4_that_reacted_with_avalible_Na2C2O4
    mols_of_O2_producted = (mols_KMnO4_avalible * 5) / 4
    O2_miligrams = mols_of_O2_producted * 32
    O2_mili_grams_per_liter = getPercentage (O2_miligrams * 10, sample_volume)
    return O2_mili_grams_per_liter
```
[Back to the top](#Table-of-contents)