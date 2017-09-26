hoReverse is a workbench to ease reverse Engineering of C/C++ into EA (Enterprise Architect). It helps you make a model out of existing C/C++ code. The major focus is to make Activity Diagrams of code and link it to the static architecture.

In essence, it helps you to produce a Functional Safety compliant detailed design on the basic of Activity Diagrams, Classes, Interfaces with Operations and Attributes. All the model elements are linked together to make maintainable models.

Because in embedded I like the concept of Ports there are a lot of features to boost the work.

## History

In a lot of embedded C/C++ projects with EA I missed functionality to create and maintain:

- Architecture
- Detailed Design from Code
- Activity Diagrams to model module behavior

Especially the requirements of safety (ASIL D or SIL 3) projects forced me to do dull work with a lot of errors and frustrating reviews or to find something to make it run more smoothly.

That was the start of hoReverse. By the time it grows and in current projects I'm able to make a decent detailed design from Code with not too much manual work. 

Is this all according to theory or the processes? 

Let's discuss it, but it works.


![](images/ExampleGenerate.png)


## Functions

- A lot of hoTools functionality
   - [Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityForOperation) 
   - [Line Style](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Linestyle) 
- C-Code
   - Make Operation
   - Make [Attributes](InsertAttributes), Operations, Macros, Enums, Structs,.. 
   - Make Ports from Interfaces
   - Link Interfaces to classes in case of #include
   - Make Activity Diagram, Activity from operation
   - [Model behavior in Activity Diagram](ModelActivity)
     - ActC  Composite Activity
     - F Final
     - I [Insert Code](InsertCode)
     - Write Text in selected item / connector
     - Act Activity
     - M Merge
     - nM No Merge, create Merge node and connect to selected nodes with a **[no]** guard
     - RT Read text from element/connector and write it to clipboard
     - [N] No connector, write **[no]** to connector
     - [Y] Yes connector, write **[yes]** to connector
     - []  Empty connector, write **[]space** to connector
     - SA  **S**plit nodes **a**round selected node, isolate selected node (delete flows)
     - S   **S**plit the first selected nodes from the last selected node (delete flows)
   - Model Activity diagrams 
   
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
- [Tips](Tips)
