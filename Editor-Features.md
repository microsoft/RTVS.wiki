## The Editor
==========

When developing, most of your time is spent in the text editor.
R Tools provides a rich editor with functionality to help you be more productive, such as syntax highlighting, identifier and member completion, signature help, method overrides, and search and navigation.
A background analysis engine uses type inference and whole-program analysis to determine the possible types of each variable, ensuring that the information provided is accurate and up to date.

For a four minute video introduction to editing R code, see this video.  TBD: new R video

[![Getting Started Part 3: Editing](VideoThumbnails/GettingStarted03.png)](https://youtu.be/uZGZNEyyeKs?list=PLReL099Y5nRdLgGAdrb_YeTdEnd23s6Ff)

This section describes the editor features in detail.

TBD

Navigation
----------

TBD ?applicable to RTVS?

There are four ways to utilize the program analysis to help you navigate your code.
These are the navigation bar, Go To Definition, Navigate To and Find All References.

### Navigation Bar

The navigation bar is displayed at the top of each editor window and includes a two-level list of definitions.
The left dropdown contains top level class and function definitions in the current file, while the right dropdown has a list of definitions within the scope shown in the left.
As you move around in the editor, these will update to show your current context, and you can also select an entry from these lists to jump directly to in.

![Navigation Bar](Images/NavigationBar.png) 

(To show or hide the navigation bar, enable or disable Tools -> Options -> Text Editor -> R -> General -> Navigation Bar.)

### Navigate To

Navigate To can be displayed at any time by selecting the Edit -> Navigate To command or pressing Ctrl+Comma.
A search box is provided in the editor where you can type any name to see a list of possible matches in your project.
The same search is used as for completions, and so partial matches will also be displayed.
Double-clicking any name, or selecting with arrow keys and Enter, will navigate to the definition of that item.

![Navigate To](Images/NavigateTo.png)

### Go To Definition

Go To Definition is invoked through the context menu of an identifier or a keyboard shortcut, typically F12, and will open the file containing the definition of the currently selected identifier.
This works for most class, function, and variable references in your projects and external libraries, provided source code has been found by the analyzer.
If you are unable to go to a definition, it is likely that it was defined in a compiled file and there is no Python source file.

![Go To Definition](Images/GoToDefinition.png)

### Find All References

Find All References is also invoked through the context menu or by pressing its keyboard shortcut, typically Shift+F12.
It will display a list of all references to the selected symbol that were found by the analyzer, including definitions, import, accesses, and assignments.
Double-clicking on any item in this list will navigate to its location.

![Find symbol results](Images/FindAllReferences.png)

### The Object Browser

When a project is loaded, R Tools supports using the Object Browser for viewing classes defined in each module and the functions defined in those classes.
The left hand pane of the Object Browser enables you to view all of the modules defined and drill down into them.
As you do so, the right hand side updates to reflect the current class you are browsing, and the bottom right hand pane will show you any information about the method currently selected on the right hand side.

![Object browser](Images/ObjectBrowser.png)

### Outlining TBD: ?applicable?

When code is longer than a few lines, R Tools gives you the ability to collapse that code. When you work in outlined code, you can expand the sections you want to work on, collapse them when you are done, and then move to other sections. When you do not wish to have outlining displayed, you can use the Stop Outlining command to remove the outline information without disturbing your underlying code. 

You can choose to hide some code from view by collapsing a region of code so that it appears under a plus sign (+). You expand a collapsed region by clicking the plus sign. (Or you can press CTRL + M + M to collapse a region and then CTRL+ M + M to expand it again.) You can also collapse an outlining region by double-clicking any line in the region on the outlining margin, which appears just to the left of the code. You can see the contents of a collapsed region as a tooltip when you hover over the collapsed region. 

Regions in the outlining margin are also highlighted when you hover over the margin with the mouse. The default highlighting color may seem rather faint in some color configurations. You can change it in Tools, Options, Environment, Fonts and Colors, Collapsible Region.

Arbitrary regions can be defined by putting `# region` and `# endregion` comments around a block of code.

![Outlining](Images/Outlining.png)
![OutliningCollapsed](Images/OutliningCollapsed.png)