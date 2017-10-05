# Insert Activity

Making a loop you can:

1. Make a [Composite Activiy](InsertActivityComposition)
2. Make an Activity and put some Actions inside it

For complex loops I prefer the Composite Activity. For small one I use the simple Activity and put some Actions inside it.

See also: [Pattern](Pattern)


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

### Insert Activity
![](images/InsertActivity1.png)

### Complete

Thw examples, one lazy without init and final and the other more complete.
![](images/InsertActivity2.png)

### Composite Activity

For contrast see the Composition Activiy.

![](images/ActivityComposition.png)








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
- [Tips](Tips)
- [Update Activity from Operation](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/UpdateParameter)

