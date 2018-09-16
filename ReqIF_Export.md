# ReqIF Export

hoReverse supports [ReqIF](ReqIF) export from nested EA Elements like Requirements. It's useful to exchange Requirements with e.g.

- Customers
- Suppliers
- Test & verification



It supports:
-  Nested EA Requirements or other EA Elements
-  EA Linked Documents with graphics or Notes as simple text
-  Files defined in EA Elements (e.g. *.pdf documents)
-  Tagged values for text and enumerations

## EA: Requirement with Linked Document (*.rtf)
![](images/ReqIfExportLinkedDocument.png)

## After import in ReqIF Studio, Overview
![](images/ReqIfExportStudioOverview.png)

##  After import in ReqIF Studio,, an EA Linked Document
![](images/ReqIfExportLinkedDocumentInStudio.png)

## Embedded Files in EA

![](images/ReqIfExportEmbeddedFilesInEA.png)

## Embedded Files visualization in ReqIF Studio

![](images/ReqIfEmbeddedFiles.png)

## General
See also the generated [Tagged Value Types](reqif#tagged-value-types).

The hoReverse ReqIF [Export Specification](#export-specification) defines the ReqIF export rules.

With Export you creates a *.reqIfz file which contains all the Packages, Requirements, Tagged Values, Graphics, Files according to the [Export Specification](#export-specification).

## EA Structure

These priciples cover [Import](ReqIF_Import), [Roundtrip](ReqIF_Roundtrip), [Export](ReqIF_Export).

-  EA Package
   An EA package is a ReqIF Specification. In Doors you would name it a Formal Module
-  EA Elements are the requirements. Usually, you would use nested Elements to denote the ReqIF hierarchical structure
   -  EA standard Properties
     -  Name: ReqIF.Name, the name or short text of the requirements
     -  Notes: ReqIF.Text, the ReqIF Text in EA specification/note format
     -  Linked Document: ReqIF.Text, the reqIF Text as *.docx with images and embedded files)
     -  Alias: Possible mapping to ReqIF attribute via [Import Specification](#import-specification)
     -  Multiplicity: The ReqIF identifier
   -  Tagged Values for ReqIF Attributes
     -  EA Tagged Value Types are used for Enumerations (single-value: Enumeration, multi-value: CheckList)
     -  If no Tagged Value type exists the content is XHTML formatted
-  Trash Package: A package to move deleted Requirements into to handle existing dependencies and to remove them later



## Features

*  [ReqIF](https://www.omg.org/spec/ReqIF/About-ReqIF/) (Version 1.0, 1.1, 1.2)
*  [Import/Export specification](#import-specification) to easily re-run
   * Make groups to import a bulk of requirements with one click
*  Roundtrip
   *  Auto generate EA values like "GUID", here called macros.
*  Structured/nested [requirements](#example)
*  Images and formatting in EA 'Linked Docucuments'
*  Attributes
   *  For ReqIF [Requirement](#example) in EA Element and TaggedValues
   *  For ReqIF [Module](#module-attributes) in EA Packages
   *  For ReqIF Roundtrip in TaggedValues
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
  

## Specification of Attributes / EA tagged values for Roundtrip

Usually hoReverse maps EA Tagged Values simply to ReqIF Attributes with the same name. 

*  Atributes for Export
   *  "ExportAttrNameList": ["ReqIF.ChapterName=Alias", "ReqIF.ForeignModifiedBy=EA.GUID","ReqIF.ChapterName", "ReqIF.ForeignCreatedBy"]
   *  Macros to auto update EA Tagged Values during export
      *  = EA.GUID  // set the EA GUID, for bi-directional traceability
      *  = EA.Version
      *  = EA.Phase
      *  = EA.Status
      *  = EA.Author
      *  = EA.Created
      *  = EA.Modified
      


## Export Specification

The export specification specifies:
-  Import
-  Roundtrip
-  Grouping of imports/roundtrips
-  Mapping of columns betweem EA and the Requirement Tool.

You can edit the [Import Specification](#specify-import-specification) in Settings.json , chapter "Importer".

```Settings.json
 // - Name:            The name in the EA menu to use this particular specification  
  // - Description:     Further description visualied as tooltip in the menu description
  // - ListNo:          hoReverse imports all specifications with the same ListNo with one click in the EA Menu 
  // - InputFile:       The Path of the file to import, you have to use the extensions (*.csv, *.reqif,, *.reqifz, *.xml) depending on the particular 'ImportType'
  // - PackageGuidList: The list of Guids for the packages to import into. The compressed *.reqifz format allows/demands one GUID for each imported 'Module'. The other file types only support one GUID/package.
  //                    ["{F199A750-C7BF-4625-A95D-F4C1AF8E4900}","{157D337C-13BB-4fc0-AA10-79F0A7587C99}" ],
  // - PrefixTaggedValueTypeList
  //                    List of prefixes to use for each ReqIF module like ["ArchA_", "ArchB_"]
  // - ObjectType:      The valid EA ObjectType to create for each imported row (e.g. 'Requirement').
  // - Stereotype:      The EA Stereotype to use for each imported row (e.g. 'Functional Requirement')
  // - ImportType:      'DoorsCsv'   = Doors *.csv import format for requirements (tested with Doors 9.6)
  //                    'DoorsReqIf' = DOORS reqif format (*.reqif, *.reqifz)
  //                    'ReqIf'      = ReqIf format (*.reqif, *.reqifz)
  //                    'XmlStruct'  = Structured xml for requirements, tests or so
  // - StatusNew:       The EA status property to set for new EA element
  // - StatusChanged:   The EA status property to set for changed EA elements (only supported for ImportType 'DoorsCsv')
  // - RtfNameList      List of ReqIF attribute names to put in EA Linked Document (support of graphics)
  //                    ["Object Text",],
  // - AttrNameList     List of ReqIF attribute names to put in EA Name
  //                    ["ReqIF.ForeignID", "ReqIF.Chaptername", "ReqIF.Text"],
  // - AttrNotes        The attribute name to import into the EA property 'Note', e.g. "Object Text"
  // - ExportMappingList Map EA Properties/Tagged Value to ReqIF Attributes  ["ReqIF.Text=EA.LinkedDocument;", "ReqIF.ForeignID=EA.GUID"]
  //                    - ReqIF.Name  (default: Name)
  //                    - ReqIF.Text  (default: Linked Document, Notes)
  //                    - ReqIF.ForeignID (default: EA.GUID)
  //                    - EA.LinkedDocument
  //                    - EA.Alias
  //                    - EA.GUID (GUID of requirement or whatever EA type you use)
  //                     - EA.Note (EA Notes)
  //
  // - AliasList        List of attribute names to import into the EA property 'Alias', e.g. ["RequirementID"] or ["ReqIF.ForeignID"]
  // - WriteAttrNameList List of attribue names to export back to the ReqIF file (Implementation of ReqIF Workflow). Only Tagged values of string or xhtml are allowed.
  //                    You can use variables to autfill fields. ["MyReferenceToEA=EA.GUID"]
  //                    hoReverse supports the following autofill fields:
  //                    - EA.GUID
  //                    - EA.Created
  //                    - EA.Modified
  //                    - EA.Version
  //                    - EA.Status
  //                    - EA.Author
  //                    - EA.Phase
  // - EmbeddedFileStorageDictionary
  //                    Dictionary/Folder of ReqIF embedded files to store. If blank or empty then don't store 
  // - IdList"          Only "XmlStruct":
  //                    List of attribute names to use for ImportType "XmlStruct" as unique ID, e.g.  ["ForeignID"] 
  "Importer":
  [
```

## Example

Export three packages as ReqIF Module/Specification Tested with:
-  Linked Documents and Notes as main requirement part
-  Embedded Files like *.pdf
-  Tagged Values, also use for bidirectional traceability


```
{
         "Name"            :  "15. Export from EA 'Test_Export.reqifz'",
          "Description"     :  "Export from EA to ReqIF",
          "ListNo"          :  "15", 
          "InputFile"       :  "c:/hoData/Projects/00Current/Veoneer/ReqIF/Test.reqifz" ,
          "ExportFile"      :  "c:/hoData/Projects/00Current/Veoneer/ReqIF/Test_Export.reqifz" ,
          "RoundtripFile"   :  "c:/hoData/Projects/00Current/Veoneer/ReqIF/Test_Roundtrip.reqifz" ,
          "PackageGuidList" :  ["{2482DFA8-8498-4002-B738-EA307925D826}","{16C5B7E5-B8D0-4671-B0D2-CC3F26E854AF}","{FF51AD07-D203-495a-884B-ADAF878758FA}" ],
          "PrefixTaggedValueTypeList": ["A_", "B_","C_"],
          "ObjectType"      :  "Requirement", 
          "Stereotype"      :  "",
          "StereotypeDependency": "satisfy",
          "ImportType"      :  "DoorsReqIF", 
          "StatusNew"       :  "Proposed",
          "StatusChanged"   :  "None",
          "RtfNameList"     :  ["ReqIF.Text"],
          "AttrNameList"    :  ["ReqIF.ForeignID", "ReqIF.Chaptername", "ReqIF.Text"],
          "AttrNotes"       :  "ReqIF.Text",
          "AliasList"       :  ["ReqIF.ForeignID"],
          //"EmbeddedFileStorageDictionary" : "c:/Temp/ReqIF/Store/15/",
          "WriteAttrNameList": [ "_BlockId=EA.GUID", "_Comment","_Status","_SortingCrit"]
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
- [ReqIF Test data](https://hudson.eclipse.org/rmf/job/rmf.develop.luna/lastSuccessfulBuild/artifact/test-data/) (Eclipse)
- [Tagged Values](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/thetaggedvaluestab.html)

## Glossary

- GUID [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) used by EA to uniquely identify an object 
- MCDF Microsoft Compound Document Format (used by DOORS embedded files)
- ReqIF Roundtrip, often called ReqIF Workflow. The Standard how to exchange ReqIF requirements between two partners
- ReqIF Standard of the OMG to exchange requirements between different tools, see [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
- ReqIF Workflow: ReqIF workflow specifies how to exchange requirements between tools. Often called Roundtrip
- [SPICE](https://de.wikipedia.org/wiki/Automotive_SPICE)Process Reference Model to assess process majurity. 
- [EA Tagged Values](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/thetaggedvaluestab.html) are a UML/SysML compliant method to provide additional properties to UML/SysML elements and connectors. Here we use it to define arbitrary ReqIF Attributes to exchange with other tools.
- [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability)  