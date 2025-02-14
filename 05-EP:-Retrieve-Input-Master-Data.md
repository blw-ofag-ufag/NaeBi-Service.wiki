# Input Master Data Explained
NaeBi-Service master data (NMD) can be retrieved by using GET-endpoints described in the [openAPI-documentation](https://rf-vp.agate.ch/digiflux/naebi/naebiservice-backend/q/openapi?format=json).  Where input type from calculation request body is specified as **id** or **code** (see Object Structure Descriptions in [Calculate a Planning Balance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance)), information is based on NMD. NMD are arrays containing a unique identifier, standing for an entry. This unique identifier is either a **number** (id) or a **string** (code). 

## Purpose of Input Master Data
1. Providing input data for defined **id** or **code** inputs in calculation request body
2. Providing multi language description for Frontend display 
3. Providing detailed information of data for better understanding of business logic

## Source of Master Data
NMD is based on the following sources:
- [Agrammon](https://agrammon.ch/), an ammonia calculation method used for standardized swiss wide evaluation of ammonia emission in farming.
- [EPPO](https://gd.eppo.int/), a global database providing data of animal and plant characteristics.  
- [GRUD](https://www.agroscope.admin.ch/agroscope/de/home/themen/pflanzenbau/ackerbau/Pflanzenernaehrung/grud.html), scientifically proven principles for fertilizing agricultural crops in Switzerland, providing animal nutrient excretion and plant nutrient requirement information.  
- [Nachweis Plus](https://agridea.abacuscity.ch/de/A~1608~1/2~230200~Shop/Software/Pflanzenbau/NACHWEIS-Nachweispflicht-Einzelverarbeitung/Deutsch/Einzellizenz), a pre-NaeBi-Service version of a nutrient balance calculation software, providing information for correct logic implementation.
- [GMF-Guidance](https://github.com/blw-ofag-ufag/digiFLUX/wiki), a pre-NaeBi-Service Guidance document for calculation of grassland-based milk and meat production.
- [Additional Modules Guidance](https://github.com/blw-ofag-ufag/digiFLUX/wiki), a pre-NaeBi-Service Guidance document for IMPEX and LK calculation.
- [SuiBi-Guidance](https://github.com/blw-ofag-ufag/digiFLUX/wiki), a pre-NaeBi-Service Guidance document describing calculation of the SuiBi.
- [NäBi](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/01-Home), the calculation service itself, for data which is specific for the nutrient calculation and is not accessible from other sources.

Wherever available, NMD has been formatted to the existing eCH standards. 

## Examples of Input Master Data

### Example 1
`typesofmanurerecyclingproduct`

In this example, the unique identifier is the attribute `typeOfManureRecyclingProduct`, which is used as calculation input for instance for the objects [`supply`](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance#nutrientCyclefarmManureTradingsupply) and [`dispense`](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance#nutrientCyclefarmManureTradingdispense).

1. Unique identifier for calculation input: string `typeOfManureRecyclingProduct`, **code** type 
2. Multi language description in enum `descriptor`
3. Properties and business logic:  
  a. `matterState`: the matter state of the product  
  b. `productFamilyType`: the product family of the product  
  b. `manureRecyclingProductCategory`: the manure recycling product category of the product  

```yaml
[{
        "descriptor": {
            "designation_deu": "Mist",
            "designation_eng": "Mist",
            "designation_fra": "Mist",
            "designation_ita": "Mist"
        },
        "manureRecyclingProductCategory": "FARM_MANURE",
        "matterState": "SOLID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "MANURE"
    }, {
        "descriptor": {
            "designation_deu": "Gülle",
            "designation_eng": "Gülle",
            "designation_fra": "Gülle",
            "designation_ita": "Gülle"
        },
        "manureRecyclingProductCategory": "FARM_MANURE",
        "matterState": "LIQUID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "SLURRY"
    }, {
        "descriptor": {
            "designation_deu": "Gärgülle",
            "designation_eng": "Gärgülle",
            "designation_fra": "Gärgülle",
            "designation_ita": "Gärgülle"
        },
        "manureRecyclingProductCategory": "FARM_MANURE",
        "matterState": "LIQUID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "FERMENTED_SLURRY"
    }, {
        "descriptor": {
            "designation_deu": "Gärgut Flüssig",
            "designation_eng": "Gärgut Flüssig",
            "designation_fra": "Gärgut Flüssig",
            "designation_ita": "Gärgut Flüssig"
        },
        "manureRecyclingProductCategory": "RECYCLING",
        "matterState": "LIQUID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "DIGEST_LIQUID"
    }, {
        "descriptor": {
            "designation_deu": "Gärgut Fest",
            "designation_eng": "Gärgut Fest",
            "designation_fra": "Gärgut Fest",
            "designation_ita": "Gärgut Fest"
        },
        "manureRecyclingProductCategory": "RECYCLING",
        "matterState": "SOLID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "DIGEST_SOLID"
    }, {
        "descriptor": {
            "designation_deu": "Kompost",
            "designation_eng": "Kompost",
            "designation_fra": "Kompost",
            "designation_ita": "Kompost"
        },
        "manureRecyclingProductCategory": "RECYCLING",
        "matterState": "SOLID",
        "productFamilyType": "FARM_MANURE_RECYCLING",
        "typeOfManureRecyclingProduct": "COMPOST"
    }
]

```


### Example 2

`covers`

In this example, the unique identifier is the attribute `id`, which is used as calculation input for the objects [`slurryTank`](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance#nutrientCyclestorageslurryTank) and [`manurePit`](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance#nutrientCyclestoragemanurePit).

1. Unique identifier for calculation input: integer, **id** type  
2. Multi language description in enum `descriptor`  
3. Properties and business logic:  
  a. `permittedForStorageType`: describes for wich storage type input is permitted in calculation request  
  b. `explanation`: gives short explanation of the cover for better understanding

```yaml
[{
        "descriptor": {
            "designation_deu": "Keine Abdeckung",
            "designation_eng": "Keine Abdeckung",
            "designation_fra": "Keine Abdeckung",
            "designation_ita": "Keine Abdeckung"
        },
        "explanation": "",
        "id": 1,
        "permittedForStorageType": ["SLURRY_TANK", "MANURE_PIT"]
    }, {
        "descriptor": {
            "designation_deu": "Fest (Beton, Holz)",
            "designation_eng": "Fest (Beton, Holz)",
            "designation_fra": "Fest (Beton, Holz)",
            "designation_ita": "Fest (Beton, Holz)"
        },
        "explanation": "",
        "id": 2,
        "permittedForStorageType": ["SLURRY_TANK"]
    }, {
        "descriptor": {
            "designation_deu": "Perforiert",
            "designation_eng": "Perforiert",
            "designation_fra": "Perforiert",
            "designation_ita": "Perforiert"
        },
        "explanation": "",
        "id": 3,
        "permittedForStorageType": ["SLURRY_TANK"],
        "yardFloorType": "YRD_FLOOR_PERFORATED"
    }, {
        "descriptor": {
            "designation_deu": "Folien / Folienzelt",
            "designation_eng": "Folien / Folienzelt",
            "designation_fra": "Folien / Folienzelt",
            "designation_ita": "Folien / Folienzelt"
        },
        "explanation": "",
        "id": 4,
        "permittedForStorageType": ["SLURRY_TANK"]
    }, {
        "descriptor": {
            "designation_deu": "Schwimmfolie",
            "designation_eng": "Schwimmfolie",
            "designation_fra": "Schwimmfolie",
            "designation_ita": "Schwimmfolie"
        },
        "explanation": "",
        "id": 5,
        "permittedForStorageType": ["SLURRY_TANK"]
    }, {
        "descriptor": {
            "designation_deu": "Natürliche Schwimmschicht",
            "designation_eng": "Natürliche Schwimmschicht",
            "designation_fra": "Natürliche Schwimmschicht",
            "designation_ita": "Natürliche Schwimmschicht"
        },
        "explanation": "",
        "id": 6,
        "permittedForStorageType": ["SLURRY_TANK"]
    }, {
        "descriptor": {
            "designation_deu": "Abdeckung vorhanden",
            "designation_eng": "Abdeckung vorhanden",
            "designation_fra": "Abdeckung vorhanden",
            "designation_ita": "Abdeckung vorhanden"
        },
        "explanation": "Als Abdeckung gilt eine feste Abdeckung, im Sinne eines geschlossenen Behälters oder eine andere Abdeckung wie z.B. eine Folie.Abdeckungen, welche den Luftaustausch zwischen der Oberfläche des Mistlagers und der Umgebungsluft unterbinden, wie z.B. ein geschlossener Behälter oder eine andere Abdeckung wie eine reissfeste Folie.",
        "id": 7,
        "permittedForStorageType": ["MANURE_PIT"]
    }
]


```

# Overview of NMD Arrays
While there are many arrays that are provided, not all of them are directly relevant for a calculation input.  

## Explanation of NMD
NMD can be labelled as follows:
1. Data relevant vor ExBi-calculation input: **inputExBiEndPoint = 1**
2. Data relevant vor SuiBi-calculation input: **inputSuiBiEndpoint = 1**
3. Data only functioning as description of attributes within relevant input data, but not relevant for calculation: **Arrays not corresponding to 1 or 2**

| arrayName                      | explanation                                                                                                                                                                      | inputExBiEndPoint | inputSuiBiEndpoint |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|--------------------|
| substance                       | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| agronomicCropCategory           | See [eCH-0265](https://www.ech.ch/de/ech/ech-0265/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| cultivationCategory             | See [eCH-0265](https://www.ech.ch/de/ech/ech-0265/1.0.0)                                                                                                                                                                   | 0                 | 0                  |
| fodder                          | Describes all basic feedstuffs that can be used for a basic feed balance within the nutrient balance and GMF.                                                                | 1                 | 1                  |
| typeOfFeedstuffProduct          | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| typeOfManureRecyclingProduct    | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| fertiliserProductCategory       | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| productFamilyType               | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 0                 | 0                  |
| animalCategoryPRIFType          | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| animalManureExcretion           | Describes the absolute excretion mass or volume of manure and slurry per GRUD animal category. Relevant for farm-specific product calculation.                               | 0                 | 0                  |
| animalNutrientsImpexLk          | Describes the nutrient values for correction according to IMPEX and LK per GRUD animal category.                                                                             | 0                 | 0                  |
| animalGroup                     | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 0                 | 0                  |
| impexCategory                   | Describes the different IMPEX categories. One IMPEX may be calculated per IMPEX category.                                                                                    | 1                 | 1                  |
| utilisation                     | See [eCH-0266](https://www.ech.ch/de/ech/ech-0266/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| animalCategoryIMPEX             | Describes the different IMPEX animal categories. An IMPEX animal category may occur multiple times per IMPEX category.                                                      | 1                 | 1                  |
| zoologicalAnimalType            | See [eCH-0263](https://www.ech.ch/de/ech/ech-0263/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| husbandryType                   | See [eCH-0262](https://www.ech.ch/de/ech/ech-0262/1.0.0)                                                                                                                                                                   | 1                 | 1                  |
| yardFloorType                   | Categorization of yard floor types.                                                                                                                                           | 1                 | 0                  |
| yardFeeding                     | Categorization of yard feeding types.                                                                                                                                         | 1                 | 0                  |
| stableAirPurification           | Categorization of air purification systems in stables (scrubbers).                                                                                                           | 1                 | 1                  |
| stableVentilationType           | Categorization of stable ventilation systems.                                                                                                                                 | 1                 | 0                  |
| stableManureRemovalFrequency    | Categorization of manure removal intervals.                                                                                                                                  | 1                 | 0                  |
| stableWaterSupply               | Categorization of stable drinking systems.                                                                                                                                    | 1                 | 0                  |
| cover                           | Categorization of manure storage cover types.                                                                                                                                | 1                 | 1                  |
| storageMixingFrequency          | Categorization of slurry stirring frequency in manure storage.                                                                                                               | 1                 | 0                  |
| applicationTechnologyType       | Categorization of slurry application methods on the field.                                                                                                                    | 1                 | 0                  |
| applicationDuringWarmDays       | Categorization of temperature conditions during manure application.                                                                                                           | 1                 | 0                  |
| applicationIncorporationTime    | Categorization of incorporation time during manure application.                                                                                                              | 1                 | 0                  |
| applicationSoilpH               | Categorization of soil pH value.                                                                                                                                              | 1                 | 0                  |

_For difference between ExBi and SuiBi see [Difference between Extended Nutrient Balance and SuisseBilanz](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/02-Calculation-Method#difference-between-extended-nutrient-balance-and-suissebilanz)._