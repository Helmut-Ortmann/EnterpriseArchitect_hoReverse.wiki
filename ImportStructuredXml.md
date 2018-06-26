# Import structured XML

Import structured XML as EA structured requirements of what EA type or &Lt;stereotype&Gt; you like.

![](images/StructuredXmlExample.png)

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

## Example xml

The xml structure is devised to support:

*  Meta data
*  Structered items (similare to ReqIF and DOORS)
   *  Standard attributes needed for functionality
      * e.g. identifier
      * free attribute names
   *  Additional attributes
      * Free attribute names   

With the Import Specification you define the attribute names to assign to EA Properties or Tagged Values. See the [Example Import Specification](#example-import-specification)

See: [XmlStructReference.xml](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/hoServices/Doors/XmlStructReference.xml)

## Pictures

### Menu Do

![](images/DoorsCsvDoMenu.png)





### Import Specification

You can edit the [Import Specification](#specify-import-specification) in Settings.json , chapter "Importer". See also: [Example](#example-import-specification)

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
  // - RtfNameList      [],
  // - AttrNameList     ["RequirementID", "Object Heading", "Object Text"],
  // - AttrNotes        The attribute name to import into the EA property 'Note', e.g. "Object Text"
  // - RtfNameList      List of attribute names to import into the EA property 'Linked Document', e.g.  ["Object Text",]
  // - AliasList        List of attribute names to import into the EA property 'Alias', e.g. ["RequirementID"] or ["ReqIF.ForeignID"]
  // - AttrNameList     List of attribute names to import into the EA property 'Name', e.g.  ["RequirementID", "Object Heading", "Object Text"]
  // - IdList"          Only "XmlStruct":
  //                    List of attribute names to use for ImportType "XmlStruct" as unique ID, e.g.  ["ForeignID"]   
  "Importer":
  [
```

### Example Import Specification


```
"Importer":
  [
      {
          "Name"            :  "6. Import xml hierarchical (reference)",
          "Description"     :  "Import xml hierarchical",
          "ListNo"          :  "6", 
          "InputFile"       :  "c:/hoData/Development/GitHub/EnterpriseArchitect_hoReverse/hoServices/Doors/XmlStructReference.xml" ,
          "PackageGuidList"     :  ["{92184AE3-EA1E-4e5d-AA6B-F60FCAA75C94}"] ,
          "ObjectType"      :  "Requirement", 
          "Stereotype"      :  "",
          "ImportType"      :  "XmlStruct",
          "StatusNew"       :  "Proposed",
          "StatusChanged"   :  "None",
          "RtfNameList"     :  [],
          "AttrNameList"    :  ["ForeignID", "Text"],
          "AttrNotes"       :  "Text",
          "AliasList"       :  ["ForeignID"],
          "IdList"          :  ["ForeignID"]   // only ImportType: "XmlStruct"

      }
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