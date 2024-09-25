![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/df41dd8e95ef1e5e121e41d3d6e123cb7aa12779/resources/underconstruction.svg)  
_Please note, this page is under construction_

The NäBi-Service (NBS) aims to provide a backend calculation service for Farm Management Information Systems (FMIS). The service is intended to introduce a centrally maintained and Switzerland-wide standardized calculation methodology for the SuisseBilanz (SuiBi) and to align the current calculation with the latest scientific findings.

The different functionalities of the calculation service can be called up by the FMIS via specific Rest API endpoints. 

# The functionalities of the NBS:
1. [Calculate a Planning Balance](https://github.com/blw-ofag-ufag/NaeBi-Service/wiki/03-EP:-Calculate-a-Planning-Balance)
2. [Calculate a Control balance](#2-Calculate-a-Control-Balance)
3. [Retrieve master data for calculation input](#Retrieve-master-data-for-calculation-input)
4. Retrieve digiFLUX-core data for calculation input
5. Validate input data for calculation with transaction data from digiFLUX-core
6. Save results of control balance in digiFLUX-core
7. Change status of saved control balance in digiFLUX-core
8. View calculation results of saved control balance in digiFLUX-core

**Important:**

This wiki does not define the mandatory SuisseBilanz (SuiBi) inputs which are specified by the Ordinance on direct payments. This wiki solely describes the functions of the NBS, its API-endpoints and the required request body arrays, objects and fields which are necessary for the correct functionality. 

# Conventions and Terminology

## Naming Convention of API-Body

### eCH compliance

If attributes of API-request and response body JSON-sctructure are defined in Swiss eCH-data standard, both terminology and object structure origin from the following eCH standards:

[1. Hofdaten und Anwendung Betriebsmittel](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-03-08_eCH-0262_V1.0.0_Datenstandard_Agrardaten_Hofdaten.pdf)

[2. Betriebsmittel](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-02_07_eCH-0263_V1.0.0_Datenstandard_Agrardaten_Betriebsmittel.pdf)

[3. Flächen und Kulturen](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-02_07_eCH-0265_V1.0.0_Datenstandard_Agrardaten_Fl%C3%A4chenKulturen.pdf)

[4. Nutztierhaltung](https://www.ech.ch/sites/default/files/imce/eCH-Dossier/eCH-Dossier_PDF_Publikationen/Hauptdokument/STAN_d_DEF_2024-05-06_eCH-0266_V1.0.0_Datenstandard_Agrardaten_Nutztierhaltung_%C3%84nderungen.pdf)

### NBS specific Naming Convention
1. Flags in JSON-request and response body are characterized by an auxillary verb such as "has" or "is"
2. Percentage input or output variables are characterized by the words "proportion", "content" or defined by a `unit` entry

## Terminology of Explanations

**Terminology for Input Description**

| term        | meaning                                                                                                   |
|-------------|-----------------------------------------------------------------------------------------------------------|
| mandatory   | Input is mandatory if object body is not empty. If input is not given an   error is generated.            |
| optional    | Input is optional if object body is not empty. If input is not given no   error is generated.             |
| forbidden   | Input is not allowed and will generate error if declared.                                                 |
| conditional | In certain conditions input is mandatory or forbidden. If conditions are   not met an error is generated. |
| dependency  | Input possibility depends on input of other items.  If conditions are not met an error is   generated.    |

# Main architectural properties
NBS persists only of a backend layer. There is neither a frontend nor a database layer allowing FMIS to provide frontend solutions for customers. Subsequently NBS does not store any calculation results. However, dontrol balances can be transmitted from NBS to the digiFLUX-core service via API-endpoint, in order to be persisted. 
