# Input Master Data Explained
Where input type from calculation request body is specified as **id** or **code** (see Object Structure Descriptions in [Calculate a Planning Balance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance)), information is based on NaeBi-Service master data (NMD). NMD are lists containing a unique identifier, standing for an entry. This unique identifier is either a **number** (id) or a **string** (code). 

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
Example for NMB with **code** type as unique identifier: `typesofmanurerecyclingproduct`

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
In this example, the unique identifier is the string `typeOfManureRecyclingProduct`, which is used as calculation input.

Example for NMB with id **type** as unique identifier:
