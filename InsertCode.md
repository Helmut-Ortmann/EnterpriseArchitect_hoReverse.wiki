# Insert Code

Put some C-Code into the input filed. With double left click you can copy it from cliboard into the input field. 



## Procedure

1. Put some C-Code into intput field
2. Select a node in the Activity Diagram
3. Click 'I'
4. hoReverse translates the code into Nodes and connect them like   

   - Atomic Action
   - Call Action if hoReverse finds an operation
   - Switch Case
   - Connector with / without [guards]


## Example

### Switch Case
![](images/ExampleGenerate.png)

### Function
![](images/ExampleGenerate1.png)

### Pseudo Code

You can use real C code or Pseudo-Code like:

    function01(aaaa);
    
    function01(aaa,bbb);
    
    myStatement = a-5;
    
    if (a == 0)
       mymyStatement = a-6;


This generates:

![](images/CodeFromPseudoCode.png)

## Settings

### UseCallBehavior

The standard procedure is to define for a C-Function:

- Class with operation (the C-Funtion)
- Behavior as an Activity with the name of the C-Function
- Function call as a CallOperation Action

You may switch this behavior to use CallBehavior Actions instead of the usual CallOperation Action.

![](images/SettingsUseCallBehavior.png)

## References

- [Create Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/CreateActivityFromOperation)
- [FAQ](FAQ)
- [Home](home)
- [Generate Include](GenInclude)
- [Generate Function](GenFunction)
- [Insert Activity Composition](InsertActivityComposition)
- [Generate Attributes](GenAttributes)
- [Insert Code](InsertCode)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki)
- [Pattern](Pattern)
- [Settings](Settings)
- [Tips](Tips)
- [Update Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/UpdateParameter)

