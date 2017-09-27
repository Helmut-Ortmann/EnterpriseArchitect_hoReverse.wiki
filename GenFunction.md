# Generate Functions

hoReverse generates functions from code. It needs one or more C functions (signitures or more) to generate:

- Operation
- Returntype
- Parameter
  - Name
  - Type

hoReverse tries to assign an available type to returntype or parameter type.

After generating C-Functions you can:

-  [Create Activities from Operations](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityForOperation) 
-  [Update Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/UpdateParameter)



## Procedure

1. Select Class or Interface on the Diagram
2. Insert Code of functions (signature is enough)
2. Code, Insert function
3. hoReverse generates the functions for the code

## Pictures  


![](images/InsertFunction.png)

### Code

    void BSP_MonStkPatternChk( BSP_MON_STK_T const * const monData_lpu32 )
    u32 void L2C_BSP_MonStkMeasurement( tsL2C_BSP_MON_STK_T const * const monData_lpu32, uint32 * const free_lpu32 )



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