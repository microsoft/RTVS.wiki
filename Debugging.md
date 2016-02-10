Debugging
=========

For a four minute overview of debugging R code with Visual Studio, see this video.

[![Getting Started Part 4: Debugging](VideoThumbnails/GettingStarted04.png)](https://youtu.be/bO7wpzgy74A?list=PLReL099Y5nRdLgGAdrb_YeTdEnd23s6Ff)

Visual Studio includes support for debugging applications including attaching to running processes, evaluating expressions in the watch and immediate windows, and inspecting local variables, step in, out, and over statements, set the next statement, and breaking on exceptions. With Python Tools for Visual Studio installed, all of this functionality is available for R projects.

## Debugging 

If you’re an experienced Visual Studio user, you’ll find that the debugging experience is a bit different from what you may be used to. For example, if you’re writing a C# console application, you’re used to just pressing F5 to launch your console application under control of the debugger.

In the R World, the experience is a bit different.[1] First, you must attach the debugger to the R Runtime, using the R Tools/Session/Attach Debugger command. 


In your everyday work you should use the toolbar in R Interactive, as it saves you a number of mouse clicks / keystrokes:

 
Next you need to set any breakpoints that you want to hit in the debugger..

Finally, you need to tell R to run the code that you want to debug. This is called sourcing your file. This tells the R interpreter to run the code inside the file, and since you’ve attached a debugger to the R process, execution will stop at the first appropriate breakpoint.

For example, if the code that you want to debug is at global scope (i.e., not within a function) in a file called Tutorial.R, you would:

1. Attach the debugger to R (you’ll notice that Visual Studio will change your window layout to the debugger window layout).
2. Set a breakpoint in the file – in the example below, this is on line 3.
3. Source the file – you can do this via R Tools/Session/Source R Script command, or by typing CTRL+R, CTRL+S with the input focus set to the editor.[2]


All standard Visual Studio debugger commands work, with a few known limitations. You can:
* Set, Delete, and Deactivate Breakpoints
* Step Over (F10), Step Into (F11) and Step Out (SHIFT-F11) the current line
* Continue Execution (F5)
* Inspect local variables using the Locals Window
* Inspect arbitrary expressions (that are in scope) using Watch Windows
* Stop Debugging (SHIFT-F5)

After each debugger command, you’ll also see that you are stopped at the Environment Browser prompt in the R Interactive Window.  From there, you can also issue Environment Browser commands (e.g., n for next command, or c to continue execution). 

### Known Issues in the Debugger:

* Step Out (F11) will sometimes step out of the current block scope (e.g., within a for() loop) and not out of the current function. We are working on a fix for this for a subsequent release.
* Setting a breakpoint on the first line of a function declaration doesn’t work: line 1 the example below, so don’t do this:

`   f <- function(x) {`
      `print(x + 1)`
   `}`

* We are working on adding tool tips (hover over a variable to see a tooltip display the value of the variable) for a future release.
* The Browse prompt in the R Interactive Window is frequently out of date with respect to the actual state when debugging. This manifests itself when a debugging session runs to completion, but you still see a Browse> prompt in the R Interactive Window. We are working on a fix for this in a future release.
* If you are stopped on a breakpoint you may need to press F10 multiple times to step over the line that contains the breakpoint. This is a known issue with R itself (you see similar behavior in RStudio), and we are working on a long term fix for this. You can simply turn off the breakpoint on that line and continue stepping without having to press F10 multiple times to get over that line.
* Editing the value of variables in a watch or locals window does not currently work. This will be fixed in a future release.

[1] R is different than C# because there isn’t a main() function to start debugging at. Furthermore, since there isn’t a compilation step either, you need to first tell RTVS what code you would like to debug. In this way, R is more like ASP.NET debugging, where you need to tell Visual Studio which page to start debugging at. In the Public Preview of RTVS, we’re looking to make the model more similar to the ASP.NET model to simplify things, and to allow you to return to F5-style debugging.

[2] Note that calling the standard source() function from the R Interactive Window will not work in this scenario. 

## Variable Explorer and Table View

We have greatly improved the Variable Explorer over the Preview 2. You can launch it from the R Tools/Windows/Variable Explorer menu:

 
As you can see in the Variable Explorer, if a variable can be viewed in a tabular format, you will see an icon at the far left of the Value column. Clicking on that will open that in the Table View. 

 
### Known Issues in the Variable Explorer / Table View:

-	The last column and/or last row in the Table View may be partially cut off. We are working on a fix for this in a future release.

##History Window

We now have a History window that shows all of the commands that you have typed into the R Interactive Window. If you want to “replay” a command, double-click on the line in the History Window that you want to send to the R Interactive Window. You will need to press ENTER in the R Interactive Window to actually run the command. One notable feature of the R History Window is that it supports multi-line mode (enabled by default). In this mode, we will send a multi-line statement (e.g., a function definition) in its entirety to the R Interactive Window when you double click on it:


If you don’t like this multi-line functionality, you can always turn it off by clicking on the icon on the far right of the R History toolbar. You also have the option to save your history, load a previous history from a file, send a command to the R Interactive Window or the active editor, as well as clearing all the entries in the History Window.

##Streamlined Data Scientist Window Layout Settings Command

In response to feedback, we have created a new top-level command to reset Visual Studio to a simpler set of toolbars and menus that is more appropriate for the Data Scientist workflow. You can do this through the R new Tools / Data Science Settings command:

 
--------------------------------------------------------

BELOW IS FROM PTVS - TDB: relevant?
This section provides a brief overview of debugging in Visual Studio, and details the extensions and features specific to R projects.

Basic Debugging
---------------

To access full debugging support, you generally need to be using a project. (See [Projects](Projects) for information on creating and using project.) With a project, you can associate debugging settings with your script, including a startup file and command-line arguments. These options save you from needing to start your programs from the command line. See [Debugging with a Project](#debugging-with-a-project) for information about modifying these settings, and [Debugging without a project](#debugging-without-a-project) for information on using the debugger without creating a project.

However, with or without a project, most of the same functionality is available. The following features are common to all languages in Visual Studio.

### Breakpoints

Breakpoints, as shown in the image below, are lines of code where the debugger should stop executing and allow you to investigate the program state. They can be set by clicking in the margin of the code editor, or by right-clicking on a line of code and selecting Breakpoint -> Insert Breakpoint.

Some breakpoints in Python can be surprising for those who are used to other languages. When loading a source file, Python executes the file to create any top-level class or function definitions. If a breakpoint has been set, you may find the debugger breaking part-way through a class declaration. In Python, the entire file is executable code, so this is the correct, if sometimes surprising, behavior.

![Breakpoints](Images/Breakpoints.png)

If you want to set a breakpoint that only breaks under certain circumstances, you can set a condition. To do this, set the breakpoint, then right-click on the dot in the margin and select "Condition". In this dialog, you can provide a Python expression to evaluate each time the breakpoint is hit. If the expression is not True, or has not changed, the debugging will continue executing.

![Conditional breakpoint](Images/ConditionalBreakpoint.png)

(Note that if the expression has side-effects then it may affect the behavior of your program.)

You can also set a condition against the number of times a breakpoint has been hit by selecting "Hit Count" from the combo box. For example, you may only want to break every third time, or only after a breakpoint has been hit at least 10 times.

![Hit Count breakpoint](Images/HitCountBreakpoint.png)

Rather than interrupting execution at a breakpoint, you can log a message to the Output window and continue running by checking the "Actions" checkbox. The message can contain any local state by specifying expressions in braces.

![Tracepoint](Images/Tracepoint.png)

Breakpoints can be removed by clicking on the dot in the margin, or through the Breakpoints window (Debug, Windows, Breakpoints).

### Stepping

Once you've broken into the debugger, you can step through your code one statement at a time. The step commands include Step Into, Step Over, and Step Out.

![Stepping commands](Images/StepCommands.png)

Step Into will execute the next statement and stop. If the next statement is a call to a function, the debugger will stop at the first line of the function being called. Check the Debug -> Step Into menu to find the keyboard shortcut to use to step (typically F11).

Step Over will execute the next statement, but if it is a call to a function then the entire function will be executed. This allows you to easily skip functions when you are not interested in debugging them. Check the Debug -> Step Over menu to find the keyboard shortcut (typically F10).

Step Out will execute until the end of the current function. It is useful when there is nothing else interesting in the current function. Check the Debug -> Step Out menu to find the keyboard shortcut (typically Shift+F11).

If you want to continue running, press F5. Your program will not break until the next breakpoint. Note that when you Step Over or Step Out, if the running code hits a breakpoint it will break again, even if it has not reached the end of the function.

### Inspecting values

While your program is broken in the debugger, you can view the contents of local and global variables using DataTips or the Watch windows.

To view a value using DataTips, simply hover the mouse over any variable in the editor.

![DataTips](Images/QuickTips.png)

While debugging, you can also inspect variables using the Locals, Autos and Watch windows. The Locals window (Debug -> Windows -> Locals) contains all variables that are in the current scope.

![Locals Window](Images/LocalsWindow.png)

The Autos window (Debug -> Windows -> Autos) contains variables and expressions that are close to the current statement.

![Autos Window](Images/AutosWindow.png)

The Watch windows (Debug, Windows, Watch, Watch 1-4) allow you to enter arbitrary Python expressions and view the results. These will be reevaluated for each step.

![Watch Window](Images/WatchWindow.png)

When a value being inspected is a string (`str`, `unicode`, `bytes` and `bytearray` are all considered strings for this purpose), you will see a magnifying glass icon on the right side of the value. Clicking on it will display the unquoted string value in a popup dialog, with wrapping and scrolling, which is useful for long strings. In addition, clicking on the drop-down arrow on the icon will allow you to select the visualization mode that you want to use: plain text, HTML, XML, and JSON. 

![String Visualizers](Images/DebugStringVisualizers.png)

In HTML mode, an embedded browser instance will be used to render the HTML code in the string. In XML and JSON modes, there is syntax highlighting for the corresponding markup, and you can expand and collapse individual nodes in the tree. 

![JSON Visualizer](Images/DebugStringVisualizerJson.png)

![XML Visualizer](Images/DebugStringVisualizerXml.png)

### Exceptions

If an error occurs while your program is being debugged, and you don't have an exception handler for it, the debugger will break and show you the error.

![Exception popup](Images/ExceptionPopup.png)

Now the debugger can be used to inspect the current state, including variables and the traceback. If you continue or step, the exception will continue being thrown until it is either handled or your program exits.

If you are being interrupted often by the debugger breaking on exceptions, or if the debugger is not breaking on some exceptions that you would like it to break on, you can modify the settings in the Exceptions window. On the Debug menu, click Exceptions, and expand the Python Exceptions entry. Here you can see all the exceptions that are already know and can be configured.

![Exceptions window](Images/ExceptionsDialog.png)

The checkbox for each exception controls whether the debugger *always* breaks when it is raised. You should check this box when you want to break more often for a particular exception.

By default, most exceptions will break when an exception handler cannot found in the source code. To change this behavior, right-click any exception and check or uncheck "Continue When Unhandled in User Code". You should uncheck this box when you want to break less often for an exception.

To configure an exception that does not appear in this list, click the Add button to add it. The name must match the full name of the exception.