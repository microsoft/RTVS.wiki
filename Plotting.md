##Plotting

a. We have support for generating R plots as part of the interactive programming experience.  Here's a command that generates a simple linear XY plot:

`> plot(1:100)`

It creates a new Visual Studio tool window (added in Preview 2) that contains the plot figure:

[Linear plot]()https://github.com/Microsoft/RTVS/wiki/plot-1to100.PNG
 
b. Since the plot window is a Visual Studio tool window:

it supports all of the standard tool window operations such as tearing off the window into its own top level window:
 
Docking it in various parts of the IDE:
 
c.The plot window will resize the contained plot as the window is resized:

d. The current implementation just re-hosts the  plot window. For details, see the functional spec for the production level behavior of the plot window.
