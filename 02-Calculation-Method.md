## Calculation Process
The calculation method is made up of nutrient accumulation and a plant nutrient requirement calculation. The nutrient input is calculated from the animal excrements via the farmyard manure cascade and emission-modification factors as well as the supply and dispense of farmyard manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. The result of the plant nutrient requirement calculation, which is calculated using the fodder balance and information on cultivation categories, is balanced with the amount produced.


The calculation processes in the NäBi service are organised sequentially as follows:Start with the nutrient requirement calculation farmyard manure cascade & NAG, which can be preceded by additional modules such as IMPEX (import-export balance) and LK (linear correction).The plant nutrient requirement is then calculated via PNB (Plant Nutrient Requirement).Partial results of the PNB calculation are then used for the second part of the nutrient requirement calculation via EMF and NAG, before the final nutrient requirement can be balanced with the nutrient requirement.


## How to Calculate a Nutrient Balance
A nutrient balance can be calculated by using the following Rest-API-endpoints:
* Calculate a Planning Balance
* Calculate a Controlling Balance
For calculation a valid JSON-request body needs to be posted to the specific endpoint.
The result of the calculation is transmitted inside the JSON-response body after a successful post request.

## The Difference between ExBi & SuiBi

While SuiBi corresponds to the calculation methodology, which is relevant to enforcement, ExBi corresponds to the full nutrient accumulation calculation, which is not relevant to enforcement. Thus ExBi methodology can only be used to calculate a planning balance. SuiBi methodology is simplyfied by fixing certain constants and using default input values. The proof of SuiBi makes it possible to check whether parts of the requirements of the Proof of Ecological Performance (PEP) are fulfilled and thus whether the associated direct payments to the farms are released or not. 

**Important:**

This document does not define the mandatory SuiBi inputs which are specified by the Ordinance on direct payments. This document solely describes the functions of the NBS, its API-endpoints and the required request body arrays, objects and fields which are necessary for the correct funtionality. 

### General request logic

Transmitted input fields determine not only the constants which are chosen for the nutrient balance calculation but also the methodology being used for different calculation steps. Several input fields are specific for `animalCategoryPRIF` and `stableSystem`. Depending on which `animalCategoryPRIF` and `stableSystem` are chosen, different constants are chosen and alternative calculation steps will be carried out. Errors do only appear, for fields where conditions for dependency are not met or fields which are forbidden. Fields which are methodolocially not relevant for a certain `animalCategoryPRIF` or a certain `stableSystem` are simply ignored by the NBS.

e.g. ExBi
> For `stableSystem` of the `zoologicalAnimal` bovine an input for the field `stableManureRemovalFrequency` does technically make no sense, as `stableManureRemovalFrequency` is only methodologically relevant for `stableSystem` of the `zoologicalAnimal` poultry. <u>No error occurs, the field is simply ignored.</u>

> For `stableSystem` of the `zoologicalAnimal` bovine `hasStableDeepLitter` and `hasStableManureAndSlurryProduction` are both set to true. Both fields are methodologically relevant for `stableSystem` of the `zoologicalAnimal` bovine but can not be both true as the calculation method does not allow it. <u>An error occurs.</u>

### Master Data for Input

Request input types string(code) and number(id) correspond to a defined selection of master data. Every input possibility for master data can be requested from the NBS by GET-Request. For explanations how to retrieve master data see [Retrieve master data for calculation input](#Retrieve-master-data-for-calculation-input).