# ReqIF (Requirement Interchange Format)

hoReverse allows you to [Roundtrip](ReqIF_Roundtrip) according to [ReqIF](https://www.omg.org/spec/ReqIF/About-ReqIF/) into EA packages. It supports *.reqif and compressed *.reqifz.

I've tested it with DOORS, ReqIF Studio and stuff from [ReqIF.academy](https://reqif.academy/)

![](images/RoundTripOverview.png)
![](images/ReqIfExample.png)

The ReqIF concept also allows to exchange information [Roundtrip](ReqIF_Roundtrip) with test and can establish be-directional traceability.

## Workflow

hoReverse supports ReqIF [RoundTrip/Workflow](ReqIF_Roundtrip) of ReqIF requirements. This includes bi-directional traceability according to [SPICE](https://de.wikipedia.org/wiki/Automotive_SPICE) by sending the EA-GUID of the EA model element to your requirement tool. 

The typical process:
*  Requirement Tool: Initial export
*  EA: Initial import 
*  EA: Update the EA Tagged Values which are intended for roundtrip
*  EA: Export to your Requirement Tool (ReqIF compatible)
*  Requirement Tool: Roundtrip import

## Formats

*  [RoundTrip/Workflow](ReqIF_Roundtrip)
*  [Import](ImportExport)
   *  [ReqIF Import](ReqIf)
   *  [Structured XML](ImportStructuredXml)
   *  [DOORS *.csv import](ImportDoorsCsv)

## Features

*  [ReqIF](https://www.omg.org/spec/ReqIF/About-ReqIF/) (Version 1.0, 1.1, 1.2)
*  [RoundTrip/Workflow](ReqIF_Roundtrip)
*  [Import specification](#import-specification) to easily re-run
   * Specify import
   * Specify export / roundtrip
   * Make groups to import/export a bulk of requirements with one click
*  Structured/nested [requirements](#example)
*  Images and formatting in EA 'Linked Docucuments'
*  Attributes
   *  [Requirement](#example)
   *  [Module](#module-attributes)
   *  hoReverse extensions
*  Specify what you [see in EA](#example)
   * Name (which ReqIF attributes it's constructed of)
   * Alias (which ReqIF attributes it's constructed of)
   * LinkedDocument/RTF (which ReqIF attributes it's constructed of)
   * Notes (which ReqIF attribute it's constructed of) 
   * [GUID](#glossary) of package (always import in the specified package)
   * Deleted folder to see deleted requirements
   * The EA object to create (EA Object Type like 'Requirment' and the &Lt;Stereotype&Gt;)
   * The ReqIF attributes as EA Tagged Values
*  Embedded ReqIF files are stored with the EA Requirement as EA Files.
   *   DOORS: *.ole files and if *.pdf/*.wmf converted to their type
   *   [Search to find embedded files](#find-embedded-files)
  

## Procedure

### Import Requirements into EA

1. User: Export Requirements from your Requirement Tool in ReqIF format
2. User: EA Menu Do,  Import *.csv, ReqIF, Select the import from the list
3. EA: Imports the requirements in the specified EA-Packages ([see Example](#example))

### Specify Import specification

1. User: EA Menu File, Settings: ReqIF,..
2. EA: Opens Setting.json to edit the [import specifications](#import-specification)
3. User: Goto section "Importer"
4. User: Edit the import specifications
5. User: Restart EA

## Attributes

hoReverse uses the following EA items to store atrributes:

*  Name  (you can define which ReqIF attributes are combined as Name)
   *  For DOORS I usually use: Id + Name, limited to 60 characters without control character
   *  '1284 My Requirement with ID=1284'
*  Alias (you can define which ReqIF attributes are combined as Alias)
   *  For DOORS I usually use the DOORS ID
*  Linked Document to show formatting and graphics
   *  Usually Text or Heading, you can define which ReqIF attributes are combined as Alias
*  Motes (you can define which ReqIF attribute is used as Notes)
*  Multiplicity (50 character long which holds the unique identifier)
*  TaggedValues 
   *  The ReqIF attributes
*  EA Property status when newly created

[See Import Specification](#import-specification)

### Requirement Attributes

[see](#example)

### Module Requirements

hoReverse stores the module attributes as Tagged Values. [See](#module-attributes)


## Pictures

### Example

![](images/ReqIfExample.png)

### EA properties

![](images/ReqIfEaProperties.png)

### Module attributes

![](images/ReqIfModuleAttributes.png)

### Menu Do
![](images/ReqIfMenu.png)

### Menu File, Settings

![](images/ReqIfSettings.png)

### Find imported Requirements

![](images/ReqIfFindPackage.png)

## Visualize Tagged Values

hoReverse visualises most ReqIF columns as EA Tagged Values. With Tagged Value types you can define how to enter and visualise e.g. the Enumeration "State".

To do this define a Tagged Value type with the name of the Column/TaggedValue. You can do this by a profile/MDG or by EA GUI ([Configure UML Types](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/predefinedtaggedvaluetypes.html)).

To use EA [TaggedValue Types](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/predefinedtaggedvaluetypes.html) just add an EA Tagged Value type. You can do it before or after importing. The ReqIF column name is the Tagged Value Type name. 

hoReverse converts the ReqIF Attribute type into EA [TaggedValue Types](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/predefinedtaggedvaluetypes.html):

### String

Standard for all not explicitly supported types. hoReverse tries to covert XHTML into a meaningful string.

### Enumeration

#### Definition

![](images/EaTvEnumeration.png)

#### Input & Visualization 

![](images/ReqIFEnumRoundtrip.png)

![](images/ReqIFEnumMultiValueRoundtrip.png)




## Import Specification

The import specification specifies:
-  Import
-  [Roundtrip](ReqIF_Roundtrip)
-  Grouping of imports/roundtrips
-  Mapping of columns betweem EA and the Requirement Tool.

You can edit the [Import Specification](#specify-import-specification) in Settings.json , chapter "Importer".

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
// - PrefixTaggedValueTypeList The list of prefixes for EA Tagged Values. Each Modul according to PackageGuidList may get a prefix.
// - ObjectType:      The valid EA ObjectType to create for each imported row (e.g. 'Requirement').
// - Stereotype:      The EA Stereotype to use for each imported row (e.g. 'Functional Requirement')
// - ImportType:      'DoorsCsv'   = Doors *.csv import format for requirements (tested with Doors 9.6)
//                    'DoorsReqIf' = DOORS reqif format (*.reqif, *.reqifz)
//                    'ReqIf'      = ReqIf format (*.reqif, *.reqifz)
//                    'XmlStruct'  = Structured xml for requirements, tests or so
// - StatusNew:       The EA status property to set for new EA element
// - StatusChanged:   The EA status property to set for changed EA elements (only supported for ImportType 'DoorsCsv')
// - RtfNameList      ["Object Text",],
// - AttrNameList     ["RequirementID", "Object Heading", "Object Text"],
// - AttrNotes        The attribute name to import into the EA property 'Note', e.g. "Object Text"
// - RtfNameList      List of attribute names to import into the EA property 'Linked Document', e.g.  ["Object Text",]
// - AliasList        List of attribute names to import into the EA property 'Alias', e.g. ["RequirementID"] or ["ReqIF.ForeignID"]
// - AttrNameList     List of attribute names to import into the EA property 'Name', e.g.  ["RequirementID", "Object Heading", "Object Text"]
// - EmbeddedFileStorageDictionary
//                    Dictionary of embedded files to store. If blank or empty then don't store embedded files. 
//                    Embedded files are stored in the EA Element as EA Files. 
//                    DOORS: Doors stores embedded files as *.ole. Currently *.pdf and *.wmf are decoded.
// - IdList"          Only "XmlStruct":
//                    List of attribute names to use for ImportType "XmlStruct" as unique ID, e.g.  ["ForeignID"]  
  "Importer":
  [
```

## Example


```
{
          "Name"            :  "Import '_SHR_FCA.reqif' DOORS Requirements as *.reqIF",
          "Description"     :  "Use EA Multiplicity as reqIF identifier",
          "ListNo"          :  "5", 
          "InputFile"       :  "c:/Temp/SHR_FCA/_SHR_FCA.reqif" ,
          "PackageGuidList"     :  ["{39FFE3C1-1BA1-438b-AB5D-C11A53CA15E1}"] ,
          "PrefixTaggedValueTypeList": ["Mod1_"],
          "ObjectType"      :  "Requirement", 
          "Stereotype"      :  "FunctionalRequirement",
          "ImportType"      :  "DoorsReqIF",
          "StatusNew"       :  "Proposed",
          "StatusChanged"   :  "None",
          "RtfNameList"     :  ["ReqIF.Text"],
          "AttrNameList"    :  ["ReqIF.ForeignID", "ReqIF.Chaptername", "ReqIF.Text"],
          "AttrNotes"       :  "ReqIF.Text",
          "AliasList"       :  ["ReqIF.ForeignID"],
          "EmbeddedFileStorageDictionary" : "c:/Temp/ReqIF/Store/5/"

      }
```

## Search

### Find embedded files

Select the package with requirements and run the Search. It shows you all Requirements with stored embedded files.

```
select o.ea_guid as CLASSGUID, o.object_type as CLASSTYPE, pkg.name As[Package], o.name As [Requirement], f.FileName as [File Name] 
         from (t_object o
         inner join t_objectfiles f on o.object_id = f.object_id)
		 inner join t_package pkg on o.package_id = pkg.package_id
where pkg.package_id in (#Branch#)
order by 3,4

```

## Thanks

* [ReqIF#](https://reqifsharp.org/), open-source C# Library to read/write ReqIF via .NET
* [ReqIF.academy](https://reqif.academy/)
* [OpenMCDF](http://openmcdf.sourceforge.net/)


## References

- [Eclipse ProR](http://www.eclipse.org/rmf/)
- [Import & Export](ImportExport)
- [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
- [ReqIF.academy](https://reqif.academy/)
- [ReqIF in DOORS](https://www.ibm.com/support/knowledgecenter/de/SSYQBZ_9.6.0/com.ibm.doors.administering.doc/topics/c_aboutRIF.html)
- [ReqIF Studio, the free ReqIF Editor & a lot more](http://formalmind.com/tools/studio/)

## Glossary

- GUID [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) used by EA to uniquely identify an object 
- MCDF Microsoft Compound Document Format (used by DOORS embedded files)
- ReqIF Roundtrip, often called ReqIF Workflow. The Standard how to exchange ReqIF requirements between two partners
- ReqIF Standard of the OMG to exchange requirements between different tools, see [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
- ReqIF Workflow: ReqIF workflow specifies how to exchange requirements between tools. Often called Roundtrip
- [SPICE](https://de.wikipedia.org/wiki/Automotive_SPICE)Process Reference Model to assess process majurity. 
- [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability)  