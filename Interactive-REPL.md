## Working with the Interactive Window
---------------------
Welcome to R Tools for Visual Studio (RTVS) Preview 3!

We’re looking for your feedback! This is the final internal preview before we go public with RTVS, so please join the internal community by clicking on this [link](TBD) if you haven’t already. If you have joined our community already, feel free to send mail to rtvsdisc@microsoft.com with your feedback.

If you’re reporting a bug, oftentimes it’s helpful to send logs, which is why we’ve added a feature to RTVS to make it easy to send mail with logs automatically attached. You can use the R Tools/Feedback/Send a Frown command to send mail with attached logs to rtvsdisc@microsoft.com. 

Key new features in Preview 3:
Debugging support! Please read the notes on debugging support below
New graphical plotting device implementation, that no longer relies on R GUI support for rendering
Improved Variable Explorer and Table Viewer
History Window
Simplified experience for setting Visual Studio to Data Science window and menu layout

Please remember: this is an internal release of RTVS intended for use only by Microsoft FTEs, and is covered under the Microsoft Confidential Information Policy.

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
 
a. Typing valid R code and pressing ENTER at the end of the line will execute the code on that line.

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
 
## REPL history

a. The REPL supports history. Every line that you type and execute using the REPL is preserved in your history. Consider this example:
 

In this case your history will contain 3 entries: 3 + 3, 4 + 4, and 5 + 5.
 

b. The REPL supports navigating through history. If you have an empty input and you press the UP ARROW key, we will put the first entry in your history into the current input line:
 

c. If you press UP ARROW repeatedly, you will navigate backwards through your REPL history until you reach the first element in your history. Pressing UP ARROW once you have reached the "top" of your history has no effect:
 

d. Pressing DOWN ARROW repeatedly will navigate you forwards through your history until you reach the most recent element in your history. Pressing DOWN ARROW once you have reached the "bottom" of your history has no effect:
 

e. If you start typing something on the current line, and then press UP ARROW, the current line will be added to your history. 
 
Now press UP ARROW: 

Now press DOWN ARROW:
 
Note that what you originally typed is preserved in this case, and that we have positioned the cursor at the start of the line. TODO: start or end in this case? 
 

f. The REPL supports multi-line behavior. So if you define a function and press {, we will both auto-type } for you as well as enable smart multi-line behavior. 
 

This means that if you press the ENTER key while your cursor is positioned within the curly brace scope, we will enter multi-line mode and place the cursor at the correctly indented position:
 

TODO: If you are not on Visual Studio Update 1, you'll see this unfortunate behavior instead:

This is a bug in the VS REPL and will be fixed in Update 1 (due in Nov).


g. In multi-line mode, the ENTER key will execute the multi-line block only when it is positioned at the very end of the multi-line block:


If you want to execute the multi-line block when your cursor is not at the very end of the multi-line block, you can press CTRL-ENTER from anywhere within the multi-line block.


h. The multi-line REPL has unique behavior with respect to history. If you are within a multi-line block, the cursor arrow keys (LEFT, RIGHT, UP, and DOWN) will navigate throughout the code block, just like it were an editor window. However, if you are on the first line of a multi-line code block and press the UP ARROW key, the REPL will replace the current multi-line code block with the most recent item from history. Below you can see that the caret is positioned on the first line of the multi-line block. 
 

When I press CURSOR UP from this point, you will see that the multi-line block was replaced by "5 + 5", the most recent item from my history:
 

If I press CURSOR DOWN at this point, my original input will be restored:
 

Note that the cursor is positioned at the start of the first line, which makes it easy to reverse direction and go backwards in history with a single CURSOR UP keypress.
 

i. Now consider a case where the last two most recent entries in history are multi-line inputs:
 

If you press CURSOR UP once, you will see that the current input line now contains the sub() function definition:
 

Note that the cursor is positioned at the very end of the sub function definition. This lets a user immediately hit ENTER to execute the multi-line code block. This was done to optimize for the case of users repeatedly re-executing the same command by pressing CURSOR UP + ENTER repeatedly.

 
If you press UP ARROW two more times, you will wind up on the first line of the sub() function definition multi-line code block. If you press UP ARROW one more time, you will see the sub() function multi-line code block replaced by the add() function multi-line code block. As was the case before, notice how the cursor is placed at the very end of the add() function multi-line code block. This makes it convenient for the user to immediately hit ENTER to execute that multi-line code block.
 
Now, if you press DOWN ARROW, you will see that the cursor is on the first line of the next most recent item in history. This was done so that you can immediately go backwards in history by pressing CURSOR UP. Note that the position of the cursor will not let you go down and immediately execute the multi-line code block by pressing ENTER in this case. You can execute by either moving to the last character in the multi-line code block and pressing ENTER, or by pressing CTRL-ENTER from anywhere in the multi-line code block.
 

j. At any point in time, if you want to force navigation through history and you don't want to navigate to the top / bottom of a multi-line code block (especially annoying with large multi-line code blocks) first, press ALT+UP ARROW or ALT+DOWN ARROW. Notice that the REPL window has toolbar buttons for these as well as tooltips that will help make this feature more discoverable:


