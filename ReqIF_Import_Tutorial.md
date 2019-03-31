# ReqIF Import Tutorial

It took me a while to get things working. Here you find some ideas to get the import from your beloved Requirement Tool to work.

If you have experiences or advice, don't hesitate to contact me. You may also [validate](ReqIF_Info) the ReqIF.

See:

* [Import Tutorial](ReqIF_Import_Tutorial)
* [Export Tutorial](ReqIF_Export_Tutorial)
* [Helpers](ReqIF_Helpers)
* [Validate ReqIF](ReqIF_Info)

## Quick Import

* Configure Settings.json as specified in [Import Specification](#import-specification)
* Create Folders:
  * c:/Temp/ReqIF/
  * c:/Temp/ReqIF/Store/01/
  * Copy [Doors_Import.reqifz](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/Doors_Import.reqifz) to c:/Temp/ReqIF/
* Open EA ReqIF Tutorial [ReqIfTutorial.eapx](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/ReqIfTutorial.eapx) with EA
* hoReverse Add-in: Do, Import ReqIF, 01: My ReqIF Import specification, [see picture](#ea)
* Results:
  * updated EA Model (ReqIfTutorial.eap)
  * c:/Temp/ReqIF/Store/01/..  The files which are part of the requirements
  * See the original made with DOORS [ReqIF_Import.reqifz](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/Doors_Import.reqifz) 
    * Open it in [ReqIF Studio](http://formalmind.com/tools/studio/) if you want to see the details

### GUID

You need to insert the EA Package GUID (e.g. {3EF72685-0CE0-469f-B82B-4267E494FAE4}) of the Specification/Module into the Import/Export -Specification (ExportModule1, ModuleA, ModuleB respectively). You get the Package GUID by:

EA Projekt-Browser, Select Package, Right Click, Copy / Paste, Copy Node GUID to Clipboard

### Change Settings

See: - [Settings Import, Roundtrip, Export](ReqIF_Settings)

hoRverse, File, Settings, ReqIF,....

You may need to configure the extension *.json to your favorite editor.

or Edit

```json
c:/users/<user>/AppData/Roaming/ho/hoReverse/Settings.json
````

### Result

See in EA:

* Project Browser
  * Packages
    * 2 ReqIF Modules/Specifications with Requirements
* Properties of Requirements
  * Name
  * Notes
  * Linked Documents
  * Tagged Values 
* Generated Tagged Value Types for enums (single value or multiple values)

![](images/ReqIf_Import_Example_Studio.png)

### EA

![](images/ReqIf_Import_Example.png)

![](images/ReqIf_Import_Example_Do.png)

### Tagged Value Types

For Enums you need to define Tagged Value Types:

* Ribbon: Configure, UML Types
* Tagged Value Types

![](images/ReqIf_Export_Example_TaggedValueTypes.png)

## Approach

The general approach is to import from your beloved Requirement Tool and see how hoReverse converts it into EA and its

* Tagged Values
* TaggedValue types for enums
* Linked Documents
* Notes
* Names

**Procedure**:

* DOORS: Export ReqIF (format: *.reqifz, zipped ReqIF with embedded files/images)
* ReqIF Studio:  Import ReqIF to check the ReqIF export
* EA: Create Package for Module
* EA: Get GUID from creating Package of DOORS Module
* EA: Add Import specification to settings.json and update GUID
* EA: Import
* EA: Make your EA requirements according to the imported
* EA: Add Export specification to settings.json and update GUID
* EA: Export
* DOORS: Import

## Import Specification

See: [Settings Import, Roundtrip, Export](ReqIF_Settings)

The example you find in 'Resource/':

* [EA Repository](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/ReqIfTutorial.eapx)
* [Doors_Import.reqifz](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/Doors_Import.reqifz)

Add or edit c:/users//&lt;user>/AppData/Roaming/ho/hoReverse/settings.json an entry behind:  

```json
"Importer":
  [
````

````xml
    {
          "Name"            :  "1. My ReqIF Import specification",
          "Description"     :  "My Tutorial ReqIF Import specification",
          "ListNo"          :  "1", 
          "InputFile"       :  "c:/Temp/ReqIF/Doors_Import.reqifz" ,
          "PackageGuidList" :  ["{3EF72685-0CE0-469f-B82B-4267E494FAE4}","{A6D555F6-7812-40bf-8150-EFD71F6A3121}"],
          "ObjectType"      :  "Requirement",
          "Stereotype"      :  "",
          "StereotypeDependency": "satisfy",
          "ImportType"      :  "DoorsReqIF",
          "StatusNew"       :  "Proposed",
          "RtfNameList"     :  ["ReqIF.Text"],
          "AttrNameList"    :  ["ReqIF.ForeignID", "ReqIF.Chaptername", "ReqIF.Text"],
          "AttrNotes"       :  "ReqIF.Text",
          "AliasList"       :  ["ReqIF.ForeignID"],
          "EmbeddedFileStorageDictionary" : "c:/Temp/ReqIF/Store/1/"
    }
````

## Export Specification

See: - [Settings Import, Roundtrip, Export](ReqIF_Settings)

The example you find in 'Resource/':

* [EA Repository](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/ReqIfTutorial.eapx)
* Result: [Doors_Export.reqifz](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoReverse/blob/master/Resources/Doors_Export.reqifz)

Add or edit settings.json an entry behind:  

```json
"Importer":
  [
````

````xml
    {
          "Name"            :  "02: My ReqIF Export specification",
          "Description"     :  "My Tutorial ReqIF Export specification",
          "ListNo"          :  "2",
          "ExportFile"      :  "c:/Temp/ReqIF/export.reqifz" ,
          "PackageGuidList" :  ["{B408F6F3-A1F9-47f7-8AD4-CBE2284627D1}"],
          "ObjectType"      :  "Requirement",
          "Stereotype"      :  "",
          "StereotypeDependency": "satisfy",
          "ImportType"      :  "DoorsReqIF",
          "StatusNew"       :  "Proposed",
          "EmbeddedFileStorageDictionary" : "c:/Temp/ReqIF/Store/02/"
    }
````

## Helpers

Useful to improve:

* [Helpers](ReqIF_Helpers)
* [Metrics](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Metric)

## References

* [ReqIF](ReqIF)
* [ReqIF Information](ReqIF_Info) of a file or folder with *.reqif or *.reqifz
* [ReqIF Export](ReqIF_Export)
* [ReqIF Export Tutorial](ReqIF_Export_Tutorial)
* [ReqIF Import](ReqIF_Import)
* [ReqIF Import Tutorial](ReqIF_Import_Tutorial)
* [ReqIF Roundtrip](ReqIF_Roundtrip)
* [Eclipse ProR](http://www.eclipse.org/rmf/)
* [Import & Export](ImportExport)
* [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
* [ReqIF.academy](https://reqif.academy/)
* [Helpers](ReqIF_Helpers)
* [ReqIF in DOORS](https://www.ibm.com/support/knowledgecenter/de/SSYQBZ_9.6.0/com.ibm.doors.administering.doc/topics/c_aboutRIF.html)
* [ReqIF Studio, the free ReqIF Editor & a lot more](http://formalmind.com/tools/studio/)
* [ReqIF Test data](https://hudson.eclipse.org/rmf/job/rmf.develop.luna/lastSuccessfulBuild/artifact/test-data/) (Eclipse)
* [Settings Import, Roundtrip, Export](ReqIF_Settings)
* [Tagged Values](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/thetaggedvaluestab.html)

## Naming conventiona

* .reqif for a single ReqIF XML file
* .reqifz for a ZIP achieve containing ReqIF files and additional files

## Glossary

* Attribute (ReqIF) With Attributes a Requirement may contain additional information stored in the Attributes. In EA this are Tagged Values.
* [EA Tagged Values](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/thetaggedvaluestab.html) are a UML/SysML compliant method to provide additional properties to UML/SysML elements and connectors. Here we use it to define arbitrary ReqIF Attributes to exchange with other tools.
* GUID [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) used by EA to uniquely identify an object 
* MCDF Microsoft Compound Document Format (used by DOORS embedded files)
* Package The Package which contains the requirements. In terms of ReqIF its the Specification or in DOORS the Module. 
* ReqIF Requirements Interchange Format
* ReqIF Roundtrip, often called ReqIF Workflow. The Standard how to exchange ReqIF requirements between two partners
* ReqIF Standard of the OMG to exchange requirements between different tools, see [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
* ReqIF Workflow: ReqIF workflow specifies how to exchange requirements between tools. Often called Roundtrip
* ReqIF Tool: A tool that imports/exports ReqIF compliant XML documents
* Requirements authoring tool: A tool to create and modifying requirements
* Specification In ReqIF the container which contains the requirements. In DOORS it's named 'Module'.
* [SPICE](https://de.wikipedia.org/wiki/Automotive_SPICE) Process Reference Model to assess process maturity.
* Tagged Values UML/EA measure to add values to a classifier/requirement. For enumerations EA needs Tagged Value Types (Enum or Checklist).
* [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability)  