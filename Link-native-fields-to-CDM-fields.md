## Start field mapping
To start field mapping: 
* Use double click on pair of native and cdm tables 
* Or "Go To Link Fields" button 
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsStart.gif"  height="600"/>

## Direct mapping
The value from the source field will be moved to the CDM field as it is without modification.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsDirect.gif"  height="600"/>

## Constant
The entered value will be used in the CDM field
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsConst.gif"  height="600"/>

## Sql functions
The entered SQL function will applied to the value from source field before move to the CDM field
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsSql.gif"  height="600"/>

## Vocabulary lookup
The configured lookup will be used for mapping value from the source field to concept ID before move to the CDM field
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsLookup.gif"  height="600"/>

## Mixed
Sql function transformation can be used together with Vocabulary lookup transformation
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsMix.gif"  height="600"/>

## Fields groups
Use ctrl key to select multiple source fields and create group
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsGroups.gif"  height="600"/>

## Clone
Fields settings can be cloned (fields mappings will be copied to the new clone). CDM entity will be created for each clones.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsClone.gif"  height="600"/>

## Condition
You can add condition for each clones, CDM entity will be created only if enteredcondition expression is TRUE.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsCondition.gif"  height="600"/>

## Similar fields
Fields with same names available in Similar tab. All actions with similar fields will be repeated on corresponding fields.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsSimilar.gif"  height="600"/>

## Concept configuration
Concept configuration dialog is for main concepts (condition occurrence, procedure occurrence, drug exposure concepts...). 
Main concept has:
* Source value - original(native) value, original value + sql transformation or constant
* Concept Id - original(native) value, original value + sql transformation or constant or lookup (source to standard) 
* Source Concept Id - lookup (source to source)
* Type Concept Id - original(native) value, original value + sql transformation or constant

For each concept field will be created separate CDM entity.
<img src="https://github.com/SoftwareCountry/Perseus/blob/master/images/LinkFieldsConcept.gif"  height="600"/>
