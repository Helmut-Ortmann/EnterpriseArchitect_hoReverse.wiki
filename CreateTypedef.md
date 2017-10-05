# Create Struct, Typedef, Enum

You want to generate or update a typedef from C-Code:

- Structure
- Union
- Enum

## Procedure


### Generate beneath Classifier

1. Select Classifier(es) like Class, Interface to generate typedef beneath
2. Insert C-Code into input field 
3. Code, Create typedef struct/union
4. hoReverse creates or updates the typedef beneath the selected classifier which owns the typedef.

### Update Typedef

1. Select Typedef to update (struct, union, enum)
2. Insert C-Code into input field 
3. Code, Create typedef struct/union/typedef
4. hoReverse updates the typedef.


![](images/CreateTypedef1.png)

## Struct

### EA

![](images/CreateTypedef4.png)
### Code

    typedef struct
    {
    	uint32  el1;  /*  brief External referenced by..*/
    	sint32  el2;  /*  brief External referenced by..*/
    	uint64  el3;  /*   brief External referenced by..*/
    } myStruct;

## Union

### EA

![](images/CreateTypedef2.png)

### Code

    typedef union
    {
	    teL_CODE_Core0Core0; // Core 1
	    teL_CODE_Core1Core1; // Core 2
	    teL_CODE_Core2Core2;
   
    } tu_CmdCode;

### Enumeration



#### EA Enum

![](images/CreateTypedef2.png)

#### Code
    typedef enum
    {
        E_HAM00 = HAMMING_DIST_0,   /* my Hamming code 0   */
    	E_HAM01 = HAMMING_DIST_1,   /* my Hamming code 1*/
    	E_HAM02	= HAMMING_DIST_2,   /* my Hamming code 2 */
    	E_HAM03	= HAMMING_DIST_3,   /* my Hamming code 3*/
    	E_HAM04	= HAMMING_DIST_4,   /* my Hamming code 4*/
    } my_haming_e;



## Pictures  

![](images/PortShow1.png)
![](images/PortShow2.png)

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
- [Hide / Show Port](PortShow)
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