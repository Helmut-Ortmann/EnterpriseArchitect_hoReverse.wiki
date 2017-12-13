# Analyze C/C++ Code

The code editor VC Code has a powerful [C/C++ Symbol Database](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). The Analyze features of hoReverse allows you to use this information to better model and understand your C/C++ code.

Find the insides of your C/C++ code and relate it your technical EA-Model. The main features are:

- Find the Provided and Required Interfaces of your EA Component
- Find all Functions, regardless whether they are redefined by macros

These are just examples to leverage the possibilities of EA by the features of [C/C++ for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).  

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

![](images/Analyze1.png)

## Analyze Provided and Required Interfaces for an EA Component

**Procedure:**

-  Menu C-DB
-  Select Component or Class
-  Right Click
- Show Provided / Required Functions
 
![](images/AnalyzeComponent1.png)



## Analyze all Functions

**Procedure:**

-  Menu C-DB
-  Show all Functions

![](images/AnalyzeFunctions.png)

## Background

[C/C++ for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) is a great editor for C/C++.  It also provides an SQLite database about all your C/C++ Code symbols. 

![](images/SymbolDatabase.png)

You can expore the symbols by:

-  hoReverse with the connection to the EA Model
-  Query Editor which can SQLite
-  VS Code Editor


## Troubles

In case of trouble reset the VS Code Symbol Databases by deleting the content of the folder:

-  C:\users\\&lt;user>\AppData\Roaming\Code\User\workspaceStorage\

You than have to open a C/C++ file with VS Code to make sure that VS Code recreates the Symbol database.


## References

-  [C/C++ VS Code Plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

