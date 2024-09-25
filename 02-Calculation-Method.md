**Important:**

This wiki does not define the mandatory SuisseBilanz (SuiBi) inputs which are specified by the Ordinance on direct payments. This wiki solely describes the functions of the NBS, its API-endpoints and the required request body arrays, objects and fields which are necessary for the correct functionality. 

## How to Calculate a Nutrient Balance
A nutrient balance can be calculated by using the following Rest-API-endpoints:
* Calculate a Planning Balance
* Calculate a Controlling Balance  

For calculation a valid JSON-request body needs to be posted to the specific endpoint.
The result of the calculation is transmitted inside the JSON-response body after a successful post request.

## Calculation Process
The calculation method is made up of nutrient cycle and additional module calculations.

![](https://github.com/blw-ofag-ufag/NaeBi-Service/blob/main/resources/wiki_images/naebi_calculation_endpoint_process.png)  

The calculation processes in the NäBi service are organised sequentially as follows: Start with the nutrient requirement calculation farmyard manure cascade & nitrogen utilisation rate calculation, which can be preceded by additional modules such as IMPEX (import-export balance) and LK (linear correction). Subsequently plant nutrient requirement is calculated. Before the final nutrient requirement can be balanced with the nutrient requirement, correction of the calculated nutrient accumulation via emission-modifying factors is follows.

### Nutrient Cycle
The [Nutrient cycle](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCycle) is made up of nutrient accumulation and a plant nutrient requirement calculation. 

#### Nutrient Accumulation
The nutrient input is calculated from the animal excrements via the farmyard manure cascade and emission-modification factors as well as the supply and dispense of farmyard manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. 

Nutrient accumulation is calculated via the following inputs:
* [Animal Lifestock](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCycleanimalStock)
* [Animal Lifetime Performance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclelifetimePerformance)
* [Manure and Slurry Storage](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclestorage)  
* [Farm Manure Trading](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclefarmManureTrading)
* [Fertiliser Field Spreading](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclefieldSpreading) 

#### Nutrient Requirement
Plant nutrient requirement calculation, is calculated using inputs for fodder balance and information on cultivation categories. 

Nutrient requirement is calculated via the following inputs:
* [Fodder Balance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclefodder)    
* [Field Cultivation](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#nutrientCyclefieldCultivation)     

#### Nutrient Balance
Plant-available nitrogen is subsequently balanced with nutrient requirement of cultivation to result in the nutrient balance.
Nutrient accumulation and requirement are automatically balanced and do not need further input for balancing.

### Additional Modules
The [Additional Modules](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#additionalModules) calculate nutrient accumulation from animal lifestock based on either [IMPEX](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance/#additionalModulesimpex)  or LK. Additional modules can be used for the following two use cases
* Send yearly proof of IMPEX or LK to cantonal enforcement -> Calculation of additional modules without calculating nutrient cycle 
* Use result of IMPEX or LK for calculation of nutrient balance -> Calculation of additional modules in addition to calculating nutrient cycle 

## The Difference between Extended Nutrient Balance (ExBi) & SuisseBilanz (SuiBi) calculation
While SuiBi corresponds to the calculation methodology, which is relevant to enforcement, ExBi corresponds to the full nutrient accumulation calculation, which is not relevant to enforcement. Thus ExBi methodology can only be used to calculate a planning balance. SuiBi methodology is simplyfied by fixing certain constants and using default input values. The proof of SuiBi makes it possible to check whether parts of the requirements of the Proof of Ecological Performance are fulfilled and thus whether the associated direct payments to the farms are released or not. 

## Difference between Planning Balance and Control Balance

There are two different endpoints for calculating a planning balance and a control balance. The calculation methodology is made up of nutrient production and a nutrient requirement calculation. The nutrient production is calculated from the animal excrement via the farmyard manure cascade according to the Agramon model, the supply and removal of manure and the nitrogen utilisation rate of the recycled, mineral and farmyard manure produced on the pasture or applied to the field. The nutrient requirement, which is calculated using the basic forage balance and information on the basic forage, arable and specialised areas, is compared with the amount produced.

## Calculation Request Logic

### Input Validation
Transmitted input fields determine not only the constants which are chosen for the nutrient balance calculation but also the methodology being used for different calculation steps. Several input fields are specific for `animalCategoryPRIF` and `stableSystem`. Depending on which `animalCategoryPRIF` and `stableSystem` are chosen, different constants are chosen and alternative calculation steps will be carried out. Errors do only appear, for fields where conditions for dependency are not met or fields which are forbidden. Fields which are methodolocially not relevant for a certain `animalCategoryPRIF` or a certain `stableSystem` are simply ignored by the NBS.

e.g. ExBi
> For `stableSystem` of the `zoologicalAnimal` bovine an input for the field `stableManureRemovalFrequency` does technically make no sense, as `stableManureRemovalFrequency` is only methodologically relevant for `stableSystem` of the `zoologicalAnimal` poultry. <u>No error occurs, the field is simply ignored.</u>

> For `stableSystem` of the `zoologicalAnimal` bovine `hasStableDeepLitter` and `hasStableManureAndSlurryProduction` are both set to true. Both fields are methodologically relevant for `stableSystem` of the `zoologicalAnimal` bovine but can not be both true as the calculation method does not allow it. <u>An error occurs.</u>

### Master Data for Input
Request input types string(code) and number(id) correspond to a defined selection of master data. Every input possibility for master data can be requested from the NBS by GET-Request. For explanations how to retrieve master data see [Retrieve master data for calculation input](#Retrieve-master-data-for-calculation-input).

