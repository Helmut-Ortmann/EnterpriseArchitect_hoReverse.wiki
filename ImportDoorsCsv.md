# Import DOORS csv

Import DOORS spreadsheets as EA structured requirements or what type or &Lt;stereotype&Gt; you like.

![](images/DoorsCsvExample.png)

## Import Formats


*  [Import](ImportExport)
   *  [ReqIF Import](ReqIf)
   *  [Structured XML](ImportStructuredXml)
   *  [DOORS *.csv import](ImportDoorsCsv)

## Features

*  Structured list
*  [Import Specification](#import-specification)
   *  Import type
   *  EA Elementtype + &Lt;Stereotype>>
   *  Packages to import
   *  EA State of newly created elements
   *  Advanced
      *   Package: Deleted Requirements
      *   Identifier instead of name (configurable)


## Pictures

### Menu Do

![](images/DoorsCsvDoMenu.png)





### Import Specification

You can edit the [Import Specification](#specify-import-specification) in Settings.json , chapter "Importer". See also: [Example](#Example)

```Settings.json
// Importer settings to import ReqIf, DoorsCsv, DoorsReqIF, xmlStruct into EA packages:
// - Specify import rules to import a type of file into one or more EA Packages.
// - see class: 'FileImportSettingsItem'
//
// Rules: 
// - A File path may be written with either '\', or '/'
//
// Settings:
// - Name:            The name in the EA menu to use this particular specification  
// - Description:     Further description visualied as tooltip in the menu description
// - ListNo:          hoReverse imports all specifications with the same ListNo with one click in the EA Menu 
// - InputFile:       The Path of the file to import, you have to use the extensions (*.csv, *.reqif,, *.reqifz, *.xml) depending on the particular 'ImportType'
// - PackageGuidList: The list of Guids for the packages to import into. The compressed *.reqifz format allows/demands one GUID for each imported 'Module'. The other file types only support one GUID/package.
// - ObjectType:      The valid EA ObjectType to create for each imported row (e.g. 'Requirement').
// - Stereotype:      The EA Stereotype to use for each imported row (e.g. 'Functional Requirement')
// - ImportType:      'DoorsCsv'   = Doors *.csv import format for requirements (tested with Doors 9.6)
//                    'DoorsReqIf' = DOORS reqif format (*.reqif, *.reqifz)
//                    'ReqIf'      = ReqIf format (*.reqif, *.reqifz)
//                    'XmlStruct'  = Structured xml for requirements, tests or so
// - StatusNew:       The EA status property to set for new EA element
// - StatusChanged:   The EA status property to set for changed EA elements (only supported for ImportType 'DoorsCsv')
  "Importer":
  [
```

### Example

```
"Importer":
  [
      {   // *.csv
          "Name"            :  "1. Import *.csv Requirements from Doors",
          "Description"     :  "Use EA Multiplicity as DOORS absolute number",
          "ListNo"          :  "1", 
          "InputFile"       :  "c:/hoData/Knowledge/ReqIF/csv/Requirements.csv" ,
          "PackageGuidList"     :  ["{F1D2E81B-F934-434c-8E7B-864579E8D92E}"] ,
          "ObjectType"      :  "Requirement", 
          "Stereotype"      :  "",
          "ImportType"      :  "DoorsCsv", 
          "StatusNew"       :  "Proposed",
          "StatusChanged"   :  "Change" 
      },
      {   // *.csv
          "ListNo"          :  "1", 
          "InputFile"       :  "c:/hoData/Knowledge/ReqIF/csv/FunctionalRequirements.csv" ,
          "PackageGuidList"     :  ["{51680E85-010F-459b-9848-C811BBA54C73}"] ,
          "ObjectType"      :  "Requirement", 
          "Stereotype"      :  "FunctionalRequirement",
          "ImportType"      :  "DoorsCsv",
          "StatusNew"       :  "Mandatory",
          "StatusChanged"   :  "Change" 
      },
```
## References

- [DOORS to spreadsheet](https://www.ibm.com/support/knowledgecenter/en/SSYQBZ_9.6.0/com.ibm.doors.requirements.doc/topics/t_exportspreadsheet.html)
- [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
- [ReqIF.academy](https://reqif.academy/)
- [ReqIF in DOORS](https://www.ibm.com/support/knowledgecenter/de/SSYQBZ_9.6.0/com.ibm.doors.administering.doc/topics/c_aboutRIF.html)
- [ReqIF Studio, the free ReqIF Editor & a lot more](http://formalmind.com/tools/studio/)

## Glossary

- GUID [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) used by EA to uniquely identify an object 
- MCDF Microsoft Compound Document Format (used by DOORS embedded files)
- ReqIF Standard of the OMG to exchange requirements between different tools, see [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)