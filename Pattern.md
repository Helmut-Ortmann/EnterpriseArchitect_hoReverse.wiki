# Pattern

A software design patterns is a general reusable solution to a commonly occurring problem. To make work easy hoReverse supports the patterns with one click:

- ActC Make **C**omposite **Act**ivity from input text
- Act  Make **Act**ivity from input text
- 'Menu Code, Set Macro' from input text (sets the &LT;&LT;stereotype>>)
- Button Feature, Constraint, Note

## Overview

- [Brain-friendly](#brain-friendly)
- [Switch case](#switch-case)
- [#if macro](#if_macro)
- [loop](#loop)
 

## #if Macros 

You can model '#if' macros with Switch & Merge, of course. Maybe you find another more compact solution.

![](images/PatternIfMacro.png)

## Loop

In my point of view make an Activity or a Composite Activity and use the loop description as the name.

![](images/PatternLoop.png)

The Composite Activity.

![](images/PatternLoop2.png)

## Brain friendly

We work and think with our short-term memory. Most people can handle around 7 +/- 2 items at a time. Therefore try to "Hide Complexity". With Composite Activities and hoReverse, it's just a few clicks to get a brain-friendly behavior design. 

A good idea is not to put more than 9 to 11 items on an Activity Diagram. 

Also keep in mind: Critical and risky things don't stash away in the deepest corner of your model.

![](images/PatternBrainFriendly.png)

## Macros

C in embedded often use macros to make code efficient in terms of performance or CPU load.

You can model a macro:

-  Tagged Value
-  Stereotype
-  Constraint

Personally, I often use &lt;&lt;stereotypes>> to make it visible at first glance. It's also easy to search for it.

## Switch case

![](images/PatternSwitchCase.png)

## References

- [FAQ](FAQ)
- [hoTools](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki)
- [Insert Attributes](InsertAttributes)
- [Model Activity](ModelActivity)
- [Tips](Tips)
