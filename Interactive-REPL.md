# Working with the Interactive Window (REPL)

For a three minute introduction to the R interactive Window, see this video. TBD: ?confirm this video will exist?

[![Getting Started Part 5: Interactive](VideoThumbnails/GettingStarted05Small.png)](https://youtu.be/yc2CROtTsC0?list=PLReL099Y5nRdLgGAdrb_YeTdEnd23s6Ff)

R Tools for Visual Studio includes interactive windows for each of your installed environments. Also known as REPL (Read/Evaluate/Print Loop) windows, these allow you to enter R code and see the results immediately. You can use all modules, syntax and variables, just like in an R script.

![Python Interactive window](Images/InteractiveMath.png)

To open an interactive window, bring up the [Python Environments](Python-Environments#global-environments) window (Ctrl+K, Ctrl+backtick, or View -> Other Windows -> R Interactive).

![Interactive Window link in the Python Environments window](Images/InteractiveWindow.png)

The interactive window supports executing files or the start file of your project. The text of the menu item will change depending on if you have a project opened or not. When in a project the command will be called "Execute Project in Python Interactive". When you have a file that is not part of a project, the command will be "Execute File in Python Interactive":

![Execute Project in Python Interactive menu](Images/ExecuteProjectInPythonInteractive.png)

As well as the built-in Interactive window, you can choose to use IPython if you have it installed. IPython is an advanced yet user-friendly interactive development environment that's cross-platform and has Interactive Parallel Computing features (discussed elsewhere). See [Using IPython with PTVS](Using-IPython-with-PTVS) for more information.

## REPL in general
 
a.       Typing valid R code and pressing ENTER at the end of the line will execute the code on that line.

b. All previous input and output in the REPL is read-only and cannot be changed. You can select output using the mouse and copy to the clipboard using CTRL-C. You can also right-click using the mouse and select copy from the context menu:



TODO: open bug where CTRL-C on an input line doesn't work (popup menu for copy to clipboard a workaround).

 

c. You can paste input into the REPL by using CTRL-V at an input prompt or by right-clicking and using the context menu:

 


 

d. On a single-line REPL input, pressing ENTER anywhere within that line will execute the code on that line:

 


 

e. If you are executing some code in the REPL, and you want to cancel the currently running code, you can press ESCAPE, or click on the Interrupt R button on the toolbar:
 


 

f. While you are executing code in you are building up context (i.e., global variables, function definitions, library loads etc.). This context is collectively called a Workspace, and you have the ability to load and save workspaces. To save a Workspace using a specific filename (the default is .RData), click on the Save Workspace button in the REPL:


It brings up this dialog where you can choose where to save the Workspace to:
 

g. If you want to reset that context to start over again from a clean slate, you can do so by clicking on the Reset button:
 


h. If you want to re-load a previous Workspace, you can do so using the Load Workspace button in the REPL toolbar:

This will pop up a dialog that asks you what Workspace file you want to load:
 


 

# REPL History


Switching Scopes
----------------

The interactive window when initially started is in the scope for the main module. If you bring up the interactive window without starting a file, the module is empty. If you start a file or your project, the module contents is the starting file, as if you ran it from the command prompt. You can also view other scopes which contain user code and switch amongst them to execute code within those modules. For example, after typing `import os` a number of modules execute, and you can now switch between them using the File Scope drop down. 

Selecting a module changes the current scope, and input now executes in that module. Whenever you perform any actions such as switching scopes, a log message is written to the output window, so you can keep track of how you got to a certain state during your development. 

![Interactive Window scopes](Images/InteractiveScopes.png)

The interactive window also supports several meta commands. All meta commands start with `$`, and you can type `$` or `$help` to get a list of the meta commands. This `$module` command switches between scopes without using the dropdown when followed by the module name you'd like to switch to. Other commands include clearing the screen, running a file (which can also include `$` commands), or resetting the interactive process. The commands are also extensible via MEF (the Managed Extensibility Framework for .NET).

![Interactive Window in the UserDict scope](Images/InteractiveUserDictScope.png)

Code Completions
----------------

The interactive window includes IntelliSense based on the live objects, unlike the code editor where only source code analysis is used. The main benefit of this is that the suggestions are always more correct in the interactive window, especially when code is being dynamically generated. The drawback is that functions which have side effects may impact your development experience, for example, logging messages may interrupt your typing. If this is a problem, you can modify the behavior.

Interactive options are available through the Python Environments window, or through Tools -> Options -> Python Tools -> Interactive Options. To control whether suggestions in the interactive window are found by executing code and optionally, by calling functions, you can change the Completion Mode.

![Completion Mode](Images/CompletionMode.png)

If "Never evaluate expressions" is selected, the normal IntelliSense engine will be used for suggestions. If "Never evaluate expressions containing calls" is selected, simple expressions such as "a.b" will be evaluated but expressions involving calls, such as "a().b", will use the normal engine. Finally, "Always evaluate expressions" will execute the complete expression to get suggestions, regardless of whether it may have side-effects.


<a id="SendTo" />
Sending Code to Interactive
---------------------------

In addition to working within the interactive window there are commands available that send selected code from the editor to the interactive window. This lets you work within the interactive window, update code in the editor, and then quickly send the updated code to the interactive window. 

![Send to Interactive menu](Images/SendToInteractive.png)

In addition to simply sending the code to the current scope in the interactive window there is also a separate command which sends the code to the defining module. This command will search the interactive process to find the module that matches the current file being edited. If the command finds the correct module, then it uses the `$module` command to switch to that module. The `$module` command becomes part of the history of the interactive window so that the interactive buffer remains as a comprehensive history of everything you've done. Then the command pastes the selection into the interactive window for evaluation. 

The end result of this in the interactive window is indistinguishable from if you had manually switched to the correct scope and pasted the text yourself.

![Send to Defining Module memu](Images/SendToDefiningModule.png)