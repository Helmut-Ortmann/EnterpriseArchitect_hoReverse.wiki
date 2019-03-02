# ReqIF Information

More helps on [Helpers](ReqIF_Helpers).

Get information of file(s) or folders with:

* *.reqif
* *.reqifz
* Validate reqif format

like

* Specification name
* Identifier
* Description
* Last changed
* Count of requirements
* Count of requirements with links to other requirements

## Selection

If you want to select the folder choose the folder selection in the file dialog.

![ReqIF information](images/ReqIfInfo01.png)

## Example

![ReqIF information](images/ReqIfInfo02.png)

## References

* [Tutorial Export](ReqIF_Export_Tutorial)
* [Tutorial Import](ReqIF_Import_Tutorial)
* [Eclipse ProR](http://www.eclipse.org/rmf/)
* [Eclipse ProR](http://www.eclipse.org/rmf/)
* [Import & Export](ImportExport)
* [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
* [Show nested Requirements](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/ShowNestedElements)
* [ReqIF.academy](https://reqif.academy/)
* [Helpers](ReqIF_Helpers)
* [ReqIF in DOORS](https://www.ibm.com/support/knowledgecenter/de/SSYQBZ_9.6.0/com.ibm.doors.administering.doc/topics/c_aboutRIF.html)
* [ReqIF Studio, the free ReqIF Editor & a lot more](http://formalmind.com/tools/studio/)
* [ReqIF Test data](https://hudson.eclipse.org/rmf/job/rmf.develop.luna/lastSuccessfulBuild/artifact/test-data/) (Eclipse)
* [ReqIF Information](ReqIF_Info) of a file or folder with *.reqif or *.reqifz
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