# Input Master Data Explained
Where input type from calculation request body is specified as **id** or **code ** (see Object Structure Descriptions in [Calculate a Planning Balance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance), information is based on naebi master data (NMD). NMD are lists containing a unique identifier, standing for an entry. This unique identifier is either a **number **(id) or a **string **(code). 

## Source of Master Data
NMD is based on the following sources:
- [Agrammon](https://agrammon.ch/), an ammonia calculation method used for standardized swiss wide evaluation of ammonia emission in farming.
- [EPPO](https://gd.eppo.int/), a global database providing data of animal and plant characteristics.  
- [GRUD](https://www.agroscope.admin.ch/agroscope/de/home/themen/pflanzenbau/ackerbau/Pflanzenernaehrung/grud.html), a global database providing animal nutrient excretion and plant nutrient requirement information.  
- [NäBi](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/01-Home), the calculation service itself, for data which is specific for the nutrient calculation and is not accessible from other sources.
- [Nachweis Plus](https://agridea.abacuscity.ch/de/A~1608~1/2~230200~Shop/Software/Pflanzenbau/NACHWEIS-Nachweispflicht-Einzelverarbeitung/Deutsch/Einzellizenz), a pre-NaeBi-Service version of a nutrient balance calculation software, providing information for correct logic implementation.
- [Produktkatalog](https://agridea.abacuscity.ch/de/A~1608~1/2~230200~Shop/Software/Pflanzenbau/NACHWEIS-Nachweispflicht-Einzelverarbeitung/Deutsch/Einzellizenz), a pre-NaeBi-Service version of a nutrient balance calculation software, providing information for correct logic implementation.

## Examples of Input Master Data
NMD 