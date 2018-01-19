# Analyze C/C++ Code

If you want your model to match your implementation you have the following possibilities:

-  Search in Code 
-  Use hoReverse to map model to code
   -   Required Interfaces
   -   Provides Interfaces


## Background

### VS Code Symbol Database

The code editor VC Code has a powerful [C/C++ Symbol Database](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). The Analyze features of hoReverse allow you to use this information to better model and understand your C/C++ code.

Find the insides of your C/C++ code and relate it your technical EA-Model. The main features are:

- Analyze the [Provided and Required Interfaces](#analyze-provided-and-required-interfaces-for-an-ea-component) of your EA Component
- Analyze [all Functions](#analyze-all-functions), regardless whether they are redefined by macros

These are just examples leveraging the possibilities of EA by the features of [C/C++ for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).  

### LSP (Language Server Protocol)

Microsoft has defined a standard protocol, [LSP, Language Server Protocol](https://microsoft.github.io/language-server-protocol/),  to get symbols and more from arbitrary languages. There are a lot of  free available language servers and tools to query code for symbols and more.

Currently I use:

- [CQuery](https://github.com/jacobdufault/cquery) 
  -   Language Server for C/C++
- [csharp-language-server-protocol](https://github.com/OmniSharp/csharp-language-server-protocol)
  -   C# language server protocoll to easily access a Language Server by C# Code (EA-Addin).

If you are interested in leverage the power of programming languages in the context of EA contact me.

## Major features

-   Find in C/C++ Code
    - Implementation
    - Macros and the association to Implementation
    - Provided and Required Interfaces for Component/Class
    - Where the implementation is used outside the Component/Module-Context   
-	Multiple Filter
    -    AND
    -    NOT
-   Grid view
    -   Free sorting
    -   Column width 
-   [Print Screen](#print-screen)  	

![](images/Analyze1.png)

## Analyze Provided and Required Interfaces for an EA Component

**Procedure:**

-  Menu C-DB
-  Select Component or Class
-  Right Click
-  Show Provided / Required Functions
 
![](images/AnalyzeComponent1.png)



## Analyze all Functions

**Procedure:**

-  Menu C-DB
-  Show all Functions

![](images/AnalyzeFunctions.png)

## Print Screen

![](images/AnalyzepPrint.png)

**Procedure:**

-  Menu File, Print

## Filter

![](images/ComponentAnalyzer.png)

You can filter the columns of the grid by:

-  **Interface** Function/Interface name
-  **Implemntation** Function Name if redefined by macros, if not than blank
-  **FileName** File name
-  **FilePath** File path 
-  **FileNameCallee** File name of the calling file
-  **FilePathCallee** File path of the calling file



hoReverse visualize the names to use in filters as tooltips of the grid headers. Everything is case insensitive.

Rules:

-  The filters are case insensitive
-  All filters are combined 'AND'
-  Arbitrary filter
   -   ( myArbitraryFilter )
   -   E.g.: ( Interface = 'myCFunction' AND NOT FileName '*dummy*')
-  Standard filter  
   -   Standard filters refer to one grid colums  
   -   Standard filters contains a Wildcard ('*') at the end
   -   You can add a Wildcard ('*' at the beginning of the filter String)
   -   You can precede a 'NOT ' to inverse logic 
   -   Locate a Wildcard only at the beginning 

Examples (not case sensitive):

-  **NOT %GEN**: Not includes a 'GEN' 
-  ***GEN**: Includes a 'GEN' 
-  **GEN**: Starts with 'GEN'
-  **(FileName LIKE '*Mockuo' AND Interface NOT LIKE '*dummy*' )** 

See also [Microsoft syntax description](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396).

### Typical error

- '*my*String' isn't allowed
   - Wildcards are allowed at the beginning or at the end
   - hoReverse puts the Wildcard always at string end.

# Background

[C/C++ for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) is a great editor for C/C++.  It also provides an SQLite database about all your C/C++ Code symbols. 

![](images/SymbolDatabase.png)

You can expore the symbols by:

-  hoReverse with the connection to the EA Model
-  Query Editor which can SQLite
-  VS Code Editor
-  [LINQPad](https://www.linqpad.net/), Powerful, for SQL and more!!


# Troubles

In case of trouble reset the VS Code Symbol Databases by deleting the content of the folder:

-  C:\users\\&lt;user>\AppData\Roaming\Code\User\workspaceStorage\

You than have to open a C/C++ file with VS Code to make sure that VS Code recreates the Symbol database.


# References

-  [C/C++ VS Code Plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
-  Tools for Analyze
   -  [grepWin: Search like grep](https://sourceforge.net/projects/grepwin/)  
   -  [LINQPad](https://www.linqpad.net/)
   -  [Regex: Test+Reference](http://regexstorm.net/)

