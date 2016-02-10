Debugging
=========

For a four minute overview of debugging R code with Visual Studio, see this video.

[![Getting Started Part 4: Debugging](VideoThumbnails/GettingStarted04.png)](https://youtu.be/bO7wpzgy74A?list=PLReL099Y5nRdLgGAdrb_YeTdEnd23s6Ff)

Visual Studio includes support for debugging applications including attaching to running processes, evaluating expressions in the watch and immediate windows, and inspecting local variables, step in, out, and over statements, set the next statement, and breaking on exceptions. With Python Tools for Visual Studio installed, all of this functionality is available for R projects.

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