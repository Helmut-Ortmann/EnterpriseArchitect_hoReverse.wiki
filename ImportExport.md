# Import and Export

For standards like 

* SPICE
* Functional Safety (e.g. ISO 26 62 2)

you need to establish traceability with e.g. Requirement Engineering and Test.

## Import Formats


*  [Import](ImportExport)
   *  [ReqIF Import](ReqIf)
   *  [Structured XML](ImportStructuredXml)
   *  [DOORS *.csv import](ImportDoorsCsv)



## Example

![](images/DoorsCsvExample.png)

## Features

*  Structured list
*  Import Specification
   *  Import type
   *  EA Elementtype + &Lt;Stereotype>>
   *  Packages to import
   *  EA State of new created elements
   *  Advanced
      *   Package deleted elements
      *   Identifier instead of name (configurable)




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