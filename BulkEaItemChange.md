# Bulk EA Item change

You want to change

- Stereotypes
- Tagged Values 

of Diagram Elements


## Procedure

1. Update settings.json, chapter  '"BulkItems" :'
2. Select Elements to change 
4. Run


## Pictures

![](images/BulkChangeStart.png)

![](images/BulkChangeResult.png)

## Settings.json

The %appdata%Roaming\ho\hoReverse\Settings.json contains the rules to change elements and what to set.

### Parameter

#### Name

The name in the Do-Menu.

#### Description

The tooltip in the Do-Menu

#### TypesCheck

A list of Types for which the changes to apply. Types and Stereotypes are AND combined.
 
#### StereotypesCheck

A list of Stereotypes for which the changes to apply. Types and Stereotypes are AND combined.

#### StereotypeApply

List of Stereotypes to set. You may use full names of the form:

-  namespace::name

#### TaggedValueApply

List of tagged Values to set. You may use full names of the form:

-  namespace::name

### Example

      // Bulk changes of EA elements
      //
      // TypesCheck: The EA-Types to apply the bulk change
      // StereotypeCheck:The Stereotypes to apply the change
      // StereotypesApply:   Comma separated list of Stereotypes to set, you may use full qualified named like 'ZF_LE::LE Action'
      // TaggedValuesApply:  The Tagged Values to set, you may use full qualified named like 'ZF_LE::LE Action::Criticality' 
      "BulkItems" :
      [
    	 {
    "Name"  : "Action ASIL B",
    "Description"   : "Set Stereotype and ASIL B for Action", 
    "TypesCheck": ["Action"],
    "StereotypesCheck"  : [""],
    "StereotypesApply"  : ["ZF_LE::LE Action"], 
    "TaggedValuesApply" : [ {"Name" : "ZF_LE::LE Action::Criticality", "Value" : "ASIL B" } ]
    },
    	  {
    "Name"  : "Activity ASIL B",
    "Description"   : "Set Stereotype and ASIL B for Activity", 
    "TypesCheck": ["Activity"],
    "StereotypesCheck"  : [""],
    "StereotypesApply"  : ["ZF_LE::LE Activity"], 
    "TaggedValuesApply" : [ {"Name" : "ZF_LE::LE Activity::Criticality", "Value" : "ASIL B" } ]
    },
    {
    "Name"  : "Action ASIL C",
    "Description"   : "Set Stereotype and ASIL C for Action", 
    "TypesCheck": ["Action"],
    "StereotypesCheck"  : [""],
    "StereotypesApply"  : ["ZF_LE::LE Action"], 
    "TaggedValuesApply" : [ {"Name" : "ZF_LE::LE Action::Criticality", "Value" : "ASIL C" } ]
    },
    {
    "Name"  : "Activity ASIL C",
    "Description"   : "Set Stereotype and ASIL C for Activity", 
    "TypesCheck": ["Activity"],
    "StereotypesCheck"  : [""],
    "StereotypesApply"  : ["ZF_LE::LE Activity"], 
    "TaggedValuesApply" : [ {"Name" : "ZF_LE::LE Activity::Criticality", "Value" : "ASIL C" } ]
    }
    	
      ]

## References

- [Create Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityFromOperation)
- [FAQ](FAQ)
- [Home](home)
- [Generate Include](GenInclude)
- [Generate Function](GenFunction)
- [Insert Activity Composition](InsertActivityComposition)
- [Generate Attributes](GenAttributes)
- [Insert Code](InsertCode)
- [Insert Final](InsertFinal)
- [Insert Merge](InsertMerge)
- [Insert &#91;no&#93; Merge](InsertNoMerge)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki)
- [Pattern](Pattern)
- [Read Text from Node](ReadText)
- [S](SeparateFromSelected) Separate from selected
- [SA](SeparateContextNode) Separate All /context Node
- [Tips](Tips)
- [Update Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/UpdateParameter)
- [Write &#91;&#93; Guard](WriteEmptyGuard)
- [Write &#91;N&#93; Guard](WriteNoGuard)
- [Write &#91;Y&#93; Guard](WriteNoGuard)
- [Write Text to Node](WriteText)

