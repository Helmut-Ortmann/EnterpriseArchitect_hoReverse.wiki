# ReqIF Settings

## Table

| Name         | Description                           | Example                           | Type  | Impact |
| ---------    | -----------                           | -------                           | ----  | ------ |
| AliasList    | Attributes to concatenate to EA Alias | ["ReqIF.ForeignID"]               | List  | I,R    |
| AllowedOperations | Comma separated list of allowed Operations | "Export, Import,Roundtrip"        | Value  | E,I,R  |
| AttrNameList | Attributes to concatenate to EA Name  | ["ReqIF.ForeignID","ReqIF.Text"]  | List  | I,R    |
| AttrNotes    | Attribute to assign to EA Notes       |  "ReqIF.Text"                     | Value | I,R    |
| Description  | Description to show for list item in Dialog | "My lovely import list"     | Value  | E,I,R  |
| Name         | Name to show for list item in Dialog | "My lovely import list"            | Value  | E,I,R  |


!!!!not complete!!!!

## Explanation

### General

Apply the rules for JSON:

- Value : "Key": "Value"
- List : "Key": ["Value1", "Value2","Value3"]

### Impact

- I Import
- R Roundtrip
- E Export

### Attribute List

List of ReqIF-Attributes to fill an EA Property like:

- Name
- Alias

The ReqIF Attributes are concatenated and cut off after 100 characters.

Example:
 "AttrNameList"    :  ["ReqIF.ForeignID", "ReqIF.Chaptername", "ReqIF.Text"],


## Glossary

- Attribute (ReqIF) With Attributes a Requirement may contain additional information stored in the Attributes. In EA this are Tagged Values.
- [EA Tagged Values](http://www.sparxsystems.com/enterprise_architect_user_guide/14.0/modeling_tools/thetaggedvaluestab.html) are a UML/SysML compliant method to provide additional properties to UML/SysML elements and connectors. Here we use it to define arbitrary ReqIF Attributes to exchange with other tools.
- GUID [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) used by EA to uniquely identify an object 
- MCDF Microsoft Compound Document Format (used by DOORS embedded files)
- Package The Package which contains the requirements. In terms of ReqIF its the Specification or in DOORS the Module.
- ReqIF Requirements Interchange Format
- ReqIF Roundtrip, often called ReqIF Workflow. The Standard how to exchange ReqIF requirements between two partners
- ReqIF Standard of the OMG to exchange requirements between different tools, see [OMG Specification](https://www.omg.org/spec/ReqIF/About-ReqIF/)
- ReqIF Workflow: ReqIF workflow specifies how to exchange requirements between tools. Often called Roundtrip
- ReqIF Tool: A tool that imports/exports ReqIF compliant XML documents
- Requirements authoring tool: A tool to create and modifying requirements
- Specification In ReqIF the container which contains the requirements. In DOORS it's named 'Module'.
- [SPICE](https://de.wikipedia.org/wiki/Automotive_SPICE) Process Reference Model to assess process maturity.
- Tagged Values UML/EA measure to add values to a classifier/requirement. For enumerations EA needs Tagged Value Types (Enum or Checklist).
- [Traceability](https://en.wikipedia.org/wiki/Requirements_traceability)  