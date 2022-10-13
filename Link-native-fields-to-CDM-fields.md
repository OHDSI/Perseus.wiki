## Start field mapping
To start field mapping: 
* Use double click on a pair of native and cdm tables 
* Or "Go To Link Fields" button 
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsStart.gif"  height="600"/>

## Direct mapping
The value from the source field will be moved to the CDM field as it is without modification.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsDirect.gif"  height="600"/>

## Constant
The entered value will be used in the CDM field
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsConst.gif"  height="600"/>

## Sql functions
The entered SQL function will be applied to the source field value prior to the transition to the CDM field

### Visual mode 
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsSqlVisual.gif"  height="600"/>

### Manual mode 
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsSqlManual.gif"  height="600"/>

## Vocabulary lookup
A configured lookup will be used for mapping value from the source field to concept ID prior to the transition to the CDM field
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsLookup.gif"  height="600"/>

***

<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsLookup2.gif"  height="500"/>

## Mixed
An SQL function transformation can be used together with Vocabulary lookup transformation
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsMix.gif"  height="600"/>

## Fields groups
Use ctrl key to select multiple source fields and create a group
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsGroups.gif"  height="600"/>

## Clone
Fields settings can be cloned (fields mappings will be copied to the new clone). A CDM entity will be created for each clone.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsClone.gif"  height="600"/>

## Condition
You can add a condition for each clone; the CDM entity will be created only when the entered condition expression is TRUE.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsCondition.gif"  height="600"/>

## Similar fields
Fields with the same names are available in Similar tab. All actions with the similar fields will be repeated on the corresponding fields.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsSimilar.gif"  height="600"/>

## Concept configuration
Concept configuration dialog is for main concepts (condition occurrence, procedure occurrence, drug exposure concepts...). 
Main concept has:
* Source value - original(native) value, original value + sql transformation or constant
* Concept Id - original(native) value, original value + sql transformation or constant or lookup (source to standard) 
* Source Concept Id - lookup (source to source)
* Type Concept Id - original(native) value, original value + sql transformation or constant

**What is concept?**
In CDM data tables the content of each record is fully normalized and represented through Concepts. Concepts are stored in Event tables with their CONCEPT_ID values, which are foreign keys to the CONCEPT table, which serves as the general reference table. All CDM instances use the same CONCEPT table as a reference of the Concepts, which together with the Common Data Model is a key mechanism of interoperability and the foundation of the OHDSI research network.

For each concept field a separate CDM entity will be created.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsConcept.gif"  height="600"/>
