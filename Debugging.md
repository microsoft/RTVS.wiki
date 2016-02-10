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