## Auto-complete behavior 

a. Typing in the REPL will trigger auto-completion as you are typing. Note that we have both the name of the function in the auto-complete drop-down, as well a brief summary of what the function does in a tool tip. Note that matches are case-sensitive.


COMPETE: RStudio shows a summary description of the function as well:


b. Auto complete suggestions are also available for members of R objects:
 

c. To accept the current highlighted suggestion while typing, press the TAB key:


d. To dismiss the autocomplete suggestions while typing, press the ESC.

e. To restore the autocomplete suggestions while typing, press CTRL-SPACE.

f. For a function completion, when you type the open parenthesis character (, we will auto-type the close parenthesis character and pop up function parameter help:


g. Since there are multiple overloads for this function, you can click the down caret with your mouse or press TODO get keystroke to get parameter help for the next overload:

 
h. You can dismiss the parameter help by pressing ESC

i. If you have dismissed the parameter help popup and you want to get it back, press CTRL-SHIFT-Spacebar to restore it.

j. If you find the parameter help is obscuring text underneath it, as can be the case in the file editor, you can press and hold the CTRL key to make the parameter help text translucent.

 
k. If you type a named parameter name with popup help showing, we will boldface and display additional information about that parameter name in the help:


l. TODO: file bug on parameter help where you type the named parameter that you switch to the correct overload page (or the first correct overload page) in the parameter help.

m. TODO: file a feature enhancement on parameter help so that if you press F1 with the popup displayed that you go to the detailed HTML doc page.

n. TODO: file a feature enhancement to see if we can make IntelliSense work with the R attach() syntax which is similar to Visual Basic's with syntax.

 
## Variable Explorer

 
a. Provides a list of all variables at global scope. So, if in the REPL you executed:
 

The variable explorer will show:
 

b. If you have a more complex R data frame defined in the REPL, you drill into the data. If you execute these commands:
 

You will see this view in the Variable Explorer:
 

Next we click on the chevron to drill into the data:


We can drill as deep as the data is nested within the data frame:
 

## Switching Scopes
----------------

The interactive window when initially started is in the scope for the main module. If you bring up the interactive window without starting a file, the module is empty. If you start a file or your project, the module contents is the starting file, as if you ran it from the command prompt. You can also view other scopes which contain user code and switch amongst them to execute code within those modules. For example, after typing `import os` a number of modules execute, and you can now switch between them using the File Scope drop down. 

Selecting a module changes the current scope, and input now executes in that module. Whenever you perform any actions such as switching scopes, a log message is written to the output window, so you can keep track of how you got to a certain state during your development. 

![Interactive Window scopes](Images/InteractiveScopes.png)

The interactive window also supports several meta commands. All meta commands start with `$`, and you can type `$` or `$help` to get a list of the meta commands. This `$module` command switches between scopes without using the dropdown when followed by the module name you'd like to switch to. Other commands include clearing the screen, running a file (which can also include `$` commands), or resetting the interactive process. The commands are also extensible via MEF (the Managed Extensibility Framework for .NET).

![Interactive Window in the UserDict scope](Images/InteractiveUserDictScope.png)

## Code Completions

The interactive window includes IntelliSense based on the live objects, unlike the code editor where only source code analysis is used. The main benefit of this is that the suggestions are always more correct in the interactive window, especially when code is being dynamically generated. The drawback is that functions which have side effects may impact your development experience, for example, logging messages may interrupt your typing. If this is a problem, you can modify the behavior.

Interactive options are available through the Python Environments window, or through Tools -> Options -> Python Tools -> Interactive Options. To control whether suggestions in the interactive window are found by executing code and optionally, by calling functions, you can change the Completion Mode.

![Completion Mode](Images/CompletionMode.png)

If "Never evaluate expressions" is selected, the normal IntelliSense engine will be used for suggestions. If "Never evaluate expressions containing calls" is selected, simple expressions such as "a.b" will be evaluated but expressions involving calls, such as "a().b", will use the normal engine. Finally, "Always evaluate expressions" will execute the complete expression to get suggestions, regardless of whether it may have side-effects.


## Sending Code to Interactive

In addition to working within the interactive window there are commands available that send selected code from the editor to the interactive window. This lets you work within the interactive window, update code in the editor, and then quickly send the updated code to the interactive window. 

![Send to Interactive menu](Images/SendToInteractive.png)

In addition to simply sending the code to the current scope in the interactive window there is also a separate command which sends the code to the defining module. This command will search the interactive process to find the module that matches the current file being edited. If the command finds the correct module, then it uses the `$module` command to switch to that module. The `$module` command becomes part of the history of the interactive window so that the interactive buffer remains as a comprehensive history of everything you've done. Then the command pastes the selection into the interactive window for evaluation. 

The end result of this in the interactive window is indistinguishable from if you had manually switched to the correct scope and pasted the text yourself.

![Send to Defining Module memu](Images/SendToDefiningModule.png)