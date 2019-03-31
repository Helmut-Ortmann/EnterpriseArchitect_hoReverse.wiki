# hoReverse Home

New:

- [ReqIF Import](ReqIf)
- [ReqIF Roundtrip](ReqIF_Roundtrip)
- [ReqIF Export](ReqIF_Export)
- [ReqIF Export Tutorial](ReqIF_Export_Tutorial)
- [ReqIF Import Tutorial](ReqIF_Import_Tutorial)
- [ReqIF Information](ReqIF_Info), [Validate](ReqIF_Info)
  of a file or folder with *.reqif or *.reqifz

Requirements from DOORS & co via [ReqIF](https://www.omg.org/spec/ReqIF/About-ReqIF/). 

See [ImportExport](ImportExport) and [ReqIF Roundtrp](ReqIF_Roundtrip) for all supported formats. With the ReqIF format you may establish bi-directional traceability according to [SPICE](https://en.wikipedia.org/wiki/ISO/IEC_15504).
![ReqIF Example](images/ReqIfExample.png)

hoReverse is a workbench to ease reverse Engineering of C/C++ into EA (Enterprise Architect). It helps you make a model out of existing C/C++ code. The major focus is to make Activity Diagrams out of code and link it to the static architecture.

In essence, it helps you to produce a Functional Safety compliant detailed design on the basic of Activity Diagrams, Classes, Interfaces with Operations and Attributes. All the model elements are linked together to make maintainable models.

Because in embedded I like the concept of Ports there are a lot of features to boost the work with ports.

![Example Generate](images/ExampleGenerate.png)

## History

In a lot of embedded C/C++ projects with EA I missed functionality to create and maintain:

- Architecture
- Detailed Design from Code
- Activity Diagrams to model module behavior

Especially the requirements of safety (ASIL D or SIL 3) projects forced me to do dull work with a lot of errors and frustrating reviews or to find something to make it run more smoothly.

That was the start of hoReverse. By the time it grows and in current projects I'm able to make a decent detailed design from Code with not too much manual work.

Is this all according to theory or the processes?

Let's discuss it, but it works.

## Example: Create Activity from Opertion

Select Class, Operation and generate the Activities for every Operation with:

- Activity
- Activity Diagram
- Parameter
- Stereotype

![](imagesR/CreateActivityForOperationCommand.png)
![](imags/CreateActivityForOperation.png)

If the operation has changed just [Update](UpdateParameter) it or them.

## Functions

- A lot of hoTools functionality
  - [Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityForOperation)
  - [Line Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Linestyle) 
  - [Bulk change of diagram elements](BulkEaItemChange) 
- C-Code
- Code Activity handling
  - [ActC](InsertActivityComposition) **Act**ivity **C**omposition  
    - [F](InsertFinal) **F**inal
    - [I **I**nsert](InsertCode) bulk code
    - [WT](WriteText) Write Text
    - [Act Activity](InsertActivity)
    - [M](InsertMerge) Merge
    - [nM](InsertNoMerge) [**n**o] Merge
    - [RT](ReadText) Read Text
    - [&#91;N&#93;](WriteNoGuard) [no]Guard
    - [&#91;Y&#93;](WriteYesGuard) [yes]Guard
    - [&#91;&#93;](WriteEmptyGuard)  [empty]Guard
    - [SA](SeparateContextNode)  **S**eparate node **a**ll
    - [S](SeparateFromSelected) **S**eparate selected from context
  - Code static design (Class, Interface, Port)
    - [Generate data](GenAttributes)
    - [Create Typedef](TypedefStruct)
    - [Generate Functions](GenFunction)
    - [Update Operation in Action](UpdateOperation)
    - [Gen Comp. Ports](GenerateComponentPorts)
    - [Hide all Ports](PortShow)
    - [Show all Ports](PortShow)
    - [Gen Includes](GenInclude)
    - [Set Macro](Macro)
    - [Add Macro](Macro)
    - [Del Macro](Macro)
  - Import
    - [ReqIF (DOORS & co)](ReqIf)
    - DOORS *.csv
    - structured xml for tests & co (similare ReqIF, in development)
  
- General
  - Navigation
    - Static <--> Behavior
    - Type
    - Usage
  - Services on Toolbar
  - Searches on Toolbar 
- Link static design and behavior together
- Extensible

And a lot more!

## References

- [Bulk change of diagram elements](BulkEaItemChange) 
- [FAQ](FAQ)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki)
- [Implemtation](Implementation)
- [Insert Code](InsertCode)
- [Insert Attributes](InsertAttributes)
- [Menu File](MenuFile)
- [Menu Do](MenuDo)
- [Menu Code](MenuCode)
- [Menu Version Control](MenuVersionControl)
- [Model Activity](ModelActivity)
- [Pattern](Pattern)
- [ReqIF, Doors & co.](ReqIf)
- [Tips](Tips)
