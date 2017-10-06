# Generate Componet Ports

You want to generate Components ports with ProvidedInterfaces and RequiredInterfaces from:

-  Diagram with
  -  Component to generate for
  -  Classes the component consists of
    - Classes are linked to their implementation in C  
  -  Interfaces the component consists of
    - Interfaces are linked to their implementation in C     

![](images/GenerateComponentPort2.png)

## Procedure

1. Create Diagram 
2. Select Component
2. Click GenerateComponentPorts
4. hoReverse generates:
  - Port with ProvidedInterface for every Public Interface on the diagram (no extension '_i')
  - Port with RequiredInterface for every '#include "name.h" in the implementation (Class + Interface)


## Pictures

### Link Class / Interface to implementation

Link Classes and Interfaces to the implementation so that hoReverse can find required Interfaces.

![](images/GenerateComponentPort1.png)

### Component before generation

The Component consists of Interfaces and Classes.

![](images/GenerateComponentPort3.png)

### Component after generation

![](images/GenerateComponentPort4.png)

### Component with visualized Ports/Interfaces

![](images/GenerateComponentPort5.png)

See: 
- [Port Show](PortShow)
- [Port Hide](PortShow)









## References

- [Create Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityFromOperation)
- [FAQ](FAQ)
- [Home](home)
- [Generate Include](GenInclude)
- [Generate Function](GenFunction)
- [Insert Activity Composition](InsertActivityComposition)
- [Generate Attributes](GenAttributes)
- [Insert Code](InsertCode)
- [Insert Final](InsertFinal)
- [Insert Merge](InsertMerge)
- [Insert &#91;no&#93; Merge](InsertNoMerge)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki)
- [Pattern](Pattern)
- [Read Text from Node](ReadText)
- [S](SeparateFromSelected) Separate from selected
- [SA](SeparateContextNode) Separate All /context Node
- [Tips](Tips)
- [Update Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/UpdateParameter)
- [Write &#91;&#93; Guard](WriteEmptyGuard)
- [Write &#91;N&#93; Guard](WriteNoGuard)
- [Write &#91;Y&#93; Guard](WriteNoGuard)
- [Write Text to Node](WriteText)